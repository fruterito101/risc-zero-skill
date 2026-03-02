# RISC Zero — Quick Start

## Requisitos

- Rust (via rustup)
- 16GB+ RAM (para proofs locales)
- Linux x86-64 o macOS arm64

## Paso 1: Instalar Toolchain

```bash
# Instalar rzup
curl -L https://risczero.com/install | bash

# Reiniciar terminal, luego:
rzup install

# Verificar instalación
cargo risczero --version
```

## Paso 2: Crear Proyecto

```bash
cargo risczero new genesis_zk --guest-name ownership_proof
cd genesis_zk
```

## Paso 3: Estructura Generada

```
genesis_zk/
├── Cargo.toml              # Workspace config
├── host/
│   ├── Cargo.toml
│   └── src/
│       └── main.rs         # Tu código host
└── methods/
    ├── Cargo.toml
    ├── guest/
    │   ├── Cargo.toml
    │   └── src/
    │       └── main.rs     # Tu código guest (ESTO SE PRUEBA)
    └── src/
        └── lib.rs          # Image IDs auto-generados
```

## Paso 4: Escribir Guest (lo que se prueba)

```rust
// methods/guest/src/main.rs
use risc0_zkvm::guest::env;

risc0_zkvm::guest::entry!(main);

fn main() {
    // Leer inputs privados del host
    let owner: [u8; 20] = env::read();
    let agent_id: u64 = env::read();
    let secret_data: Vec<u8> = env::read();
    
    // Tu lógica privada
    let is_valid = verify_ownership(owner, agent_id, &secret_data);
    
    // Commit resultado público (esto va al journal)
    env::commit(&is_valid);
    env::commit(&agent_id);  // Revelar qué agent, no los datos
}

fn verify_ownership(owner: [u8; 20], agent_id: u64, data: &[u8]) -> bool {
    // Tu lógica de verificación
    !data.is_empty() && agent_id > 0
}
```

## Paso 5: Escribir Host (orquestador)

```rust
// host/src/main.rs
use methods::{OWNERSHIP_PROOF_ELF, OWNERSHIP_PROOF_ID};
use risc0_zkvm::{default_prover, ExecutorEnv};

fn main() {
    // Datos privados (nunca se revelan)
    let owner: [u8; 20] = [0x12; 20];
    let agent_id: u64 = 42;
    let secret_data = vec![1, 2, 3, 4, 5];
    
    // Construir environment con inputs
    let env = ExecutorEnv::builder()
        .write(&owner).unwrap()
        .write(&agent_id).unwrap()
        .write(&secret_data).unwrap()
        .build()
        .unwrap();
    
    // Generar proof
    let prover = default_prover();
    let prove_info = prover.prove(env, OWNERSHIP_PROOF_ELF).unwrap();
    let receipt = prove_info.receipt;
    
    // Verificar localmente
    receipt.verify(OWNERSHIP_PROOF_ID).unwrap();
    
    // Leer journal (output público)
    let (is_valid, proven_agent_id): (bool, u64) = receipt.journal.decode().unwrap();
    
    println!("Proof generado!");
    println!("Agent {} ownership válido: {}", proven_agent_id, is_valid);
    
    // El receipt.seal es lo que va onchain para verificación
}
```

## Paso 6: Correr

```bash
# Desarrollo rápido (sin proof real)
RISC0_DEV_MODE=1 cargo run --release

# Producción (genera proof real - toma tiempo)
RISC0_DEV_MODE=0 cargo run --release
```

## Paso 7: Ver Estadísticas

```bash
RISC0_DEV_MODE=1 RUST_LOG=info cargo run --release
```

Output:
```
Total Cycles: 1234567
Session Cycles: 1000000
Segments: 5
Execution time: 2.3s
```

## Siguiente Paso

Ver `EVM-INTEGRATION.md` para verificar proofs onchain en Monad.
