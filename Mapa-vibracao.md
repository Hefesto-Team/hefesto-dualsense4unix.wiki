<!-- gerado por scripts/wiki/gerar.py a partir de docs/data/mapa-controles.csv; não edite aqui -->
# O mapa dos controles: Vibração

Cada recurso de vibração em cada controle, no cabo e no rádio; a legenda está no [mapa dos controles](Mapa-dos-controles).

| Recurso | Controle | Cabo | Rádio | Prova |
| --- | --- | --- | --- | --- |
| Haptics VCM / PCM (motores voice-coil com forma de onda) `vibracao.haptics_vcm` | DualSense | sim | sim | [test_haptica_e_vibracao.py](https://github.com/Hefesto-Team/hefesto-dualsense4unix/blob/main/tests/unit/test_haptica_e_vibracao.py) |
| Haptics VCM / PCM (motores voice-coil com forma de onda) `vibracao.haptics_vcm` | Nintendo Pro | não | não | — |
| Haptics VCM / PCM (motores voice-coil com forma de onda) `vibracao.haptics_vcm` | 8BitDo SN30 Pro | não | não | — |
| Rumble — motor DIREITO (weak) `vibracao.rumble.direito` | DualSense | sim | sim | [test_entrada_do_controle.py](https://github.com/Hefesto-Team/hefesto-dualsense4unix/blob/main/tests/unit/test_entrada_do_controle.py) |
| Rumble — motor DIREITO (weak) `vibracao.rumble.direito` | Nintendo Pro | não | não | — |
| Rumble — motor DIREITO (weak) `vibracao.rumble.direito` | 8BitDo SN30 Pro | não | não | — |
| Rumble — motor ESQUERDO (strong) `vibracao.rumble.esquerdo` | DualSense | sim | sim | [test_entrada_do_controle.py](https://github.com/Hefesto-Team/hefesto-dualsense4unix/blob/main/tests/unit/test_entrada_do_controle.py) |
| Rumble — motor ESQUERDO (strong) `vibracao.rumble.esquerdo` | Nintendo Pro | não | não | — |
| Rumble — motor ESQUERDO (strong) `vibracao.rumble.esquerdo` | 8BitDo SN30 Pro | não | não | — |
| Rumble por amplitude (FF_RUMBLE — motor esquerdo = strong, direito = weak) `vibracao.rumble.ff` · pelo modo DualSense | DualSense | sim | sim | [test_pads_virtuais.py](https://github.com/Hefesto-Team/hefesto-dualsense4unix/blob/main/tests/unit/test_pads_virtuais.py) |
| Rumble por amplitude (FF_RUMBLE — motor esquerdo = strong, direito = weak) `vibracao.rumble.ff` | Nintendo Pro | não | não | — |
| Rumble por amplitude (FF_RUMBLE — motor esquerdo = strong, direito = weak) `vibracao.rumble.ff` | 8BitDo SN30 Pro | não | não | — |
| Rumble HD — controle de FREQUÊNCIA por motor `vibracao.rumble.frequencia` | DualSense | não | não | — |
| Rumble HD — controle de FREQUÊNCIA por motor `vibracao.rumble.frequencia` | Nintendo Pro | não | não | — |
| Rumble HD — controle de FREQUÊNCIA por motor `vibracao.rumble.frequencia` | 8BitDo SN30 Pro | não | não | — |
| Habilitar o motor no firmware (enable vibration) `vibracao.rumble.habilitar` | DualSense | parcial | parcial | — |
| Habilitar o motor no firmware (enable vibration) `vibracao.rumble.habilitar` | Nintendo Pro | não | não | — |
| Habilitar o motor no firmware (enable vibration) `vibracao.rumble.habilitar` | 8BitDo SN30 Pro | não | não | — |
| Vibração do jogo levada pelo Hefesto do controle virtual ao físico `vibracao.rumble.passthrough` · pelo modo DualSense | DualSense | sim | sim | [test_pads_virtuais.py](https://github.com/Hefesto-Team/hefesto-dualsense4unix/blob/main/tests/unit/test_pads_virtuais.py) |
| Vibração do jogo levada pelo Hefesto do controle virtual ao físico `vibracao.rumble.passthrough` | Nintendo Pro | não | não | — |
| Vibração do jogo levada pelo Hefesto do controle virtual ao físico `vibracao.rumble.passthrough` | 8BitDo SN30 Pro | não | não | — |

---
Esta página nasce de [`docs/data/mapa-controles.csv`](https://github.com/Hefesto-Team/hefesto-dualsense4unix/blob/main/docs/data/mapa-controles.csv).
