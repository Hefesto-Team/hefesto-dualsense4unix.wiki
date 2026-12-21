<!-- gerado por scripts/wiki/gerar.py a partir de docs/data/mapa-controles.csv; não edite aqui -->
# O mapa dos controles: Som

Cada recurso de som em cada controle, no cabo e no rádio; a legenda está no [mapa dos controles](Mapa-dos-controles).

| Recurso | Controle | Cabo | Rádio | Prova |
| --- | --- | --- | --- | --- |
| Alto-falante do controle — som saindo `audio.alto_falante` | DualSense | parcial | sim | [test_haptica_e_vibracao.py](https://github.com/Hefesto-Team/hefesto-dualsense4unix/blob/main/tests/unit/test_haptica_e_vibracao.py) |
| Alto-falante do controle — som saindo `audio.alto_falante` | Nintendo Pro | não | não | — |
| Alto-falante do controle — som saindo `audio.alto_falante` | 8BitDo SN30 Pro | não | não | — |
| Alto-falante — pré-amplificador `audio.alto_falante.preamp` | DualSense | sim | sim | [test_entrada_do_controle.py](https://github.com/Hefesto-Team/hefesto-dualsense4unix/blob/main/tests/unit/test_entrada_do_controle.py) |
| Alto-falante — pré-amplificador `audio.alto_falante.preamp` | Nintendo Pro | não | não | — |
| Alto-falante — pré-amplificador `audio.alto_falante.preamp` | 8BitDo SN30 Pro | não | não | — |
| Alto-falante — rota de saída `audio.alto_falante.rota` | DualSense | sim | sim | [test_entrada_do_controle.py](https://github.com/Hefesto-Team/hefesto-dualsense4unix/blob/main/tests/unit/test_entrada_do_controle.py) |
| Alto-falante — rota de saída `audio.alto_falante.rota` | Nintendo Pro | não | não | — |
| Alto-falante — rota de saída `audio.alto_falante.rota` | 8BitDo SN30 Pro | não | não | — |
| Alto-falante — volume `audio.alto_falante.volume` | DualSense | sim | sim | [test_entrada_do_controle.py](https://github.com/Hefesto-Team/hefesto-dualsense4unix/blob/main/tests/unit/test_entrada_do_controle.py) |
| Alto-falante — volume `audio.alto_falante.volume` | Nintendo Pro | não | não | — |
| Alto-falante — volume `audio.alto_falante.volume` | 8BitDo SN30 Pro | não | não | — |
| Jack — detecção de fone/microfone plugados `audio.jack.deteccao` · pelo modo DualSense | DualSense | sim | sim | [test_laco_do_servico.py](https://github.com/Hefesto-Team/hefesto-dualsense4unix/blob/main/tests/unit/test_laco_do_servico.py) |
| Jack — detecção de fone/microfone plugados `audio.jack.deteccao` | Nintendo Pro | não | não | — |
| Jack — detecção de fone/microfone plugados `audio.jack.deteccao` | 8BitDo SN30 Pro | não | não | — |
| Fone de ouvido (jack do controle) — volume `audio.jack.volume` | DualSense | parcial | parcial | — |
| Fone de ouvido (jack do controle) — volume `audio.jack.volume` | Nintendo Pro | não | não | — |
| Fone de ouvido (jack do controle) — volume `audio.jack.volume` | 8BitDo SN30 Pro | não | não | — |
| Áudio — leitura de volta (qualquer registrador) `audio.leitura_de_volta` | DualSense | não | não | — |
| Áudio — leitura de volta (qualquer registrador) `audio.leitura_de_volta` | Nintendo Pro | não | não | — |
| Áudio — leitura de volta (qualquer registrador) `audio.leitura_de_volta` | 8BitDo SN30 Pro | não | não | — |
| Microfone — captação do áudio `audio.microfone` | DualSense | sim | parcial | [test_som_microfone.py](https://github.com/Hefesto-Team/hefesto-dualsense4unix/blob/main/tests/unit/test_som_microfone.py) |
| Microfone — captação do áudio `audio.microfone` | Nintendo Pro | não | não | — |
| Microfone — captação do áudio `audio.microfone` | 8BitDo SN30 Pro | não | não | — |
| Microfone — ganho de entrada `audio.microfone.ganho` | DualSense | sim | não | [test_som_microfone.py](https://github.com/Hefesto-Team/hefesto-dualsense4unix/blob/main/tests/unit/test_som_microfone.py) |
| Microfone — mudo no firmware `audio.microfone.mudo` | DualSense | sim | parcial | [test_entrada_do_controle.py](https://github.com/Hefesto-Team/hefesto-dualsense4unix/blob/main/tests/unit/test_entrada_do_controle.py) |
| Microfone — mudo no firmware `audio.microfone.mudo` | Nintendo Pro | não | não | — |
| Microfone — mudo no firmware `audio.microfone.mudo` | 8BitDo SN30 Pro | não | não | — |
| Microfone — volume `audio.microfone.volume` | DualSense | sim | parcial | [test_entrada_do_controle.py](https://github.com/Hefesto-Team/hefesto-dualsense4unix/blob/main/tests/unit/test_entrada_do_controle.py) |
| Microfone — volume `audio.microfone.volume` | Nintendo Pro | não | não | — |
| Microfone — volume `audio.microfone.volume` | 8BitDo SN30 Pro | não | não | — |
| Saída de áudio dedicada `audio.saida_dedicada` | DualSense | parcial | sim | [test_haptica_e_vibracao.py](https://github.com/Hefesto-Team/hefesto-dualsense4unix/blob/main/tests/unit/test_haptica_e_vibracao.py) |
| Saída de áudio dedicada `audio.saida_dedicada` | Nintendo Pro | não | não | — |
| Saída de áudio dedicada `audio.saida_dedicada` | 8BitDo SN30 Pro | não | não | — |
| Saída de áudio por rádio — o CONTEÚDO do payload dos degraus `audio.saida_dedicada.payload_do_degrau` | DualSense | não | sim | [test_haptica_e_vibracao.py](https://github.com/Hefesto-Team/hefesto-dualsense4unix/blob/main/tests/unit/test_haptica_e_vibracao.py) |

---
Esta página nasce de [`docs/data/mapa-controles.csv`](https://github.com/Hefesto-Team/hefesto-dualsense4unix/blob/main/docs/data/mapa-controles.csv).
