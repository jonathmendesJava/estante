# Visão de arquitetura

O Estante é uma API em Python com um grafo de agente e um banco vetorial. A interface é fina. O documento entra por um pipeline de ingestão. A pergunta entra pelo grafo.

## Contexto

```mermaid
flowchart LR
  Pessoa[Pessoa] --> UI[Interface mínima]
  UI --> API[API FastAPI]
  API --> Grafo[LangGraph]
  API --> Ingestao[Ingestão]
  Ingestao --> PG[(Postgres + pgvector)]
  Grafo --> PG
  Grafo --> Modelo[Provedor do modelo]
```

A interface fala só com a API. A ingestão e o grafo falam com o Postgres. O grafo é o único componente que chama o modelo.

## Ingestão

1. Recebe markdown ou PDF.
2. Extrai o texto.
3. Corta em trechos com tamanho e sobreposição definidos.
4. Gera o embedding de cada trecho.
5. Grava texto, metadados e vetor.

Metadados mínimos de cada trecho: documento de origem, posição e texto. A citação na resposta usa esses metadados.

## Grafo da pergunta

```mermaid
flowchart TD
  Inicio[Pergunta] --> Classificar[Classificar intenção]
  Classificar --> Buscar[Buscar trechos]
  Buscar --> Avaliar[Avaliar se os trechos sustentam a resposta]
  Avaliar -->|sustentam| Responder[Responder com citação]
  Avaliar -->|não sustentam e ainda há tentativa| Reescrever[Reescrever a pergunta]
  Avaliar -->|não sustentam e o limite acabou| SemFonte[Responder sem inventar fonte]
  Reescrever --> Buscar
```

O limite é duas reescritas. Resumo e quiz são caminhos do mesmo grafo, sobre um documento já indexado, e não passam pela reescrita da pergunta.

## Módulos

| Módulo | Responsabilidade |
|---|---|
| API | HTTP, validação de entrada, healthcheck, chamar ingestão ou grafo |
| Ingestão | Extrair, cortar, embedar, gravar |
| Grafo | Estado da conversa da pergunta, ferramentas, limite de tentativas |
| Recuperação | Busca vetorial e devolução dos trechos com metadados |
| Avaliação | Rodar o conjunto de perguntas e comparar com o esperado |
| Interface | Enviar arquivo, perguntar, mostrar citação |

A API não contém a lógica de corte nem o fluxo do grafo. O grafo não abre conexão HTTP. A recuperação não chama o modelo de resposta.

## Ambientes

| Ambiente | Quando | O que sobe |
|---|---|---|
| Local | Fases 1 a 5 | Docker Compose: API, Postgres, interface |
| CI | Fase 0 em diante, imagem na fase 6 | Testes e build da imagem |
| Nuvem | Fase 7 | Armazenamento de arquivos, Postgres gerenciado, runtime do container |
| Kubernetes | Fase 8 | A imagem publicada, com healthcheck |

Arquivo bruto, vetor e segredo trocam de lugar conforme o ambiente. A aplicação fala com eles por portas estáveis: armazenamento de arquivo, banco, embeddings e modelo. A primeira implementação concreta de arquivo pode ser disco local. Objeto na nuvem entra na fase 7.

## Dados

Postgres guarda documentos, trechos e vetores. pgvector fica nesse mesmo banco para a aplicação ter um único serviço de dados no laptop, na AWS e no Azure.

Não há fila no MVP. A ingestão roda na requisição enquanto os documentos forem pequenos. Se o tempo de indexação passar a incomodar, a fila vira uma decisão nova, registrada em [decisões](decisoes.md).

## Observabilidade

Até a fase 9, o mínimo é log da requisição e healthcheck. Na fase 9, cada pergunta registra o caminho no grafo: classificação, buscas, avaliação dos trechos e resposta.
