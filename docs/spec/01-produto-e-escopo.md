# Produto e escopo

## Nome

**Estante.** Nome de trabalho. Pode mudar sem alterar o escopo.

## Problema

Um chat genérico não deixa visível ingestão, busca, grafo de agente, avaliação nem deploy. O repositório precisa de um produto pequeno, com uma demo curta e um caminho claro de estudo: RAG, LangChain, LangGraph, arquitetura, nuvem, Kubernetes e CI/CD.

## O que o produto faz

A pessoa envia markdown ou PDF. O sistema corta o texto, gera embeddings e grava os trechos. Na pergunta, um grafo classifica a intenção, busca trechos, descarta o que não sustenta a resposta, responde citando a fonte e, quando a confiança é baixa, reescreve a pergunta e tenta de novo.

A demo cabe em poucos passos: enviar um documento, fazer uma pergunta, ver a resposta e o trecho citado.

## Fora do primeiro entregável

- Vários usuários com permissão, login social e billing.
- Várias nuvens ao mesmo tempo.
- Interface grande. A primeira tela é mínima. O centro do código é o grafo e a ingestão.
- Agente genérico com ferramentas arbitrárias.
- Busca na web e aprovação humana. Ficam como variação possível, descrita abaixo.

## Capacidades do MVP

1. Enviar markdown e PDF.
2. Indexar o documento em pedaços com embedding.
3. Perguntar em linguagem natural e receber resposta com citação.
4. Resumir um documento.
5. Gerar um quiz a partir de um documento.
6. Reescrever a pergunta e buscar de novo, no máximo duas vezes, quando os trechos não sustentam a resposta.
7. Subir API, banco e interface com um comando local.
8. Ter pipeline de teste, build e publicação da imagem.
9. Ter um conjunto de perguntas com resposta esperada para avaliar a qualidade.

Nuvem e Kubernetes entram depois do fluxo local e do CI, nas fases 7 e 8. O detalhe está em [fases](02-fases.md).

## Usuário

Uma pessoa estudando e usando o próprio material. Não há multiusuário no MVP. Os documentos pertencem a essa instalação.

## Critério de pronto do MVP local

O MVP local está pronto quando estes passos funcionam numa máquina limpa, seguindo o README do repositório:

1. `docker compose up` sobe API, banco e interface.
2. Um PDF ou markdown é aceito e indexado.
3. Uma pergunta devolve resposta e a citação do trecho usado.
4. Uma pergunta sem apoio nos documentos não inventa fonte.
5. Resumo e quiz funcionam sobre um documento já indexado.
6. O workflow de CI roda testes e constrói a imagem.

## Variações que não são o produto

Duas ideias foram consideradas e ficam fora do escopo, a menos que a spec mude:

- **Runbooks.** O agente consulta procedimentos de incidente e sugere o próximo passo. A demo depende de dados de exemplo.
- **Pesquisa com aprovação.** O grafo busca na web, monta um rascunho e espera aprovação. O centro deixa de ser o RAG.

## Stack prevista

| Peça | Escolha | Papel |
|---|---|---|
| Backend | Python | API, ingestão, grafo, recuperação, avaliação e testes |
| API | FastAPI | Contrato HTTP, healthcheck, camadas |
| Agente | LangGraph | Estado, ferramentas, loop com limite |
| RAG | LangChain | Carga, corte, embedding, busca |
| Dados | Postgres com pgvector | Trechos e vetores num banco que existe na AWS e no Azure |
| Local | Docker Compose | Sobe o sistema com um comando |
| Entrega | GitHub Actions | Teste, build e push da imagem |
| Nuvem | Terraform de uma nuvem | Primeira nuvem escolhida na fase 7 |
| Orquestração | Manifests Kubernetes | A mesma imagem, outro runtime |
| Modelo | Interface trocável | OpenAI e Azure OpenAI sem duplicar o produto |

A nuvem da fase 7 ainda não foi escolhida. As opções estão em [decisões](../arquitetura/decisoes.md).
