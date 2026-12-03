# Documentação do Estante

Esta pasta é a fonte do projeto. Código, issues e pull requests seguem o que está escrito aqui.

O Estante é um agente que responde perguntas sobre documentos enviados pelo usuário e cita o trecho que sustentou a resposta. O recorte, a stack e as fases estão na spec. A forma do sistema está na arquitetura. As regras de desenvolvimento ficam em `regras/` e são escritas ao longo do projeto.

## Mapa

| Pasta | Conteúdo | Estado |
|---|---|---|
| [spec/](spec/01-produto-e-escopo.md) | Produto, escopo do MVP e fases | Escrita a partir da conversa inicial |
| [arquitetura/](arquitetura/visao-geral.md) | Visão do sistema, fluxos e decisões | Escrita a partir da conversa inicial |
| [regras/](regras/README.md) | Backend, GitHub, arquitetura, regras gerais e skills do agente | Skills definidas. As outras seções seguem em aberto |

## Ordem de leitura

1. [Produto e escopo](spec/01-produto-e-escopo.md)
2. [Fases](spec/02-fases.md)
3. [Visão de arquitetura](arquitetura/visao-geral.md)
4. [Decisões](arquitetura/decisoes.md)
5. [Regras](regras/README.md)

## Como esta pasta evolui

- Mudou o que o produto faz: atualize `spec/`.
- Mudou como o sistema é montado: atualize `arquitetura/` e registre a decisão em `arquitetura/decisoes.md`.
- Mudou como o código, o GitHub ou o time trabalham: atualize o arquivo correspondente em `regras/`.
