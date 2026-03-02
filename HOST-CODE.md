# RISC Zero — Host Code Patterns

El host es el código que corre FUERA del zkVM. Orquesta la ejecución y proof generation.

## Estructura Básica

```rust
// host/src/main.rs
use methods::{GUEST_ELF, GUEST_ID};
use risc0_zkvm::{default_prover, ExecutorEnv};

fn main() {
    // 1. Preparar inputs
    let private_input = get_private_data();
    
    // 2. Construir environment
    let env = ExecutorEnv::builder()
        .write(&private_input).unwrap()
        .build()
        .unwrap();
    
    // 3. Generar proof
    let prover = default_prover();
    let prove_info = prover.prove(env, GUEST_ELF).unwrap();
    let receipt = prove_info.receipt;
    
    // 4. Verificar
    receipt.verify(GUEST_ID).unwrap();
    
    // 5. Leer journal
    let output: OutputType = receipt.journal.decode().unwrap();
}
```

## API del Host

### ExecutorEnv Builder

```rust
use risc0_zkvm::ExecutorEnv;

// Básico
let env = ExecutorEnv::builder()
    .write(&input).unwrap()
    .build()
    .unwrap();

// Múltiples inputs (orden importa)
let env = ExecutorEnv::builder()
    .write(&input1).unwrap()
    .write(&input2).unwrap()
    .write(&input3).unwrap()
    .build()
    .unwrap();

// Con stdin (para input grande)
let env = ExecutorEnv::builder()
    .stdin(my_reader)
    .build()
    .unwrap();
```

### Prover Options

```rust
use risc0_zkvm::{default_prover, ProverOpts, ReceiptKind};

// Default prover (usa env vars para decidir local vs Bonsai)
let prover = default_prover();

// Con opciones específicas
let prover = default_prover();
let opts = ProverOpts::default()
    .with_receipt_kind(ReceiptKind::Groth16); // Para onchain

let prove_info = prover.prove_with_opts(env, ELF, &opts).unwrap();
```

### Verificación

```rust
// Verificar con image ID
receipt.verify(GUEST_ID).unwrap();

// Verificar con claim específico
receipt.verify_with_claim(GUEST_ID, &expected_claim).unwrap();

// Solo verificar integridad (no image ID)
receipt.verify_integrity().unwrap();
```

### Leer Journal

```rust
// Decode single value
let result: MyType = receipt.journal.decode().unwrap();

// Decode multiple values (en orden)
let (a, b, c): (u32, String, bool) = receipt.journal.decode().unwrap();

// Raw bytes
let bytes: &[u8] = &receipt.journal.bytes;
```

## Patterns Comunes

### 1. Proof Generation Service

```rust
use axum::{Router, Json, routing::post};
use risc0_zkvm::{default_prover, ExecutorEnv};

#[tokio::main]
async fn main() {
    let app = Router::new()
        .route("/prove", post(generate_proof));
    
    axum::Server::bind(&"0.0.0.0:3000".parse().unwrap())
        .serve(app.into_make_service())
        .await
        .unwrap();
}

async fn generate_proof(Json(input): Json<ProofRequest>) -> Json<ProofResponse> {
    let env = ExecutorEnv::builder()
        .write(&input.data).unwrap()
        .build()
        .unwrap();
    
    let prover = default_prover();
    let receipt = prover.prove(env, GUEST_ELF).unwrap().receipt;
    
    Json(ProofResponse {
        journal: receipt.journal.bytes,
        seal: receipt.inner.groth16().unwrap().seal.clone(),
    })
}
```

### 2. Bonsai (Remote Proving)

```rust
use bonsai_sdk::alpha as bonsai;

async fn prove_remote(input: &[u8]) -> Receipt {
    // Setup client
    let client = bonsai::Client::from_env().unwrap();
    
    // Upload input
    let input_id = client.upload_input(input.to_vec()).await.unwrap();
    
    // Submit proof request
    let session = client.create_session(
        GUEST_IMAGE_ID,
        input_id,
    ).await.unwrap();
    
    // Wait for proof
    loop {
        let status = client.session_status(&session.uuid).await.unwrap();
        match status.status.as_str() {
            "SUCCEEDED" => {
                return client.download_receipt(&session.uuid).await.unwrap();
            }
            "FAILED" => panic!("Proof generation failed"),
            _ => tokio::time::sleep(Duration::from_secs(5)).await,
        }
    }
}
```

### 3. Batch Processing

```rust
use rayon::prelude::*;

fn prove_batch(inputs: Vec<Input>) -> Vec<Receipt> {
    inputs.par_iter()
        .map(|input| {
            let env = ExecutorEnv::builder()
                .write(input).unwrap()
                .build()
                .unwrap();
            
            default_prover().prove(env, GUEST_ELF).unwrap().receipt
        })
        .collect()
}
```

### 4. Proof Caching

```rust
use std::collections::HashMap;
use std::sync::Mutex;

lazy_static! {
    static ref PROOF_CACHE: Mutex<HashMap<[u8; 32], Receipt>> = 
        Mutex::new(HashMap::new());
}

fn prove_with_cache(input: &Input) -> Receipt {
    let input_hash = sha256(input);
    
    // Check cache
    if let Some(receipt) = PROOF_CACHE.lock().unwrap().get(&input_hash) {
        return receipt.clone();
    }
    
    // Generate proof
    let env = ExecutorEnv::builder()
        .write(input).unwrap()
        .build()
        .unwrap();
    let receipt = default_prover().prove(env, GUEST_ELF).unwrap().receipt;
    
    // Cache
    PROOF_CACHE.lock().unwrap().insert(input_hash, receipt.clone());
    
    receipt
}
```

### 5. Error Handling

```rust
use risc0_zkvm::{ProveError, VerifyError};

fn prove_and_verify(input: &Input) -> Result<Output, AppError> {
    let env = ExecutorEnv::builder()
        .write(input)
        .map_err(|e| AppError::Serialization(e))?
        .build()
        .map_err(|e| AppError::EnvBuild(e))?;
    
    let receipt = default_prover()
        .prove(env, GUEST_ELF)
        .map_err(|e| match e {
            ProveError::GuestPanic(msg) => AppError::GuestPanic(msg),
            ProveError::ExecutorError(e) => AppError::Executor(e),
            _ => AppError::Unknown,
        })?
        .receipt;
    
    receipt.verify(GUEST_ID)
        .map_err(|e| AppError::Verification(e))?;
    
    let output: Output = receipt.journal.decode()
        .map_err(|e| AppError::Deserialization(e))?;
    
    Ok(output)
}
```

## Configuración por Environment Variables

```bash
# Dev mode (no genera proofs reales)
export RISC0_DEV_MODE=1

# Usar Bonsai
export BONSAI_API_KEY="your_key"
export BONSAI_API_URL="https://api.bonsai.xyz"

# GPU acceleration
export RISC0_PROVER=cuda  # o "metal" en Mac

# Logging
export RUST_LOG=risc0_zkvm=info
```

## Cargo.toml del Host

```toml
[package]
name = "host"
version = "0.1.0"
edition = "2021"

[dependencies]
risc0-zkvm = { version = "1.0", features = ["client"] }
methods = { path = "../methods" }
serde = { version = "1.0", features = ["derive"] }
anyhow = "1.0"

# Para Bonsai
bonsai-sdk = { version = "1.0", optional = true }

# Para API
axum = { version = "0.7", optional = true }
tokio = { version = "1", features = ["full"], optional = true }

[features]
default = []
bonsai = ["bonsai-sdk"]
server = ["axum", "tokio"]
```

## Performance Tips

1. **Dev mode para desarrollo**: `RISC0_DEV_MODE=1` es 1000x más rápido
2. **Bonsai para producción**: Más rápido que local, no requiere hardware
3. **Caching**: Cache receipts para inputs idénticos
4. **Batch**: Procesa múltiples proofs en paralelo
5. **GPU**: Usa CUDA o Metal si está disponible
