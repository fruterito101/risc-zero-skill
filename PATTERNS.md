# RISC Zero — Common Patterns

## Pattern 1: Private Input, Public Output

El más común. Inputs privados, resultado público.

```rust
// Guest
fn main() {
    let private_data: Secret = env::read();
    let result = process(private_data);
    env::commit(&result); // Solo esto es público
}
```

## Pattern 2: Hash Commitment

Probar que conoces un preimage sin revelarlo.

```rust
fn main() {
    let secret: [u8; 32] = env::read();
    let expected_hash: [u8; 32] = env::read();
    
    let computed = sha256(&secret);
    assert_eq!(computed, expected_hash);
    
    env::commit(&expected_hash);
    env::commit(&true); // "Sé el preimage"
}
```

## Pattern 3: Range Proof

Probar que un valor está en un rango sin revelarlo.

```rust
fn main() {
    let value: u64 = env::read();
    let min: u64 = env::read();
    let max: u64 = env::read();
    
    let in_range = value >= min && value <= max;
    
    env::commit(&min);
    env::commit(&max);
    env::commit(&in_range);
}
```

## Pattern 4: Merkle Inclusion

Probar que un elemento está en un árbol.

```rust
fn main() {
    let leaf: [u8; 32] = env::read();
    let path: Vec<([u8; 32], bool)> = env::read();
    let root: [u8; 32] = env::read();
    
    let computed_root = compute_merkle_root(&leaf, &path);
    let is_valid = computed_root == root;
    
    env::commit(&root);
    env::commit(&is_valid);
}

fn compute_merkle_root(leaf: &[u8; 32], path: &[([u8; 32], bool)]) -> [u8; 32] {
    let mut current = *leaf;
    for (sibling, is_left) in path {
        current = if *is_left {
            sha256_pair(sibling, &current)
        } else {
            sha256_pair(&current, sibling)
        };
    }
    current
}
```

## Pattern 5: Signature Verification

Verificar firma sin revelar la clave.

```rust
fn main() {
    let message: Vec<u8> = env::read();
    let signature: [u8; 64] = env::read();
    let public_key: [u8; 33] = env::read();
    
    let is_valid = verify_ecdsa(&message, &signature, &public_key);
    
    env::commit(&sha256(&message)); // Hash del mensaje
    env::commit(&public_key);
    env::commit(&is_valid);
}
```

## Pattern 6: Batch Processing

Procesar múltiples items eficientemente.

```rust
fn main() {
    let items: Vec<Item> = env::read();
    
    let mut results = Vec::new();
    let mut all_valid = true;
    
    for item in items {
        let valid = verify(&item);
        results.push(valid);
        all_valid &= valid;
    }
    
    env::commit(&results.len());
    env::commit(&all_valid);
}
```

## Pattern 7: Conditional Reveal

Revelar datos solo si se cumple condición.

```rust
fn main() {
    let secret: u64 = env::read();
    let condition: bool = env::read();
    
    if condition {
        // Revelar en este caso
        env::commit(&secret);
    } else {
        // Solo revelar que NO se cumplió
        env::commit(&0u64);
    }
    env::commit(&condition);
}
```

## Pattern 8: State Transition

Probar transición de estado válida.

```rust
fn main() {
    let old_state: State = env::read();
    let action: Action = env::read();
    let new_state: State = env::read();
    
    // Verificar que new_state es resultado válido de action en old_state
    let expected = apply_action(&old_state, &action);
    let is_valid = expected == new_state;
    
    env::commit(&hash(&old_state));
    env::commit(&hash(&action));
    env::commit(&hash(&new_state));
    env::commit(&is_valid);
}
```

## Pattern 9: Multi-Party Computation

Combinar inputs de múltiples partes.

```rust
fn main() {
    // Cada parte provee su input privado
    let input_a: u64 = env::read();
    let input_b: u64 = env::read();
    let input_c: u64 = env::read();
    
    // Computación conjunta
    let result = (input_a + input_b + input_c) / 3;
    
    // Solo el resultado es público
    env::commit(&result);
}
```

## Pattern 10: Recursive Proofs (Composición)

Verificar un proof dentro de otro proof.

```rust
use risc0_zkvm::guest::env;

fn main() {
    // Verificar receipt de otro programa
    let inner_receipt: Receipt = env::read();
    let expected_image_id: [u8; 32] = env::read();
    
    // Esto agrega el inner_receipt como "assumption"
    env::verify(expected_image_id, &inner_receipt.journal).unwrap();
    
    // Ahora puedes usar el journal del inner_receipt
    let inner_result: u64 = inner_receipt.journal.decode().unwrap();
    
    // Continuar con tu lógica
    let final_result = inner_result * 2;
    env::commit(&final_result);
}
```

## Anti-Patterns (evitar)

### ❌ Loops Grandes

```rust
// MAL - muchos cycles
for i in 0..1_000_000 {
    // ...
}
```

### ❌ Crypto Pesado sin Necesidad

```rust
// MAL - caro si no es necesario
let hash = sha256(&sha256(&sha256(&data)));
```

### ❌ Allocations Grandes

```rust
// MAL - mucha memoria
let huge_vec: Vec<u8> = vec![0; 100_000_000];
```

### ✅ Pre-computar en Host

```rust
// BIEN - host hace trabajo pesado, guest verifica
// Host:
let precomputed = expensive_calculation();
env.write(&precomputed);

// Guest:
let precomputed: Result = env::read();
assert!(verify_result(&precomputed)); // barato
```

## Optimización de Cycles

| Operación | Cycles Aprox |
|-----------|--------------|
| ADD/SUB | 1 |
| MUL/DIV | 2-4 |
| SHA256 (32 bytes) | ~1000 |
| ECDSA verify | ~100,000 |
| Memory allocation | Variable |

**Tips:**
1. Minimizar crypto operations
2. Pre-computar en host cuando sea posible
3. Usar tipos pequeños (u32 vs u64)
4. Evitar strings, usar bytes
5. Batch operations
