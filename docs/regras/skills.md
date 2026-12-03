# Skills do agente

O projeto usa duas coleções. Cada uma cobre um momento diferente. A spec em `docs/spec/` continua sendo o que o produto faz. As decisões já tomadas estão em `docs/arquitetura/decisoes.md`. Termos novos e ADR novos seguem `docs/agents/domain.md`.

## Superpowers

Plugin do Cursor, repositório [obra/superpowers](https://github.com/obra/superpowers). Não é copiado para este repositório. O plugin se atualiza sozinho.

Conduz a construção depois que o que fazer já está aceito na spec: plano, TDD, worktree, execução, verificação antes de declarar pronto e revisão.

Skills deste fluxo: `brainstorming`, `writing-plans`, `using-git-worktrees`, `test-driven-development`, `executing-plans`, `subagent-driven-development`, `verification-before-completion`, `requesting-code-review`, `systematic-debugging`, `finishing-a-development-branch`.

`brainstorming` só entra quando o desenho ainda não está escrito em `docs/`. Se a spec já cobre o assunto, o trabalho começa no plano.

## Matt Pocock

Cópia editável em `.agents/skills/`, trancada em `skills-lock.json`, a partir de [mattpocock/skills](https://github.com/mattpocock/skills). Atualização manual com `npx skills@latest update`.

Conduz o alinhamento com a pessoa: entrevista, linguagem do domínio, spec e tickets. A pessoa invoca o fluxo pelo comando. A lista está em [comandos-matt-pocock.md](comandos-matt-pocock.md).

## Quando as duas cobrem o mesmo momento

- Definir o que construir: Matt Pocock, e o resultado fica em `docs/`.
- Implementar e testar o que já foi aceito: Superpowers.
- A pessoa chamou uma skill pelo nome: essa skill conduz, e a outra não abre um segundo fluxo em paralelo.

`/implement` e `/implement-spec` são o fluxo do Matt Pocock. Sem essa chamada, a implementação segue Superpowers.

## Setup

O setup rodou uma vez.

- Rastreador: markdown local em `.scratch/`. Ver `docs/agents/issue-tracker.md`.
- Rótulos: `needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`. Ver `docs/agents/triage-labels.md`.
- Domínio: um contexto só. Ver `docs/agents/domain.md`.
- Bloco do agente: `AGENTS.md`.

`GLOSSARY.md` e `docs/adr/` nascem quando um termo ou uma decisão fechar, pela skill de modelagem. Não criar os dois vazios.
