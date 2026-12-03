# Regras de uso do GitHub

O trabalho segue um Scrum enxuto: um backlog de cards, uma sprint por vez, e três branches de longa duração. O número do card entra em todo commit de trabalho.

## Branches

Existem três branches.

| Branch | Papel |
|---|---|
| `dev` | Onde o card é desenvolvido. O commit do dia nasce aqui. |
| `homolog` | O que já saiu de `dev` e entra no CI/CD. |
| `main` | O principal. Só recebe o que já passou por `homolog`. |

A promoção sobe um degrau: `dev` → `homolog` → `main`. Não se commita direto em `homolog` nem em `main`.

Não há branch por card nesta fase. O card é feito em `dev`.

## Commits

Formato:

```text
#<N> <tipo>: <o que foi feito>
```

`<N>` é o número do card no backlog, sem zero à esquerda. `<tipo>` é uma destas abreviações:

| Tipo | Significado |
|---|---|
| `feat` | Feature. Capacidade nova. |
| `fix` | Correção. |
| `impl` | Implementação de algo já previsto, que não é feature nova nem correção. |

A frase começa com verbo no presente e diz o que o commit faz. Exemplos:

```text
#1 feat: aceita envio de markdown e pdf
#4 fix: cita o trecho quando a resposta vem da base
#2 impl: grava o embedding no pgvector
```

Um commit, um card. Se o trabalho mistura dois cards, são dois commits.

O único commit sem número é o que cria o repositório, antes de existir card: `impl: inicia o repositorio`.

## Backlog

O backlog é a lista de cards. Um card é um arquivo:

```text
.scratch/backlog/cards/<NN>-<slug>.md
```

`<NN>` tem dois dígitos e é o número do card. O próximo card usa o número seguinte. Esse número, sem o zero, é o `<N>` do commit.

O quadro está em `.scratch/backlog/board.md`. Cada card está em uma coluna:

| Coluna | Status no card |
|---|---|
| Backlog | `backlog` |
| Sprint | `sprint` |
| Fazendo | `fazendo` |
| Feito | `feito` |

A sprint é a coluna Sprint. Só os cards dessa coluna estão no ciclo atual. O card em implementação fica em Fazendo. Ao terminar, vai para Feito.

Cabeçalho de cada card:

```text
# NN Título

Status: backlog
```

O número dentro de `.scratch/<feature>/issues/` não entra no commit. Esse número é local da feature. O commit usa só o card do backlog.

## Pull requests

## Branch principal

`main` é a branch padrão do GitHub e a linha principal do produto. Ela só avança com o conteúdo que já está em `homolog`.

## O que não entra no repositório

## Issues

O card do Scrum é o item de trabalho numerado. Specs e tickets gerados pelas skills continuam em `.scratch/<feature>/`, como em `docs/agents/issue-tracker.md`.

## CI

O CI/CD roda em `homolog`. `dev` integra o trabalho. `main` publica o que `homolog` já validou.
