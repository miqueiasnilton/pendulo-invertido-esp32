# Pêndulo invertido rotacional (Furuta) com ESP32

Controle de um pêndulo invertido rotacional (pêndulo de Furuta) com ESP32, motor de passo e encoder incremental. O controlador foi projetado pelo **lugar das raízes** com duas malhas: um PD que equilibra a haste e um PID que posiciona o braço.

Projeto da disciplina **Sistemas de Controle II**, Engenharia de Computação, UFERSA.

## Especificações de projeto

Para um degrau na referência do braço:

| Requisito | Valor |
|---|---|
| Ultrapassagem máxima (Mp) | 15 % |
| Tempo de acomodação (ts, critério de 2 %) | 3 s |

Pelo modelo linear, o projeto resulta em **Mp = 15,0 %** e **ts = 2,94 s**.

## Hardware

| Componente | Modelo | Observações |
|---|---|---|
| Microcontrolador | ESP32 DevKit (30 pinos) na placa de bornes MRD068A | |
| Driver do motor | HW-134A (módulo A4988) | |
| Motor de passo | Minebea 17PM-K044UG01LN | 1,8°/passo, 1,2 A/fase, unipolar (6 fios) |
| Encoder | E38S6G5-600B-G24 | 600 PPR (2400 contagens/volta, 0,15°), 5–24 V, saída NPN coletor aberto |
| Haste | Antena telescópica | m = 8,5 g, L = 29 cm |

### Ligações

| Sinal | GPIO do ESP32 | Observação |
|---|---|---|
| Encoder A (fio verde) | 32 | Pull-up para **3V3** |
| Encoder B (fio branco) | 33 | Pull-up para **3V3** |
| STEP do driver | 25 | Usar GPIO < 32 |
| DIR do driver | 26 | Usar GPIO < 32 |
| ENABLE do driver | 27 | Ativo em nível baixo (`-1` se EN estiver fixo no GND) |

Encoder: vermelho = +V, preto = GND, malha = GND.

> **Atenção:** a saída do encoder é NPN coletor aberto. O código ativa os pull-ups internos do ESP32 (~45 kΩ), mas o recomendado é usar resistores externos de 2,2–4,7 kΩ ligados ao **3V3**. Nunca ligue o pull-up em 5 V, porque os GPIOs do ESP32 não toleram essa tensão.

Os pinos ficam no início do código (seção `1) PINOS`) e podem ser ajustados conforme a sua montagem.

## Modelo

A entrada de controle é a aceleração angular do braço, `u`, imposta diretamente pelo motor de passo:

```
θ̈ = a·θ − b·u        α̈ = u
```

- `θ`: ângulo da haste em relação à vertical para cima
- `α`: ângulo do braço
- `a = (2π/T)²`, onde `T` é o período de oscilação da haste pendurada (ou `3g/(2L)` para uma haste uniforme)
- `b = a·r/g`, onde `r` é a distância do eixo do motor ao plano da haste

Valores usados na bancada: `T = 0,9398 s` (medido com o comando `w`) e `r = 36,1 mm`.

## Controle

Os ganhos são calculados no próprio ESP32 a partir do modelo (função `computeGains`). Por isso, quando o período da haste é medido de novo, os ganhos são recalculados automaticamente.

**Malha interna (haste), PD:**

```
u1 = Kp_h·θ + Kd_h·θ̇
```

Zero em −7 rad/s e polo rápido em −60 rad/s, imposto pela condição de módulo.

**Malha externa (braço), PID com peso β na referência:**

```
u2 = Kp_b·(α − β·α_ref) + Ki_b·∫(α − α_ref)dt + Kd_b·α̇
```

O par dominante (ζ = 0,54, ωn = 2,64 rad/s) e o polo do integrador (−3) são impostos como pontos do lugar das raízes pelas condições de ângulo e módulo. O integrador mantém o braço centrado mesmo com erro no zero do encoder.

**Polos de malha fechada:** −13,0 ± j3,5; −1,43 ± j2,22; −3.

Outros detalhes da implementação:

- Laço de controle a **1 kHz**.
- Pulsos do motor gerados por uma interrupção de timer a **40 kHz** com acumulador de fase.
- Encoder lido pelo periférico **PCNT** do ESP32 em quadratura completa (x4).
- Velocidade da haste por derivada filtrada (40 Hz) ou, com micropasso ≥ 1/8, por um observador de estados.
- Anti-windup no integrador e saturação da aceleração e da velocidade do braço.
- Engate automático quando a haste chega perto da vertical com pouca velocidade, e retorno do braço ao zero se a haste cair.

## Requisitos de software

- Arduino IDE
- Pacote de placas **esp32 by Espressif Systems**, versão **3.x** (*Ferramentas → Placa → Gerenciador de Placas*). O código não compila com a versão 2.x.

## Como usar

1. Abra `pendulo_invertido_esp32_final/pendulo_invertido_esp32_final.ino` na Arduino IDE.
2. Selecione a placa **ESP32 Dev Module** e a porta correta, e faça o upload.
3. Abra o Monitor Serial em **115200 baud**, com terminador **"Nova linha"**.
4. Ao ligar, deixe a haste **pendurada e parada**: essa posição é a referência de 180°.
5. Antes de equilibrar, com a haste pendurada:
   1. Envie `w` e dê um empurrão de 10–15° na haste. O programa mede o período, recalcula os ganhos e encontra o zero verdadeiro (centro da oscilação).
   2. Com a haste parada, envie `v`. O braço dá um pequeno tranco para conferir os sentidos do encoder e do motor e estimar o raio do braço.
6. Leve a haste **devagar** até a vertical, quase parada, e solte com cuidado. O controle engata sozinho.
7. Durante o equilíbrio, use `r<graus>` para mudar a posição do braço ou `q<graus>` para fazer um ensaio de degrau.

## Comandos do Monitor Serial

| Comando | Função |
|---|---|
| `h` | Mostra a ajuda |
| `m` / `m<n>` | Painel legível com encoder e motor (`m5` = 5 atualizações/s) |
| `p` | Saída para o Plotter Serial |
| `s` | Silencia a saída periódica |
| `g` | Arma o equilíbrio |
| `x` | Parada: desabilita o motor |
| `e` | Reabilita o motor |
| `z` | Define o zero do braço na posição atual |
| `c` | Zera o encoder (haste pendurada e parada) |
| `t` | Teste do motor: braço vai a +90° e volta |
| `j<n>` | Gira o braço `n` graus (ex.: `j30`, `j-30`) |
| `n` | Teste de micropasso: 100 passos devagar e tabela do ângulo esperado |
| `v` | Calibra os sentidos (encoder × motor) e o raio do braço |
| `w` | Mede o período da haste pendurada, recalcula os ganhos e acha o zero verdadeiro |
| `r<n>` | Referência do braço em graus (ex.: `r45`, `r0`) |
| `q<n>` | Ensaio de degrau de `n` graus: grava 8 s e imprime Mp, ts e os dados em CSV |
| `q<n>,<k>` | `k` degraus alternados (ida e volta) com a resposta média (ex.: `q60,6`) |
| `k` | Mostra o modelo, os polos e os ganhos |

## Parâmetros que podem precisar de ajuste

Todos ficam no início do código:

| Constante | Significado |
|---|---|
| `PIN_*` | Pinos do encoder e do driver |
| `ROD_LEN`, `ARM_RADIUS`, `PEND_PERIOD_S` | Comprimento da haste, raio do braço e período medido |
| `MICROSTEPS` | Micropasso configurado no A4988 (o código usa 1/2). Deve corresponder aos pinos MS1, MS2 e MS3 do driver; o comando `n` ajuda a conferir |
| `DIR_INVERT`, `ENC_INVERT` | Sentidos do motor e do encoder (o comando `v` indica se precisam ser trocados) |
| `DOM_ZETA`, `DOM_WN`, `POLE_INT`, `PD_ZERO`, `INNER_FAST_POLE` | Polos e zero do projeto pelo lugar das raízes |
| `U_MAX`, `V_MAX` | Limites de aceleração e velocidade do braço |

## Estrutura do repositório

```
pendulo-invertido-esp32/
├── pendulo_invertido_esp32_final/
│   └── pendulo_invertido_esp32_final.ino
├── LICENSE
└── README.md
```

O sketch fica numa pasta com o mesmo nome do arquivo `.ino`, como a Arduino IDE exige.

## Licença

Distribuído sob a licença MIT. Veja o arquivo [LICENSE](LICENSE).
