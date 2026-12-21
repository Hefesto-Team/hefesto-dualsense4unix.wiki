<!-- gerado por scripts/wiki/gerar.py a partir de docs/data/mapa-controles.csv; não edite aqui -->
# O mapa dos controles: Energia

Cada recurso de energia em cada controle, no cabo e no rádio; a legenda está no [mapa dos controles](Mapa-dos-controles).

| Recurso | Controle | Cabo | Rádio | Prova |
| --- | --- | --- | --- | --- |
| Bateria — nível em cinco degraus `energia.bateria.degraus` | DualSense | sim | sim | [test_entrada_do_controle.py](https://github.com/Hefesto-Team/hefesto-dualsense4unix/blob/main/tests/unit/test_entrada_do_controle.py) |
| Bateria — nível em cinco degraus `energia.bateria.degraus` | Nintendo Pro | não | não | — |
| Bateria — nível em cinco degraus `energia.bateria.degraus` | 8BitDo SN30 Pro | não | não | — |
| Bateria — o jogo vê a carga pelo controle virtual `energia.bateria.jogo` · pelo modo DualSense | DualSense | sim | sim | [test_laco_do_servico.py](https://github.com/Hefesto-Team/hefesto-dualsense4unix/blob/main/tests/unit/test_laco_do_servico.py) |
| Bateria — o jogo vê a carga pelo controle virtual `energia.bateria.jogo` | Nintendo Pro | não | não | — |
| Bateria — o jogo vê a carga pelo controle virtual `energia.bateria.jogo` | 8BitDo SN30 Pro | não | não | — |
| Bateria — leitura pelo Hefesto `energia.bateria.leitura_hefesto` | DualSense | sim | sim | [test_entrada_do_controle.py](https://github.com/Hefesto-Team/hefesto-dualsense4unix/blob/main/tests/unit/test_entrada_do_controle.py) |
| Bateria — leitura pelo Hefesto `energia.bateria.leitura_hefesto` | Nintendo Pro | não | não | — |
| Bateria — leitura pelo Hefesto `energia.bateria.leitura_hefesto` | 8BitDo SN30 Pro | não | não | — |
| Bateria — percentual e estado de carga `energia.bateria.percentual` | DualSense | sim | sim | [test_entrada_do_controle.py](https://github.com/Hefesto-Team/hefesto-dualsense4unix/blob/main/tests/unit/test_entrada_do_controle.py) |
| Bateria — percentual e estado de carga `energia.bateria.percentual` | Nintendo Pro | não | não | — |
| Bateria — percentual e estado de carga `energia.bateria.percentual` | 8BitDo SN30 Pro | não | não | — |
| Desligar o controle por software `energia.desligar` | DualSense | não | não | — |
| Desligar o controle por software `energia.desligar` | Nintendo Pro | não | não | — |
| Desligar o controle por software `energia.desligar` | 8BitDo SN30 Pro | não | não | — |

---
Esta página nasce de [`docs/data/mapa-controles.csv`](https://github.com/Hefesto-Team/hefesto-dualsense4unix/blob/main/docs/data/mapa-controles.csv).
