# rf-channels

[![Crates.io](https://img.shields.io/crates/v/rf-channels.svg)](https://crates.io/crates/rf-channels)
[![License: GPL-3.0-or-later](https://img.shields.io/badge/License-GPLv3-blue.svg)](LICENSE)

Crate independiente en Rust para simular efectos y degradaciones de canal RF sobre señales I/Q complejas (`[f32]` entrelazado o complejos), permitiendo emular condiciones reales de transmisión por radio y satélite.

## Características

- **Ruido Blanco Gaussiano Aditivo (AWGN):** Calibración precisa por SNR (dB).
- **Desplazamiento Doppler:** Modos orbital LEO (`LeoPass` con curva *tanh*), deriva lineal (`LinearDrift`) y desplazamiento estático (`StaticOffset`).
- **Desvanecimiento y Canal:** Atenuación, desvanecimiento multitrayecto (*Rayleigh/Rician*), ruido de fase y desbalance I/Q.
- **Presets Educativos:** Configuraciones listas para satélites LEO VHF (NOAA APT / METEOR LRPT), ISS, Banda L (HRPT), HF ionosférico, banda aérea y enlaces terrestres.
- **Alto Rendimiento:** Procesamiento paralelo automático mediante `std::thread::scope` para señales extensas.

## Instalación

```toml
[dependencies]
rf-channels = "0.1"
```

Opcionalmente, con soporte para cargar/guardar archivos I/Q mediante `iq-files`:

```toml
[dependencies]
rf-channels = { version = "0.1", features = ["io"] }
```

## Ejemplo de Uso

```rust
use rf_channels::{apply_channel_effects, ChannelPreset, ChannelSimulationParams};

let iq_samples = vec![1.0_f32, 0.0, 0.0, 1.0]; // Muestras I/Q entrelazadas
let params = ChannelSimulationParams::from_preset(ChannelPreset::LeoVhfStandard, 137.5);
let impaired = apply_channel_effects(&iq_samples, 48_000, &params);
```

## Repositorio

- Código fuente: <https://github.com/tcasaniv/rf-channels-rs>

## Licencia

GPL-3.0-or-later
