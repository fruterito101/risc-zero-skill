# RISC Zero — Deploy en Monad

Guía completa para deployear el RISC Zero Verifier en Monad.

## Prerequisitos

```bash
# Foundry instalado
curl -L https://foundry.paradigm.xyz | bash
foundryup

# RISC Zero toolchain
curl -L https://risczero.com/install | bash
rzup install
```

## Paso 1: Clonar risc0-ethereum

```bash
git clone https://github.com/risc0/risc0-ethereum.git
cd risc0-ethereum
git checkout release-3.0  # Usar release estable

# Instalar dependencias
git submodule update --init --recursive
forge install
```

## Paso 2: Configurar Variables

```bash
# Crear .env
cat > .env << 'EOF'
# Monad Testnet
RPC_URL=https://testnet-rpc.monad.xyz
CHAIN_ID=10143

# Tu wallet para deploy
PRIVATE_KEY=0x...tu_private_key...

# Etherscan (para verificar, si Monad tiene)
ETHERSCAN_API_KEY=
EOF

source .env
```

## Paso 3: Script de Deploy

```solidity
// script/DeployMonad.s.sol
// SPDX-License-Identifier: Apache-2.0
pragma solidity ^0.8.20;

import {Script, console} from "forge-std/Script.sol";
import {RiscZeroGroth16Verifier} from "../contracts/src/groth16/RiscZeroGroth16Verifier.sol";
import {RiscZeroVerifierRouter} from "../contracts/src/RiscZeroVerifierRouter.sol";
import {RiscZeroVerifierEmergencyStop} from "../contracts/src/RiscZeroVerifierEmergencyStop.sol";
import {ControlID} from "../contracts/src/groth16/ControlID.sol";

contract DeployMonad is Script {
    function run() external {
        uint256 deployerPrivateKey = vm.envUint("PRIVATE_KEY");
        address deployer = vm.addr(deployerPrivateKey);
        
        console.log("Deploying to Monad...");
        console.log("Deployer:", deployer);
        
        vm.startBroadcast(deployerPrivateKey);
        
        // 1. Deploy Groth16 Verifier
        RiscZeroGroth16Verifier groth16Verifier = new RiscZeroGroth16Verifier(
            ControlID.CONTROL_ROOT,
            ControlID.BN254_CONTROL_ID
        );
        console.log("RiscZeroGroth16Verifier:", address(groth16Verifier));
        
        // 2. Deploy Emergency Stop Wrapper
        RiscZeroVerifierEmergencyStop emergencyStop = new RiscZeroVerifierEmergencyStop(
            groth16Verifier,
            deployer  // Guardian address
        );
        console.log("RiscZeroVerifierEmergencyStop:", address(emergencyStop));
        
        // 3. Deploy Router
        RiscZeroVerifierRouter router = new RiscZeroVerifierRouter(deployer);
        console.log("RiscZeroVerifierRouter:", address(router));
        
        // 4. Register verifier in router
        bytes4 selector = emergencyStop.SELECTOR();
        router.addVerifier(selector, emergencyStop);
        console.log("Verifier registered with selector:", vm.toString(selector));
        
        vm.stopBroadcast();
        
        console.log("");
        console.log("=== DEPLOYMENT COMPLETE ===");
        console.log("Use this address in your contracts:");
        console.log("VERIFIER_ADDRESS:", address(router));
    }
}
```

## Paso 4: Deploy

```bash
# Simular primero (dry run)
forge script script/DeployMonad.s.sol:DeployMonad \
  --rpc-url $RPC_URL \
  -vvvv

# Deploy real
forge script script/DeployMonad.s.sol:DeployMonad \
  --rpc-url $RPC_URL \
  --broadcast \
  -vvvv

# Si quieres verificar (cuando Monad tenga explorer)
forge script script/DeployMonad.s.sol:DeployMonad \
  --rpc-url $RPC_URL \
  --broadcast \
  --verify
```

## Paso 5: Guardar Direcciones

Después del deploy, guarda las direcciones:

```bash
# monad-verifier-addresses.json
{
  "chain": "monad-testnet",
  "chainId": 10143,
  "contracts": {
    "RiscZeroGroth16Verifier": "0x...",
    "RiscZeroVerifierEmergencyStop": "0x...",
    "RiscZeroVerifierRouter": "0x..."
  },
  "deployedAt": "2026-02-14",
  "deployer": "0x..."
}
```

## Paso 6: Verificar que Funciona

```solidity
// test/MonadVerifier.t.sol
// SPDX-License-Identifier: Apache-2.0
pragma solidity ^0.8.20;

import "forge-std/Test.sol";
import {IRiscZeroVerifier} from "../contracts/src/IRiscZeroVerifier.sol";

contract MonadVerifierTest is Test {
    IRiscZeroVerifier verifier;
    
    function setUp() public {
        // Fork Monad testnet
        vm.createSelectFork(vm.envString("RPC_URL"));
        verifier = IRiscZeroVerifier(0x...); // Tu deployed address
    }
    
    function testVerifierDeployed() public {
        // Verificar que el contrato existe
        assertTrue(address(verifier).code.length > 0);
    }
    
    function testVerifyFailsWithBadProof() public {
        bytes memory badSeal = hex"deadbeef";
        bytes32 imageId = bytes32(uint256(1));
        bytes32 journalDigest = sha256("test");
        
        // Debe revertir con proof inválido
        vm.expectRevert();
        verifier.verify(badSeal, imageId, journalDigest);
    }
}
```

```bash
# Correr test
forge test --match-contract MonadVerifierTest -vvv
```

## Uso en tus Contratos

```solidity
// contracts/Genesis.sol
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import {IRiscZeroVerifier} from "risc0/IRiscZeroVerifier.sol";

contract Genesis {
    // Usar la dirección deployeada
    IRiscZeroVerifier public constant VERIFIER = IRiscZeroVerifier(
        0x... // Tu RiscZeroVerifierRouter address
    );
    
    bytes32 public immutable BREEDING_IMAGE_ID;
    
    constructor(bytes32 _imageId) {
        BREEDING_IMAGE_ID = _imageId;
    }
    
    function breed(
        uint256 parentA,
        uint256 parentB,
        bytes calldata seal,
        bytes calldata journal
    ) external returns (uint256) {
        // Verificar ZK proof
        VERIFIER.verify(seal, BREEDING_IMAGE_ID, sha256(journal));
        
        // Lógica de breeding...
    }
}
```

## Gas Estimations en Monad

| Operación | Gas | Costo Estimado |
|-----------|-----|----------------|
| Deploy Groth16Verifier | ~2,500,000 | ~$5 |
| Deploy Router | ~500,000 | ~$1 |
| Deploy EmergencyStop | ~300,000 | ~$0.50 |
| verify() call | ~230,000 | ~$0.05 |

**Total deploy: ~$6-7**
**Cada verificación: ~$0.05**

## Troubleshooting

### Error: "Precompile not found"

Monad debe tener el precompile BN254 (ecPairing). Si no:

```solidity
// Alternativa: usar verificador en Solidity puro
// Más caro en gas pero no requiere precompile
import {Groth16Verifier} from "snarkjs/Groth16Verifier.sol";
```

### Error: "Out of gas"

Aumentar gas limit:

```bash
forge script ... --gas-limit 5000000
```

### Error: "Invalid proof"

Verificar que:
1. Seal está en formato correcto (Groth16)
2. Image ID coincide con el guest compilado
3. Journal digest es sha256(journal), no keccak

## Archivos Importantes

```
risc0-ethereum/
├── contracts/
│   └── src/
│       ├── IRiscZeroVerifier.sol      # Interface
│       ├── RiscZeroVerifierRouter.sol # Router principal
│       ├── RiscZeroVerifierEmergencyStop.sol
│       └── groth16/
│           ├── RiscZeroGroth16Verifier.sol  # Verifier core
│           └── ControlID.sol                 # Control IDs
├── script/
│   └── DeployMonad.s.sol  # Script que creamos
└── lib/
    └── forge-std/
```

## Siguiente

Una vez deployeado, usa `GENESIS-TEMPLATE.md` para implementar los contratos de Genesis.
