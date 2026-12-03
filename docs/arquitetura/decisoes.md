# Decisões

Decisões já tomadas ficam aqui. Uma decisão em aberto permanece nesta lista até ser fechada. Quando uma decisão mudar, o registro antigo permanece, com a data e o motivo da troca.

Formato de cada item: contexto, decisão, consequência.

## D1 — Um produto vertical

**Contexto.** O repositório precisa servir de estudo e de portfólio. Um framework de agentes sem usuário concreto espalha o código.

**Decisão.** O produto é o Estante: perguntas sobre documentos da própria pessoa, com citação.

**Consequência.** Runbooks e pesquisa na web ficam fora da spec até uma revisão explícita.

## D2 — Postgres com pgvector

**Contexto.** O banco vetorial precisa rodar no laptop e ter serviço gerenciado na AWS e no Azure.

**Decisão.** Trechos e vetores ficam no Postgres com pgvector.

**Consequência.** A aplicação tem um banco. A busca do MVP é vetorial nesse banco. Outro motor de busca só entra com um registro novo.

## D3 — LangGraph para o fluxo da pergunta

**Contexto.** Uma única chamada ao modelo não mostra estado, ferramenta nem limite de tentativa.

**Decisão.** Classificar, buscar, avaliar, responder e reescrever são nós de um grafo LangGraph. O máximo é duas reescritas.

**Consequência.** LangChain fica na carga, no corte, no embedding e na busca. O controle do fluxo fica no grafo.

## D4 — Interface de modelo trocável

**Contexto.** O estudo inclui OpenAI e Azure OpenAI. Duplicar o grafo para cada provedor espalha o código.

**Decisão.** O grafo depende de uma interface de modelo. O provedor concreto é configuração.

**Consequência.** Trocar de provedor não muda os nós do grafo.

## D5 — Uma nuvem primeiro

**Contexto.** AWS e Azure no mesmo ciclo atrasam a fase em que o sistema responde perguntas.

**Decisão.** A fase 7 usa uma nuvem. Armazenamento, banco, embeddings e segredos ficam atrás de interfaces para a segunda nuvem ser um adaptador.

**Consequência.** Não há Terraform das duas nuvens ao mesmo tempo.

**Estado.** Em aberto: qual nuvem entra na fase 7.

| Opção | Desenho previsto |
|---|---|
| AWS | S3, RDS com pgvector, ECS Fargate |
| Azure | Blob, Azure Database for PostgreSQL, Container Apps |

## D6 — Compose antes de Kubernetes

**Contexto.** Kubernetes sem uma imagem e um fluxo local estáveis vira o centro do esforço cedo demais.

**Decisão.** Docker Compose é o ambiente de desenvolvimento. Kubernetes chega na fase 8, com a imagem que o CI já publica.

**Consequência.** O manifesto reaplica a mesma imagem. Não há outro build para o cluster.

## D7 — Citação obrigatória

**Contexto.** A demo e o estudo de RAG dependem de mostrar de onde a resposta saiu.

**Decisão.** Toda resposta factual cita documento e trecho. Sem trecho que sustente a resposta, o sistema diz que a base não cobre a pergunta.

**Consequência.** O conjunto da fase 4 inclui casos sem resposta na base.

## D8 — Ingestão síncrona no MVP

**Contexto.** Fila, worker e retentativa aumentam a arquitetura antes de existir um documento indexado.

**Decisão.** A indexação ocorre na requisição de envio.

**Consequência.** Documentos grandes podem estourar o tempo da requisição. Esse limite, quando aparecer, motiva uma decisão sobre fila.

## D9 — Backend em Python

**Contexto.** O estudo cobre LangChain e LangGraph, e o ecossistema desses projetos é Python.

**Decisão.** API, ingestão, grafo, recuperação, avaliação e testes são escritos em Python.

**Consequência.** Não há segundo serviço de backend em outra linguagem no MVP.

## D10 — Superpowers e Matt Pocock

**Contexto.** O agente precisa de um fluxo para alinhar o que será construído e de outro para implementar com teste e revisão. As duas coleções fazem as duas coisas se rodarem juntas sem combinação.

**Decisão.** O projeto usa o plugin Cursor Superpowers (`obra/superpowers`) e as skills de Matt Pocock (`mattpocock/skills`), copiadas em `.agents/skills/` e travadas em `skills-lock.json`. Matt Pocock alinha spec, linguagem e tickets. Superpowers implementa, testa e revisa o que a spec já aceitou. O detalhe está em `docs/regras/skills.md`.

**Consequência.** Uma skill chamada pelo nome conduz sozinha. O setup gravou rastreador local em `.scratch/`, rótulos padrão e layout de um contexto só. A spec permanece em `docs/spec/`. As decisões já tomadas permanecem neste arquivo. Glossário e ADR novos nascem em `GLOSSARY.md` e `docs/adr/` quando um termo ou uma decisão fechar.

## D11 — Scrum, commits e três branches

**Contexto.** O repositório precisa de um backlog numerado para o estudo andar em cards, e de branches estáveis para separar desenvolvimento, validação e o que é principal.

**Decisão.** O backlog vive em `.scratch/backlog/`. O commit de trabalho usa `#<N> <tipo>: <o que foi feito>`, com `feat`, `fix` ou `impl`. As branches são `dev`, `homolog` e `main`. O dia a dia é em `dev`. O CI/CD roda em `homolog`. `main` só recebe o que já passou por `homolog`.

**Consequência.** Não há branch por card. O número dentro de `.scratch/<feature>/issues/` não entra no commit. O detalhe está em `docs/regras/github.md`.
