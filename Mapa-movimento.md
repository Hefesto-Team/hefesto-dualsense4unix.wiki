<!-- gerado por scripts/wiki/gerar.py a partir de docs/data/mapa-controles.csv; não edite aqui -->
# O mapa dos controles: Movimento

Cada recurso de movimento em cada controle, no cabo e no rádio; a legenda está no [mapa dos controles](Mapa-dos-controles).

| Recurso | Controle | Cabo | Rádio | Prova |
| --- | --- | --- | --- | --- |
| Acelerômetro — número para a interface `movimento.acelerometro` | DualSense | sim | sim | [test_entrada_do_controle.py](https://github.com/Hefesto-Team/hefesto-dualsense4unix/blob/main/tests/unit/test_entrada_do_controle.py) |
| Acelerômetro — número para a interface `movimento.acelerometro` | Nintendo Pro | não | não | — |
| Acelerômetro — número para a interface `movimento.acelerometro` | 8BitDo SN30 Pro | não | não | — |
| Acelerômetro — dado para o jogo `movimento.acelerometro.jogo` · pelo modo DualSense | DualSense | sim | sim | [test_movimento_e_dsu.py](https://github.com/Hefesto-Team/hefesto-dualsense4unix/blob/main/tests/unit/test_movimento_e_dsu.py) |
| Acelerômetro — dado para o jogo `movimento.acelerometro.jogo` | Nintendo Pro | não | não | — |
| Acelerômetro — dado para o jogo `movimento.acelerometro.jogo` | 8BitDo SN30 Pro | parcial | parcial | — |
| Giroscópio — número para a interface `movimento.giroscopio` | DualSense | sim | sim | [test_entrada_do_controle.py](https://github.com/Hefesto-Team/hefesto-dualsense4unix/blob/main/tests/unit/test_entrada_do_controle.py) |
| Giroscópio — número para a interface `movimento.giroscopio` | Nintendo Pro | parcial | não | — |
| Giroscópio — número para a interface `movimento.giroscopio` | 8BitDo SN30 Pro | não | não | — |
| Giroscópio — dado para o jogo pelo controle virtual `movimento.giroscopio.jogo` · pelo modo DualSense | DualSense | sim | sim | [test_movimento_e_dsu.py](https://github.com/Hefesto-Team/hefesto-dualsense4unix/blob/main/tests/unit/test_movimento_e_dsu.py) |
| Giroscópio — dado para o jogo pelo controle virtual `movimento.giroscopio.jogo` | Nintendo Pro | não | não | — |
| Giroscópio — dado para o jogo pelo controle virtual `movimento.giroscopio.jogo` | 8BitDo SN30 Pro | parcial | parcial | — |
| Giroscópio — taxa declarada contra entregue `movimento.giroscopio.taxa` · pelo modo DualSense | DualSense | parcial | parcial | — |
| Giroscópio — taxa declarada contra entregue `movimento.giroscopio.taxa` | Nintendo Pro | não | não | — |
| Giroscópio — taxa declarada contra entregue `movimento.giroscopio.taxa` | 8BitDo SN30 Pro | não | não | — |
| Calibração de fábrica da IMU `movimento.imu.calibracao` | DualSense | sim | sim | [test_entrada_do_controle.py](https://github.com/Hefesto-Team/hefesto-dualsense4unix/blob/main/tests/unit/test_entrada_do_controle.py) |
| Calibração de fábrica da IMU `movimento.imu.calibracao` | Nintendo Pro | não | não | — |
| Calibração de fábrica da IMU `movimento.imu.calibracao` | 8BitDo SN30 Pro | não | não | — |
| Ligar a IMU `movimento.imu.ligar` | DualSense | não | não | — |
| Ligar a IMU `movimento.imu.ligar` | Nintendo Pro | parcial | não | — |
| Ligar a IMU `movimento.imu.ligar` | 8BitDo SN30 Pro | não | não | — |
| Perda de amostras de IMU `movimento.imu.perda` | DualSense | não | parcial | — |
| Perda de amostras de IMU `movimento.imu.perda` | Nintendo Pro | não | não | — |
| Perda de amostras de IMU `movimento.imu.perda` | 8BitDo SN30 Pro | não | não | — |

---
Esta página nasce de [`docs/data/mapa-controles.csv`](https://github.com/Hefesto-Team/hefesto-dualsense4unix/blob/main/docs/data/mapa-controles.csv).
