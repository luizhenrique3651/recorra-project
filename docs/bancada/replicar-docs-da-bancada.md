# Replicar a documentação da bancada em outro projeto

Instruções para o **maestro** de qualquer bancada do Egeon criar, no projeto dele, os dois documentos que o DynoGarage usa
para trocar de máquina sem perder nada:

| Documento | Para que serve | Muda quando |
|---|---|---|
| `docs/bancada/recriar-bancada.md` | Montar a bancada **igual** em outra máquina: nós, papéis, regras, arestas e o manual do maestro | A bancada muda (nó, papel, modelo, regra, aresta) ou o usuário cria uma regra nova de trabalho |
| `docs/bancada/contexto.md` | Dizer **onde o trabalho parou**: estado, o que está em andamento, pendências, fatos caros e histórico | **Em todo commit de tarefa** |

Os dois viajam pelo git: o que é commitado e enviado pelo `git push` chega à outra máquina com o `git pull`. O banco local, o `.env`
e o trabalho não commitado **não viajam**.

Modelos prontos: [`recriar-bancada.md`](recriar-bancada.md) e [`contexto.md`](contexto.md) deste repositório. Copie a **estrutura**,
nunca o conteúdo: cada projeto tem os próprios papéis, comandos, regras e fatos.

---

## 0. Como o usuário usa este documento

1. Copie este arquivo para o outro repositório, em `docs/bancada/replicar-docs-da-bancada.md`. Também dá para passar o caminho
   absoluto deste arquivo, se as duas pastas estão na mesma máquina.
2. No terminal **maestro** da bancada desse projeto, mande:

   > Leia `docs/bancada/replicar-docs-da-bancada.md` e siga do começo ao fim para este projeto. Mostre os dois documentos
   > antes de commitar.

3. Responda às perguntas que o maestro fizer. São poucas: o que o código e a bancada não dizem.
4. Revise os dois documentos e autorize o commit. **Faça o push** em seguida, porque sem ele a outra máquina não recebe nada.

---

## 1. Pré-requisitos (o maestro confere antes de escrever)

- [ ] `egeon status` mostra `maestro: true`. Se não mostrar, pare e diga ao usuário: só o maestro lê a bancada inteira e aplica plano.
- [ ] A bancada já existe e funciona (`egeon bench` lista os nós). Este documento **registra** uma bancada; ele não a desenha.
      Para desenhar uma do zero, use a skill `egeon-maestro` ou `egeon guide`.
- [ ] O repositório tem um arquivo de instruções para agentes (`AGENTS.md`, `CLAUDE.md` ou equivalente). Se não tiver, avise:
      os dois documentos apontam para ele como fonte das regras do projeto.
- [ ] A árvore de trabalho foi conferida (`git status`). Se algum agente estiver no meio de uma tarefa, **não toque** nos arquivos
      dele: você só vai criar `docs/bancada/*` e editar uma seção do arquivo de instruções.
- [ ] Você sabe qual é o branch de trabalho (ex.: `develop`) e quem faz commit e push neste projeto. Consulte as regras da
      bancada e o arquivo de instruções; na dúvida, pergunte ao usuário.

---

## 2. Coleta (leia tudo antes de escrever uma linha)

Rode e guarde a saída num arquivo no scratchpad (nunca no repositório):

```bash
egeon status            # seu endereço, papel, nome da bancada
egeon bench > <scratchpad>/bench.json   # nós, papéis, regras, arestas, cmd dos shells
egeon models            # modelos e esforços que cada CLI aceita (para registrar os nomes certos)
egeon guide             # manual do Egeon desta versão (campos aceitos pelo plano)
git log --oneline -40   # o que já foi feito; últimos commits de produto
git status --short      # se há trabalho em andamento
```

Leia também:

- O arquivo de instruções do projeto (`AGENTS.md`/`CLAUDE.md`), inteiro: comandos de build/teste, convenções de commit,
  regras de dados, fluxo da bancada.
- O `README.md`: como rodar, o que precisa estar instalado e a seção de roadmap ou de limitações, se houver.
- As decisões registradas (`docs/adr/` ou equivalente): só os títulos, para o "Estado".
- A **trilha da bancada**: o caminho aparece no resultado de `egeon trace`; costuma ser `~/.egeon/workbenches/<id>/trace.md`.
  Leia as últimas 30–60 entradas. É dali que saem o "Em andamento" e os "Fatos que custaram caro".
- A sua própria memória e conversa: regras que o usuário deu ao longo do trabalho e que não estão no arquivo de instruções.
  Exemplos: "commits só depois do APROVADO", "limpe os agentes no fim da tarefa", "push é meu", "nunca apague o banco".

**Pergunte ao usuário só o que não dá para descobrir**, numa única rodada de perguntas:

1. Quais máquinas participam? Por exemplo: "Mac" e "Linux". Os nomes vão para o histórico de passagens.
2. Quais ferramentas e passos manuais a máquina nova precisa? Confira primeiro no README; pergunte só o que faltar.
3. Há dados reais ou sensíveis no repositório ou na máquina que não podem viajar? Por exemplo: pastas no `.gitignore` e arquivos de clientes.
4. Qual modelo o terminal maestro usa? Ele não aparece como nó no plano.

---

## 3. Gerar o plano da bancada (o JSON que recria tudo)

O plano é a parte que mais quebra quando escrita à mão. **Gere-o da bancada real**, não reescreva os papéis:

```bash
egeon bench | python3 -c '
import json, sys
b = json.load(sys.stdin)
keep = ("id", "kind", "cli", "model", "effort", "role", "rules", "cmd")
nodes = [{k: n[k] for k in keep if k in n and n[k] not in (None, "")}
         for n in b["nodes"] if not n.get("maestro") and not n.get("you")]
edges = [{"from": e["from"], "to": e["to"], "maxSends": e.get("maxSends", 10)} for e in b["edges"]]
print(json.dumps({"rules": b.get("rules", ""), "nodes": nodes, "edges": edges}, ensure_ascii=False, indent=2))
' > <scratchpad>/plano.json
egeon plan < <scratchpad>/plano.json     # prova: tem de responder "nada muda"
```

- **A prova é obrigatória.** Aplicado à própria bancada, o plano tem de dar `"summary": "nada muda"`. Isso mostra que ele a
  descreve exatamente. Se aparecer `~nó` ou `restarted`, algum campo ficou de fora ou mudou: confira com o `bench.json`.
- O snippet tira o que é da instância e não do desenho: `frame` (posição na tela), `state`, `approvesPermissions`,
  `you`/`maestro` e o próprio nó maestro. O maestro de uma máquina nova é criado à mão pelo usuário (ver 4.1, item 5).
- **Nunca** acrescente `"force": true` no plano do documento. `force` reinicia terminais, e na máquina nova não há nada a reiniciar.
- Se o `egeon guide` desta versão aceitar campos que o snippet não copia (ex.: `skills`, `env`), acrescente-os ao `keep` e
  repita a prova.
- Segredos: o `cmd` de um shell e as regras **não podem** conter senha, token ou caminho com nome de cliente real. Se
  contiverem, pare e avise o usuário antes de escrever o documento.

---

## 4. Escrever `docs/bancada/recriar-bancada.md`

Escreva para quem chega numa máquina **vazia** e não viu nada desta conversa. Seções, nesta ordem:

### 4.1 Título e aviso
- `# Recriar a bancada do <Projeto> no Egeon (qualquer máquina)`.
- Um parágrafo: para quem é (o maestro da bancada nova), o que fazer ao terminar (ler o `contexto.md`).
- Linha de fonte: `> Fonte: egeon bench da bancada original em <AAAA-MM-DD>. Se algo divergir do AGENTS.md, o AGENTS.md vence.`

### 4.2 "O que o usuário faz antes (à mão)"
Passos numerados e testáveis:
1. Clonar o repositório e ir para o branch de trabalho: `git clone … && cd <pasta> && git checkout <branch> && git pull`.
2. Criar os arquivos que não estão no git (`.env` etc.). Diga de onde vêm os valores, por exemplo `.env.example` ou o próprio usuário,
   e quais chaves mudam entre local e produção. **Nunca** escreva valores reais no documento.
3. Ferramentas, com versão e o comando de instalação dos extras (ex.: navegadores do Playwright, dependências do sistema no Linux).
   Seja específico por sistema operacional quando houver diferença.
4. Subir o que os agentes testam: stack local, banco, servidor de preview. Inclua as portas.
5. No Egeon: criar a bancada com a pasta do repositório como raiz e **um** terminal maestro. Informe o CLI, o modelo e a
   permissão de aprovar pedidos do time.
6. A frase que o usuário manda ao maestro: *"Leia docs/bancada/recriar-bancada.md e recrie a bancada; depois leia docs/bancada/contexto.md."*

### 4.3 "O que o maestro faz"
Checklist numerado:
1. `egeon status`, `egeon guide` e `egeon models`. Confirme que os modelos e esforços do plano existem; se o nome mudou,
   use o equivalente e avise o usuário. Leia o "Manual do maestro" (seção 4.6) **antes** de aplicar: a partir dali, as regras dele
   (commit, limpeza de agentes, janela do revisor, dossiê, publicação) valem para você. Grave-as na sua memória persistente,
   para valerem nas próximas conversas nessa máquina.
2. Mostre o desenho (seção 4.4) ao usuário e aplique **só com o ok dele**: salve o JSON, rode `egeon plan < plano.json` e
   depois `egeon apply < plano.json`.
3. Confira com `egeon bench` o número de nós e de arestas. Escreva os números esperados.
4. Leia o arquivo de instruções, o README, as decisões, o `git log` e o `contexto.md`.
5. Mande o agente revisor principal (ex.: techlead) se contextualizar, com o texto da seção 4.7.
6. Resuma ao usuário o que está pronto e o que o `contexto.md` diz que falta.
7. A partir daí, **em todo commit de tarefa**, atualize e commite o `docs/bancada/contexto.md` junto (seção 5.3).

### 4.4 "O desenho"
- O fluxo em ASCII, de quem manda para quem: o mesmo texto do campo `rules` da bancada, se ele descrever o fluxo.
- Uma tabela `Nó | Tipo | Modelo / esforço | Papel resumido`, com uma linha por nó, gerada do `bench.json`. Destaque em negrito
  os nós com modelo mais forte.
- Uma frase sobre as arestas: o padrão de `maxSends` e as exceções.

### 4.5 "O plano (`egeon apply`)"
- Frase obrigatória: *"Papéis, regras por nó, regras da bancada e arestas exatamente como na bancada original. Não resuma
  nem reescreva os textos."*
- O JSON da seção 3 num bloco ` ```json `, **sem editar à mão**.
- Frase final: o que fazer se a versão nova do Egeon recusar um campo: ajustar só o campo recusado e avisar.

### 4.6 "Manual do maestro"
O que vale **além** do arquivo de instruções do projeto: o jeito de trabalhar que o usuário ensinou ao longo do tempo. Esta seção existe
para que a bancada recriada **trabalhe igual**, não só tenha os mesmos nós. Sem ela, o maestro novo commita do jeito dele, esquece de
limpar os agentes e deixa o revisor estourar a janela.

**Itens obrigatórios.** Cada um abaixo tem de aparecer no documento, com o valor real deste projeto. Se o projeto não tiver a regra,
escreva "não se aplica" e o porquê. Nunca omita em silêncio:

| # | Regra a preservar | O que registrar (com os valores reais) |
|---|---|---|
| 1 | Padrão de commit | Quem commita e quando (ex.: só o maestro, depois do APROVADO); branch; identidade git; trailer de coautoria sim/não; convenção e idioma da mensagem, com 2–3 exemplos do `git log`; testes/build que rodam antes; arquivos que nunca entram; proibição de `git add -A` |
| 2 | Push e dependências | Quem faz push; se dependência nova precisa de ok e de quem |
| 3 | Limpeza dos agentes no fim da tarefa | Quando (só depois do commit, nunca no meio); o comando exato (ex.: `printf '/clear' \| egeon send <id>`); a **lista nominal** de quem é limpo e de quem nunca é (ex.: o revisor principal e os shells) |
| 4 | Janela de contexto do revisor principal | O limite (ex.: 40% da janela); a janela do modelo; como medir (comando `/context` ou a soma dos tokens do último `usage` no `.jsonl`); o que fazer ao passar (limpar + texto da seção 4.7) |
| 5 | Dossiê de passagem | Os campos obrigatórios e o envio por arquivo |
| 6 | Limite de rodadas | Em que rodada a esteira para e para quem volta |
| 7 | Publicação | Quem publica, quando (antes da próxima tarefa), como conferir, o que os agentes nunca fazem |
| 8 | Contexto de passagem | A regra da seção 5.2 com as mesmas palavras |
| 9 | Dados | O que nunca se apaga ou nunca sai da máquina; o que fazer se o usuário pedir limpeza |
| 10 | Permissões do time | Critério de `egeon allow` / `egeon deny` |
| 11 | Queda da bancada | Sintoma, como religar com a mesma conversa e como recuperar a mensagem perdida |
| 12 | Trilha | `egeon trace` ao fim de cada turno |

Onde achar os valores: o arquivo de instruções (`AGENTS.md`), as regras da bancada (`bench.json`), a sua memória persistente
(ex.: `~/.claude/projects/<projeto>/memory/`) e as mensagens do usuário. Regra que o usuário mudou e depois desfez vale na versão
**final**: na dúvida, confirme com ele.

Detalhes que o modelo do DynoGarage registra em cada tema:

- **Esteira e dossiê**:
  - o que toda passagem leva (pedido original na íntegra, rodada, etapa, `git diff --stat`, veredito, achados com `arquivo:linha`);
  - mensagem longa vai por arquivo: `egeon send <id> < arquivo`, porque um heredoc quebra com `$`, crases e parênteses;
  - em que rodada a esteira para.
- **Commits**:
  - quem commita e quando;
  - branch, identidade, trailer (sim ou não) e convenção da mensagem;
  - **nunca `git add -A`**: liste os arquivos que nunca entram;
  - quem faz o push;
  - dependência nova precisa de ok?
- **Publicação**: onde a versão nova vai para o ar, quem publica, como conferir. Inclua o truque de publicar com a árvore suja
  via `git worktree`, se o projeto tiver stack local.
- **Contexto de passagem**: a regra da seção 5.3, com as mesmas palavras.
- **Fim de tarefa e limpeza de contexto**: quais agentes recebem `/clear`, quem nunca recebe, o limite de janela do revisor
  principal e como medir. Uma forma de medir: somar `input_tokens + cache_read_input_tokens + cache_creation_input_tokens` do
  último `usage` no `.jsonl` da sessão dele em `~/.claude/projects/<projeto>/`.
- **Permissões do time**: como decidir `egeon allow` ou `egeon deny`.
- **Quando a bancada cai**: sintoma, porque `dead` no `egeon bench` significa mensagens perdidas. Para religar com a mesma conversa,
  troque o `effort` dos nós mortos por outro valor com `egeon apply` e `"force": true`, e depois volte ao original. Em seguida
  descubra na trilha a última passagem e peça o reenvio.
- **Trilha**: `egeon trace` ao fim de cada turno.

### 4.7 "Recontextualização do <revisor principal>"
O texto exato para mandar a ele, num bloco de código: o que reler (instruções, README, roadmap, decisões, `git log`, `contexto.md`)
e como responder ("2–3 linhas").

### 4.8 "Cuidados com dados reais"
O que nunca entra em commit, teste ou fixture, e o que não sai da máquina. Inclua as particularidades de sistema operacional
que já custaram caro. Exemplo: arquivos baixados no macOS ganham `com.apple.quarantine`.

---

## 5. Escrever `docs/bancada/contexto.md`

Arquivo **vivo**: alguém retoma o trabalho só com ele, depois de uma pausa longa ou em outra máquina. Seções, nesta ordem:

### 5.1 Cabeçalho
- `# Contexto de passagem entre máquinas (<Máquina A> ⇄ <Máquina B>)`.
- Uma frase: para que serve, com o link para o `recriar-bancada.md`.

### 5.2 "Como usar (protocolo)"
Copie este texto, trocando só os nomes:

> **Tudo o que é commitado viaja** pelo `git push`/`git pull` do `<branch>`, e este arquivo viaja junto, sempre atualizado.
> O banco local e o trabalho não commitado não viajam (são de cada máquina).
>
> **A cada tarefa commitada** (não só na troca de máquina), o maestro, no mesmo ciclo de commit:
> 1. Atualiza "Estado", "Em andamento" e "Pendências" deste arquivo.
> 2. Inclui este arquivo **no próprio commit da tarefa** (ou num commit `docs(bancada): …` logo em seguida).
> 3. Lembra o usuário de dar **push**: sem push, a outra máquina não vê o que foi feito.
>
> **Ao sair de uma máquina**, além disso: não deixa tarefa da esteira pela metade sem registro. Anota em "Em andamento" a etapa, a
> rodada e o que falta (o trabalho não commitado fica para trás) e acrescenta uma linha em "Histórico de passagens".
>
> **Ao chegar na outra máquina**, o usuário dá `git pull` no `<branch>` e manda o maestro ler este arquivo. O maestro:
> 1. Lê este arquivo, o arquivo de instruções, o README, as decisões novas e o `git log` desde a última passagem.
> 2. Confere se a bancada está como em `recriar-bancada.md` (`egeon bench`); se não, recria.
> 3. Republica a stack local com o HEAD e confere que ela subiu (migrations, saúde).
> 4. Retoma de "Em andamento" ou pergunta ao usuário qual é a próxima tarefa.

### 5.3 "Estado (atualizado em AAAA-MM-DD, no <máquina>)"
Lista curta, do mais novo para o mais antigo:
- Branch e **último commit**, com uma frase do que entregou. Depois, "Antes: …" com os commits de produto anteriores,
  uma frase cada. Corte o que ficou velho: o `git log` guarda o resto.
- Contadores que mudam o trabalho: última decisão registrada (ex.: "ADRs até a 0037"), última migration, versão lançada.
- Onde roda o quê: produção (desde quando, como foi montada) e a stack local de cada máquina (em que commit).
- Dados locais relevantes **sem dados pessoais**. Exemplo: "banco do Mac com a importação real: 335 clientes". Nunca nomes ou placas.

### 5.4 "Em andamento"
- "Nada na esteira", **ou** a tarefa com: nome, rodada, etapa em que está, quem está com ela, o que falta e quais arquivos já
  estão na árvore. Esta é a seção que impede retrabalho na outra máquina.
- Pendências de operação que dependem do usuário, como passos na VPS, DNS ou um teste que só ele pode rodar.

### 5.5 "Pendências e próximos passos"
- Uma linha por item, agrupada por assunto: o que falta, de quem depende e o motivo.
- Inclua as **sugestões do revisor** que ficaram para depois em cada aprovação. Assim elas não se perdem entre máquinas.
- Retire o item quando ele for feito, no mesmo commit que o resolve.

### 5.6 "Fatos que custaram caro descobrir"
- Só o que levou horas e que alguém repetiria: causa raiz e como resolver, uma ou duas linhas cada.
  Exemplos: limite de um framework que os testes não pegam; comportamento de navegador ou sistema operacional; como a bancada
  cai e como religar.
- Se o fato virar regra do projeto, ele vai também para o arquivo de instruções.

### 5.7 "Histórico de passagens"
Tabela `| Data | De → Para (ou máquina) | Último commit | Observação |`, com uma linha por tarefa commitada e por troca de máquina.
- A linha do commit atual usa `(este)` no lugar do hash, porque o hash ainda não existe.
- No commit seguinte, troque o `(este)` da linha anterior pelo hash real (`git log -1 --format=%h`).

---

## 6. Ligar os dois documentos ao resto

1. **Arquivo de instruções do projeto** (`AGENTS.md`): na seção da bancada, acrescente:
   > Bancada em outra máquina: o maestro recria tudo com [`docs/bancada/recriar-bancada.md`](docs/bancada/recriar-bancada.md)
   > e retoma de onde parou com [`docs/bancada/contexto.md`](docs/bancada/contexto.md), que ele atualiza e commita **a cada
   > tarefa commitada** (tudo o que é commitado viaja com o push, e o contexto junto).
2. **Memória do maestro**: grave um registro curto. Exemplo: "todo commit de tarefa leva o `docs/bancada/contexto.md` atualizado;
   lembrar o push". Ele vale para as próximas conversas nesta máquina.
3. **Regras da bancada**: não mude. O plano registrado deve continuar idêntico à bancada (prova da seção 3).

---

## 7. Validar antes de commitar

- [ ] `egeon plan < plano.json` responde "nada muda" na bancada atual.
- [ ] Os **12 itens obrigatórios** da seção 4.6 estão no `recriar-bancada.md`, cada um com o valor real ou com "não se aplica" e
      o motivo. Confira pelo número: commit, push, limpeza, janela, dossiê, rodadas, publicação, contexto, dados, permissões,
      queda, trilha.
- [ ] Os valores batem com a fonte. Os exemplos de commit saíram do `git log`, a lista de quem é limpo bate com os nós do
      `bench.json` e o limite da janela é o que o usuário definiu por último.
- [ ] Os blocos de código copiados no documento abrem e fecham certo, e o JSON é válido: `python3 -m json.tool`, com o bloco extraído para um arquivo.
- [ ] Nenhum segredo, senha, token, e-mail ou dado de cliente real nos dois arquivos: `grep -niE 'senha|password|token|@'` e leitura.
- [ ] Todo link relativo aponta para um arquivo que existe.
- [ ] Um teste de leitura: alguém que só tem o repositório consegue seguir o `recriar-bancada.md` sem perguntar nada? Se um
      passo depende de algo que só você sabe, escreva-o.
- [ ] O `contexto.md` responde em 30 segundos: em que commit estamos, o que está pela metade, o que vem depois.

---

## 8. Commitar e manter

- Mostre os dois arquivos ao usuário. Commite **só** eles e o trecho do arquivo de instruções, adicionando por nome. Exemplo:
  `docs(bancada): guia para recriar a bancada em outra máquina e contexto de passagem`.
  Siga a convenção de commits do projeto e quem pode commitar.
- Lembre o usuário do **push**.
- Daqui em diante:
  - **todo commit de tarefa** atualiza o `contexto.md` (Estado, Em andamento, Pendências, Histórico);
  - **toda mudança na bancada** (`egeon apply` que muda papel, regra, modelo, nó ou aresta) regenera o plano da seção 3 e
    atualiza o `recriar-bancada.md` no mesmo ciclo, com a prova "nada muda" de novo;
  - **toda regra nova que o usuário der** ao maestro entra no "Manual do maestro" e, se valer para todos os agentes, no
    arquivo de instruções.

---

## 9. Armadilhas conhecidas

| Armadilha | Como evitar |
|---|---|
| Plano escrito à mão diverge da bancada (texto resumido, aresta esquecida) | Gere pelo snippet da seção 3 e exija "nada muda" |
| `force: true` deixado no plano do documento | Nunca no documento; `force` é só para religar nós mortos na hora |
| Heredoc com `$`, crases ou parênteses quebra o `egeon send` | Escreva a mensagem num arquivo e envie com `egeon send <id> < arquivo` |
| Contexto atualizado só na troca de máquina e esquecido | Regra fixa: vai em todo commit de tarefa |
| `(este)` no histórico nunca trocado pelo hash | Troque no commit seguinte |
| "Estado" vira um diário gigante | Mantenha as últimas entregas; o `git log` guarda o resto |
| Trabalho não commitado dado como "viajou" | Diga em "Em andamento" o que ficou só na máquina de origem |
| Dados reais de cliente no contexto (nomes, placas, e-mails) | Só contagens e caminhos que estão no `.gitignore` |
| Nó maestro dentro do plano | O snippet o remove; o maestro novo é criado à mão |
| Bancada recriada com os mesmos nós, mas trabalhando diferente (commit sem padrão, agentes nunca limpos, revisor com a janela cheia) | Os 12 itens obrigatórios da seção 4.6 e o passo 1 da seção 4.3 |
| Modelos com nomes diferentes noutra versão do Egeon ou do CLI | `egeon models` na máquina nova; troque pelo equivalente e avise |
