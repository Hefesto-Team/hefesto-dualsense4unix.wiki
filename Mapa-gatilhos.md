<!-- gerado por scripts/wiki/gerar.py a partir de docs/data/mapa-controles.csv; não edite aqui -->
# O mapa dos controles: Gatilhos

Cada recurso de gatilhos em cada controle, no cabo e no rádio; a legenda está no [mapa dos controles](Mapa-dos-controles).

| Recurso | Controle | Cabo | Rádio | Prova |
| --- | --- | --- | --- | --- |
| Gatilhos adaptativos (resistência por zona) — os dois `gatilho.adaptativo` | DualSense | sim | sim | [test_entrada_do_controle.py](https://github.com/Hefesto-Team/hefesto-dualsense4unix/blob/main/tests/unit/test_entrada_do_controle.py) |
| Gatilhos adaptativos (resistência por zona) — os dois `gatilho.adaptativo` | Nintendo Pro | não | não | — |
| Gatilhos adaptativos (resistência por zona) — os dois `gatilho.adaptativo` | 8BitDo SN30 Pro | não | não | — |
| Gatilhos analógicos (eixo de curso em ZL/ZR ou L2/R2) `gatilho.analogico` | DualSense | sim | sim | [test_entrada_do_controle.py](https://github.com/Hefesto-Team/hefesto-dualsense4unix/blob/main/tests/unit/test_entrada_do_controle.py) |
| Gatilhos analógicos (eixo de curso em ZL/ZR ou L2/R2) `gatilho.analogico` | Nintendo Pro | sim | sim | [test_entrada_do_controle.py](https://github.com/Hefesto-Team/hefesto-dualsense4unix/blob/main/tests/unit/test_entrada_do_controle.py) |
| Gatilhos analógicos (eixo de curso em ZL/ZR ou L2/R2) `gatilho.analogico` | 8BitDo SN30 Pro | não | não | — |
| Gatilho adaptativo DIREITO `gatilho.direito.adaptativo` | DualSense | sim | sim | [test_entrada_do_controle.py](https://github.com/Hefesto-Team/hefesto-dualsense4unix/blob/main/tests/unit/test_entrada_do_controle.py) |
| Gatilho adaptativo DIREITO `gatilho.direito.adaptativo` | Nintendo Pro | não | não | — |
| Gatilho adaptativo DIREITO `gatilho.direito.adaptativo` | 8BitDo SN30 Pro | não | não | — |
| Gatilho adaptativo ESQUERDO `gatilho.esquerdo.adaptativo` | DualSense | sim | sim | [test_entrada_do_controle.py](https://github.com/Hefesto-Team/hefesto-dualsense4unix/blob/main/tests/unit/test_entrada_do_controle.py) |
| Gatilho adaptativo ESQUERDO `gatilho.esquerdo.adaptativo` | Nintendo Pro | não | não | — |
| Gatilho adaptativo ESQUERDO `gatilho.esquerdo.adaptativo` | 8BitDo SN30 Pro | não | não | — |
| Gatilho — leitura do estado `gatilho.leitura` | DualSense | não | não | — |
| Gatilho — leitura do estado `gatilho.leitura` | Nintendo Pro | não | não | — |
| Gatilho — leitura do estado `gatilho.leitura` | 8BitDo SN30 Pro | não | não | — |
| Modo dos gatilhos: Automático ou Personalizado (`triggers.modo`) `gatilho.modo` | DualSense | sim | sim | [test_perfis.py](https://github.com/Hefesto-Team/hefesto-dualsense4unix/blob/main/tests/unit/test_perfis.py) |
| Modo dos gatilhos: Automático ou Personalizado (`triggers.modo`) `gatilho.modo` | Nintendo Pro | não | não | — |
| Modo dos gatilhos: Automático ou Personalizado (`triggers.modo`) `gatilho.modo` | 8BitDo SN30 Pro | não | não | — |
| Gatilho — modos do firmware (enum) `gatilho.modos_firmware` | DualSense | parcial | parcial | — |
| Gatilho — modos do firmware (enum) `gatilho.modos_firmware` | Nintendo Pro | não | não | — |
| Gatilho — modos do firmware (enum) `gatilho.modos_firmware` | 8BitDo SN30 Pro | não | não | — |

---
Esta página nasce de [`docs/data/mapa-controles.csv`](https://github.com/Hefesto-Team/hefesto-dualsense4unix/blob/main/docs/data/mapa-controles.csv).
