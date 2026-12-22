<!-- gerado por scripts/wiki/gerar.py a partir de docs/data/mapa-controles.csv; não edite aqui -->
# O mapa dos controles

Cada recurso de cada controle, no cabo e no rádio, lado a lado.

## Como ler

Cabo é o USB; Rádio é o Bluetooth. Em cada um:

- **sim**: o Hefesto faz o recurso funcionar nesse caminho, e isso foi medido.
- **parcial**: funciona em parte nesse caminho, ou só em parte dos casos.
- **não**: o Hefesto ainda não o aciona nesse caminho, ou ninguém o mediu de novo; não quer dizer que seja impossível.
- **desconhecido**: ninguém mediu ainda.
- **pelo modo DualSense**, ao lado do recurso: ele chega ao jogo só quando o jogo enxerga um DualSense, o modo escolhido na aba Jogar.

O nome em `código` é a chave do recurso, a mesma que o código e os testes usam. A Prova é o teste que garante a linha; «a provar», a linha que ainda espera a prova no aparelho.

## As famílias

| Família | Recursos |
| --- | ---: |
| [Gatilhos](Mapa-gatilhos) | 7 |
| [Luz](Mapa-luz) | 19 |
| [Som](Mapa-som) | 13 |
| [Vibração](Mapa-vibracao) | 7 |
| [Movimento](Mapa-movimento) | 8 |
| [Toque](Mapa-toque) | 5 |
| [Entrada](Mapa-entrada) | 10 |
| [Energia](Mapa-energia) | 5 |
| [Identidade](Mapa-identidade) | 8 |
| [Plataforma](Mapa-plataforma) | 62 |
| [Vários controles](Mapa-varios-controles) | 9 |

---
Esta página nasce de [`docs/data/mapa-controles.csv`](https://github.com/Hefesto-Team/hefesto-dualsense4unix/blob/main/docs/data/mapa-controles.csv).
