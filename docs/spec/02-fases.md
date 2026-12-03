# Fases

Cada fase fecha com algo que roda. A fase seguinte começa quando a anterior está no repositório e documentada.

O objetivo das fases também é manter o GitHub com entregas reais: uma fase, um conjunto de commits, uma capacidade nova.

| Fase | Entrega | Estudo principal |
|---|---|---|
| 0 | Repositório, README, CI de lint e teste | Estrutura e GitHub Actions |
| 1 | Ingestão de markdown e PDF até o pgvector | RAG: corte, embedding, persistência |
| 2 | Endpoint de pergunta com citação | Recuperação e contrato da API |
| 3 | Grafo com reescrita, avaliação de trechos, resumo e quiz | LangGraph |
| 4 | Conjunto de perguntas com resposta esperada | Qualidade do RAG |
| 5 | `docker compose up` sobe API, banco e interface | Ambiente local reproduzível |
| 6 | Actions faz teste, build e push da imagem | CI/CD |
| 7 | Terraform da nuvem escolhida | AWS ou Azure |
| 8 | Kubernetes com healthcheck | A mesma imagem em outro runtime |
| 9 | Tracing | LangSmith ou OpenTelemetry |

## Fase 0 — Esqueleto

Repositório com a documentação desta pasta, README de como ler o projeto e um workflow que roda lint e testes mesmo que a suíte ainda seja mínima.

## Fase 1 — Ingestão

Aceita markdown e PDF, corta o texto, gera embeddings e grava no Postgres com pgvector. Dá para consultar o que foi indexado.

## Fase 2 — Pergunta com citação

Endpoint que recebe uma pergunta, busca trechos e devolve a resposta junto com a fonte. Pergunta sem apoio nos documentos não recebe uma citação inventada.

## Fase 3 — Grafo

O fluxo deixa de ser uma única chamada. O grafo classifica, busca, avalia os trechos e responde. Se os trechos forem fracos, reescreve a pergunta e busca de novo, no máximo duas vezes. Resumo e quiz entram como ferramentas sobre um documento já indexado.

## Fase 4 — Avaliação

Um conjunto versionado de perguntas com a resposta esperada, ou com o documento e o trecho que devem aparecer. Rodar a avaliação mostra se uma mudança no corte, no embedding ou no grafo piorou o resultado.

## Fase 5 — Compose

Um comando sobe API, Postgres e a interface mínima. O README descreve o fluxo da demo: enviar documento, perguntar, ver a citação.

## Fase 6 — Imagem e pipeline

O workflow testa, constrói a imagem e publica. Segredos não ficam no repositório. A imagem é a mesma que a nuvem e o Kubernetes vão usar.

## Fase 7 — Uma nuvem

Terraform da nuvem escolhida. O desenho previsto é objeto de armazenamento, Postgres gerenciado e um runtime de container. A escolha entre AWS e Azure continua em aberto nas [decisões](../arquitetura/decisoes.md).

## Fase 8 — Kubernetes

Manifests que sobem a mesma imagem, com healthcheck. Essa fase mostra orquestração. Ela não substitui o Compose nem o pipeline.

## Fase 9 — Tracing

Cada pergunta deixa rastro do caminho no grafo: classificação, buscas, avaliação dos trechos e resposta. A ferramenta pode ser LangSmith ou OpenTelemetry. A escolha entra nas decisões quando a fase começar.

## Ordem

A ordem é obrigatória até a fase 6. Nuvem, Kubernetes e tracing dependem da imagem e do fluxo local. Avaliação pode avançar em paralelo com o grafo, desde que a fase 2 já responda com citação.
