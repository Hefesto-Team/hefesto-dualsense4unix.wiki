<!-- gerado por scripts/wiki/gerar.py a partir de docs/data/mapa-controles.csv; não edite aqui -->
# O mapa dos controles: Luz

Cada recurso de luz em cada controle, no cabo e no rádio; a legenda está no [mapa dos controles](Mapa-dos-controles).

| Recurso | Controle | Cabo | Rádio | Prova |
| --- | --- | --- | --- | --- |
| LED do botão HOME / PS iluminado `luz.led_home` | DualSense | não | não | — |
| LED do botão HOME / PS iluminado `luz.led_home` | Nintendo Pro | não | não | — |
| LED do botão HOME / PS iluminado `luz.led_home` | 8BitDo SN30 Pro | não | não | — |
| LED de jogador (as lâmpadas de numeração) `luz.led_jogador` | DualSense | sim | sim | [test_entrada_do_controle.py](https://github.com/Hefesto-Team/hefesto-dualsense4unix/blob/main/tests/unit/test_entrada_do_controle.py) |
| LED de jogador (as lâmpadas de numeração) `luz.led_jogador` | Nintendo Pro | não | não | — |
| LED de jogador (as lâmpadas de numeração) `luz.led_jogador` | 8BitDo SN30 Pro | não | não | — |
| LED de jogador — brilho de hardware (3 degraus) `luz.led_jogador.brilho` | DualSense | sim | sim | [test_entrada_do_controle.py](https://github.com/Hefesto-Team/hefesto-dualsense4unix/blob/main/tests/unit/test_entrada_do_controle.py) |
| LED de jogador — brilho de hardware (3 degraus) `luz.led_jogador.brilho` | Nintendo Pro | não | não | — |
| LED de jogador — brilho de hardware (3 degraus) `luz.led_jogador.brilho` | 8BitDo SN30 Pro | não | não | — |
| LED de jogador — escrita pelo Hefesto `luz.led_jogador.escrita_hefesto` | DualSense | sim | parcial | [test_entrada_do_controle.py](https://github.com/Hefesto-Team/hefesto-dualsense4unix/blob/main/tests/unit/test_entrada_do_controle.py) |
| LED de jogador — escrita pelo Hefesto `luz.led_jogador.escrita_hefesto` | Nintendo Pro | parcial | parcial | [test_gatilho_e_luz.py](https://github.com/Hefesto-Team/hefesto-dualsense4unix/blob/main/tests/unit/test_gatilho_e_luz.py) |
| LED de jogador — escrita pelo Hefesto `luz.led_jogador.escrita_hefesto` | 8BitDo SN30 Pro | não | não | — |
| LED de jogador — leitura (saber o que está aceso) `luz.led_jogador.leitura` | DualSense | parcial | parcial | — |
| LED de jogador — leitura (saber o que está aceso) `luz.led_jogador.leitura` | Nintendo Pro | parcial | parcial | — |
| LED de jogador — leitura (saber o que está aceso) `luz.led_jogador.leitura` | 8BitDo SN30 Pro | não | não | — |
| LED de jogador — o padrão que o driver acende na probe `luz.led_jogador.padrao_driver` | DualSense | parcial | parcial | — |
| LED de jogador — o padrão que o driver acende na probe `luz.led_jogador.padrao_driver` | Nintendo Pro | não | não | — |
| LED de jogador — o padrão que o driver acende na probe `luz.led_jogador.padrao_driver` | 8BitDo SN30 Pro | não | não | — |
| LED de jogador — pisca em hardware `luz.led_jogador.pisca` | DualSense | não | não | — |
| LED de jogador — pisca em hardware `luz.led_jogador.pisca` | Nintendo Pro | não | não | — |
| LED de jogador — pisca em hardware `luz.led_jogador.pisca` | 8BitDo SN30 Pro | não | não | — |
| LED de jogador — a quinta lâmpada `luz.led_jogador.quinto` | DualSense | sim | sim | [test_entrada_do_controle.py](https://github.com/Hefesto-Team/hefesto-dualsense4unix/blob/main/tests/unit/test_entrada_do_controle.py) |
| LED de jogador — a quinta lâmpada `luz.led_jogador.quinto` | Nintendo Pro | não | não | — |
| LED de jogador — a quinta lâmpada `luz.led_jogador.quinto` | 8BitDo SN30 Pro | não | não | — |
| LED de jogador — regra udev que o torna gravável sem sudo `luz.led_jogador.udev` | DualSense | parcial | parcial | — |
| LED de jogador — regra udev que o torna gravável sem sudo `luz.led_jogador.udev` | Nintendo Pro | sim | sim | [test_gatilho_e_luz.py](https://github.com/Hefesto-Team/hefesto-dualsense4unix/blob/main/tests/unit/test_gatilho_e_luz.py) |
| LED de jogador — regra udev que o torna gravável sem sudo `luz.led_jogador.udev` | 8BitDo SN30 Pro | parcial | parcial | — |
| LED do microfone (o botão de mudo iluminado) `luz.led_microfone` | DualSense | sim | sim | [test_entrada_do_controle.py](https://github.com/Hefesto-Team/hefesto-dualsense4unix/blob/main/tests/unit/test_entrada_do_controle.py) |
| LED do microfone (o botão de mudo iluminado) `luz.led_microfone` | Nintendo Pro | não | não | — |
| LED do microfone (o botão de mudo iluminado) `luz.led_microfone` | 8BitDo SN30 Pro | não | não | — |
| Lightbar — aviso de MODO (três piscadas na cor do modo novo) `luz.lightbar.aviso_de_modo` | DualSense | sim | sim | [test_gatilho_e_luz.py](https://github.com/Hefesto-Team/hefesto-dualsense4unix/blob/main/tests/unit/test_gatilho_e_luz.py) |
| Lightbar — aviso de MODO (três piscadas na cor do modo novo) `luz.lightbar.aviso_de_modo` | Nintendo Pro | não | não | — |
| Lightbar — aviso de MODO (três piscadas na cor do modo novo) `luz.lightbar.aviso_de_modo` | 8BitDo SN30 Pro | não | não | — |
| Lightbar — brilho de hardware `luz.lightbar.brilho` | DualSense | não | não | — |
| Lightbar — brilho de hardware `luz.lightbar.brilho` | Nintendo Pro | não | não | — |
| Lightbar — brilho de hardware `luz.lightbar.brilho` | 8BitDo SN30 Pro | não | não | — |
| Lightbar — cor RGB `luz.lightbar.cor` | DualSense | sim | sim | [test_entrada_do_controle.py](https://github.com/Hefesto-Team/hefesto-dualsense4unix/blob/main/tests/unit/test_entrada_do_controle.py) |
| Lightbar — cor RGB `luz.lightbar.cor` | Nintendo Pro | não | não | — |
| Lightbar — cor RGB `luz.lightbar.cor` | 8BitDo SN30 Pro | não | não | — |
| Lightbar — efeito animado (arco-íris, respirar, piscar, Maré, Onda, Relâmpago, Ondulação, Vaivém, Enche e Respira em cores) `luz.lightbar.efeito` | DualSense | sim | sim | [test_gatilho_e_luz.py](https://github.com/Hefesto-Team/hefesto-dualsense4unix/blob/main/tests/unit/test_gatilho_e_luz.py) |
| Lightbar — efeito animado (arco-íris, respirar, piscar, Maré, Onda, Relâmpago, Ondulação, Vaivém, Enche e Respira em cores) `luz.lightbar.efeito` | Nintendo Pro | não | não | — |
| Lightbar — efeito animado (arco-íris, respirar, piscar, Maré, Onda, Relâmpago, Ondulação, Vaivém, Enche e Respira em cores) `luz.lightbar.efeito` | 8BitDo SN30 Pro | não | não | — |
| Lightbar — fade in/out `luz.lightbar.fade` | DualSense | não | não | — |
| Lightbar — fade in/out `luz.lightbar.fade` | Nintendo Pro | não | não | — |
| Lightbar — fade in/out `luz.lightbar.fade` | 8BitDo SN30 Pro | não | não | — |
| Lightbar — devolver o claim (RELEASE_LEDS 0x08) `luz.lightbar.release_leds` | DualSense | não | parcial | — |
| Lightbar — devolver o claim (RELEASE_LEDS 0x08) `luz.lightbar.release_leds` | Nintendo Pro | não | não | — |
| Lightbar — devolver o claim (RELEASE_LEDS 0x08) `luz.lightbar.release_leds` | 8BitDo SN30 Pro | não | não | — |
| Modo da iluminação: Automático ou Personalizado (`leds.modo`) `luz.modo` | DualSense | sim | sim | [test_perfis.py](https://github.com/Hefesto-Team/hefesto-dualsense4unix/blob/main/tests/unit/test_perfis.py) |
| Modo da iluminação: Automático ou Personalizado (`leds.modo`) `luz.modo` | Nintendo Pro | não | não | — |
| Modo da iluminação: Automático ou Personalizado (`leds.modo`) `luz.modo` | 8BitDo SN30 Pro | não | não | — |
| Recursos próprios do fabricante (turbo, LEDs de modo) `luz.recursos_proprios` | DualSense | não | não | — |
| Recursos próprios do fabricante (turbo, LEDs de modo) `luz.recursos_proprios` | Nintendo Pro | não | não | — |
| Recursos próprios do fabricante (turbo, LEDs de modo) `luz.recursos_proprios` | 8BitDo SN30 Pro | não | não | — |
| Réplica do output do jogo (lightbar, LED de jogador, gatilho) `luz.replica_output_jogo` · pelo modo DualSense | DualSense | parcial | parcial | — |
| Réplica do output do jogo (lightbar, LED de jogador, gatilho) `luz.replica_output_jogo` · pelo modo DualSense | Nintendo Pro | não | não | [test_gatilho_e_luz.py](https://github.com/Hefesto-Team/hefesto-dualsense4unix/blob/main/tests/unit/test_gatilho_e_luz.py) |
| Réplica do output do jogo (lightbar, LED de jogador, gatilho) `luz.replica_output_jogo` · pelo modo DualSense | 8BitDo SN30 Pro | não | não | [test_gatilho_e_luz.py](https://github.com/Hefesto-Team/hefesto-dualsense4unix/blob/main/tests/unit/test_gatilho_e_luz.py) |

---
Esta página nasce de [`docs/data/mapa-controles.csv`](https://github.com/Hefesto-Team/hefesto-dualsense4unix/blob/main/docs/data/mapa-controles.csv).
