# AGENTS.md — guia para agentes de IA no Recorra

Este arquivo diz **onde está a verdade e em que ordem lê-la**. Ele não repete as regras: aponta para os documentos que as definem. Se algo aqui divergir deles, valem os documentos (e corrija este arquivo).

## 1. Ordem de leitura (discovery)

Antes de agir em qualquer tarefa:

1. **`tecDoc/CONTEXTO-PROJETO.md`** — o que é o produto, decisões de arquitetura fixas (§3), decisões em aberto (§5) e mapa dos artefatos (§8).
2. **`tecDoc/roadmap-desenvolvimento-sdd.md`**
   - §1 Core de negócio: linguagem ubíqua (§1.3) e **invariantes** (§1.6);
   - §3 Convenções do board: workflow (§3.2), **Definition of Done (§3.3)**, branches e commits (§3.4);
   - **o card inteiro** (`### REC-XXX`): descrição, instruções, critérios de aceite, cenários de teste e **NÃO FAZER**.
3. **`docs/adr/`** — toda ADR citada pelo card ou que toque o assunto. Índice em §2 abaixo.
4. **`specs/REC-XXX/`** — `spec.md` e `plan.md` do card, se já existirem (veja `specs/REC-001/` como modelo).
5. **`tecDoc/revisoes/`** — registros datados de auditorias e decisões do usuário. São **histórico**: o que foi aceito já está refletido no roadmap e nas ADRs; não edite esses arquivos.

## 2. Precedência e divergências

- Quando dois documentos se contradizem, ou um documento contradiz o código: **vale a ADR mais recente**, depois o card do roadmap, depois o CONTEXTO.
- **Aponte a divergência** (arquivo:linha dos dois lados) em vez de escolher em silêncio.
- Decisão em aberto (CONTEXTO §5 ou marcada ⚠️ no roadmap) **não se fecha por conta própria**: pergunte ao usuário.

| ADR | Assunto |
|---|---|
| [0001](docs/adr/0001-formato-contrato-canonico.md) | Contrato canônico: JSON Schema como fonte única, Java gerado |
| [0002](docs/adr/0002-baseline-spring-boot-4.md) | Baseline Spring Boot 4.1 (não 3.3) |
| [0003](docs/adr/0003-whatsapp-somente-api-oficial-no-mvp.md) | WhatsApp só pela API oficial da Meta no MVP |
| [0004](docs/adr/0004-criptografia-pii-em-repouso.md) | Criptografia de PII em repouso (Tink, chave por comércio) e papéis LGPD |
| [0005](docs/adr/0005-qodana-adiado-ate-servidor-docker.md) | Qodana fora das revisões até haver um servidor Docker dedicado (REC-075) |

Ao criar uma ADR nova, acrescente-a a esta tabela.

## 3. Fronteiras que não se negociam

Resumo; o detalhe está no CONTEXTO §3 e nas ADRs.

- As fronteiras abaixo são verificadas pelo ArchUnit no módulo `architecture-tests` (REC-004). Violar uma delas quebra o build.
- **`core-api` nunca conhece um ERP** — nenhum import de `com.recorra.driver..`, nenhum `if` por ERP. A única ponte core↔driver é `com.recorra.contracts`.
- **`contracts` é gerado** do JSON Schema (ADR-0001); nada escrito à mão ali, nenhum campo específico de ERP.
- **Drivers só leem do ERP.**
- **Multi-tenant** por `comercio_id` + RLS; idempotência por `erp_venda_id`; outbox para eventos internos.
- **PII cifrada** pelo componente do REC-016 (ADR-0004) e **nunca em log**.
- WhatsApp atrás da `MessagingPort`; regra de vertical é configuração (`RegraVertical`), não código.
- Convenções de build em `build-logic/`; versões só em `gradle/libs.versions.toml`.

## 4. Fluxo de um card (SDD)

`specs/REC-XXX/spec.md` (contratos, modelo tocado, casos de teste) → `specs/REC-XXX/plan.md` (passos) → código → um PR verde para `develop`.
Pronto = **DoD do roadmap §3.3**. Não altere nada fora do escopo do card.

Etapas de revisão de cada card, nesta ordem:
1. caça a erros;
2. revisões de arquitetura, performance e manutenibilidade;
3. tech lead;
4. warnings;
5. QA.

**QA:** além do teste funcional, o QA **analisa os testes escritos pelo dev** e **adiciona testes unitários, de integração ou funcionais quando julgar relevante**, por exemplo para cobrir lacunas nos cenários do card, bordas, invariantes do §1.6 ou PII fora de log e de `toString`.
- Faz isso **sem pedir confirmação** ao usuário nem ao tech lead.
- Escreve só em `src/test` e nunca altera código de produção.
- Os testes acrescentados entram no commit do card e são listados na entrega do QA.

## 5. Comandos

O JDK 21 vem do SDKMAN, que só carrega em shell interativo. Em shell não interativo, prefixe:

```bash
export JAVA_HOME=$HOME/.sdkman/candidates/java/current PATH=$HOME/.sdkman/candidates/java/current/bin:$PATH
```

Sem isso o macOS responde "Unable to locate a Java Runtime"; não falta Java nenhum.

```bash
./gradlew build             # compila, Spotless, SpotBugs, testes, JaCoCo (>= 80%)
./gradlew spotlessApply     # corrige a formatação
./gradlew :core-api:bootRun                # core em :8080
./gradlew :drivers:driver-bling:bootRun    # driver em :8081
```

Sempre pelo wrapper (`./gradlew`), nunca por `gradle`/`mvn` global.

## 6. Git

O usuário controla o que sai da máquina; o maestro faz os commits.

- **Agentes podem criar branch** para a task (a partir da `develop`, com o nome do roadmap §3.4).
- **Só o maestro (`maestro-recorra`) commita**: um commit por card, na branch do card, depois do **QA aprovado**
  (que vem depois do APROVADO do tech lead e do WARNINGS OK).
  - Com a identidade do `git config` do usuário (sem `--author`) e **sem trailer `Co-Authored-By`** ou outra atribuição.
  - Mensagem no formato do roadmap §3.4, em português (ex.: `feat(REC-002): ...`).
  - `./gradlew build` verde antes; arquivos adicionados **por nome**, nunca `git add -A` (nunca entram `.env`, `build/`,
    `.kotlin/`, `*.log`, temporários).
  - O commit leva o `docs/bancada/contexto.md` atualizado (§7).
- **Os demais agentes nunca commitam.** Deixam o trabalho na árvore e avisam o maestro.
- **Push, PR e merge são só do usuário**, nem com autorização implícita. Depois do commit, o maestro avisa o usuário com o
  hash, a branch e o comando de push. **Só então** começa a próxima task, salvo pedido de lote (§6.1).
- Instalar ferramentas na máquina: **peça antes**.

### 6.1 Execução em lote (várias tasks sem revisão intermediária)

Quando o usuário pedir uma sequência (ex.: "execute do REC-010 ao REC-012"), cada task segue o fluxo completo (§4 + revisões), **na ordem**, e cada uma é construída sobre a anterior:

1. Crie a branch da task (`git switch -c` a partir da branch da task anterior; a primeira sai da `develop`).
2. Implemente e passe pelas revisões até a task ficar pronta (QA aprovado).
3. O maestro commita a task na branch dela (regras do §6) e segue para a próxima.

No fim, entregue ao usuário **um único bloco** com os pushes e a **ordem das PRs**:

```bash
cd ~/Documents/recorraProject
git push -u origin feature/REC-010-...
git push -u origin feature/REC-011-...
# ... uma linha por task, na ordem
```

```text
PRs, nesta ordem (empilhadas):
1. feature/REC-010-... -> develop
2. feature/REC-011-... -> feature/REC-010-...  (ou -> develop, depois do merge da 1)
```

Regras do lote:
- Antes de cada commit, confira o `git status` para que lixo de build (ex.: `build-logic/.kotlin/`) não entre.
- Se uma task falhar ou depender de decisão do usuário, **pare o lote ali** e entregue o bloco só até a última task commitada.

## 7. Bancada de agentes (Egeon)

O fluxo de revisão do §4 roda numa bancada do Egeon Deck: maestro, dev, caçador de erros, três revisores, tech lead,
revisor de warnings e QA.

Bancada em outra máquina: o maestro recria tudo com [`docs/bancada/recriar-bancada.md`](docs/bancada/recriar-bancada.md)
e retoma de onde parou com [`docs/bancada/contexto.md`](docs/bancada/contexto.md), que ele atualiza e commita **a cada
tarefa commitada** (tudo o que é commitado viaja com o push, e o contexto junto).

- Toda mudança na bancada (nó, papel, modelo, regra ou aresta) regenera o plano do `recriar-bancada.md` no mesmo ciclo.
- Regra nova de trabalho dada pelo usuário ao maestro entra no "Manual do maestro" do `recriar-bancada.md` e, se valer
  para todos os agentes, também aqui.
- Para levar estes documentos a outro projeto: [`docs/bancada/replicar-docs-da-bancada.md`](docs/bancada/replicar-docs-da-bancada.md).
