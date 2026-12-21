<!-- gerado por scripts/wiki/gerar.py a partir de docs/data/mapa-controles.csv; não edite aqui -->
# O mapa dos controles: Entrada

Cada recurso de entrada em cada controle, no cabo e no rádio; a legenda está no [mapa dos controles](Mapa-dos-controles).

| Recurso | Controle | Cabo | Rádio | Prova |
| --- | --- | --- | --- | --- |
| Ação de teclado de um botão (tecla, combinação, «Abrir a Steam»): o botão digita no computador `entrada.acao_de_tecla` | DualSense | sim | sim | [test_mouse_e_teclado.py](https://github.com/Hefesto-Team/hefesto-dualsense4unix/blob/main/tests/unit/test_mouse_e_teclado.py) |
| Ação de teclado de um botão (tecla, combinação, «Abrir a Steam»): o botão digita no computador `entrada.acao_de_tecla` | Nintendo Pro | parcial | parcial | — |
| Ação de teclado de um botão (tecla, combinação, «Abrir a Steam»): o botão digita no computador `entrada.acao_de_tecla` | 8BitDo SN30 Pro | parcial | desconhecido | — |
| Botões digitais (A/B/X/Y, L/R, ZL/ZR, −, +, Home, Captura, L3/R3) + D-pad `entrada.botoes` | DualSense | sim | sim | [test_entrada_do_controle.py](https://github.com/Hefesto-Team/hefesto-dualsense4unix/blob/main/tests/unit/test_entrada_do_controle.py) |
| Botões digitais (A/B/X/Y, L/R, ZL/ZR, −, +, Home, Captura, L3/R3) + D-pad `entrada.botoes` | Nintendo Pro | sim | sim | [test_entrada_do_controle.py](https://github.com/Hefesto-Team/hefesto-dualsense4unix/blob/main/tests/unit/test_entrada_do_controle.py) |
| Botões digitais (A/B/X/Y, L/R, ZL/ZR, −, +, Home, Captura, L3/R3) + D-pad `entrada.botoes` | 8BitDo SN30 Pro | não | não | — |
| Botões, sticks e gatilhos analógicos (entrada bruta) `entrada.bruta` | DualSense | sim | sim | [test_entrada_do_controle.py](https://github.com/Hefesto-Team/hefesto-dualsense4unix/blob/main/tests/unit/test_entrada_do_controle.py) |
| Botões, sticks e gatilhos analógicos (entrada bruta) `entrada.bruta` | Nintendo Pro | parcial | parcial | — |
| Botões, sticks e gatilhos analógicos (entrada bruta) `entrada.bruta` | 8BitDo SN30 Pro | não | não | — |
| Combo PS + R3 — a LEITURA do gesto que pede a próxima ponte `entrada.combo.ponte` | DualSense | sim | sim | [test_mouse_e_teclado.py](https://github.com/Hefesto-Team/hefesto-dualsense4unix/blob/main/tests/unit/test_mouse_e_teclado.py) |
| Combo PS + R3 — a LEITURA do gesto que pede a próxima ponte `entrada.combo.ponte` | Nintendo Pro | não | não | — |
| Combo PS + R3 — a LEITURA do gesto que pede a próxima ponte `entrada.combo.ponte` | 8BitDo SN30 Pro | não | não | — |
| Analogico como movimento do cursor (emulacao) `entrada.emulacao_mouse.analogico` | DualSense | sim | sim | [test_mouse_e_teclado.py](https://github.com/Hefesto-Team/hefesto-dualsense4unix/blob/main/tests/unit/test_mouse_e_teclado.py) |
| Gatilhos L2/R2 como botao do mouse (emulacao) `entrada.emulacao_mouse.gatilhos` | DualSense | sim | sim | [test_mouse_e_teclado.py](https://github.com/Hefesto-Team/hefesto-dualsense4unix/blob/main/tests/unit/test_mouse_e_teclado.py) |
| Sequência: um botão toca uma lista de botões com tempos (grava no controle, toca no controle virtual) `entrada.sequencia` | DualSense | sim | sim | [test_janela_e_bandeja.py](https://github.com/Hefesto-Team/hefesto-dualsense4unix/blob/main/tests/unit/test_janela_e_bandeja.py) |
| Sequência: um botão toca uma lista de botões com tempos (grava no controle, toca no controle virtual) `entrada.sequencia` | Nintendo Pro | parcial | parcial | — |
| Sequência: um botão toca uma lista de botões com tempos (grava no controle, toca no controle virtual) `entrada.sequencia` | 8BitDo SN30 Pro | parcial | desconhecido | — |
| Sticks analógicos (dois eixos por stick) `entrada.stick` | DualSense | sim | sim | [test_entrada_do_controle.py](https://github.com/Hefesto-Team/hefesto-dualsense4unix/blob/main/tests/unit/test_entrada_do_controle.py) |
| Sticks analógicos (dois eixos por stick) `entrada.stick` | Nintendo Pro | parcial | parcial | — |
| Sticks analógicos (dois eixos por stick) `entrada.stick` | 8BitDo SN30 Pro | não | não | — |
| Calibração de fábrica dos sticks `entrada.stick.calibracao` | DualSense | não | não | — |
| Calibração de fábrica dos sticks `entrada.stick.calibracao` | Nintendo Pro | não | não | — |
| Calibração de fábrica dos sticks `entrada.stick.calibracao` | 8BitDo SN30 Pro | não | não | — |
| Troca de botões: um botão faz o papel de outro (por perfil e por controle) `entrada.troca` | DualSense | sim | sim | [test_mouse_e_teclado.py](https://github.com/Hefesto-Team/hefesto-dualsense4unix/blob/main/tests/unit/test_mouse_e_teclado.py) |
| Troca de botões: um botão faz o papel de outro (por perfil e por controle) `entrada.troca` | Nintendo Pro | parcial | parcial | — |
| Troca de botões: um botão faz o papel de outro (por perfil e por controle) `entrada.troca` | 8BitDo SN30 Pro | parcial | desconhecido | — |

---
Esta página nasce de [`docs/data/mapa-controles.csv`](https://github.com/Hefesto-Team/hefesto-dualsense4unix/blob/main/docs/data/mapa-controles.csv).
