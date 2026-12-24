<!-- gerado por scripts/wiki/gerar.py a partir de docs/protocol/; não edite aqui -->
# O protocolo

- [DualSense — a referência canônica do protocolo](Protocolo-dualsense-referencia-canonica): **A fonte única de verdade deste projeto sobre o que o controle entende**, levantada em 01/08/2026 por duas frentes de pesquisa e conferida contra o código desta árvore.
- [A porta das modificações](Protocolo-porta-das-modificacoes): O contrato entre uma modificação e o serviço.

## Para quem desenvolve

- [Protocolo IPC — Unix Socket JSON-RPC 2.0](Protocolo-ipc-unix-socket): `$XDG_RUNTIME_DIR/hefesto-dualsense4unix/hefesto-dualsense4unix.sock` (Unix socket, stream).

## Mais

- [O driver hid-nintendo por dentro — o C que governa o Pro e o clone 8BitDo](Protocolo-driver-hid-nintendo): O que o código C do `hid-nintendo` faz com o Pro Controller e com o 8BitDo no modo Switch: o envelope, as luzes, a IMU e o que muda do cabo ao rádio.
- [O driver hid-playstation — a referência do lado do kernel](Protocolo-driver-hid-playstation): O que o **código C do driver** faz com o DualSense, campo a campo, e o que ele entrega ao espaço de usuário.
- [O protocolo DSU (cemuhook) que o servidor do Hefesto fala](Protocolo-o-protocolo-dsu): Só bytes e regras: o que um emulador (Azahar, Dolphin, Cemu) precisa receber para aceitar o Hefesto como fonte de toque e de movimento.
- [O protocolo UDP dos mods: o envelope numerado e o envelope textual](Protocolo-udp-schema): `127.0.0.1:6969` (UDP).
- [Os externos — a referência canônica do Pro Controller e do 8BitDo](Protocolo-externos-referencia-canonica): **A fonte única de verdade deste projeto sobre o que os controles que NÃO são DualSense entendem.**
- [Os modos de gatilho: o nome no código e o valor no fio](Protocolo-trigger-modes): O que cada byte de modo faz no firmware, com o grau e as medições, está no §4 da referência canônica do DualSense.
- [Por que USB 3.0 atrapalha 2,4 GHz — a fonte da afirmação](Protocolo-usb3-e-o-radio): De onde vem a afirmação de que o USB 3.0 atrapalha o rádio de 2,4 GHz dos controles, e o que ela autoriza o produto a dizer.
