<!-- gerado por scripts/wiki/gerar.py a partir de docs/data/mapa-controles.csv; não edite aqui -->
# O mapa dos controles: Vários controles

Cada recurso de vários controles em cada controle, no cabo e no rádio; a legenda está no [mapa dos controles](Mapa-dos-controles).

| Recurso | Controle | Cabo | Rádio | Prova |
| --- | --- | --- | --- | --- |
| O adaptador Bluetooth e o cabo no MESMO controlador USB `combinacao.adaptador_no_mesmo_controlador` | DualSense | não | não | — |
| O adaptador Bluetooth e o cabo no MESMO controlador USB `combinacao.adaptador_no_mesmo_controlador` | Nintendo Pro | não | não | — |
| O adaptador Bluetooth e o cabo no MESMO controlador USB `combinacao.adaptador_no_mesmo_controlador` | 8BitDo SN30 Pro | não | não | — |
| Dois na mesa (um no cabo, um no rádio) — a ENTRADA de cada um continua chegando? `combinacao.cabo_e_radio.entrada` | DualSense | sim | sim | [test_entrada_do_controle.py](https://github.com/Hefesto-Team/hefesto-dualsense4unix/blob/main/tests/unit/test_entrada_do_controle.py) |
| Dois na mesa (um no cabo, um no rádio) — a ENTRADA de cada um continua chegando? `combinacao.cabo_e_radio.entrada` | Nintendo Pro | não | não | — |
| Dois na mesa (um no cabo, um no rádio) — a ENTRADA de cada um continua chegando? `combinacao.cabo_e_radio.entrada` | 8BitDo SN30 Pro | não | não | — |
| Dois na mesa (um no cabo, um no rádio) — a SAÍDA de cada um sobrevive? `combinacao.cabo_e_radio.saida` | DualSense | sim | sim | [test_entrada_do_controle.py](https://github.com/Hefesto-Team/hefesto-dualsense4unix/blob/main/tests/unit/test_entrada_do_controle.py) |
| Dois na mesa (um no cabo, um no rádio) — a SAÍDA de cada um sobrevive? `combinacao.cabo_e_radio.saida` | Nintendo Pro | parcial | não | — |
| Dois na mesa (um no cabo, um no rádio) — a SAÍDA de cada um sobrevive? `combinacao.cabo_e_radio.saida` | 8BitDo SN30 Pro | não | não | — |
| Dois na mesa (um no cabo, um no rádio) — a TAXA de relatórios de cada um, medida junta `combinacao.cabo_e_radio.taxa` | DualSense | sim | sim | a provar |
| Dois na mesa (um no cabo, um no rádio) — a TAXA de relatórios de cada um, medida junta `combinacao.cabo_e_radio.taxa` | Nintendo Pro | não | não | — |
| Dois na mesa (um no cabo, um no rádio) — a TAXA de relatórios de cada um, medida junta `combinacao.cabo_e_radio.taxa` | 8BitDo SN30 Pro | não | não | — |
| Dois no RÁDIO — os erros de CRC de entrada aumentam? `combinacao.dois_no_radio.crc` | DualSense | não | não | — |
| Dois no RÁDIO — os erros de CRC de entrada aumentam? `combinacao.dois_no_radio.crc` | Nintendo Pro | não | não | — |
| Dois no RÁDIO — os erros de CRC de entrada aumentam? `combinacao.dois_no_radio.crc` | 8BitDo SN30 Pro | não | não | — |
| Dois no RÁDIO ao mesmo tempo — a saída de cada um sobrevive? `combinacao.dois_no_radio.saida` | DualSense | não | sim | [test_entrada_do_controle.py](https://github.com/Hefesto-Team/hefesto-dualsense4unix/blob/main/tests/unit/test_entrada_do_controle.py) |
| Dois no RÁDIO ao mesmo tempo — a saída de cada um sobrevive? `combinacao.dois_no_radio.saida` | Nintendo Pro | não | não | — |
| Dois no RÁDIO ao mesmo tempo — a saída de cada um sobrevive? `combinacao.dois_no_radio.saida` | 8BitDo SN30 Pro | não | não | — |
| Rumble em dois controles ao mesmo tempo `combinacao.rumble_simultaneo` | DualSense | sim | sim | [test_entrada_do_controle.py](https://github.com/Hefesto-Team/hefesto-dualsense4unix/blob/main/tests/unit/test_entrada_do_controle.py) |
| Rumble em dois controles ao mesmo tempo `combinacao.rumble_simultaneo` | Nintendo Pro | não | não | — |
| Rumble em dois controles ao mesmo tempo `combinacao.rumble_simultaneo` | 8BitDo SN30 Pro | não | não | — |
| O número de jogador se mantém quando outro controle entra ou sai? `combinacao.slot_jogador.estabilidade` | DualSense | parcial | desconhecido | — |
| O número de jogador se mantém quando outro controle entra ou sai? `combinacao.slot_jogador.estabilidade` | Nintendo Pro | sim | sim | [test_pads_virtuais.py](https://github.com/Hefesto-Team/hefesto-dualsense4unix/blob/main/tests/unit/test_pads_virtuais.py) |
| O número de jogador se mantém quando outro controle entra ou sai? `combinacao.slot_jogador.estabilidade` | 8BitDo SN30 Pro | parcial | parcial | — |
| TRÊS controles ao mesmo tempo (o caso de co-op) `combinacao.tres_na_mesa` | DualSense | sim | sim | [test_entrada_do_controle.py](https://github.com/Hefesto-Team/hefesto-dualsense4unix/blob/main/tests/unit/test_entrada_do_controle.py) |
| TRÊS controles ao mesmo tempo (o caso de co-op) `combinacao.tres_na_mesa` | Nintendo Pro | não | não | — |
| TRÊS controles ao mesmo tempo (o caso de co-op) `combinacao.tres_na_mesa` | 8BitDo SN30 Pro | não | não | — |

---
Esta página nasce de [`docs/data/mapa-controles.csv`](https://github.com/Hefesto-Team/hefesto-dualsense4unix/blob/main/docs/data/mapa-controles.csv).
