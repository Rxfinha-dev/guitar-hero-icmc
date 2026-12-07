# Guitar Hero ICMC

Jogo de ritmo no estilo Guitar Hero escrito em **Assembly do Processador ICMC**, com uma
**instrução nova (`SNDN`)** adicionada ao processador para que a música toque sem travar o jogo.

Trabalho da disciplina **SSC0511 – Organização de Computadores Digitais** (ICMC-USP),
Prof. Eduardo do Valle Simões.

```
+--------------------------------------+
|         s GUITAR HERO ICMC s         |
|--------------------------------------|
|          :(=):   :   :   :           |
| MUSICA   :   :   :   :   : PONTOS    |
| ODE A    :   :   :   :   :  01000    |
| ALEGRIA  :   :   :   :   :           |
| BEETHOVEN:   :   :   :   : COMBO     |
|          :   :   :   :   :  040      |
|          :   :(=):   :   :           |
| TECLAS   :   :   :   :   : MULT      |
| D F J K  :   :   :   :   :  X4       |
|          :   :   :   :   :           |
| ACERTE   :   :   :   :   : ACERTOS   |
| AS NOTAS :   :   :   :   :  040      |
| NO ALVO  :   :   :(=):   :           |
|          :   :   :   :   : ERROS     |
|          :   :   :   :   :  000      |
|          :   :   :   :(=):           |
| VELOC. 9 :   :   :   :   :           |
|          :   :   :   :   :           |
|          :   :   :(=):   :           |
|          :   :   :   :   :           |
|          :   :   :   :   :           |
|          :   :   :   :   :           |
|          :[_]:[*]:[_]:[_]:           |   <- alvos (com uma faisca de acerto)
|          : D : F : J : K :           |   <- teclas
|          :   PERFEITO!   :           |
|          :   :   :   :   :           |
+--------------------------------------+
```
*(tela real capturada em texto pelo harness de testes no meio de uma partida: `(=)` é uma nota,
`[_]` um alvo e `:` a divisória das pistas. No simulador eles são sprites coloridos.)*

## Índice

**Quero jogar:** [Instalar e jogar](#instalar-e-jogar) · [Como jogar](#como-jogar) · [Problemas comuns](#problemas-comuns)

**Quero rodar as outras partes:** [Simple Simulator](#simple-simulator-requisitos-2-e-3) · [Testes](#testes) · [Mudar o jogo](#mudar-o-jogo) · [Músicas](#músicas)

**Quero entender o trabalho:** [Vídeo](#vídeo) · [Requisitos da disciplina](#requisitos-da-disciplina) · [Instrução SNDN](#modificação-na-arquitetura-instrução-sndn) · [Estrutura do repositório](#estrutura-do-repositório)

## Vídeo

> **TODO:** link do vídeo explicando o projeto (YouTube/Drive).

## Instalar e jogar

Não é preciso saber programar: siga os passos na ordem, copiando um comando de cada vez, colando no
terminal e apertando **Enter**. O jogo já vem montado no repositório; só falta compilar o simulador,
que é o programa que abre a janela do jogo.

### Passo 1: prepare o computador (só na primeira vez)

<details open>
<summary><b>Windows</b></summary>

1. Baixe e instale o [MSYS2](https://www.msys2.org/), mantendo as opções sugeridas.
2. No menu Iniciar, abra o **MSYS2 UCRT64** (ícone amarelo). O nome precisa ser esse: o "MSYS2 MSYS" e
   o "MSYS2 MINGW64" não servem. **Todos os comandos deste README são digitados nessa janela.**
3. Cole o comando abaixo (botão direito do mouse → *Paste*, ou `Shift` + `Insert`):

   ```bash
   pacman -S --needed git mingw-w64-ucrt-x86_64-gcc mingw-w64-ucrt-x86_64-gtk2 mingw-w64-ucrt-x86_64-SDL2 mingw-w64-ucrt-x86_64-pkgconf mingw-w64-ucrt-x86_64-python
   ```

4. Quando ele perguntar se deve continuar, aperte **Enter** e espere terminar.

</details>

<details>
<summary><b>Linux (Ubuntu/Debian)</b></summary>

Abra o terminal e rode:

```bash
sudo apt update
```

```bash
sudo apt install git build-essential pkg-config libgtk2.0-dev libsdl2-dev python3 python-is-python3
```

</details>

### Passo 2: baixe o projeto (só na primeira vez)

```bash
git clone https://github.com/Rxfinha-dev/guitar-hero-icmc.git
```

### Passo 3: entre na pasta do projeto

```bash
cd guitar-hero-icmc
```

Repita este passo sempre que abrir um terminal novo.

### Passo 4: compile (só na primeira vez)

```bash
bash build.sh
```

Pode levar alguns minutos. Deu certo se a última linha for `OK`.

### Passo 5: abra o jogo

```bash
./Simulador/sim cpuram.mif charmap.mif
```

O comando é o mesmo no Windows e no Linux. Uma janela do simulador vai abrir.

### Passo 6: comece a jogar

1. Clique na janela do simulador e aperte **Home**. Sem isso o jogo fica parado.
2. No menu, escolha a velocidade (`1` a `9`) e a música (`M`).
3. Aperte **Espaço** e toque com `D` `F` `J` `K`.

Para sair, aperte **Esc** ou feche a janela.

**Nas próximas vezes**, basta abrir o terminal e repetir os passos 3, 5 e 6.

## Como jogar

| Tecla | Ação |
|---|---|
| `1` … `9` (no menu) | escolhe a velocidade |
| `M` (no menu) | troca a música |
| `ESPAÇO` | começa a música / joga de novo |
| `D` `F` `J` `K` | acerta a nota da pista verde, vermelha, amarela, azul |

- **No alvo, com folga de 1 linha:** 10 pontos (`PERFEITO!`) e uma faísca
- **A 2 linhas do alvo:** 5 pontos (`QUASE`) e uma faísca
- **A cada 10 acertos seguidos** o multiplicador sobe, até **x4**
- **Deixar a nota passar** zera o combo (`ERROU!`)
- **Apertar sem nota por perto** preenche o alvo da pista e zera o combo

A música toca sozinha, e cada nota soa no instante em que chega ao alvo. No fim aparecem pontos,
acertos, combo máximo, precisão e um conceito (S, A, B, C, D).

## Problemas comuns

| O que aconteceu | O que fazer |
|---|---|
| A janela abriu, mas nada se mexe | Clique na janela e aperte **Home** (em alguns notebooks, `Fn` + `Home`) |
| As teclas não respondem | Clique na janela do simulador, para as teclas irem para ela e não para o terminal |
| `gcc`, `g++` ou `pkg-config`: `command not found` | Refaça o passo 1. No Windows, confira se o terminal é o **MSYS2 UCRT64** |
| `No such file or directory` ao abrir o jogo | Você está fora da pasta do projeto (passo 3) ou ainda não compilou (passo 4) |
| `Permission denied` ao compilar | Use `bash build.sh`, e não `./build.sh`. No Windows, feche também o simulador |
| Erro de DLL no Windows | Abra o jogo pelo terminal **MSYS2 UCRT64**, e não com dois cliques no `sim.exe` |
| `montador nao encontrado` | Rode `bash build.sh` antes |
| O jogo abriu sem som | Confira o volume e a saída de áudio do computador, feche o simulador e abra de novo |

## Simple Simulator (requisitos 2 e 3)

[`SimpleSimulator/simple_simulator.c`](SimpleSimulator/simple_simulator.c) é o processador ICMC
**ciclo a ciclo** em C, a partir do template da disciplina (estados `FETCH → DECODE → EXECUTE`,
muxes `M1`–`M6`, ULA e sinais de controle), com as instruções completadas e a **`SNDN`** adicionada.

Ele não tem tela nem áudio: o `OUTCHAR` escreve o caractere no terminal e a `SNDN` escreve a nota.
Para jogar, use o simulador gráfico ([Instalar e jogar](#instalar-e-jogar)).

**Para ver a `SNDN` funcionando** (depois dos passos 1 a 4), a partir da pasta do projeto:

1. Monte o programa de teste:
   ```bash
   ./Montador/montador testes/simples/TesteSndn.asm testes/simples/cpuram.mif
   ```
2. Entre na pasta do teste, porque o simulador sempre lê o `cpuram.mif` da pasta atual:
   ```bash
   cd testes/simples
   ```
3. Execute:
   ```bash
   ../../SimpleSimulator/simples
   ```
   Aparecem as notas e as letras de `a` a `f`, uma por verificação que passou (`X` indica falha):
   ```
   [SNDN] freq=262 dur=200 onda=1
   a[SNDN] freq=294 dur=150 onda=2
   b[SNDN] freq=262 dur=262 onda=262
   ...
   f
   ```
4. Digite `q` e **Enter** para sair (ou `r` e **Enter** para rodar de novo).
5. Volte para a pasta do projeto:
   ```bash
   cd ../..
   ```

Para rodar `TesteCPU.asm` ou `TesteExtra.asm`, troque o nome do arquivo no item 1.

## Testes

Depois de compilar (passo 4), um comando confere o projeto inteiro:

```bash
python tools/testa_tudo.py
```

Confere as partituras, o conversor de tablatura, o jogo inteiro (um "robô" joga cada música do menu
no simulador sem janela e o teste confere pontos, janelas de acerto, efeitos visuais e reinício) e o
Simple Simulator. Leva cerca de 10 segundos e, no fim,
todas as linhas do resumo devem mostrar `[OK   ]`.

## Mudar o jogo

Só é necessário para quem quer alterar o projeto. Edite o arquivo e rode o comando da linha correspondente:

| O que você mudou | Comando |
|---|---|
| Lógica do jogo (`jogo.asm`), telas (`tools/telas/`), músicas (`tools/musicas/`) ou sprites (`tools/gera_charmap.py`) | `python tools/gera_jogo.py` |
| Código em C/C++ (`Simulador/`, `Montador/`, `SimpleSimulator/`) | `bash build.sh`, com o simulador fechado |

Depois, abra o jogo de novo (passo 5). No `jogo.asm`, não edite à mão os blocos entre `; >>>` e `; <<<`:
eles são gerados a partir das telas e das músicas, e o comando os substitui.

## Músicas

As músicas do menu e a ordem delas ficam em **`tools/musicas/lista.txt`**, um arquivo por linha.

- **Escrever uma partitura:** formato em [docs/formato_partitura.md](docs/formato_partitura.md)
  (inclui um prompt pronto para pedir a transcrição a um modelo de IA).
- **Converter uma tablatura** em texto (padrão Cifra Club):
  ```bash
  python tools/tab_para_jogo.py Tabs/minha_tab.txt -o tools/musicas/nova_musica.txt --nome "NOVA MUSICA"
  ```
  O ritmo é deduzido do espaçamento da tab; use `--max-tempos 1.5` para encurtar pausas longas e
  `--frames-por-unidade 6` para deixar a música mais lenta.
- **Colocar no jogo:** acrescente o nome do arquivo em `tools/musicas/lista.txt` e rode
  `python tools/gera_jogo.py`.
- **Conferir:** `python tools/gera_musica.py --validar` aponta notas fora da faixa ou impossíveis de jogar.

> Músicas comerciais são protegidas por direito autoral. Se o repositório for público, prefira obras
> em domínio público (como a Ode à Alegria) ou composições próprias.

## Requisitos da disciplina

| Item do [trabalho da SSC0511](https://gitlab.com/simoesusp/disciplinas/-/blob/master/SSC0511-Organizacao-de-Computadores-Digitais/README.md) | Onde está |
|---|---|
| 1. Jogo em Assembly | [`jogo.asm`](jogo.asm), montado em [`cpuram.mif`](cpuram.mif), com os sprites em [`charmap.mif`](charmap.mif) |
| 2. Hardware do processador no Simple Simulator | [`SimpleSimulator/simple_simulator.c`](SimpleSimulator/simple_simulator.c) |
| 3. Nova instrução no Simple Simulator | `SNDN`, no `case SNDN` do `simple_simulator.c` |
| 3. Montador reconhecendo a instrução | [`Montador/defs.h`](Montador/defs.h) e [`Montador/montador.c`](Montador/montador.c) |
| 3. README descrevendo a instrução | [seção abaixo](#modificação-na-arquitetura-instrução-sndn) e [docs/nova_instrucao.md](docs/nova_instrucao.md) |
| 4. Opcional: jogo usando a instrução em um simulador com tela | `TocaMelodia` no `jogo.asm`, rodando em [`Simulador/`](Simulador/) |
| Vídeo explicando o projeto | link na seção [Vídeo](#vídeo) |

## Modificação na arquitetura: instrução `SNDN`

A instrução original `SOUND Rx, Ry, Rz` **trava a CPU** até a nota terminar; num jogo de ritmo, as notas
param de cair enquanto a música toca. A nova **`SNDN Rx, Ry, Rz`** recebe os mesmos operandos
(frequência em Hz, duração em ms, forma de onda), mas só inicia a nota e devolve o controle na hora.

| | |
|---|---|
| **Opcode** | `110110` (54), livre, vizinho de `SOUND` (`110100`) e `INCHAR` (`110101`) |
| **Formato** | `110110 \| Rx \| Ry \| Rz \| 0`, uma palavra, igual ao `SOUND` |
| **Semântica** | interrompe a nota que estiver tocando e começa a nova (monofônico) |
| **Resultado** | música inteira: CPU travada **24 960 ms** com `SOUND` e **0 ms** com `SNDN` |

Implementada em três lugares, e o Assembly é o mesmo nos dois simuladores (`sndn r0, r1, r2`):

- **Simple Simulator (`SimpleSimulator/`):** executa a instrução ciclo a ciclo na máquina de estados.
  Como ele não tem áudio, mostra a nota no terminal: `[SNDN] freq=330 dur=390 onda=1`.
- **Simulador gráfico (`Simulador/`):** toca a nota de verdade, com SDL2. É onde se joga.
- **Montador (`Montador/`):** reconhece `SNDN` e gera o opcode.

Detalhes em [docs/nova_instrucao.md](docs/nova_instrucao.md).

**Outras melhorias no simulador:** clock fixo de 5 MHz (o jogo tem a mesma velocidade em qualquer
computador e a janela redesenha sem trancos), áudio funcionando no Windows, volume menor, sem estalos
e com ~12 ms de latência.

## Estrutura do repositório

```
jogo.asm                 o jogo (Assembly do Processador ICMC, comentado)
cpuram.mif, charmap.mif  jogo montado e caracteres com os sprites do jogo
build.sh                 compila os programas em C/C++
Simulador/               simulador gráfico (GTK2 + SDL2) com SNDN, clock fixo e áudio corrigido
Montador/                montador com a instrução SNDN
SimpleSimulator/         processador ciclo a ciclo em C, com a instrução SNDN (requisitos 2 e 3)
docs/                    documentação técnica (PDF), nova instrução e formato de partitura
tools/
  gera_jogo.py           regenera tudo e monta o jogo (usa os três geradores abaixo)
  gera_charmap.py        sprites -> charmap.mif
  gera_telas.py          tools/telas/*.txt -> telas do jogo.asm
  gera_musica.py         tools/musicas/*.txt (lista.txt) -> músicas do jogo.asm
  tab_para_jogo.py       tablatura em texto -> partitura do jogo
  gera_doc.py            docs/documentacao_tecnica.md -> PDF
  testa_tudo.py          roda todos os testes (testa_jogo.py, testa_tab.py, Simple Simulator)
  headless/              simulador sem janela usado pelos testes (mesmo Model.cpp)
  versao_sound.py, mede_sincronia.py   comparação SOUND x SNDN e medição da sincronia
testes/                  programas de teste (som, clock, áudio, Simple Simulator)
```

A documentação técnica completa (dados, tempo, cada subrotina, ferramentas e testes) está em
[docs/documentacao_tecnica.pdf](docs/documentacao_tecnica.pdf). Para regenerá-la depois de mudar o
texto em `docs/documentacao_tecnica.md`: `python tools/gera_doc.py`
(precisa do pacote `reportlab` do Python).
