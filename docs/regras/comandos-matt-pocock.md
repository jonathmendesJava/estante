# Comandos do Matt Pocock

No chat do agente, digite a barra e o nome. Exemplo: `/grill-with-docs`.

A combinação com o Superpowers está em [skills.md](skills.md). O setup deste repositório ainda não rodou: o primeiro comando da lista abaixo é o que falta.

## Para o Estante

| Comando | O que faz |
|---|---|
| `/setup-matt-pocock-skills` | Configura o repositório uma vez: rastreador de issues, rótulos de triagem e onde ficam glossário e ADR |
| `/ask-matt` | Diz qual comando usar na situação atual |
| `/grill-with-docs` | Entrevista o plano até fechar e grava glossário e ADR no caminho |
| `/to-spec` | Transforma a conversa atual em spec, sem nova entrevista |
| `/to-tickets` | Quebra a spec ou a conversa em tickets, com o que bloqueia cada um |
| `/implement` | Implementa uma spec ou um conjunto de tickets |
| `/implement-spec` | Implementa o resultado de `/to-spec` e `/to-tickets` numa branch |
| `/wayfinder` | Mapeia um trabalho grande demais para uma sessão, um ticket de decisão por vez |
| `/triage` | Move issues pela triagem até virar um brief para o agente |
| `/improve-codebase-architecture` | Procura módulos rasos, mostra um relatório e aprofunda o que você escolher |
| `/retro` | Olha a sessão que acabou e sugere melhora no ambiente do agente |
| `/tdd` | Desenvolve em vermelho, verde e refatoração |
| `/diagnosing-bugs` | Diagnostica bug difícil ou regressão de desempenho |
| `/code-review` | Revisa o diff em dois eixos: padrão do repositório e fidelidade à spec |
| `/pr` | Escreve o corpo do pull request |
| `/prototype` | Faz um protótipo descartável para testar uma ideia de estado ou de interface |
| `/research` | Pesquisa em fonte primária e grava o achado em Markdown no repositório |
| `/domain-modeling` | Afia os termos do domínio, o glossário e os ADR |
| `/codebase-design` | Vocabulário para desenhar módulo profundo, com muita capacidade atrás de uma interface pequena |
| `/wizard` | Gera um assistente para um passo que só a pessoa pode fazer, como segredo ou painel de nuvem |

## Conversa e continuidade

| Comando | O que faz |
|---|---|
| `/grill-me` | A mesma entrevista de `/grill-with-docs`, sem gravar documentação |
| `/grilling` | Variante da entrevista, usada também por outros comandos |
| `/handoff` | Resume a conversa para outro agente continuar |
| `/wait-what` | Pede para a última mensagem ser reexplicada em linguagem clara |
| `/teach` | Ensina um conceito em várias sessões, usando esta pasta como estado |
| `/to-questionnaire` | Monta um questionário para outra pessoa responder uma decisão |

## Também instalados

Estes vieram no mesmo pacote. Não fazem parte do fluxo do Estante.

| Comando | O que faz |
|---|---|
| `/writing-fragments` | Junta fragmentos soltos, ainda sem estrutura de texto |
| `/writing-beats` | Organiza o material numa sequência de beats |
| `/writing-shape` | Transforma o material num artigo, parágrafo a parágrafo |
| `/writing-for-agents` | Escreve skill, `AGENTS.md` ou `CLAUDE.md` para o agente ler |
| `/perfect-docs` | Alvo de um site de documentação de biblioteca |
| `/loop-me` | Entrevista sobre fluxos que você quer construir |
| `/chief-of-staff` | Delega a subagentes e anota o que a sessão ensinou |
| `/claude-handoff` | Entrega a conversa a um agente novo em segundo plano |
| `/software-factory` | Linguagem para desenhar uma fábrica de software |
| `/setup-ts-deep-modules` | Configura dependency-cruiser para módulos profundos em TypeScript |
| `/setup-pre-commit` | Configura Husky, lint-staged, checagem de tipo e teste no commit |
| `/git-guardrails-claude-code` | Bloqueia git destrutivo no Claude Code |
| `/migrate-to-shoehorn` | Troca asserção `as` nos testes pela biblioteca shoehorn |
| `/scaffold-exercises` | Cria a pasta de exercícios de um curso |
