# RISC Zero Skill

> Zero-Knowledge Proofs para cualquier código Rust. Escribes código normal → obtenes proof verificable.

## ¿Qué es RISC Zero?

RISC Zero es un **zkVM** (Zero-Knowledge Virtual Machine) basado en RISC-V que permite:

1. Ejecutar código Rust arbitrario
2. Generar proof criptográfico de ejecución correcta
3. Verificar el proof sin revelar los inputs

```
Tu código Rust → zkVM ejecuta → Proof (Receipt) → Verificación onchain
```

## Conceptos Clave

| Término | Descripción |
|---------|-------------|
| **Guest** | Código que corre DENTRO del zkVM (lo que se prueba) |
| **Host** | Código que corre FUERA del zkVM (orquesta la prueba) |
| **Receipt** | Proof de ejecución correcta (journal + seal) |
| **Journal** | Output público del guest (lo que todos ven) |
| **Seal** | Proof criptográfico (opaco, verifica la ejecución) |
| **Image ID** | Hash del programa guest (identifica qué código corrió) |
| **Segment** | Porción del execution trace (para continuations) |
| **Session** | Ejecución completa = múltiples segments |

## Arquitectura

```
┌─────────────────────────────────────────────────────┐
│                    HOST (tu servidor)               │
├─────────────────────────────────────────────────────┤
│  ExecutorEnv::builder()                             │
│      .write(&private_input)  // inputs privados     │
│      .build()                                       │
│           ↓                                         │
│  Prover::prove(env, GUEST_ELF)                      │
│           ↓                                         │
│  Receipt { journal, seal }                          │
└─────────────────────────────────────────────────────┘
                         ↓
┌─────────────────────────────────────────────────────┐
│                   GUEST (dentro zkVM)               │
├─────────────────────────────────────────────────────┤
│  let input: T = env::read();  // lee input privado  │
│  // ... tu lógica ...                               │
│  env::commit(&output);        // output público     │
└─────────────────────────────────────────────────────┘
                         ↓
┌─────────────────────────────────────────────────────┐
│              BLOCKCHAIN (Monad/Ethereum)            │
├─────────────────────────────────────────────────────┤
│  RiscZeroVerifier.verify(seal, imageId, journal)    │
│           ↓                                         │
│  ✓ Válido → ejecutar lógica onchain                 │
└─────────────────────────────────────────────────────┘
```

## Stack Técnico

| Componente | Crate/Tool | Propósito |
|------------|------------|-----------|
| zkVM Core | `risc0-zkvm` | Ejecutar y probar guests |
| Build Tool | `cargo-risczero` | Compilar guests a RISC-V |
| Prover SDK | `bonsai-sdk` | Generar proofs remotamente |
| EVM Verifier | `risc0-ethereum` | Contratos Solidity |
| Steel | `risc0-steel` | Coprocessor para EVM |

## Seguridad

- **Bits de seguridad:** 96-99 bits (conjectured)
- **Zero-knowledge:** Perfecto (inputs ocultos)
- **Proof system:** zk-STARKs + Groth16 (para onchain)
- **Quantum safe:** STARKs sí, Groth16 no

## Costos

| Concepto | Costo |
|----------|-------|
| Software | $0 (Apache 2.0) |
| Self-hosted proofs | Tu hardware (16GB+ RAM) |
| Boundless/Bonsai | ~$0.01-0.10 por proof |
| Verificación onchain | ~200-400K gas |

## Quick Reference

### Instalación

```bash
# Instalar rzup (toolchain installer)
curl -L https://risczero.com/install | bash

# Instalar toolchain
rzup install

# Verificar
cargo risczero --version
```

### Crear Proyecto

```bash
cargo risczero new my_project --guest-name my_guest
cd my_project
```

### Estructura de Proyecto

```
my_project/
├── Cargo.toml
├── host/
│   └── src/
│       └── main.rs      # Host code
├── methods/
│   ├── guest/
│   │   └── src/
│   │       └── main.rs  # Guest code (lo que se prueba)
│   └── src/
│       └── lib.rs       # Image IDs generados
```

### Dev Mode (desarrollo rápido)

```bash
# Desarrollo (sin generar proofs reales)
RISC0_DEV_MODE=1 cargo run --release

# Producción (genera proofs)
RISC0_DEV_MODE=0 cargo run --release
```

## Recursos

- **Docs:** https://dev.risczero.com
- **GitHub:** https://github.com/risc0/risc0
- **Ethereum Integration:** https://github.com/risc0/risc0-ethereum
- **Crates:** https://docs.rs/risc0-zkvm
- **Discord:** https://discord.gg/risczero

## Archivos del Skill

| Archivo | Contenido |
|---------|-----------|
| `QUICKSTART.md` | Setup rápido paso a paso |
| `GUEST-CODE.md` | Cómo escribir código guest |
| `HOST-CODE.md` | Cómo escribir código host |
| `PATTERNS.md` | 10 patrones comunes + anti-patterns |
| `EVM-INTEGRATION.md` | Verificación onchain (Foundry) |
| `MONAD-DEPLOY.md` | **Deploy del verifier en Monad** |
| `GENESIS-TEMPLATE.md` | Template específico para Genesis |
| `REFERENCE.md` | Referencia completa (API, CLI, términos) |
| `TROUBLESHOOTING.md` | Errores comunes y soluciones |

## Monad Deployment

RISC Zero no tiene deploy oficial en Monad todavía, pero Monad es EVM-equivalent.
**Nosotros deployeamos el verifier.** Ver `MONAD-DEPLOY.md`.

```bash
# Deploy estimado: ~$6-7
# Cada verificación: ~$0.05
```
