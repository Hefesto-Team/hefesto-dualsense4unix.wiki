<!-- gerado por scripts/wiki/gerar.py a partir de docs/data/mapa-controles.csv; não edite aqui -->
# O mapa dos controles: Plataforma

Cada recurso de plataforma em cada controle, no cabo e no rádio; a legenda está no [mapa dos controles](Mapa-dos-controles).

| Recurso | Controle | Cabo | Rádio | Prova |
| --- | --- | --- | --- | --- |
| O Hefesto assume o controle (só ele o lê, cria o controle virtual, aplica o perfil) `plataforma.adocao` | DualSense | parcial | parcial | — |
| O Hefesto assume o controle (só ele o lê, cria o controle virtual, aplica o perfil) `plataforma.adocao` | Nintendo Pro | não | não | — |
| O Hefesto assume o controle (só ele o lê, cria o controle virtual, aplica o perfil) `plataforma.adocao` | 8BitDo SN30 Pro | não | não | — |
| Modo Big Picture na Steam (o controle navega o Big Picture) `plataforma.big_picture` | DualSense | sim | sim | [test_mouse_e_teclado.py](https://github.com/Hefesto-Team/hefesto-dualsense4unix/blob/main/tests/unit/test_mouse_e_teclado.py) |
| Modo Big Picture na Steam (o controle navega o Big Picture) `plataforma.big_picture` | Nintendo Pro | parcial | parcial | — |
| Modo Big Picture na Steam (o controle navega o Big Picture) `plataforma.big_picture` | 8BitDo SN30 Pro | parcial | parcial | — |
| Câmera IR `plataforma.camera_ir` | DualSense | não | não | — |
| Câmera IR `plataforma.camera_ir` | Nintendo Pro | não | não | — |
| Câmera IR `plataforma.camera_ir` | 8BitDo SN30 Pro | não | não | — |
| CRC-32 no envelope (integridade de report) `plataforma.crc32` | DualSense | não | sim | [test_laco_do_servico.py](https://github.com/Hefesto-Team/hefesto-dualsense4unix/blob/main/tests/unit/test_laco_do_servico.py) |
| CRC-32 no envelope (integridade de report) `plataforma.crc32` | Nintendo Pro | não | não | — |
| CRC-32 no envelope (integridade de report) `plataforma.crc32` | 8BitDo SN30 Pro | não | não | — |
| O que o descritor declara e o firmware NÃO entrega (EPIPE na leitura) `plataforma.declarado_sem_resposta` | DualSense | não | não | — |
| Descritor HID — o que cada transporte DECLARA (cabo 289 B x rádio 320 B) `plataforma.descritor_hid` | DualSense | parcial | parcial | — |
| Diagnóstico da morte por rádio (doctor) `plataforma.diagnostico_morte_radio` | DualSense | não | parcial | — |
| Diagnóstico da morte por rádio (doctor) `plataforma.diagnostico_morte_radio` | Nintendo Pro | parcial | sim | [test_aba09_sistema.py](https://github.com/Hefesto-Team/hefesto-dualsense4unix/blob/main/tests/unit/test_aba09_sistema.py) |
| Diagnóstico da morte por rádio (doctor) `plataforma.diagnostico_morte_radio` | 8BitDo SN30 Pro | não | parcial | — |
| Distinguir o genuíno do clone `plataforma.distinguir_clone` | DualSense | parcial | parcial | — |
| Distinguir o genuíno do clone `plataforma.distinguir_clone` | Nintendo Pro | parcial | sim | [test_pads_virtuais.py](https://github.com/Hefesto-Team/hefesto-dualsense4unix/blob/main/tests/unit/test_pads_virtuais.py) |
| Distinguir o genuíno do clone `plataforma.distinguir_clone` | 8BitDo SN30 Pro | parcial | sim | [test_pads_virtuais.py](https://github.com/Hefesto-Team/hefesto-dualsense4unix/blob/main/tests/unit/test_pads_virtuais.py) |
| Escada de reports de OUTPUT por rádio — 0x31 a 0x39, de 64 em 64 bytes `plataforma.escada_de_output` | DualSense | não | parcial | — |
| Escrita crua por hidraw (qualquer subcomando) `plataforma.escrita_crua` | DualSense | parcial | sim | [test_som_microfone.py](https://github.com/Hefesto-Team/hefesto-dualsense4unix/blob/main/tests/unit/test_som_microfone.py) |
| Escrita crua por hidraw (qualquer subcomando) `plataforma.escrita_crua` | Nintendo Pro | sim | não | [test_pads_virtuais.py](https://github.com/Hefesto-Team/hefesto-dualsense4unix/blob/main/tests/unit/test_pads_virtuais.py) |
| Escrita crua por hidraw (qualquer subcomando) `plataforma.escrita_crua` | 8BitDo SN30 Pro | não | não | — |
| FEATURE 0xF6 (547 B) — existe só no rádio, lê VAZIO, função desconhecida `plataforma.feature_f6` | DualSense | não | não | — |
| Handshake USB, baudrate 3M e no-timeout `plataforma.handshake_usb` | DualSense | não | não | — |
| Handshake USB, baudrate 3M e no-timeout `plataforma.handshake_usb` | Nintendo Pro | não | não | — |
| Handshake USB, baudrate 3M e no-timeout `plataforma.handshake_usb` | 8BitDo SN30 Pro | não | não | — |
| Inventário read-only do controle na interface e na CLI `plataforma.inventario` | DualSense | sim | sim | [test_ipc_e_linha_de_comando.py](https://github.com/Hefesto-Team/hefesto-dualsense4unix/blob/main/tests/unit/test_ipc_e_linha_de_comando.py) |
| Inventário read-only do controle na interface e na CLI `plataforma.inventario` | Nintendo Pro | sim | sim | [test_ipc_e_linha_de_comando.py](https://github.com/Hefesto-Team/hefesto-dualsense4unix/blob/main/tests/unit/test_ipc_e_linha_de_comando.py) |
| Inventário read-only do controle na interface e na CLI `plataforma.inventario` | 8BitDo SN30 Pro | parcial | parcial | — |
| Limitador de subcomando (o que governa toda escrita) `plataforma.limitador_subcomando` | DualSense | parcial | parcial | — |
| Limitador de subcomando (o que governa toda escrita) `plataforma.limitador_subcomando` | Nintendo Pro | não | não | — |
| Limitador de subcomando (o que governa toda escrita) `plataforma.limitador_subcomando` | 8BitDo SN30 Pro | não | não | — |
| Parâmetros do link (supervisão, sniff negociado, latência) `plataforma.link_parametros` | DualSense | não | não | — |
| Parâmetros do link (supervisão, sniff negociado, latência) `plataforma.link_parametros` | Nintendo Pro | não | sim | a provar |
| Parâmetros do link (supervisão, sniff negociado, latência) `plataforma.link_parametros` | 8BitDo SN30 Pro | não | não | — |
| Mapeamento por posição nos jogos lançados pelo Hefesto `plataforma.mapeamento_posicao` | DualSense | não | não | — |
| Mapeamento por posição nos jogos lançados pelo Hefesto `plataforma.mapeamento_posicao` | Nintendo Pro | sim | sim | a provar |
| Mapeamento por posição nos jogos lançados pelo Hefesto `plataforma.mapeamento_posicao` | 8BitDo SN30 Pro | parcial | parcial | — |
| Modo de relatório (SET_REPORT_MODE) `plataforma.modo_relatorio` | DualSense | não | não | — |
| Modo de relatório (SET_REPORT_MODE) `plataforma.modo_relatorio` | Nintendo Pro | não | não | — |
| Modo de relatório (SET_REPORT_MODE) `plataforma.modo_relatorio` | 8BitDo SN30 Pro | não | não | — |
| NFC / amiibo `plataforma.nfc` | DualSense | não | não | — |
| NFC / amiibo `plataforma.nfc` | Nintendo Pro | não | não | — |
| NFC / amiibo `plataforma.nfc` | 8BitDo SN30 Pro | não | não | — |
| Porta das extensões — ler os gestos do botão PS que comandam os acessórios (`acessorios.gesto`) `plataforma.porta.acessorios_gesto` | DualSense | parcial | parcial | — |
| Porta das extensões — ler a carga da bateria (`bateria`) `plataforma.porta.bateria` | DualSense | parcial | parcial | — |
| Porta das extensões — ler o botão apertado e solto (`botoes`) `plataforma.porta.botoes` | DualSense | parcial | parcial | — |
| Porta das extensões — ler o controle que entra ou sai (o tópico da conexão) `plataforma.porta.conexao` | DualSense | parcial | parcial | — |
| Porta das extensões — ler os analógicos, os gatilhos e o touchpad de cada controle (`entradas`) `plataforma.porta.entradas` | DualSense | parcial | parcial | — |
| Porta das extensões — escrever a fonte e o volume do alto-falante (`escrever:alto_falante`) `plataforma.porta.escrever_alto_falante` | DualSense | parcial | parcial | — |
| Porta das extensões — escrever o som do jogo na vibração e a vibração ao apertar L2 e R2 (`escrever:corpo`) `plataforma.porta.escrever_corpo` | DualSense | parcial | parcial | — |
| Porta das extensões — escrever a resistência dos gatilhos (`escrever:gatilho`) `plataforma.porta.escrever_gatilho` | DualSense | parcial | parcial | — |
| Porta das extensões — escrever os padrões de vibração fina (`escrever:haptica`) `plataforma.porta.escrever_haptica` | DualSense | parcial | parcial | — |
| Porta das extensões — escrever as cinco luzes de jogador (`escrever:leds`) `plataforma.porta.escrever_leds` | DualSense | parcial | parcial | — |
| Porta das extensões — escrever a cor da luz de um controle (`escrever:luz`) `plataforma.porta.escrever_luz` | DualSense | parcial | parcial | — |
| Porta das extensões — acender ou apagar a luz do microfone (`escrever:luz_do_mic`) `plataforma.porta.escrever_luz_do_mic` | DualSense | parcial | parcial | — |
| Porta das extensões — escrever o peso da mira e o giroscópio ligado ou não (`escrever:mira`) `plataforma.porta.escrever_mira` | DualSense | parcial | parcial | — |
| Porta das extensões — escrever um som curto no alto-falante do controle (`escrever:som`) `plataforma.porta.escrever_som` | DualSense | parcial | parcial | — |
| Porta das extensões — escrever a vibração de um controle (`escrever:vibracao`) `plataforma.porta.escrever_vibracao` | DualSense | parcial | parcial | — |
| Porta das extensões — ler o estado do controle (botões, eixos, gatilhos, bateria) (`estado`) `plataforma.porta.estado` | DualSense | parcial | parcial | — |
| Porta das extensões — ler o que o jogo pede a um acessório, passado por outra extensão (`jogo.acessorio`) `plataforma.porta.jogo_acessorio` | DualSense | parcial | parcial | — |
| Porta das extensões — ler o estilo do jogo aberto (`jogo.estilo`) `plataforma.porta.jogo_estilo` | DualSense | parcial | parcial | — |
| Porta das extensões — ler o efeito de gatilho que o jogo pede a cada controle (`jogo.gatilho`) `plataforma.porta.jogo_gatilho` | DualSense | parcial | parcial | — |
| Porta das extensões — ler a vibração fina que o jogo envia a cada controle (`jogo.haptica`) `plataforma.porta.jogo_haptica` | DualSense | parcial | parcial | — |
| Porta das extensões — ler qual jogo está aberto, a versão e a loja (`jogo.identidade`) `plataforma.porta.jogo_identidade` | DualSense | parcial | parcial | — |
| Porta das extensões — ler os valores do jogo que a receita declara (`jogo.memoria`) `plataforma.porta.jogo_memoria` | DualSense | parcial | parcial | — |
| Porta das extensões — ler o som do jogo (estalo, lado e timbre, sem o áudio) (`jogo.som`) `plataforma.porta.jogo_som` | DualSense | parcial | parcial | — |
| Porta das extensões — ler o dano, o clarão, o escuro e o tremor da tela do jogo (`jogo.tela`) `plataforma.porta.jogo_tela` | DualSense | parcial | parcial | — |
| Porta das extensões — ler a vibração que o jogo pede a cada controle (`jogo.vibracao`) `plataforma.porta.jogo_vibracao` | DualSense | parcial | parcial | — |
| Porta das extensões — ler a cor que a barra de luz de cada controle mostra (`luz`) `plataforma.porta.luz` | DualSense | parcial | parcial | — |
| Porta das extensões — ler o volume do microfone de cada controle (`microfone.nivel`) `plataforma.porta.microfone_nivel` | DualSense | parcial | parcial | — |
| Porta das extensões — ler em que seções de cada controle o modo da extensão está aceso (`modo.aba`) `plataforma.porta.modo_aba` | DualSense | parcial | parcial | — |
| Porta das extensões — ler o giroscópio e o acelerômetro de cada controle (`movimento`) `plataforma.porta.movimento` | DualSense | parcial | parcial | — |
| Porta das extensões — ler o perfil, o jogo e o estilo em uso em cada controle (`perfil.jogo`) `plataforma.porta.perfil_jogo` | DualSense | parcial | parcial | — |
| Porta das extensões — ler o volume do som do computador, sem o áudio (`sistema.som`) `plataforma.porta.sistema_som` | DualSense | parcial | parcial | — |
| Subir a probe (o controle EXISTIR para o sistema) `plataforma.probe` | DualSense | sim | sim | [test_pads_virtuais.py](https://github.com/Hefesto-Team/hefesto-dualsense4unix/blob/main/tests/unit/test_pads_virtuais.py) |
| Subir a probe (o controle EXISTIR para o sistema) `plataforma.probe` | Nintendo Pro | sim | sim | a provar |
| Subir a probe (o controle EXISTIR para o sistema) `plataforma.probe` | 8BitDo SN30 Pro | sim | desconhecido | a provar |
| Retry de probe `plataforma.probe.retry` | DualSense | sim | sim | [test_entrada_do_controle.py](https://github.com/Hefesto-Team/hefesto-dualsense4unix/blob/main/tests/unit/test_entrada_do_controle.py) |
| Retry de probe `plataforma.probe.retry` | Nintendo Pro | não | sim | a provar |
| Retry de probe `plataforma.probe.retry` | 8BitDo SN30 Pro | não | parcial | — |
| Referências a Nintendo em src/ `plataforma.referencias_nintendo` | DualSense | não | não | — |
| Referências a Nintendo em src/ `plataforma.referencias_nintendo` | Nintendo Pro | não | não | — |
| Referências a Nintendo em src/ `plataforma.referencias_nintendo` | 8BitDo SN30 Pro | não | não | — |
| Religar o controle que perdeu a probe (o -71 do cabo, a disputa do rádio) `plataforma.religar` | DualSense | sim | sim | [test_cabo_e_portas.py](https://github.com/Hefesto-Team/hefesto-dualsense4unix/blob/main/tests/unit/test_cabo_e_portas.py) |
| Slot / número de jogador atribuído pelo Hefesto `plataforma.slot_jogador` | DualSense | parcial | parcial | — |
| Slot / número de jogador atribuído pelo Hefesto `plataforma.slot_jogador` | Nintendo Pro | sim | sim | [test_pads_virtuais.py](https://github.com/Hefesto-Team/hefesto-dualsense4unix/blob/main/tests/unit/test_pads_virtuais.py) |
| Slot / número de jogador atribuído pelo Hefesto `plataforma.slot_jogador` | 8BitDo SN30 Pro | parcial | parcial | — |
| Sniff / link policy do rádio `plataforma.sniff` | DualSense | não | não | — |
| Sniff / link policy do rádio `plataforma.sniff` | Nintendo Pro | não | sim | [test_radio.py](https://github.com/Hefesto-Team/hefesto-dualsense4unix/blob/main/tests/unit/test_radio.py) |
| Sniff / link policy do rádio `plataforma.sniff` | 8BitDo SN30 Pro | não | sim | [test_radio.py](https://github.com/Hefesto-Team/hefesto-dualsense4unix/blob/main/tests/unit/test_radio.py) |
| Taxa de relatórios de entrada `plataforma.taxa_relatorios` | DualSense | parcial | parcial | — |
| Taxa de relatórios de entrada `plataforma.taxa_relatorios` | Nintendo Pro | não | não | — |
| Taxa de relatórios de entrada `plataforma.taxa_relatorios` | 8BitDo SN30 Pro | não | não | — |
| Taxa de relatórios — botão na interface `plataforma.taxa_relatorios.botao` | DualSense | não | não | — |
| Taxa de relatórios — botão na interface `plataforma.taxa_relatorios.botao` | Nintendo Pro | não | não | — |
| Taxa de relatórios — botão na interface `plataforma.taxa_relatorios.botao` | 8BitDo SN30 Pro | não | não | — |
| Transporte de rádio (tipo de link) `plataforma.transporte_radio` | DualSense | parcial | parcial | — |
| Transporte de rádio (tipo de link) `plataforma.transporte_radio` | Nintendo Pro | não | não | — |
| Transporte de rádio (tipo de link) `plataforma.transporte_radio` | 8BitDo SN30 Pro | não | não | — |
| Regra udev — o controle nunca dorme no barramento USB `plataforma.udev_autosuspend` | DualSense | parcial | não | — |
| Regra udev — o controle nunca dorme no barramento USB `plataforma.udev_autosuspend` | Nintendo Pro | sim | não | [test_cabo_e_portas.py](https://github.com/Hefesto-Team/hefesto-dualsense4unix/blob/main/tests/unit/test_cabo_e_portas.py) |
| Regra udev — o controle nunca dorme no barramento USB `plataforma.udev_autosuspend` | 8BitDo SN30 Pro | sim | não | [test_cabo_e_portas.py](https://github.com/Hefesto-Team/hefesto-dualsense4unix/blob/main/tests/unit/test_cabo_e_portas.py) |
| Vigia de zumbi (link de pé e controle mudo) `plataforma.vigia_zumbi` | DualSense | parcial | parcial | — |
| Vigia de zumbi (link de pé e controle mudo) `plataforma.vigia_zumbi` | Nintendo Pro | não | parcial | — |
| Vigia de zumbi (link de pé e controle mudo) `plataforma.vigia_zumbi` | 8BitDo SN30 Pro | não | parcial | — |
| Controle virtual que o Hefesto cria `plataforma.vpad` | DualSense | sim | sim | [test_pads_virtuais.py](https://github.com/Hefesto-Team/hefesto-dualsense4unix/blob/main/tests/unit/test_pads_virtuais.py) |
| Controle virtual que o Hefesto cria `plataforma.vpad` | Nintendo Pro | parcial | parcial | — |
| Controle virtual que o Hefesto cria `plataforma.vpad` | 8BitDo SN30 Pro | parcial | parcial | — |
| O controle virtual se apresenta a todo jogo como o DualSense comum `plataforma.vpad.modelo` | DualSense | sim | sim | [test_pads_virtuais.py](https://github.com/Hefesto-Team/hefesto-dualsense4unix/blob/main/tests/unit/test_pads_virtuais.py) |

---
Esta página nasce de [`docs/data/mapa-controles.csv`](https://github.com/Hefesto-Team/hefesto-dualsense4unix/blob/main/docs/data/mapa-controles.csv).
