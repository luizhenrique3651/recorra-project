# Contexto de passagem entre máquinas (Mac ⇄ Linux)

Arquivo vivo para o maestro retomar o trabalho do Recorra em outra máquina, ou depois de uma pausa longa.
Para montar a bancada do zero, veja [`recriar-bancada.md`](recriar-bancada.md). Para criar estes dois documentos em outro
projeto, veja [`replicar-docs-da-bancada.md`](replicar-docs-da-bancada.md).

## Como usar (protocolo)

**Tudo o que é commitado viaja** pelo `git push`/`git pull` da `develop`, e este arquivo viaja junto, sempre atualizado.
O banco local e o trabalho não commitado não viajam (são de cada máquina).

**A cada tarefa commitada** (não só na troca de máquina), o maestro, no mesmo ciclo de commit:
1. Atualiza "Estado", "Em andamento" e "Pendências" deste arquivo.
2. Inclui este arquivo **no próprio commit da tarefa** (ou num commit `docs(bancada): …` logo em seguida).
3. Lembra o usuário de dar **push**: sem push, a outra máquina não vê o que foi feito.

**Ao sair de uma máquina**, além disso: não deixa tarefa da esteira pela metade sem registro. Anota em "Em andamento" a
etapa, a rodada e o que falta (o trabalho não commitado fica para trás) e acrescenta uma linha em "Histórico de passagens".

**Ao chegar na outra máquina**, o usuário dá `git pull` na `develop` e manda o maestro ler este arquivo. O maestro:
1. Lê este arquivo, o `AGENTS.md`, o `README.md`, as ADRs novas e o `git log` desde a última passagem.
2. Confere se a bancada está como em `recriar-bancada.md` (`egeon bench`); se não, recria.
3. Sobe a stack local com o HEAD (`docker compose up -d`) e confere que ela subiu: `./gradlew build` verde (o Flyway aplica
   as migrations nos testes de integração) e, se for preciso, `./gradlew :core-api:bootRun` com `/actuator/health` em `UP`.
4. Retoma de "Em andamento" ou pergunta ao usuário qual é a próxima tarefa.

> No Recorra, "tarefa" é um card `REC-XXX` e o commit é do maestro, na branch do card, com a identidade git do usuário e
> sem trailer; push, PR e merge são do usuário. As PRs vão para a `develop`: o "último commit" abaixo é o da `develop`,
> mais o de cada branch que ainda espera merge.

## Estado (atualizado em 2026-12-09, no Mac)

- `develop` em `abc3cc5` (merge da PR #4): **REC-004**, `driver-sdk` (cliente resiliente com Resilience4j, publisher,
  poller incremental, receptor de webhook, `IdempotencyKey`) e o módulo `architecture-tests` (ArchUnit: core ↛ driver,
  driver ↛ core, contrato neutro, SDK sem ERP, `common` neutro). Antes: **REC-003** (PR #3: Postgres 16 no compose, Flyway,
  Testcontainers, Prometheus, CI por escopo com o job final `ci-ok`); `docs: ADR-0005` (Qodana adiado, card REC-075,
  débitos de pré-deploy no REC-074); **REC-002** (contracts gerado do JSON Schema, gate de cobertura sem vacuidade);
  **REC-001** (bootstrap do monorepo).
- **REC-005** commitado em `739fbc6` na `feature/REC-005-logging-pii` (já no origin), **ainda fora da `develop`**: logs
  JSON com `traceparent`/MDC, mascaramento de PII no appender, handler RFC 7807. Falta a PR/merge do usuário.
- Com o merge do REC-005, o **Sprint 0 fecha** (REC-001 a REC-005). Próximo: **Sprint 1** — REC-019, REC-010, REC-011,
  REC-012 e REC-016 (REC-014 e REC-015 já decididos e fora da conta).
- ADRs até a **0005**; migrations até a **V0001** (`V0001__baseline.sql`, pgcrypto).
- Produção e staging: não existem (REC-074). CI: GitHub Actions nas PRs.
- Stack local do Mac: Postgres do compose; os apps sobem sob demanda com `bootRun`. Sem dados reais.
- Regra de commit mudou em 2026-12-09: o maestro commita cada card; o usuário faz push, PR e merge (AGENTS.md §6).

## Em andamento

Nada na esteira. A branch `chore/docs-bancada` traz estes documentos e a nova regra de commit.

Pendências de operação com o usuário:
- PR e merge do REC-005 (`feature/REC-005-logging-pii` → `develop`) e da `chore/docs-bancada`.
- No GitHub, marcar **só o `ci-ok`** como checagem obrigatória da `develop`.
- `chore/agents-md` ficou sem commit próprio e pode ser apagada; as branches já mergeadas também.
- O `gh` desta máquina não está autenticado (o maestro não abre PR, mas não consegue nem consultá-las).

## Pendências e próximos passos

- **Sprint 1**, quando o usuário mandar: REC-019 → REC-010 → REC-011 → REC-012 → REC-016 (ordem e dependências no roadmap).
- Notas deixadas nos cards pelo REC-005: REC-011 abre o `comercioId` no MDC no filtro de tenant; REC-012 devolve 401/403
  como ProblemDetail; REC-016 unifica a lista de chaves sensíveis do `MascaradorDePii` com os formatos do Tink.
- Adiado do REC-005 (sugestões do techlead): pré-filtro do mascarador, parse do `traceparent` por posição, ProblemDetail
  em `testFixtures`.
- REC-004: `IdempotencyKey` não faz trim — os drivers normalizam o id antes; o payload `Object` do publisher será
  estreitado no REC-010/REC-043.
- REC-074 (pré-deploy), débitos aceitos no REC-003: `SPRING_PROFILES_ACTIVE` explícito em produção; Prometheus com
  autenticação ou porta interna; limites do pool Hikari em produção; actions do CI fixadas por SHA.
- **REC-075 (Qodana)**: quando o usuário avisar que o servidor Docker dedicado está pronto; varre de uma vez os cards do
  REC-002 em diante.
- `~/.cache/egeon-recorra/snap-*` (snapshots do lote antigo) já foram commitados e podem ser apagados da máquina.

## Fatos que custaram caro descobrir

- SDKMAN só carrega em shell interativo: sem o prefixo `export JAVA_HOME=… PATH=…`, o macOS diz "Unable to locate a
  Java Runtime" e não falta Java nenhum.
- Qodana morre por falta de memória (exit 137) na VM de ~3,8 GB do Docker Desktop dividida com o `kind` — ADR-0005.
- Egeon: agente reiniciado antes de ter conversa volta `dead` com "No conversation found"; só remover e recriar o nó resolve.
- Egeon: o maestro perde a identidade ("esta conexão não veio de um terminal") quando o Claude Code move o Bash para um
  daemon (comum depois de Bash em segundo plano). `/exit`, `claude daemon stop --any`, `claude --continue`.
- Egeon: revisor pode fechar o laudo e não mandá-lo (o REC-005 ficou dias parado assim). Se um relatório atrasa, `egeon peek`.
- Egeon: `egeon apply` que muda as regras da bancada reinicia todos os agentes, com a conversa mantida.
- `/clear` e `/context` chegam a um agente com `printf '/clear\n' | egeon send recorraProject/<id>`; o uso da janela é
  100% − "Free space" − "Autocompact buffer".

## Histórico de passagens

| Data | De → Para | Último commit | Observação |
|---|---|---|---|
| 2026-11-16 | Mac | `739fbc6` | Lote REC-003 → REC-005 aprovado; o usuário commitou e mergeou REC-003/004 (PRs #3 e #4) |
| 2026-12-09 | Mac | (este) | Documentos da bancada (`recriar-bancada.md`, `contexto.md`); o maestro passa a commitar cada card |
