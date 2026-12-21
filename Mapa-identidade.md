<!-- gerado por scripts/wiki/gerar.py a partir de docs/data/mapa-controles.csv; não edite aqui -->
# O mapa dos controles: Identidade

Cada recurso de identidade em cada controle, no cabo e no rádio; a legenda está no [mapa dos controles](Mapa-dos-controles).

| Recurso | Controle | Cabo | Rádio | Prova |
| --- | --- | --- | --- | --- |
| Cor de fábrica do controle (a cor do plástico, lida do aparelho) `identidade.cor_do_aparelho` | DualSense | sim | sim | [test_broker.py](https://github.com/Hefesto-Team/hefesto-dualsense4unix/blob/main/tests/unit/test_broker.py) |
| O crachá que serve nos DOIS transportes sem escrita `identidade.cracha_nos_dois_transportes` | DualSense | sim | sim | [test_pads_virtuais.py](https://github.com/Hefesto-Team/hefesto-dualsense4unix/blob/main/tests/unit/test_pads_virtuais.py) |
| Atualização de firmware `identidade.firmware` | DualSense | não | não | — |
| Atualização de firmware `identidade.firmware` | Nintendo Pro | não | não | — |
| Atualização de firmware `identidade.firmware` | 8BitDo SN30 Pro | não | não | — |
| Ler feature report do aparelho — a regra de leitura, e o que a regra custa por rádio `identidade.leitura_de_feature` | DualSense | parcial | parcial | — |
| Pareamento / bond e esquecer o host `identidade.pareamento` | DualSense | não | parcial | — |
| Pareamento / bond e esquecer o host `identidade.pareamento` | Nintendo Pro | não | não | — |
| Pareamento / bond e esquecer o host `identidade.pareamento` | 8BitDo SN30 Pro | não | sim | a provar |
| REQ_DEV_INFO — endereço de rádio e tipo do controle `identidade.req_dev_info` | DualSense | sim | sim | [test_pads_virtuais.py](https://github.com/Hefesto-Team/hefesto-dualsense4unix/blob/main/tests/unit/test_pads_virtuais.py) |
| REQ_DEV_INFO — endereço de rádio e tipo do controle `identidade.req_dev_info` | Nintendo Pro | não | não | — |
| REQ_DEV_INFO — endereço de rádio e tipo do controle `identidade.req_dev_info` | 8BitDo SN30 Pro | desconhecido | desconhecido | — |
| Identidade quando o REQ_DEV_INFO não responde (endereço sintético) `identidade.req_dev_info.fallback` | DualSense | parcial | parcial | — |
| Identidade quando o REQ_DEV_INFO não responde (endereço sintético) `identidade.req_dev_info.fallback` | Nintendo Pro | sim | não | [test_pads_virtuais.py](https://github.com/Hefesto-Team/hefesto-dualsense4unix/blob/main/tests/unit/test_pads_virtuais.py) |
| Identidade quando o REQ_DEV_INFO não responde (endereço sintético) `identidade.req_dev_info.fallback` | 8BitDo SN30 Pro | sim | não | [test_pads_virtuais.py](https://github.com/Hefesto-Team/hefesto-dualsense4unix/blob/main/tests/unit/test_pads_virtuais.py) |
| Revisão de placa (`hardware_version` do sysfs) — NÃO é a cor `identidade.revisao_de_placa` | DualSense | não | não | — |

---
Esta página nasce de [`docs/data/mapa-controles.csv`](https://github.com/Hefesto-Team/hefesto-dualsense4unix/blob/main/docs/data/mapa-controles.csv).
