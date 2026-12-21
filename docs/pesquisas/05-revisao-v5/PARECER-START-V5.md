# Parecer da revisão independente — .Start 5.0.0

> Revisão independente da v5 antes da publicação. Os hashes curtos são do repositório de trabalho e não existem neste. Os caminhos partem de [`skills/start/`](../../../skills/start/SKILL.md).

**Veredito: precisa de correção.** Há 2 achados bloqueantes (1 grave e 1 médio). O restante da entrega atende ao pedido.

- **Versão avaliada:** `ec9a97a` (análise em `30021c2`), base `3fe109a`, pasta `skills/start/`.
- **Revisor:** Claude Sonnet 5.5, sessão nova. A v5 foi escrita por GPT-6.3 Astra, de outro fabricante.
- **Rodada:** 1, com todos os achados reunidos.
- **Limite:** leitura e conferência dos textos. A skill não foi executada em um projeto real.
- **Caminhos:** relativos a `skills/start/`, na versão `ec9a97a`.

## Critérios de aceite

| # | Critério | Situação | Onde | Observação |
|---|---|---|---|---|
| 1 | Público não técnico | Atende | `SKILL.md:4`, `SKILL.md:11` | |
| 2 | Quem executa não revisa | Atende | `SKILL.md:75`, `references/revisao-e-integracao.md:7-9`, `references/contrato-subagente.md:55` | Redação a ajustar (achado 6). |
| 3 | Perfil do usuário | Atende | `SKILL.md:53`, `SKILL.md:56`, `references/guardrails-e-decisoes.md:53`, `templates/core/PROJECT_GUARDRAILS.md:22` | |
| 4 | Explicação leiga antes de juntar | Atende | `templates/full/DELIVERY.md:26-40`, `references/revisao-e-integracao.md:46` | Falta a variante do commit direto (achado 4). |
| 5 | Merge automático opcional, desligado | Atende | `references/guardrails-e-decisoes.md:54`, `:57`, `references/revisao-e-integracao.md:46-48`, `SKILL.md:67` | |
| 6 | TDD por tipo, LITE direto, PR por Sprint | Atende | `references/guardrails-e-decisoes.md:71-78`, `SKILL.md:41-42`, `references/fases-full.md:56` | |
| 7 | Zero bloqueios ou até 3 rodadas | Atende | `SKILL.md:69-70`, `references/revisao-e-integracao.md:14`, `:28-31` | |
| 8 | Escala de gravidade, onde olhar, aviso | Parcial | `references/revisao-e-integracao.md:16-20`, `templates/full/DELIVERY.md:36`, `:42` | O limite de tamanho impede o parecer pedido (achado 1). O aviso ficou fora do bloco (achado 5). |
| 9 | Prioridades numeradas | Atende | `templates/full/PRD.md:14-18`, `references/fases-full.md:38`, `templates/lite/00_INDEX_LITE.md:23` | |
| 10 | Quatro correções | Atende | `references/guardrails-e-decisoes.md:45`, `references/fases-full.md:53`, `templates/core/AGENTS_BLOCK.md:7`, `SKILL.md:28-29`, `:42`, `references/modos-entrada.md:99-105` | |
| 11 | Sem Issues, fonte única de pendências | Atende | `SKILL.md:68`, `references/revisao-e-integracao.md:25` | No LITE a fonte é o `00_INDEX.md`, como a proposta aprovada previa. |
| 12 | Enxuto, links, nada apagado | Atende | `SKILL.md` | 88 linhas. 31 links relativos, nenhum quebrado. Nenhum arquivo apagado ou renomeado. |
| 13 | Coerência e viabilidade | **Não atende** | | Achados 1 e 2. |

## Achados

### 1. Grave, bloqueante — o parecer do revisor não cabe no limite de 500 caracteres

- **Onde:** `references/contrato-subagente.md:62`, `references/guardrails-e-decisoes.md:44`, `references/revisao-e-integracao.md:9`.
- **O que está errado:** o revisor responde em até `{GP-03}` caracteres (200 a 500) e não pode gravar detalhes em arquivo. Nesse espaço precisa dar, para cada achado, onde olhar, impacto, prova, gravidade e se bloqueia. Se faltar espaço, declara `INCOMPLETA`. Sem parecer completo, a entrega vai para `BLOCKED`.
- **Por que importa:** com dois ou três achados o texto já não cabe, e a revisão de uma Sprint inteira dificilmente cabe. A pessoa fica com a entrega parada sem que o código tenha um problema, e não há passo para pedir o restante. O contrato de execução tem a saída pelo campo `DETALHE` (linha 32). O de revisão a proíbe.
- **Como corrigir e conferir:** dar ao revisor um limite próprio, ou permitir a resposta em partes dentro da mesma rodada. Ajustar junto `SKILL.md:71` (GF-10) e `templates/core/AGENTS_BLOCK.md:9`. Conferir simulando um parecer com 4 achados sobre uma Sprint.

### 2. Médio, bloqueante (critério 13) — branch local sem PR não tem como chegar à principal

- **Onde:** `references/revisao-e-integracao.md:35`, `:39-41`, `references/guardrails-e-decisoes.md:52`, `:56`, `references/fases-full.md:83`.
- **O que está errado:** `direta` aceita `branch_por_task`, `worktree_por_task` e `branch_por_sprint`, e é o padrão do FULL SIMPLE local. O fluxo "Direta" só manda fazer o commit. Já "antes de qualquer merge" o item 1 exige um PR aberto, que não existe nesse fluxo.
- **Por que importa:** o agente não pode juntar a branch, a integração nunca é confirmada e a próxima Sprint fica travada. Atinge projetos locais e quem migra da v4 com branch própria.
- **Como corrigir e conferir:** descrever o merge local (versão revisada, sim explícito, confirmação no Git) e restringir o item 1 ao fluxo com PR. Conferir simulando um FULL SIMPLE sem GitHub com `branch_por_sprint`.

### 3. Médio, não bloqueante — sem roteiro quando o agente não consegue abrir outra sessão

- **Onde:** `references/revisao-e-integracao.md:8-9`, `references/guardrails-e-decisoes.md:58`, `SKILL.md:75`.
- **O que está errado:** a skill exige sessão limpa e manda bloquear sem ela. Não diz o que fazer em ferramenta sem subagentes, ou com `GP-02 = 0`.
- **Por que importa:** quem não programa não sabe que precisa abrir outro chat, nem o que colar nele. A primeira entrega pode parar ali.
- **Como corrigir e conferir:** o agente entrega um texto pronto para colar em um chat novo (contrato, mudança, critérios e provas) e explica em uma frase como trazer a resposta.

### 4. Médio, não bloqueante — no commit direto, o resumo termina em "Posso juntar?"

- **Onde:** `references/revisao-e-integracao.md:35`, `templates/full/DELIVERY.md:28`, `:39`.
- **O que está errado:** no fluxo direto o commit já entrou na principal e o texto manda entregar "o resumo". O único modelo pede um sim antes de juntar. A troca da pergunta pelo resultado só está prevista para o merge automático.
- **Por que importa:** a pessoa é consultada sobre algo que já aconteceu.
- **Como corrigir e conferir:** estender a troca de `DELIVERY.md:28` ao fluxo direto. Conferir no caso A da simulação, que hoje não mostra o resumo entregue.

### 5. Menor, não bloqueante — o aviso sobre o limite do revisor fica fora do bloco

- **Onde:** `templates/full/DELIVERY.md:42`.
- **O que está errado:** o aviso está depois do bloco que o agente copia. A simulação o coloca dentro de "O REVISOR ACHOU" (`SIMULACAO-START-V5.md`, passo 7 do caso B), coisa que o modelo não produz.
- **Como corrigir e conferir:** mover a frase para dentro do bloco.

### 6. Menor, não bloqueante — "nem em nova sessão" confunde quando há um só modelo

- **Onde:** `references/revisao-e-integracao.md:8`.
- **O que está errado:** "Nunca use o executor como revisor, nem em nova sessão" é seguido de "abra uma instância independente em sessão limpa do mesmo modelo". Um agente pode ler o mesmo modelo como "o executor" e bloquear.
- **Como corrigir e conferir:** definir executor como a conversa que construiu. Outra sessão limpa do mesmo modelo vale, declarada como mais fraca.

### 7. Menor, não bloqueante — uma linha em branco faltando vira título

- **Onde:** `SKILL.md:56-57`.
- **O que está errado:** `---` logo abaixo do texto transforma o parágrafo sobre `GP-12` em título de nível 2.
- **Como corrigir e conferir:** pôr uma linha em branco antes de `---` e olhar a prévia do Markdown.

### 8. Menor, não bloqueante — "3 rodadas" fixo em dois modelos

- **Onde:** `templates/full/TASK.md:16`, `templates/lite/00_INDEX_LITE.md:26`.
- **O que está errado:** `GP-04` aceita 1 ou 2, mas os modelos continuam escrevendo 3.
- **Como corrigir e conferir:** trocar por `GP-04` (máximo 3).

## Provas do autor

Os três casos da simulação chegam ao resultado esperado, e ela se declara como simulação em papel. As citações que conferi por amostragem batem com os arquivos. Nenhum dos três casos passa pelos cenários dos achados 1 a 3: o parecer tem um achado só, o FULL usa PR e a sessão do revisor sempre existe. Repeti a conferência de links com um script próprio e obtive os mesmos 31.

## Para o dono do projeto

**O QUE FOI FEITO:** a v5 ficou pensada para quem não programa, com outro agente conferindo o trabalho e uma explicação simples antes de juntar.
**COMO CONFERI:** li o pedido, as mudanças e as simulações, e testei os links; não rodei a skill em um projeto.
**O REVISOR ACHOU:** um problema grave (o parecer não cabe no tamanho permitido e trava a entrega), três médios, um deles bloqueia, e quatro menores.
**SE DER PROBLEMA:** nada mudou na principal; a v5 continua separada na branch dela.
**Posso juntar?** Ainda não. Recomendo corrigir os achados 1 e 2 e conferir de novo.

## Rodada 2

**Veredito: pronto para juntar.** Os oito achados foram resolvidos e não encontrei regressão nem contradição nova. A contagem atual é 0 grave, 0 médio e 0 menor.

- **Versão avaliada:** `6423203`, comparada com `ec9a97a`. Os casos D e E vêm de `SIMULACAO-START-V5.md:71-98`.
- **Rodada:** 2 de 3. Sem bloqueios, a revisão termina aqui.
- **Revisor e limite:** o mesmo da rodada 1. Leitura e conferência dos textos, sem executar a skill em um projeto real.

| Achado | Situação | Onde (em `6423203`, caminhos em `skills/start/`) | Regressão |
|---|---|---|---|
| 1. Parecer limitado a 500 caracteres (grave) | Resolvido. O teto vale só para o resumo, e os detalhes vêm em partes na mesma rodada. | `references/contrato-subagente.md:62-63`, `references/revisao-e-integracao.md:9`, `SKILL.md:72`, `references/guardrails-e-decisoes.md:44`, `templates/core/AGENTS_BLOCK.md:9` | Nenhuma |
| 2. Branch local sem caminho de merge (médio) | Resolvido. O merge local pede o sim e é confirmado no Git. O PR só é exigido no fluxo com PR. | `references/revisao-e-integracao.md:35`, `:41`, `:46`, `:50`, `references/fases-full.md:83`, `references/modos-entrada.md:20` | Nenhuma |
| 3. Sem roteiro para outra sessão (médio) | Resolvido. Há texto para a pessoa, estado `PAUSED` na espera e `BLOCKED` se não houver sessão. | `references/revisao-e-integracao.md:56-60`, `references/guardrails-e-decisoes.md:58` | Nenhuma |
| 4. "Posso juntar?" no commit direto (médio) | Resolvido. O resultado confirmado substitui a pergunta. | `references/revisao-e-integracao.md:35`, `templates/full/DELIVERY.md:28` | Nenhuma |
| 5. Aviso fora do bloco (menor) | Resolvido. | `templates/full/DELIVERY.md:37` | Nenhuma |
| 6. "Nem em nova sessão" (menor) | Resolvido. Executor é a conversa que construiu. | `references/revisao-e-integracao.md:8` | Nenhuma |
| 7. Parágrafo virando título (menor) | Resolvido. | `SKILL.md:57` | Nenhuma |
| 8. "3 rodadas" fixo (menor) | Resolvido. | `templates/full/TASK.md:16`, `templates/lite/00_INDEX_LITE.md:26` | Nenhuma |

**Casos D e E.** Os dois seguem as regras novas. D percorre o merge local sem PR, com o sim antes e a conferência no Git depois. E mostra quatro achados em duas partes, o resumo dentro de 200 caracteres e a espera sem gastar rodada. As citações que conferi batem com os arquivos. São simulações em papel.

**Achados novos:** nenhum. `SKILL.md` tem 89 linhas, os 31 links relativos resolvem e nenhum arquivo foi apagado.

**Para saber antes de juntar** (não são achados):

- O merge automático agora vale só para PR. O merge local sempre pede o sim.
- A branch de trabalho também levava `ANALISE-START-V5.md` e `SIMULACAO-START-V5.md` para a raiz. Aqui os dois ficam nesta pasta.

### Para o dono do projeto

**O QUE FOI FEITO:** o autor corrigiu os oito problemas, e a revisão longa e a branch local já não travam a entrega.
**COMO CONFERI:** comparei as duas versões, li os casos D e E e testei os links; não rodei a skill em um projeto.
**O REVISOR ACHOU:** nada grave, médio ou menor nesta rodada; a revisão por agente tem limites, então vale experimentar em um projeto pequeno.
**SE DER PROBLEMA:** você vai notar a entrega travando ou um pedido estranho do agente; dá para voltar à v4, que está preservada no histórico.
**Posso juntar?** Minha revisão libera; juntar depende do seu sim.
