# RISC Zero — Guest Code Patterns

El guest es el código que corre DENTRO del zkVM. Todo lo que hace se puede probar criptográficamente.

## Estructura Básica

```rust
// methods/guest/src/main.rs
use risc0_zkvm::guest::env;

risc0_zkvm::guest::entry!(main);

fn main() {
    // 1. Leer inputs privados
    let private_input: MyType = env::read();
    
    // 2. Ejecutar lógica
    let result = process(private_input);
    
    // 3. Commit outputs públicos
    env::commit(&result);
}
```

## API del Guest

### Leer Inputs (privados)

```rust
// Leer un valor
let value: u64 = env::read();

// Leer struct
let data: MyStruct = env::read();

// Leer vector
let items: Vec<u8> = env::read();

// Leer múltiples valores (en orden)
let a: u32 = env::read();
let b: String = env::read();
let c: bool = env::read();
```

### Commit Outputs (públicos)

```rust
// Commit valor simple
env::commit(&result);

// Commit múltiples valores
env::commit(&value1);
env::commit(&value2);

// Commit struct
env::commit(&my_struct);

// ⚠️ TODO LO QUE COMMITEAS ES PÚBLICO
// No commitear datos sensibles
```

### Logging (debug)

```rust
// Solo visible en desarrollo, no afecta el proof
env::log("Processing...");
env::log(&format!("Value: {}", value));
```

## Patterns Comunes

### 1. Verificación de Ownership

```rust
fn main() {
    let owner: [u8; 20] = env::read();
    let expected_hash: [u8; 32] = env::read();
    let secret: Vec<u8> = env::read();
    
    // Verificar que el hash del secret coincide
    let computed_hash = sha256(&secret);
    let is_valid = computed_hash == expected_hash;
    
    // Solo revelar si es válido, no el secret
    env::commit(&owner);
    env::commit(&is_valid);
}
```

### 2. Comparación Privada

```rust
fn main() {
    let my_value: u64 = env::read();
    let threshold: u64 = env::read();
    
    // Probar que my_value > threshold sin revelar my_value
    let is_above = my_value > threshold;
    
    env::commit(&threshold);
    env::commit(&is_above);
    // my_value nunca se revela
}
```

### 3. Merkle Proof Verification

```rust
fn main() {
    let leaf: [u8; 32] = env::read();
    let proof: Vec<[u8; 32]> = env::read();
    let root: [u8; 32] = env::read();
    
    let is_valid = verify_merkle_proof(&leaf, &proof, &root);
    
    env::commit(&root);
    env::commit(&is_valid);
}
```

### 4. Trait Combination (Genesis Breeding)

```rust
#[derive(Serialize, Deserialize)]
struct AgentTraits {
    trading: u8,
    social: u8,
    analytics: u8,
}

fn main() {
    let parent_a: AgentTraits = env::read();
    let parent_b: AgentTraits = env::read();
    let random_seed: u64 = env::read();
    
    // Combinar traits (lógica privada)
    let child = AgentTraits {
        trading: (parent_a.trading + parent_b.trading) / 2 + mutation(random_seed, 0),
        social: (parent_a.social + parent_b.social) / 2 + mutation(random_seed, 1),
        analytics: (parent_a.analytics + parent_b.analytics) / 2 + mutation(random_seed, 2),
    };
    
    // Solo revelar el hash del child, no los traits exactos
    let child_hash = hash(&child);
    env::commit(&child_hash);
}

fn mutation(seed: u64, index: u8) -> u8 {
    ((seed >> (index * 8)) % 10) as u8
}
```

## Dependencias Permitidas

El guest corre en RISC-V, no todas las crates funcionan. Usar:

```toml
# methods/guest/Cargo.toml
[dependencies]
risc0-zkvm = { version = "1.0", default-features = false }
serde = { version = "1.0", default-features = false, features = ["derive"] }

# Crypto (compatibles)
sha2 = { version = "0.10", default-features = false }
k256 = { version = "0.13", default-features = false }
```

**NO funcionan:**
- Crates que usan `std::net`
- Crates que hacen I/O de archivos
- Crates con FFI a C (a menos que compilen para RISC-V)

## Debugging

```bash
# Ver logs del guest
RISC0_DEV_MODE=1 RUST_LOG=guest=debug cargo run --release

# Ver cycle count
RISC0_DEV_MODE=1 RUST_LOG=risc0_zkvm=info cargo run --release
```

## Optimización

```rust
// MALO: Loops grandes = muchos cycles
for i in 0..1000000 {
    // ...
}

// MEJOR: Pre-computar en host, verificar en guest
let precomputed: Vec<Result> = env::read();
for result in precomputed {
    assert!(verify(result));
}
```

## Siguiente

Ver `HOST-CODE.md` para el código que orquesta los proofs.
