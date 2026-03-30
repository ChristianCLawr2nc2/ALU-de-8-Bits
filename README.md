# 🖥️ ALU de 8 Bits — Documentação do Circuito

> Unidade Lógica e Aritmética (ALU) de 8 bits construída com componentes digitais básicos, capaz de realizar operações aritméticas, lógicas e de deslocamento.

---

## 📋 Índice

- [Visão Geral](#visão-geral)
- [Interface da ALU](#interface-da-alu)
- [Operações Suportadas](#operações-suportadas)
- [Componentes Internos](#componentes-internos)
  - [Somador/Subtrator de 8 Bits](#somadorsubtrator-de-8-bits)
  - [Shifter (Deslocador) de 8 Bits](#shifter-deslocador-de-8-bits)
  - [Multiplicador de 8 Bits](#multiplicador-de-8-bits)
  - [NAND de 8 Bits](#nand-de-8-bits)
  - [XOR de 8 Bits](#xor-de-8-bits)
  - [Registrador de 8 Bits](#registrador-de-8-bits)
- [Arquitetura e Interligações](#arquitetura-e-interligações)
- [Fluxo de Dados](#fluxo-de-dados)
- [Seleção de Operação](#seleção-de-operação)

---

## Visão Geral

Esta ALU (Arithmetic Logic Unit) opera sobre palavras de **8 bits** e integra múltiplas unidades funcionais em um único circuito controlado por sinais de operação. O resultado de cada unidade funcional é armazenado em **registradores de 8 bits** antes de ser selecionado pelo multiplexador de saída.

A ALU recebe dois operandos de 8 bits (**AC** — Acumulador e **N** — segundo operando), executa a operação selecionada e disponibiliza o resultado em um barramento de saída de 8 bits, além de um bit de carry/overflow (**COUT**).

---

## Interface da ALU

### Entradas

| Sinal | Largura | Descrição |
|-------|---------|-----------|
| `AC` | 8 bits | Operando A (Acumulador) |
| `N` | 8 bits | Operando B (segundo operando) |
| `CIN` | 1 bit | Carry de entrada (para soma/subtração) |
| `ADDER` | 1 bit | Seleciona operação de soma |
| `SUBTRACTOR` | 1 bit | Seleciona operação de subtração |
| `SHIFT UP` | 1 bit | Seleciona deslocamento à esquerda |
| `SHIFT DOWN` | 1 bit | Seleciona deslocamento à direita |
| `MULTIPLIER` | 1 bit | Seleciona operação de multiplicação |
| `DIVISION` | 1 bit | Seleciona operação de divisão |
| `NAND` | 1 bit | Seleciona operação NAND |
| `XOR` | 1 bit | Seleciona operação XOR |
| `STORE` | 1 bit | Habilita o armazenamento nos registradores |
| `CLOCK` | 1 bit | Sinal de clock para sincronização |

### Saídas

| Sinal | Largura | Descrição |
|-------|---------|-----------|
| `OUT` | 8 bits | Resultado da operação selecionada |
| `COUT` | 1 bit | Carry de saída / bit de overflow |

---

## Operações Suportadas

| Operação | Sinal de Controle | Descrição |
|----------|-------------------|-----------|
| **Soma** | `ADDER = 1` | `AC + N + CIN` |
| **Subtração** | `SUBTRACTOR = 1` | `AC - N` (via complemento de 2) |
| **Shift Left (Up)** | `SHIFT UP = 1` | Deslocamento de `AC` 1 bit à esquerda |
| **Shift Right (Down)** | `SHIFT DOWN = 1` | Deslocamento de `AC` 1 bit à direita |
| **Multiplicação** | `MULTIPLIER = 1` | `AC × N` (resultado de 8 bits) |
| **NAND** | `NAND = 1` | `~(AC AND N)` bit a bit |
| **XOR** | `XOR = 1` | `AC XOR N` bit a bit |

---

## Componentes Internos

### Somador/Subtrator de 8 Bits

O módulo de soma e subtração é implementado com um **somador de 8 bits** (8BIT ADDR) precedido por uma camada de portas **XOR** e uma porta **OR**.

**Como funciona:**

- Os 8 bits do operando `B` (N) são passados por portas XOR, onde o segundo input de cada XOR é o sinal `SUBTRACTOR`.
- Quando `SUBTRACTOR = 0`: os bits de `B` passam inalterados → realiza **soma**.
- Quando `SUBTRACTOR = 1`: todos os bits de `B` são invertidos (complemento de 1) e o CIN é forçado para `1` via porta OR, completando o **complemento de 2** → realiza **subtração**.
- O somador de 8 bits recebe `A[7:0]`, `B_modificado[7:0]` e `CIN`, produzindo `SUM[7:0]` e `COUT`.

```
SUBTRACTOR ──┐
             ├── XOR[7:0] ──► B_inv[7:0] ──► 8BIT ADDER ──► SUM[7:0], COUT
B[7:0] ──────┘
A[7:0] ────────────────────────────────────►
CIN ────── OR(CIN, SUBTRACTOR) ────────────►
```

---

### Shifter (Deslocador) de 8 Bits

O shifter realiza deslocamento lógico de 1 posição para a esquerda (**SHIFT LEFT**) ou para a direita (**SHIFT RIGHT**) sobre o operando `AC`.

**Como funciona:**

- Utiliza uma matriz de portas **AND** e **OR** para rotear os bits para as posições deslocadas.
- Dois sinais de controle (`SHIFT LEFT` e `SHIFT RIGHT`) determinam qual caminho os bits percorrem.
- Para **SHIFT LEFT**: o bit D[i] vai para a saída D[i+1], e D0 recebe `0`.
- Para **SHIFT RIGHT**: o bit D[i] vai para a saída D[i-1], e D7 recebe `0`.
- As portas AND mascaram os caminhos indesejados, e as portas OR combinam os possíveis caminhos de cada bit de saída.

```
D[7:0] ─── AND (com SHIFT_LEFT)  ──► posições +1
        └── AND (com SHIFT_RIGHT) ──► posições -1
                                           └── OR ──► OUT[7:0]
```

---

### Multiplicador de 8 Bits

O multiplicador implementa a multiplicação binária clássica usando **somas parciais** (método array multiplier).

**Como funciona:**

- Gera os produtos parciais: cada bit de `B` é aplicado em portas **AND** com todos os bits de `A`, formando 8 linhas de produtos parciais.
- Os produtos parciais são somados usando uma rede de **Half Adders** e **Full Adders** dispostos em uma estrutura triangular (Wallace-like ou array).
- O resultado de 8 bits menos significativos é capturado (para multiplicação 8×8 → 8 bits de saída).
- O circuito usa dois registradores de 8 bits na saída para acomodar o resultado completo de 16 bits (alta e baixa ordem).

```
A[7:0] ──┐
          ├── AND (produtos parciais) ──► Half/Full Adders ──► RESULT[15:0]
B[7:0] ──┘
```

---

### NAND de 8 Bits

Opera bit a bit entre `AC` e `N`, realizando a função NOT AND.

**Como funciona:**

- 8 portas **NAND** independentes, uma para cada par de bits correspondentes (A[i], B[i]).
- `OUT[i] = ~(A[i] AND B[i])` para i de 0 a 7.
- O resultado é armazenado no registrador de 8 bits associado à operação NAND.

```
A[i] ──┐
        ├── NAND ──► OUT[i]      (para cada i de 0 a 7)
B[i] ──┘
```

---

### XOR de 8 Bits

Opera bit a bit entre `AC` e `N`, realizando a função OU EXCLUSIVO.

**Como funciona:**

- 8 portas **XOR** independentes, uma para cada par de bits correspondentes.
- `OUT[i] = A[i] XOR B[i]` para i de 0 a 7.
- O resultado é armazenado no registrador de 8 bits associado à operação XOR.

```
A[i] ──┐
        ├── XOR ──► OUT[i]       (para cada i de 0 a 7)
B[i] ──┘
```

---

### Registrador de 8 Bits

Cada unidade funcional possui seu próprio **registrador de 8 bits**, construído a partir de dois **registradores de 4 bits** (4BIT REG) em cascata.

**Como funciona:**

- Cada 4BIT REG armazena 4 bits sincronizados com o clock.
- Os dois 4BIT REGs compartilham os sinais `STORE` e `CLOCK`.
- Quando `STORE = 1` e ocorre uma borda de clock, os dados de entrada (D[7:0]) são capturados e disponibilizados nas saídas (Q[7:0]).
- Isso garante que o resultado de cada operação seja estável antes de ser selecionado pelo multiplexador.

```
D[7:0] ─── [4BIT REG (D3-D0)] ──► Q[7:4]
        └── [4BIT REG (D3-D0)] ──► Q[3:0]
STORE ──────────────────────────► ambos os registradores
CLOCK ──────────────────────────► ambos os registradores
```

---

## Arquitetura e Interligações

A ALU segue uma arquitetura **paralela**: todas as unidades funcionais recebem os operandos `AC` e `N` simultaneamente. O fluxo é:

```
                    ┌─────────────────┐
AC[7:0] ───────────►│                 │
N[7:0]  ───────────►│  Somador/Sub    ├──► 8BIT REG ──┐
CIN     ───────────►│                 │               │
                    └─────────────────┘               │
                    ┌─────────────────┐               │
AC[7:0] ───────────►│    Shifter      ├──► 8BIT REG ──┤
                    └─────────────────┘               │
                    ┌─────────────────┐               ├──► MUX 8BIT ──► OUT[7:0]
AC[7:0] ───────────►│  Multiplicador  ├──► 8BIT REG ──┤
N[7:0]  ───────────►│                 │               │
                    └─────────────────┘               │
                    ┌─────────────────┐               │
AC[7:0] ───────────►│      NAND       ├──► 8BIT REG ──┤
N[7:0]  ───────────►│                 │               │
                    └─────────────────┘               │
                    ┌─────────────────┐               │
AC[7:0] ───────────►│      XOR        ├──► 8BIT REG ──┘
N[7:0]  ───────────►│                 │
                    └─────────────────┘

Sinais de controle (ADDER, SUBTRACTOR, SHIFT UP/DOWN, MULTIPLIER, NAND, XOR)
──────────────────────────────────────────────────────────► MUX SELECT
```

### Barramentos

| Barramento | Largura | Função |
|------------|---------|--------|
| `BUS-A` | 8 bits | Operando AC para todas as unidades |
| `BUS-B` | 8 bits | Operando N para unidades aritméticas/lógicas |
| `BUS-S` | 8 bits | Barramento de saída (resultado selecionado) |
| `BUS-1` | 1 bit | Carry de saída (COUT) |

---

## Fluxo de Dados

1. **Entrada dos operandos**: Os valores de `AC` (8 bits) e `N` (8 bits) são fornecidos nos barramentos de entrada.
2. **Computação paralela**: Todas as unidades funcionais calculam seus resultados simultaneamente.
3. **Armazenamento nos registradores**: Com `STORE = 1` e na borda do clock, cada unidade armazena seu resultado no registrador correspondente.
4. **Seleção via MUX**: O multiplexador de 8 bits (MUX 8BIT) seleciona qual registrador encaminha seu valor para a saída `OUT`, baseado nos sinais de operação ativos.
5. **Saída**: O resultado de 8 bits aparece em `OUT` e o carry/overflow em `COUT`.

---

## Seleção de Operação

O multiplexador central recebe os sinais de controle e seleciona o registrador de resultado correto:

| Sinal ativo | Saída selecionada |
|-------------|-------------------|
| `ADDER = 1` | Resultado do Somador |
| `SUBTRACTOR = 1` | Resultado do Subtrator |
| `SHIFT UP = 2` | Resultado do Shifter (esquerda) |
| `SHIFT DOWN = 2` | Resultado do Shifter (direita) |
| `MULTIPLIER = 3` | Resultado do Multiplicador |
| `NAND = 5` | Resultado da operação NAND |
| `XOR = 6` | Resultado da operação XOR |

> ⚠️ **Atenção**: Apenas um sinal de operação deve estar ativo por vez. Múltiplos sinais ativos simultaneamente resultam em comportamento indefinido no multiplexador.

---

## Vídeo demonstrativo

Confira o vídeo de demonstração da ALU de 8 bits:

[![ALU de 8 Bits - Demonstração](https://img.youtube.com/vi/bFLrOmDhCk4/0.jpg)](https://www.youtube.com/watch?v=bFLrOmDhCk4)

➡️ https://www.youtube.com/watch?v=bFLrOmDhCk4

