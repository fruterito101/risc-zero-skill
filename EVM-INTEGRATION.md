# RISC Zero — EVM Integration

Verificar proofs de RISC Zero en Ethereum, Monad, y otras chains EVM.

## Arquitectura

```
┌──────────────────────────────────────────────────────────┐
│                       OFFCHAIN                            │
├──────────────────────────────────────────────────────────┤
│  1. Guest code ejecuta en zkVM                           │
│  2. Genera STARK proof                                   │
│  3. STARK → Groth16 SNARK (pequeño, barato de verificar) │
│  4. Receipt = { journal, seal (Groth16) }                │
└──────────────────────────────────────────────────────────┘
                           ↓
┌──────────────────────────────────────────────────────────┐
│                      ONCHAIN (Monad)                      │
├──────────────────────────────────────────────────────────┤
│  5. Submit receipt a tu contract                         │
│  6. Tu contract llama RiscZeroVerifier.verify()          │
│  7. Si válido → ejecutar lógica                          │
└──────────────────────────────────────────────────────────┘
```

## Setup con Foundry

### 1. Crear Proyecto

```bash
# Usar template oficial
forge init -t risc0/risc0-foundry-template ./my_project
cd my_project

# Instalar dependencias
git submodule update --init
forge install
```

### 2. Estructura

```
my_project/
├── contracts/
│   ├── YourContract.sol    # Tu contrato
│   └── ImageID.sol         # Auto-generado con Image IDs
├── methods/
│   └── guest/
│       └── src/
│           └── main.rs     # Guest code
├── apps/
│   └── src/
│       └── bin/
│           └── publisher.rs # Submits proofs onchain
└── tests/
    └── YourContract.t.sol  # Tests
```

## Contratos

### Verifier Contract (ya deployeado)

RISC Zero tiene verifiers deployeados en varias chains:

```solidity
// Direcciones oficiales
// Ethereum Mainnet: 0x...
// Sepolia: 0x...
// Para Monad: deployear o usar el oficial cuando esté disponible
```

### Tu Contrato de Aplicación

```solidity
// contracts/Genesis.sol
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import {IRiscZeroVerifier} from "risc0/IRiscZeroVerifier.sol";

contract Genesis {
    IRiscZeroVerifier public immutable verifier;
    bytes32 public immutable imageId;
    
    // Estado
    mapping(uint256 => address) public agentOwner;
    mapping(uint256 => bytes32) public agentDnaHash;
    
    event AgentCreated(uint256 indexed agentId, address owner, bytes32 dnaHash);
    event BreedingCompleted(uint256 indexed childId, uint256 parentA, uint256 parentB);
    
    constructor(IRiscZeroVerifier _verifier, bytes32 _imageId) {
        verifier = _verifier;
        imageId = _imageId;
    }
    
    /// @notice Verificar ownership de un agent
    function verifyOwnership(
        uint256 agentId,
        bytes calldata seal,
        bytes calldata journal
    ) external view returns (bool) {
        // Verificar el proof
        verifier.verify(seal, imageId, sha256(journal));
        
        // Decodificar journal
        (address provenOwner, uint256 provenAgentId, bool isValid) = 
            abi.decode(journal, (address, uint256, bool));
        
        require(provenAgentId == agentId, "Agent ID mismatch");
        require(isValid, "Invalid ownership proof");
        
        return provenOwner == agentOwner[agentId];
    }
    
    /// @notice Breeding de dos agents
    function breed(
        uint256 parentA,
        uint256 parentB,
        bytes calldata seal,
        bytes calldata journal
    ) external returns (uint256 childId) {
        // Verificar que caller es owner de ambos parents
        require(agentOwner[parentA] == msg.sender, "Not owner of parent A");
        require(agentOwner[parentB] == msg.sender, "Not owner of parent B");
        
        // Verificar el ZK proof de breeding válido
        verifier.verify(seal, imageId, sha256(journal));
        
        // Decodificar resultado del breeding (child DNA hash)
        (bytes32 childDnaHash, uint256 _parentA, uint256 _parentB) = 
            abi.decode(journal, (bytes32, uint256, uint256));
        
        require(_parentA == parentA && _parentB == parentB, "Parent mismatch");
        
        // Crear nuevo agent
        childId = uint256(keccak256(abi.encodePacked(block.timestamp, parentA, parentB)));
        agentOwner[childId] = msg.sender;
        agentDnaHash[childId] = childDnaHash;
        
        emit BreedingCompleted(childId, parentA, parentB);
    }
}
```

## Publisher (submits proofs)

```rust
// apps/src/bin/publisher.rs
use alloy::{
    providers::ProviderBuilder,
    signers::local::PrivateKeySigner,
};
use methods::{BREEDING_ELF, BREEDING_ID};
use risc0_zkvm::{default_prover, ExecutorEnv};

#[tokio::main]
async fn main() -> anyhow::Result<()> {
    // Setup provider
    let rpc_url = std::env::var("RPC_URL")?;
    let private_key = std::env::var("PRIVATE_KEY")?;
    
    let signer: PrivateKeySigner = private_key.parse()?;
    let provider = ProviderBuilder::new()
        .with_recommended_fillers()
        .signer(signer)
        .on_http(rpc_url.parse()?);
    
    // Inputs para breeding
    let parent_a_dna = get_agent_dna(1);
    let parent_b_dna = get_agent_dna(2);
    
    // Generar proof
    let env = ExecutorEnv::builder()
        .write(&parent_a_dna)?
        .write(&parent_b_dna)?
        .build()?;
    
    let receipt = default_prover()
        .prove(env, BREEDING_ELF)?
        .receipt;
    
    // Convertir a formato onchain
    let seal = receipt.inner.groth16()?.seal.clone();
    let journal = receipt.journal.bytes.clone();
    
    // Submit transacción
    let contract = Genesis::new(CONTRACT_ADDRESS, provider);
    let tx = contract.breed(1, 2, seal.into(), journal.into());
    let receipt = tx.send().await?.get_receipt().await?;
    
    println!("Breeding tx: {:?}", receipt.transaction_hash);
    Ok(())
}
```

## Testing

```solidity
// tests/Genesis.t.sol
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "forge-std/Test.sol";
import "../contracts/Genesis.sol";

contract GenesisTest is Test {
    Genesis genesis;
    
    function setUp() public {
        // En dev mode, usar MockVerifier
        // En producción, usar RiscZeroGroth16Verifier
        genesis = new Genesis(
            IRiscZeroVerifier(address(mockVerifier)),
            bytes32(BREEDING_IMAGE_ID)
        );
    }
    
    function testBreeding() public {
        // Test con mock proof
        bytes memory seal = hex"...";
        bytes memory journal = abi.encode(childDnaHash, 1, 2);
        
        uint256 childId = genesis.breed(1, 2, seal, journal);
        assertGt(childId, 0);
    }
}
```

## Correr Tests

```bash
# Dev mode (mock proofs)
RISC0_DEV_MODE=true forge test -vvv

# Producción (real proofs)
RISC0_DEV_MODE=false forge test -vvv
```

## Deploy a Monad

```bash
# 1. Exportar variables
export RPC_URL="https://testnet-rpc.monad.xyz"
export PRIVATE_KEY="0x..."
export VERIFIER_ADDRESS="0x..."  # Cuando esté disponible

# 2. Deploy
forge script script/Deploy.s.sol --rpc-url $RPC_URL --broadcast

# 3. Verify (opcional)
forge verify-contract $CONTRACT_ADDRESS Genesis --chain monad
```

## Gas Costs

| Operación | Gas Aproximado |
|-----------|----------------|
| Groth16 verify | ~230,000 |
| Tu lógica | Variable |
| **Total typical** | ~300,000-500,000 |

En Monad esto es muy barato (~centavos).

## Siguiente

Ver `GENESIS-TEMPLATE.md` para el template específico del proyecto Genesis.
