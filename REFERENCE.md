# RISC Zero — Reference Completa

## Terminología

| Término | Definición |
|---------|------------|
| **zkVM** | Zero-Knowledge Virtual Machine - ejecuta código y genera proofs |
| **Guest** | Código que corre DENTRO del zkVM (lo que se prueba) |
| **Host** | Código que corre FUERA del zkVM (orquesta) |
| **Receipt** | Proof de ejecución = Journal + Seal |
| **Journal** | Output público del guest |
| **Seal** | Proof criptográfico (opaco) |
| **Image ID** | Hash del programa guest (identifica qué código corrió) |
| **Segment** | Porción del execution trace |
| **Session** | Ejecución completa = múltiples segments |
| **Control ID** | Hash de las control columns del circuito |
| **Control Root** | Merkle root de todos los Control IDs permitidos |
| **ELF Binary** | Executable format para RISC-V |
| **Execution Trace** | Registro completo de la ejecución |
| **Groth16** | Sistema de prueba para proofs pequeños (onchain) |
| **STARK** | Sistema de prueba escalable y transparente |
| **Prover** | Componente que genera proofs |
| **Verifier** | Componente que verifica proofs |
| **Bonsai/Boundless** | Servicio de proving remoto |

## Crates Principales

| Crate | Propósito | Features |
|-------|-----------|----------|
| `risc0-zkvm` | Core zkVM | `client`, `prove`, `cuda` |
| `risc0-build` | Compilar guests | - |
| `risc0-groth16` | Proofs Groth16 | - |
| `bonsai-sdk` | Proving remoto | - |
| `risc0-ethereum` | Contratos Solidity | - |

## API Reference

### Guest Environment

```rust
use risc0_zkvm::guest::env;

// Leer input privado
let value: T = env::read();

// Escribir output público
env::commit(&value);

// Logging (solo debug)
env::log("message");

// Verificar otro receipt (composición)
env::verify(image_id, &journal).unwrap();

// Panic (aborta ejecución)
panic!("error");
```

### Host Environment

```rust
use risc0_zkvm::{ExecutorEnv, default_prover, ProverOpts};

// Construir environment
let env = ExecutorEnv::builder()
    .write(&input).unwrap()
    .build().unwrap();

// Obtener prover
let prover = default_prover();

// Generar proof
let prove_info = prover.prove(env, GUEST_ELF).unwrap();
let receipt = prove_info.receipt;

// Verificar
receipt.verify(GUEST_ID).unwrap();

// Leer journal
let output: T = receipt.journal.decode().unwrap();

// Obtener seal para onchain
let seal = receipt.inner.groth16().unwrap().seal.clone();
```

### Solidity Interface

```solidity
interface IRiscZeroVerifier {
    /// @notice Verifica un receipt
    /// @param seal El seal del receipt (Groth16 proof)
    /// @param imageId El image ID del programa guest
    /// @param journalDigest SHA256 del journal
    function verify(
        bytes calldata seal,
        bytes32 imageId,
        bytes32 journalDigest
    ) external view;
}
```

## Environment Variables

| Variable | Propósito | Valores |
|----------|-----------|---------|
| `RISC0_DEV_MODE` | Dev mode (no proofs reales) | `0`, `1` |
| `RISC0_PROVER` | Backend de proving | `local`, `bonsai` |
| `BONSAI_API_KEY` | API key para Bonsai | string |
| `BONSAI_API_URL` | URL de Bonsai | URL |
| `RISC0_USE_DOCKER` | Builds determinísticos | `0`, `1` |
| `RUST_LOG` | Logging level | `info`, `debug`, etc |

## Comandos CLI

```bash
# Instalar toolchain
curl -L https://risczero.com/install | bash
rzup install

# Verificar instalación
cargo risczero --version

# Crear proyecto
cargo risczero new my_project --guest-name my_guest

# Build
cargo build --release

# Run (dev mode)
RISC0_DEV_MODE=1 cargo run --release

# Run (real proofs)
RISC0_DEV_MODE=0 cargo run --release

# Ver estadísticas
RISC0_DEV_MODE=1 RUST_LOG=info cargo run --release
```

## Estructura de Proyecto

```
my_project/
├── Cargo.toml                 # Workspace
├── host/
│   ├── Cargo.toml
│   └── src/
│       └── main.rs            # Host code
├── methods/
│   ├── Cargo.toml
│   ├── build.rs               # Build script
│   ├── guest/
│   │   ├── Cargo.toml
│   │   └── src/
│       │   └── main.rs        # Guest code (SE PRUEBA)
│   └── src/
│       └── lib.rs             # Image IDs generados
└── contracts/                 # (opcional) Solidity
    ├── src/
    │   └── MyContract.sol
    └── foundry.toml
```

## Cargo.toml Templates

### Workspace (root)

```toml
[workspace]
resolver = "2"
members = ["host", "methods"]

[workspace.dependencies]
risc0-zkvm = "1.0"
risc0-build = "1.0"
serde = { version = "1.0", features = ["derive"] }
```

### Host

```toml
[package]
name = "host"
version = "0.1.0"
edition = "2021"

[dependencies]
methods = { path = "../methods" }
risc0-zkvm = { workspace = true, features = ["client"] }
serde = { workspace = true }
anyhow = "1.0"
```

### Methods (guest wrapper)

```toml
[package]
name = "methods"
version = "0.1.0"
edition = "2021"

[build-dependencies]
risc0-build = { workspace = true }

[dependencies]
risc0-zkvm = { workspace = true }
```

### Guest

```toml
[package]
name = "guest"
version = "0.1.0"
edition = "2021"

[dependencies]
risc0-zkvm = { workspace = true, default-features = false }
serde = { version = "1.0", default-features = false, features = ["derive"] }
```

## Security

| Parámetro | Valor |
|-----------|-------|
| Bits de seguridad | 96-99 bits |
| Zero-knowledge | Perfecto |
| Quantum-safe (STARK) | ✅ |
| Quantum-safe (Groth16) | ❌ |

## Precompiles Requeridos

Para verificación Groth16 onchain:

| Precompile | Address | Propósito |
|------------|---------|-----------|
| ecAdd | 0x06 | EC addition |
| ecMul | 0x07 | EC multiplication |
| ecPairing | 0x08 | Pairing check (BN254) |

**Monad los tiene** (EVM-equivalent).

## Links

| Recurso | URL |
|---------|-----|
| Docs | https://dev.risczero.com |
| GitHub Core | https://github.com/risc0/risc0 |
| GitHub Ethereum | https://github.com/risc0/risc0-ethereum |
| Crates.io | https://crates.io/crates/risc0-zkvm |
| Docs.rs | https://docs.rs/risc0-zkvm |
| Discord | https://discord.gg/risczero |
| Boundless | https://docs.beboundless.xyz |

## Versiones

| Componente | Versión Actual |
|------------|----------------|
| risc0-zkvm | 3.0.x |
| Rust Toolchain | 1.81.0 |
| Solidity Verifier | release-3.0 |
