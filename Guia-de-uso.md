<!-- gerado por scripts/wiki/gerar.py a partir de docs/usage/; não edite aqui -->
# Guia de uso

- [As versões em que isto funciona](Usar-versoes-validadas): O que o produto confere sozinho, o que rodou na máquina de teste e o que ainda não foi testado.
- [As nove abas](Usar-abas): A janela do Hefesto tem nove abas, nesta ordem: **Jogar · Gatilhos · Iluminação · Vibração · Navegação · Conexões · Sistema · Perfis · Experimental**.
- [Instalação](Usar-instalacao): Os requisitos, as opções do instalador, o que ele muda no sistema e como desfazer; o caminho curto está no `README.md`.
- [Privacidade: o que o Hefesto lê, guarda e baixa](Usar-privacidade): O Hefesto não pede conta, não mostra anúncio e não manda dado de uso a ninguém.
- [Como o controle chega ao jogo](Usar-modos): A aba **Jogar** decide como o jogo enxerga os controles.
- [Solução de problemas](Usar-troubleshooting): O que fazer quando o controle não aparece, o serviço não sobe ou o jogo não recebe o que a tela mostra.

## Para quem desenvolve

- [O BlueZ corrigido](Usar-receita-backport-bluez): O BlueZ do Ubuntu 24.04 e do Pop!_OS 24.04 é o 5.72, que trava com vários controles pelo Bluetooth.
- [O PipeWire corrigido](Usar-receita-backport-pipewire): Até a 1.6.8, a do Pop!_OS 24.04, o PipeWire deixa preso para sempre o cliente que faz bind num metadata enquanto o WirePlumber sai.
- [O portal de captura do COSMIC corrigido](Usar-receita-backport-portal-cosmic): O `xdg-desktop-portal-cosmic` do Pop!_OS 24.04 (`1.11.0~1792525517~24.04~f448ddf`) aborta no meio de um compartilhamento de tela com `ext_image_copy_capture_session_v1: error 1: create_frame sent before the previous frame was destroyed`: o `cosmic-client-toolkit` chama o `ready` (ou o `failed`) do frame antes de destruí-lo, e quem pede o próximo frame dentro do callback esbarra no anterior ainda vivo.
- [A troca da chave que assina](Usar-troca-da-chave): A lista `assets/assinaturas/quem-assina` diz quais chaves SSH assinam os commits do `dev` que o Hefesto aceita avançar.
- [O aplicativo do robô no GitHub](Usar-aplicativo-do-github): Este passo é de quem administra a organização no GitHub, e se faz uma vez.
- [Métricas Prometheus](Usar-metrics): O serviço pode expor métricas no formato do Prometheus em `http://127.0.0.1:<porta>/metrics`.
- [Sua primeira extensão](Usar-criar-extensao): Uma extensão é uma pasta com um `hefesto-mod.json` na raiz e um processo que fala com o Hefesto pela porta das modificações (o contrato).

## Mais

- [A linha de comando](Usar-cli): A referência da linha de comando `hefesto-dualsense4unix`.
- [Abrir a janela no início da sessão](Usar-hotplug): A janela do Hefesto não abre sozinha quando o controle é ligado.
- [Atalhos no controle](Usar-hotkeys): O Hefesto reconhece combinações com o botão PS.
- [Bluetooth](Usar-bluetooth): O Hefesto trata o cabo e o Bluetooth do mesmo jeito: gatilhos, vibração, luz, número do jogador, giroscópio, microfone e alto-falante funcionam nos dois.
- [Escrever um perfil à mão](Usar-perfis): A aba Perfis cria e edita perfis sem digitar nada.
- [Esquecer os controles](Usar-esquecer-os-controles): O `esquecer-controles` guarda o que o Hefesto sabe dos controles e o esquece, para ver de novo a primeira vez que um controle é conectado; o `--restaurar` devolve tudo.
- [Mods por UDP](Usar-mods-por-udp): Este guia é o dos mods de jogo que comandam o controle por UDP.
- [O 8BitDo SN30 Pro](Usar-troubleshooting-8bitdo): O Hefesto não gerencia o 8BitDo: ele aparece na lista de controles externos (`hefesto-dualsense4unix controller list --external`) e chega ao jogo como o controle que já é.
- [O Hefesto no COSMIC](Usar-cosmic): O COSMIC (Pop!_OS 24.04) é onde o Hefesto é testado com controles.
- [O Hefesto pelo Flatpak](Usar-flatpak): O Hefesto também pode rodar como Flatpak.
- [Que modo usar em cada jogo](Usar-jogos-e-mascaras): A pergunta do dia a dia: abri um jogo, o que escolho na aba **Jogar**?
- [Toque e movimento nos emuladores, pelo servidor DSU](Usar-emuladores-pelo-dsu): O Hefesto fala o protocolo DSU (cemuhook) em `127.0.0.1:26760`.
- [Vários controles por Bluetooth](Usar-bluetooth-varios-adaptadores): Como dividir vários DualSense com microfone entre adaptadores Bluetooth, e por que um adaptador só não comporta cinco controles ao mesmo tempo.
