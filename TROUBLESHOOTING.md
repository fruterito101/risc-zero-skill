# RISC Zero — Troubleshooting

## Errores Comunes

### 1. "Failed to build guest"

**Síntoma:**
```
error: failed to run custom build command for `methods`
```

**Solución:**
```bash
# Verificar toolchain instalado
cargo risczero --version

# Reinstalar si es necesario
rzup install

# Limpiar y rebuildar
cargo clean
cargo build --release
```

### 2. "Out of memory" durante proving

**Síntoma:**
```
memory allocation of X bytes failed
```

**Solución:**
```bash
# Usar dev mode para testing
RISC0_DEV_MODE=1 cargo run --release

# Para proofs reales, necesitas 16GB+ RAM
# O usar Bonsai/Boundless para proving remoto
```

### 3. "Image ID mismatch"

**Síntoma:**
```
receipt.verify(IMAGE_ID) failed: image ID mismatch
```

**Causas:**
1. Cambiaste el código guest pero no recompilaste
2. Builds no determinísticos

**Solución:**
```bash
# Recompilar todo
cargo clean
cargo build --release

# Para builds determinísticos
RISC0_USE_DOCKER=1 cargo build --release
```

### 4. "Proof verification failed" onchain

**Síntoma:**
```
Error: VM Exception: revert
```

**Causas:**
1. Seal no está en formato Groth16
2. Journal digest incorrecto
3. Image ID incorrecto

**Solución:**
```rust
// Asegurar formato Groth16
let groth16_receipt = receipt.inner.groth16().unwrap();
let seal = groth16_receipt.seal.clone();

// Journal digest DEBE ser sha256, no keccak
let journal_digest = sha256(&receipt.journal.bytes);
```

```solidity
// En Solidity
bytes32 journalDigest = sha256(journal);  // NO keccak256
verifier.verify(seal, imageId, journalDigest);
```

### 5. "Precompile not available"

**Síntoma:**
```
Error: execution reverted (ecPairing precompile)
```

**Causa:** La chain no tiene el precompile BN254.

**Solución:** Monad SÍ tiene este precompile. Si estás en otra chain:
```solidity
// Usar verificador en Solidity puro (más caro pero funciona)
// O cambiar a una chain que soporte ecPairing
```

### 6. "Bonsai API error"

**Síntoma:**
```
Error: Bonsai API returned 401/403
```

**Solución:**
```bash
# Verificar variables de entorno
echo $BONSAI_API_KEY
echo $BONSAI_API_URL

# Re-exportar si es necesario
export BONSAI_API_KEY="tu_key"
export BONSAI_API_URL="https://api.bonsai.xyz"
```

### 7. Guest panic

**Síntoma:**
```
Guest panicked: assertion failed
```

**Causa:** El código guest hizo `panic!()` o `assert!()` falló.

**Solución:**
```rust
// Agregar logging para debug
env::log(&format!("value: {:?}", value));

// Revisar assertions
assert!(condition, "Descripción clara del error");
```

### 8. "Segment limit exceeded"

**Síntoma:**
```
Error: segment limit exceeded
```

**Causa:** El guest es demasiado grande (muchos cycles).

**Solución:**
```rust
// Optimizar el guest
// - Reducir loops
// - Pre-computar en host
// - Usar tipos más pequeños

// O aumentar el límite (si es viable)
let env = ExecutorEnv::builder()
    .segment_limit_po2(22)  // Aumentar limit
    .build();
```

### 9. "Serialization error"

**Síntoma:**
```
Error: failed to deserialize
```

**Causa:** Tipos no coinciden entre host y guest.

**Solución:**
```rust
// Asegurar MISMO tipo y orden en host y guest

// Host
env.write(&value1)?;
env.write(&value2)?;

// Guest (MISMO ORDEN)
let v1: Type1 = env::read();
let v2: Type2 = env::read();
```

### 10. "Docker not found" (builds determinísticos)

**Síntoma:**
```
Error: docker: command not found
```

**Solución:**
```bash
# Instalar Docker
# Linux
curl -fsSL https://get.docker.com | sh

# Mac
brew install --cask docker

# O deshabilitar builds determinísticos (no recomendado para prod)
unset RISC0_USE_DOCKER
```

## Performance Tips

### Reducir Cycles

```rust
// MALO: muchos cycles
for i in 0..1000000 {
    total += i;
}

// MEJOR: formula cerrada
let total = n * (n + 1) / 2;
```

### Reducir Memoria

```rust
// MALO: allocations grandes
let huge: Vec<u8> = vec![0; 10_000_000];

// MEJOR: procesar en chunks
for chunk in data.chunks(1000) {
    process(chunk);
}
```

### Pre-computar en Host

```rust
// Host: hacer trabajo pesado
let precomputed = expensive_calculation();
env.write(&precomputed)?;

// Guest: solo verificar
let precomputed: Result = env::read();
assert!(verify(&precomputed));
```

## Debug Tips

### Ver Logs del Guest

```bash
RISC0_DEV_MODE=1 RUST_LOG=guest=debug cargo run --release
```

### Ver Cycle Count

```bash
RISC0_DEV_MODE=1 RUST_LOG=risc0_zkvm=info cargo run --release
```

### Profiling

```rust
// En el guest
let start = env::cycle_count();
// ... código a medir ...
let end = env::cycle_count();
env::log(&format!("Cycles: {}", end - start));
```

## Contacto

- **Discord:** https://discord.gg/risczero
- **GitHub Issues:** https://github.com/risc0/risc0/issues
- **Stack Overflow:** Tag `risc-zero`
