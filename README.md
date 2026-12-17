# rf-channels

Crate independiente en Rust para simulación de efectos y degradaciones de canal RF (AWGN, desvanecimiento multitrayecto, desplazamiento Doppler, ruido de fase, desbalance I/Q y presets educativos).

## Uso

```toml
[dependencies]
rf-channels = "0.1"
```

Para habilitar integración directa con archivos I/Q (`iq-files`):

```toml
[dependencies]
rf-channels = { version = "0.1", features = ["io"] }
```

## Licencia

GPL-3.0-or-later
