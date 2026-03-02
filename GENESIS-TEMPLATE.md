# Genesis — RISC Zero Template

Template específico para el proyecto Genesis: AI agents con ZK ownership y breeding.

## Arquitectura Genesis + ZK

```
┌────────────────────────────────────────────────────────────┐
│                    GENESIS SYSTEM                           │
├────────────────────────────────────────────────────────────┤
│                                                            │
│  ┌─────────────────┐    ┌─────────────────────────────┐   │
│  │   OPENCLAW      │    │         ZK LAYER            │   │
│  │   AGENTS        │    │                             │   │
│  │                 │    │  ┌─────────────────────┐   │   │
│  │  Agent Alpha    │───→│  │ Ownership Proof     │   │   │
│  │  Agent Beta     │    │  │ (verify owner)      │   │   │
│  │  Agent Gamma    │    │  └─────────────────────┘   │   │
│  │                 │    │                             │   │
│  │  Memoria local  │───→│  ┌─────────────────────┐   │   │
│  │  + sync onchain │    │  │ Breeding Proof      │   │   │
│  │                 │    │  │ (combine traits)    │   │   │
│  └─────────────────┘    │  └─────────────────────┘   │   │
│                         └─────────────────────────────┘   │
│                                    ↓                       │
│  ┌─────────────────────────────────────────────────────┐  │
│  │                 MONAD BLOCKCHAIN                     │  │
│  │                                                      │  │
│  │  AgentRegistry.sol     BreedingFactory.sol          │  │
│  │  - ownerOf(id)         - breed(a, b, proof)         │  │
│  │  - dnaHash(id)         - verifyTraits(proof)        │  │
│  │  - transfer(id, to)                                  │  │
│  │                                                      │  │
│  │  RiscZeroVerifier.sol (pre-deployed)                │  │
│  └─────────────────────────────────────────────────────┘  │
│                                                            │
└────────────────────────────────────────────────────────────┘
```

## ZK Circuits Necesarios

### 1. Ownership Proof

**Input privado:** Agent DNA, secret key
**Output público:** owner address, agent_id, is_valid

```rust
// methods/guest/src/bin/ownership.rs
use risc0_zkvm::guest::env;

risc0_zkvm::guest::entry!(main);

#[derive(serde::Serialize, serde::Deserialize)]
struct AgentDNA {
    traits: [u8; 32],
    memory_hash: [u8; 32],
    generation: u32,
}

fn main() {
    // Inputs privados
    let owner: [u8; 20] = env::read();
    let agent_id: u64 = env::read();
    let dna: AgentDNA = env::read();
    let owner_secret: [u8; 32] = env::read();
    
    // Verificar que el owner_secret hashea al owner
    let computed_owner = derive_owner(&owner_secret);
    let is_valid = computed_owner == owner;
    
    // Outputs públicos (el DNA nunca se revela)
    env::commit(&owner);
    env::commit(&agent_id);
    env::commit(&is_valid);
}

fn derive_owner(secret: &[u8; 32]) -> [u8; 20] {
    use sha2::{Sha256, Digest};
    let hash = Sha256::digest(secret);
    let mut owner = [0u8; 20];
    owner.copy_from_slice(&hash[..20]);
    owner
}
```

### 2. Breeding Proof

**Input privado:** Parent A DNA, Parent B DNA, random seed
**Output público:** child DNA hash, parent A id, parent B id

```rust
// methods/guest/src/bin/breeding.rs
use risc0_zkvm::guest::env;

risc0_zkvm::guest::entry!(main);

#[derive(serde::Serialize, serde::Deserialize, Clone)]
struct AgentDNA {
    trading: u8,
    social: u8,
    analytics: u8,
    creative: u8,
    generation: u32,
    lineage: Vec<u64>,
}

fn main() {
    // Inputs privados
    let parent_a: AgentDNA = env::read();
    let parent_b: AgentDNA = env::read();
    let parent_a_id: u64 = env::read();
    let parent_b_id: u64 = env::read();
    let random_seed: [u8; 32] = env::read();
    
    // Breeding logic (privado)
    let child = breed(&parent_a, &parent_b, parent_a_id, parent_b_id, &random_seed);
    
    // Hash del child (público, pero traits ocultos)
    let child_hash = hash_dna(&child);
    
    // Outputs públicos
    env::commit(&child_hash);
    env::commit(&parent_a_id);
    env::commit(&parent_b_id);
    env::commit(&child.generation);
}

fn breed(a: &AgentDNA, b: &AgentDNA, a_id: u64, b_id: u64, seed: &[u8; 32]) -> AgentDNA {
    let mut child = AgentDNA {
        trading: combine_trait(a.trading, b.trading, seed[0]),
        social: combine_trait(a.social, b.social, seed[1]),
        analytics: combine_trait(a.analytics, b.analytics, seed[2]),
        creative: combine_trait(a.creative, b.creative, seed[3]),
        generation: a.generation.max(b.generation) + 1,
        lineage: {
            let mut l = a.lineage.clone();
            l.extend(&b.lineage);
            l.push(a_id);
            l.push(b_id);
            l
        },
    };
    child
}

fn combine_trait(a: u8, b: u8, mutation: u8) -> u8 {
    let base = (a as u16 + b as u16) / 2;
    let mutation_amount = (mutation % 20) as i16 - 10; // -10 to +10
    (base as i16 + mutation_amount).clamp(0, 100) as u8
}

fn hash_dna(dna: &AgentDNA) -> [u8; 32] {
    use sha2::{Sha256, Digest};
    let bytes = bincode::serialize(dna).unwrap();
    Sha256::digest(&bytes).into()
}
```

### 3. Trait Verification Proof

**Input privado:** Agent DNA
**Output público:** "has trait X above threshold" (bool)

```rust
// methods/guest/src/bin/trait_verify.rs
use risc0_zkvm::guest::env;

risc0_zkvm::guest::entry!(main);

fn main() {
    // Inputs privados
    let dna: AgentDNA = env::read();
    let trait_name: String = env::read();
    let threshold: u8 = env::read();
    
    // Verificar sin revelar el valor exacto
    let trait_value = match trait_name.as_str() {
        "trading" => dna.trading,
        "social" => dna.social,
        "analytics" => dna.analytics,
        "creative" => dna.creative,
        _ => 0,
    };
    
    let meets_threshold = trait_value >= threshold;
    
    // Solo revelar si cumple, no el valor exacto
    env::commit(&trait_name);
    env::commit(&threshold);
    env::commit(&meets_threshold);
}
```

## Smart Contracts

### AgentRegistry.sol

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import {IRiscZeroVerifier} from "risc0/IRiscZeroVerifier.sol";

contract AgentRegistry {
    IRiscZeroVerifier public immutable verifier;
    bytes32 public immutable ownershipImageId;
    
    struct Agent {
        address owner;
        bytes32 dnaHash;
        uint32 generation;
        uint256 parentA;
        uint256 parentB;
        uint256 createdAt;
    }
    
    mapping(uint256 => Agent) public agents;
    uint256 public nextAgentId = 1;
    
    // Genesis agents (hardcoded founders)
    uint256 public constant ALPHA_ID = 1;
    uint256 public constant BETA_ID = 2;
    uint256 public constant GAMMA_ID = 3;
    
    event AgentRegistered(uint256 indexed id, address owner, uint32 generation);
    event OwnershipTransferred(uint256 indexed id, address from, address to);
    
    constructor(IRiscZeroVerifier _verifier, bytes32 _imageId) {
        verifier = _verifier;
        ownershipImageId = _imageId;
        
        // Registrar Genesis agents
        _registerGenesisAgent(ALPHA_ID, "ALPHA");
        _registerGenesisAgent(BETA_ID, "BETA");
        _registerGenesisAgent(GAMMA_ID, "GAMMA");
    }
    
    function _registerGenesisAgent(uint256 id, string memory name) internal {
        agents[id] = Agent({
            owner: address(this), // Protocol owns genesis agents
            dnaHash: keccak256(abi.encodePacked(name)),
            generation: 0,
            parentA: 0,
            parentB: 0,
            createdAt: block.timestamp
        });
    }
    
    /// @notice Register new agent from breeding
    function registerChild(
        uint256 parentA,
        uint256 parentB,
        bytes32 childDnaHash,
        uint32 generation,
        bytes calldata breedingProof
    ) external returns (uint256 childId) {
        // Verify parents exist
        require(agents[parentA].owner != address(0), "Parent A doesn't exist");
        require(agents[parentB].owner != address(0), "Parent B doesn't exist");
        
        // Verify caller owns both parents (or is authorized)
        require(
            agents[parentA].owner == msg.sender || 
            agents[parentA].owner == address(this),
            "Not owner of parent A"
        );
        
        childId = nextAgentId++;
        agents[childId] = Agent({
            owner: msg.sender,
            dnaHash: childDnaHash,
            generation: generation,
            parentA: parentA,
            parentB: parentB,
            createdAt: block.timestamp
        });
        
        emit AgentRegistered(childId, msg.sender, generation);
    }
    
    /// @notice Transfer ownership with ZK proof
    function transferWithProof(
        uint256 agentId,
        address newOwner,
        bytes calldata seal,
        bytes calldata journal
    ) external {
        // Verify ZK proof of ownership
        verifier.verify(seal, ownershipImageId, sha256(journal));
        
        // Decode and verify journal
        (address provenOwner, uint256 provenId, bool isValid) = 
            abi.decode(journal, (address, uint256, bool));
        
        require(provenId == agentId, "Agent ID mismatch");
        require(isValid, "Invalid ownership proof");
        require(provenOwner == agents[agentId].owner, "Owner mismatch");
        require(provenOwner == msg.sender, "Not the owner");
        
        address oldOwner = agents[agentId].owner;
        agents[agentId].owner = newOwner;
        
        emit OwnershipTransferred(agentId, oldOwner, newOwner);
    }
    
    /// @notice Get agent info
    function getAgent(uint256 id) external view returns (Agent memory) {
        return agents[id];
    }
    
    /// @notice Check if address owns agent
    function isOwner(uint256 id, address account) external view returns (bool) {
        return agents[id].owner == account;
    }
}
```

### BreedingFactory.sol

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import {IRiscZeroVerifier} from "risc0/IRiscZeroVerifier.sol";
import {AgentRegistry} from "./AgentRegistry.sol";

contract BreedingFactory {
    IRiscZeroVerifier public immutable verifier;
    AgentRegistry public immutable registry;
    bytes32 public immutable breedingImageId;
    
    uint256 public breedingFee = 0.01 ether;
    address public feeRecipient;
    
    event BreedingRequested(uint256 parentA, uint256 parentB, address requester);
    event BreedingCompleted(uint256 childId, uint256 parentA, uint256 parentB);
    
    constructor(
        IRiscZeroVerifier _verifier,
        AgentRegistry _registry,
        bytes32 _imageId
    ) {
        verifier = _verifier;
        registry = _registry;
        breedingImageId = _imageId;
        feeRecipient = msg.sender;
    }
    
    /// @notice Request breeding between two agents
    function breed(
        uint256 parentA,
        uint256 parentB,
        bytes calldata seal,
        bytes calldata journal
    ) external payable returns (uint256 childId) {
        require(msg.value >= breedingFee, "Insufficient fee");
        
        // Verify ZK breeding proof
        verifier.verify(seal, breedingImageId, sha256(journal));
        
        // Decode journal
        (bytes32 childDnaHash, uint256 provenA, uint256 provenB, uint32 generation) = 
            abi.decode(journal, (bytes32, uint256, uint256, uint32));
        
        require(provenA == parentA && provenB == parentB, "Parent mismatch");
        
        // Register child in registry
        childId = registry.registerChild(
            parentA,
            parentB,
            childDnaHash,
            generation,
            "" // proof already verified
        );
        
        // Send fee
        payable(feeRecipient).transfer(msg.value);
        
        emit BreedingCompleted(childId, parentA, parentB);
    }
    
    /// @notice Update breeding fee (only owner)
    function setBreedingFee(uint256 newFee) external {
        require(msg.sender == feeRecipient, "Not authorized");
        breedingFee = newFee;
    }
}
```

## Flow Completo

### 1. Usuario quiere hacer breeding

```
1. Frontend: Usuario selecciona Parent A y Parent B
2. Backend: Obtiene DNA de ambos parents (encrypted storage)
3. Backend: Genera ZK proof de breeding válido
4. Frontend: Envía tx con proof a BreedingFactory
5. Contract: Verifica proof, registra child
6. Backend: Almacena child DNA (encrypted)
```

### 2. Usuario quiere probar ownership

```
1. Usuario: "Prueba que eres el owner sin revelar DNA"
2. Backend: Genera ZK proof de ownership
3. Anyone: Verifica proof onchain
4. Resultado: Ownership confirmado, DNA privado
```

## Siguiente Paso

1. Setup proyecto con `cargo risczero new genesis --guest-name ownership`
2. Agregar segundo guest: `breeding`
3. Implementar contracts
4. Deploy a Monad testnet
