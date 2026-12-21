# .Start v5 para quem trabalha sozinho

> Registro histórico, escrito antes da v5. Arquivos e números de linha citados são os da v4; os links abrem o arquivo atual.

Proposta de 21/12/2026. A referência é a v4 de trabalho em [skills/start/](../../../skills/start/). Nenhuma regra mudou.

## 1. Resumo em 10 linhas

1. No LITE, manter os três arquivos de memória e salvar a mudança em um commit direto na versão principal (`main`) quando permitido.
2. No FULL com GitHub, abrir um pedido de integração (PR) por entrega pequena e demonstrável, normalmente uma Sprint.
3. O PR reúne a mudança, a prova e o risco antes de juntar o trabalho à principal (merge).
4. O agente responsável prepara e abre o PR com autorização. Outro agente confere o trabalho.
5. O usuário decide se quer o resultado na `main`. Ele pode decidir pela demonstração, sem ler código.
6. O PRD define o comportamento. O SDD descreve a solução técnica. Cada tarefa liga os dois a uma prova.
7. TDD significa escrever o teste primeiro. Vale nos dois trilhos quando dá para reproduzir a regra.
8. Para aparência, documentos e integração CAD, o agente mostra o resultado real e registra os limites.
9. A revisão termina com zero bloqueios ou para em até três rodadas, mesmo se mudar o agente.
10. Melhorias vão para a memória do projeto. Issues ficam de fora para evitar duas listas de pendências.

## 2. O que falta na v4 de trabalho

Referências relativas a `skills/start/`, no estado da v4 usado como base da análise.

| Onde | O que acontece hoje e o efeito prático |
|---|---|
| [SKILL.md, 42–43 e 64](../../../skills/start/SKILL.md) · [references/guardrails-e-decisoes.md, 58–62](../../../skills/start/references/guardrails-e-decisoes.md) | Os trilhos já separam tamanho e risco. GF-04 exige prova e proíbe testes de fachada. Um teste feito depois que já passa ainda pode esconder que nunca detectou o defeito. |
| [templates/full/PRD.md, 14–23](../../../skills/start/templates/full/PRD.md) · [SDD.md, 3–7 e 20–21](../../../skills/start/templates/full/SDD.md) · [TASK.md, 5–7 e 24–26](../../../skills/start/templates/full/TASK.md) | Há requisitos, cenários, estratégia e comandos. Falta ligar cada cenário a uma prova específica. A tarefa cita só requisitos funcionais. |
| [references/fases-full.md, 21–24, 48–54 e 66–81](../../../skills/start/references/fases-full.md) · [templates/full/DELIVERY.md, 14–23](../../../skills/start/templates/full/DELIVERY.md) | O perfil STANDARD já prevê revisão. Hoje a tarefa termina com commit, e a Sprint termina com testes integrados. Faltam revisor, critério de saída e confirmação de entrada na principal. |
| [SKILL.md, 67–73](../../../skills/start/SKILL.md) · [references/guardrails-e-decisoes.md, 42–48 e 64–68](../../../skills/start/references/guardrails-e-decisoes.md) | GF-07 exige autorização para PR e merge. GP-06/07 tratam de envio e branch. GF-09 limita a três rodadas, mas GP-04 permite cinco. Criar um objetivo por comentário também burlaria o limite. |
| [SKILL.md, 66](../../../skills/start/SKILL.md) · [references/guardrails-e-decisoes.md, 7–20](../../../skills/start/references/guardrails-e-decisoes.md) · [references/fases-full.md, 51](../../../skills/start/references/fases-full.md) · [templates/core/AGENTS_BLOCK.md, 7](../../../skills/start/templates/core/AGENTS_BLOCK.md) | GF-06 da v4 de trabalho delega escolhas técnicas ao agente. A fase 03 ainda pede aprovação de D-02 a D-04, ausentes da lista da v4 de trabalho. O bloco gerado também devolve essas escolhas ao usuário. Um revisor poderia reabrir o plano por preferência técnica. |
| [references/modos-entrada.md, 18–24 e 30–35](../../../skills/start/references/modos-entrada.md) · [templates/full/TASK_INDEX.md, 18–20](../../../skills/start/templates/full/TASK_INDEX.md) · [templates/lite/HANDOFF_LITE.md, 5 e 21–22](../../../skills/start/templates/lite/HANDOFF_LITE.md) | FULL já tem histórico de pendências. No LITE, uma sugestão guardada só no último handoff pode sumir na próxima sessão. |
| [SKILL.md, 28–32](../../../skills/start/SKILL.md) · [references/modos-entrada.md, 72–80 e 101–109](../../../skills/start/references/modos-entrada.md) | A retomada identifica 4.x e a migração termina em 4.0.0. Falta reconhecer v5 e recuperar revisão ou PR pendente antes de iniciar outra entrega. |

## 3. O que aproveitar de outros métodos

Fontes oficiais consultadas em 21/12/2026. Cada linha descreve o fluxo citado.

| Método | Requisitos e desenho técnico | Testes e TDD | PR e revisão | Trazer para a v5 / deixar de fora |
|---|---|---|---|---|
| Superpowers | [Desenho](https://raw.githubusercontent.com/obra/superpowers/main/skills/brainstorming/SKILL.md) proporcional ao trabalho e [plano](https://raw.githubusercontent.com/obra/superpowers/main/skills/writing-plans/SKILL.md) com tarefas verificáveis. | [TDD](https://raw.githubusercontent.com/obra/superpowers/main/skills/test-driven-development/SKILL.md) como regra para mudanças de comportamento. Observar a falha antes de corrigir. | [Revisor](https://raw.githubusercontent.com/obra/superpowers/main/skills/requesting-code-review/SKILL.md) recebe o intervalo de commits. [Fechamento](https://raw.githubusercontent.com/obra/superpowers/main/skills/finishing-a-development-branch/SKILL.md) testa antes de oferecer integração local, PR ou espera. | Usar a falha esperada e o recorte exato da revisão. Dispensar commits a cada passo e a instrução de apagar código escrito antes do teste, incompatível com GF-02. |
| GitHub Spec Kit | [Especificação, plano e tarefas](https://github.github.io/spec-kit/quickstart.html) com [checagem de consistência](https://raw.githubusercontent.com/github/spec-kit/main/templates/commands/analyze.md) antes de implementar. | O [modelo de tarefas](https://raw.githubusercontent.com/github/spec-kit/main/templates/tasks-template.md) inclui testes se pedidos na especificação e orienta fazê-los falhar primeiro. | A conferência final pode acrescentar tarefas até cobrir o plano. Revisão ou PR vêm depois. | Conferir cobertura nos dois sentidos. Evitar gerar novas tarefas em ciclo ou depender de o usuário pedir testes. |
| BMAD Method | [Planejamento](https://docs.bmad-method.org/plan/plan-the-work/) usa PRD e arquitetura conforme a necessidade. | [Testes de aceite antes do código](https://docs.bmad-method.org/build/test-completed-work/) são opção do módulo de testes. Também há cobertura posterior. | [Implementação](https://docs.bmad-method.org/build/build-a-change/) inclui verificação antes do PR. [Revisão](https://docs.bmad-method.org/build/review-a-change/) avalia a intenção, confirma achados e separa pendências. | Usar a triagem e um revisor independente. Dispensar quatro revisores paralelos, correções automáticas pelo revisor e nova lista de pendências. |
| Kiro | [Funcionalidades](https://kiro.dev/docs/specs/feature-specs/) podem partir de requisitos ou desenho e chegam a tarefas. | [Correções](https://kiro.dev/docs/specs/bugfix-specs/) distinguem defeito, resultado correto e comportamento a preservar. Isso ajuda a escolher testes de regressão. | O [revisor em prévia](https://kiro.dev/changelog/ide/introducing-kiro-reviewer-preview/) pode atuar antes do PR e admite até 20 iterações por revisão. | Perguntar o que deve continuar funcionando. Manter o teto menor do .Start e as autorizações explícitas. |
| OpenSpec | [Proposta e cenários](https://raw.githubusercontent.com/Fission-AI/OpenSpec/main/docs/concepts.md) descrevem só a mudança na regra existente. | [Verificação opcional](https://raw.githubusercontent.com/Fission-AI/OpenSpec/main/docs/workflows.md) compara implementação e documentos, sem impor teste primeiro nesse fluxo. | [Uma mudança por branch e PR](https://raw.githubusercontent.com/Fission-AI/OpenSpec/main/docs/team-workflow.md) dá ao revisor a intenção junto com o código. | Descrever o antes e o depois no PR. Evitar outra árvore de especificações e arquivo histórico paralelo. |
| GitHub Flow | O [fluxo](https://docs.github.com/en/get-started/using-github/github-flow) organiza a mudança em uma branch, uma linha de trabalho separada. O formato do PRD fica com o projeto. | [Verificações obrigatórias](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches) dependem do repositório. A ordem de escrita dos testes fica livre. | O PR permite conferir a mudança antes de incorporá-la à principal. | Usar esse ponto de decisão. Evitar exigir de um operador solo a aprovação formal do próprio PR. |

## 4. Proposta da v5

### Do pedido à prova

Reservar **SDD** para *Software Design Document*, o documento técnico em `.memory/sdd/`. Para *Spec-Driven Development*, usar por extenso **desenvolvimento guiado por especificação**. Trocar o rótulo "FULL SDD" por "FULL com especificação". Preservar caminhos e IDs existentes.

Exemplo hipotético de uma correção em um plugin CAD.

| Etapa | O que fica registrado |
|---|---|
| PRD, documento de requisitos do produto | `RF-007 / CA-01` — ao somar dois segmentos de 1.200 mm e 800 mm, mostrar 2,00 m. `CA-02` — manter a leitura de desenhos em metros. |
| SDD, documento técnico | Separar conversão de unidades da leitura do desenho. Testar a conta isolada e conferir a exibição no aplicativo. |
| Tarefa | Citar os dois critérios de aceite, o trecho do SDD e o teste que cobre cada caso. |
| TDD, desenvolvimento guiado por testes | Primeiro reproduzir o erro de escala. Corrigir a conversão até o teste passar. Reorganizar o código se necessário e rodar de novo, incluindo o caso em metros. |
| Revisão e PR | Mostrar resultados dos dois casos e a prova no aplicativo. Se só a conta foi testada, a exibição continua sem comprovação. |

Antes de implementar, conferir se cada critério prometido tem tarefa e prova previstas e se cada tarefa atende a um requisito ou decisão aprovada. Na entrega, substituir previsão por resultado observado. Se o esperado mudar, voltar à decisão de escopo antes de alterar o teste.

### Quando usar TDD nos dois trilhos

| Tipo de mudança | Prova mínima proposta, além das verificações do perfil |
|---|---|
| Cálculo, regra de negócio, contrato de API ou defeito reproduzível | Aplicar TDD quando houver execução confiável. Registrar teste, motivo da falha inicial e resultado final. Incluir erro ou limite relevante. |
| Texto, documentação ou aparência de tela | Conferir o texto, executar exemplos aplicáveis ou comparar a tela com o aceite. Testar separadamente qualquer comportamento alterado. |
| Integração que depende do CAD | Usar desenho de referência, versão do aplicativo, ação e resultado observado. Aplicar TDD à lógica isolável. Se faltar o aplicativo, declarar o que ficou pendente. |
| Código existente sem teste confiável | Primeiro observar e proteger o comportamento atual. Se a prova só veio depois, registrar teste de regressão posterior. Só adotar infraestrutura nova com autorização aplicável. |

Falha por ambiente quebrado ou teste que já passa não demonstra o defeito. O agente investiga a causa sem enfraquecer a verificação. O vermelho esperado faz parte da tentativa de implementar e verificar. Cada correção frustrada conta em GF-09. Escolher prova manual prevista no plano é normal. Reduzir uma verificação já combinada exige decisão do usuário (D-10).

### LITE

1. Conferir Git e regras da principal. Combinar escopo, resultado observável e forma de prova em uma mensagem.
2. Implementar no mesmo chat, com TDD nos casos indicados. Conferir alterações e rodar as verificações proporcionais ao risco.
3. Guardar prova no `HANDOFF.md` e manter pendências abertas no `00_INDEX.md`. Preservar os três arquivos habituais.
4. Fazer um commit local na principal conforme GP-05. Enviar ao GitHub só com autorização. Se o repositório exigir PR, respeitar a regra e combinar o fluxo de integração. Se o risco exigir FULL, propor a troca (D-11).

### FULL

1. **Preparar.** No início, conferir destino, permissões, regras da principal e automações disparadas por envio, PR ou merge. Em repositório novo, combinar primeiro a criação da base remota. Sem destino remoto, FULL SIMPLE pode seguir local com revisão e decisão registradas.
2. **Planejar.** Aprovar PRD e depois o conjunto SDD, DELIVERY e tarefas. O usuário valida escopo, resultado, riscos e restrições. O agente escolhe a solução dentro desses limites. Manter uma unidade por chat conforme GP-01.
3. **Separar.** Criar a branch local a partir da base conferida antes do primeiro commit da entrega, inclusive de planejamento. Agrupar uma Sprint curta por PR. Se houver duas decisões independentes ou formas diferentes de desfazer a mudança, dividir antes de codar.
4. **Construir.** Aplicar a prova de cada tarefa, atualizar a memória e fazer um commit por tarefa. Ao fechar a Sprint, executar os testes integrados e revisar toda a diferença em relação à base. Incluir ajustes pré-envio já verificados no commit de fechamento.
5. **Enviar.** Mostrar repositório, origem, destino, conteúdo e efeitos. Pedir um sim explícito que cubra o envio da branch e a abertura do PR. O responsável executa só as ações autorizadas. Se o usuário preferir esperar, preservar a branch local.
6. **Conferir o PR.** Confirmar que a versão enviada coincide com a revisada e olhar os testes automáticos do repositório (CI). Uma falha real volta ao mesmo contador. Correção após envio ganha um commit próprio identificado, com novo envio autorizado e nova verificação. Preservar o histórico.
7. **Integrar.** Com todos os requisitos satisfeitos, apresentar a demonstração e pedir o sim do usuário para aquele PR, versão e destino. Conferir de novo a base e a versão proposta. O responsável faz o merge autorizado e confirma o resultado na principal.
8. **Fechar.** Liberar a Sprint seguinte só após integração confirmada. Ao fechar a Build, conferir todos os requisitos, pacote e recuperação. Alterações de versão ou arquivos de release também seguem a política de PR. Publicação e deploy continuam sujeitos a autorização própria.

**Estado na retomada.** `DONE` da tarefa indica conclusão local. No fechamento da Sprint, guardar a branch, a base, o parecer e o próximo passo. A integração fica pendente até o Git confirmar. Na retomada, localizar o PR pela branch e conferir seu estado, inclusive se foi fechado sem merge. Registrar número e commit integrado no índice na próxima unidade normal. Evitar um commit só para gravar o próprio hash ou atualizar um PR já encerrado.

### Como a revisão termina

Um objetivo por entrega, "verificar esta mudança contra os critérios aprovados". O responsável fornece ao revisor em contexto separado a base, a mudança completa, os critérios, as provas e o saldo de rodadas. O revisor só lê e relata. O responsável confirma cada achado. [GF-10 e o contrato de delegação](../../../skills/start/references/contrato-subagente.md) continuam valendo.

| Parecer | Critério | Ação |
|---|---|---|
| Bloqueante | Critério descumprido, regressão demonstrável, risco concreto de perda ou exposição, mudança fora do autorizado ou prova obrigatória ausente. | Apontar local, condição, impacto e prova ou verificação faltante. Corrigir dentro do escopo ou parar. |
| Não bloqueante | Sugestão de estilo, melhoria futura ou problema preexistente sem efeito na entrega. | Registrar uma vez em `.memory/TASKS/PENDENCIAS_FUTURAS.md` com ID e origem. Encerrar a revisão se só restarem esses itens. |
| Sem fundamento | Preferência sem benefício concreto, duplicata ou alerta refutado pela prova. | Descartar com motivo curto. Nenhuma tarefa nova. |

- **Rodada 1** cobre a primeira versão integrada e sua verificação completa. Reunir os bloqueios de uma vez. Zero bloqueios e provas obrigatórias válidas encerram a revisão técnica. Se a CI exigir correção depois disso, usar a próxima rodada disponível. Um objetivo de teste já em andamento também conserva seu próprio saldo de GF-09. Vale o primeiro limite atingido.
- **Rodadas 2 e 3** cobrem cada correção em conjunto, nova prova e revisão focada no que mudou e nas regressões provocadas. Novo bloqueio real consome o mesmo saldo. Um comentário, outro chat ou outro agente nunca reiniciam a contagem.
- **Parar antes** se o erro se repetir sem hipótese nova ou surgir risco de segurança, destruição ou falta de permissão. Com bloqueio no teto, salvar `.memory/TASKS/BLOQUEIO_<UNIDADE>.md`, marcar `BLOCKED` e oferecer ao usuário reduzir o escopo ou pausar. Sem quarta tentativa automática e sem merge.
- **Espera** por CI ou resposta do usuário usa `PAUSED` com o contador preservado. Se a versão ou base mudar, conferir novamente o impacto e renovar o aceite. Sem saldo para a nova prova, parar.

Exemplo de saída na segunda rodada — na primeira, a conta errou por um fator de mil e o revisor sugeriu renomear uma variável. Na segunda, a conta e a prova no CAD passaram. O nome vai para pendências se trouxer benefício. A revisão termina ali.

### Regras e modelos que mudariam

| Regra | Mudança proposta |
|---|---|
| GF-04 e GF-06 | Incluir a escolha de prova por comportamento e alinhar a fase 03 e o bloco gerado à divisão de decisões da v4 de trabalho. |
| GF-09 e GP-04 | Permitir de uma a três rodadas, padrão três. Compartilhar o saldo por objetivo. Uma revisão integra a verificação daquela versão, sem bônus por achado. |
| GF-11 | Preservar um commit por unidade. Tratar uma correção pós-envio como unidade identificada vinculada ao PR original, sem reiniciar o contador. |
| GF-13, nova | Em fluxo com PR, só integrar a versão revista, com provas exigidas, zero bloqueios, regras do repositório satisfeitas e autorização específica do dono para o merge. |
| GP-06 e GP-07 | Manter `pedir_sempre`. Permissão de envio não cobre PR nem merge. Acrescentar `branch_por_sprint` ao GP-07 e manter as opções existentes. |
| GP-11, novo | `integracao = direta \| pr`. Recomendar direta no LITE permitido e PR no FULL com GitHub. PR requer branch separada. A escolha de fluxo nunca autoriza uma ação externa. |

Reutilizar os modelos em `skills/start/templates/`, sem criar arquivos obrigatórios.

- `full/PRD.md`, `full/SDD.md` e `full/TASK.md` ligam requisito funcional ou de qualidade, critério numerado e prova escolhida.
- `full/DELIVERY.md` registra base, verificações e um resumo reutilizável no PR com mudança, prova, risco, como desfazer e decisão pedida.
- `core/HANDOFF.md`, `full/TASK_INDEX.md` e `core/00_INDEX.md` distinguem conclusão local de integração, guardam o parecer ou apontam para ele e orientam a retomada.
- `lite/00_INDEX_LITE.md` e `lite/HANDOFF_LITE.md` mantêm, respectivamente, pendências abertas e última prova.
- `core/PROJECT_GUARDRAILS.md` e `core/AGENTS_BLOCK.md` refletem os parâmetros e a autoridade de cada papel.

Atualizar também a detecção de versão e as referências de entrada, fases, decisões e delegação. Ao abrir uma v4, mostrar as diferenças de regra e pedir aprovação antes de migrar. Preservar histórico, decisões, contadores e política de branch até a escolha explícita.

## 5. Como fica para o usuário

1. Você combina o resultado esperado. Por exemplo, "quero ver 2,00 m ao somar esses dois segmentos".
2. O agente trabalha numa versão separada. A principal continua como estava.
3. Outro agente confere o cálculo, o desenho e o que já funcionava. Se houver um bloqueio sem solução, a mudança para aqui.
4. Você vê o que será enviado e autoriza o agente a enviar a versão e abrir o PR, o pedido para juntar essa mudança à principal.
5. O agente confere os testes do GitHub e mostra a prova, o risco e como voltar atrás. Você pode pedir uma demonstração.
6. Você responde "pode juntar o PR 12 à principal", "quero ajustar o resultado" ou "deixa para depois".
7. Com o seu sim e as verificações em dia, o agente junta a versão conferida e confirma o que entrou. Se isso também publicar o produto, ele precisa avisar e obter autorização para esse efeito antes.

**Quem aprova no GitHub?** Se o agente abrir o PR com a conta do dono do projeto, ele é o autor e [não pode aprovar formalmente o próprio PR](https://docs.github.com/en/pull-requests/how-tos/review-pull-requests/approving-a-pull-request-with-required-reviews). O sim no chat autoriza a ação de juntar. Quando as regras permitem, o autor pode fazer o merge sem esse voto formal. Se faltar uma aprovação obrigatória de terceiro, o agente para. O parecer de um agente local não vale como voto na plataforma.

## 6. Riscos e limites

- **Revisão indisponível.** Se GP-02 for zero, respeitar a restrição. Usar outra sessão de revisão autorizada ou declarar autorrevisão onde o perfil aceitar. STANDARD mantém revisão e CI. CRITICAL mantém aprovações separadas. Se faltar uma exigência, bloquear. *(Proposta superada: a regra final exige [revisão independente](../../../skills/start/references/revisao-e-integracao.md) em qualquer perfil, sem autorrevisão.)*
- **Versão diferente da demonstrada.** Conferir o identificador do commit na hora de integrar. A [opção de conferência da versão proposta](https://cli.github.com/manual/gh_pr_merge) protege a ponta da branch. Conferir a base separadamente. Evitar merge automático e atalhos administrativos.
- **Exposição indevida.** Revisar também a memória e o histórico incluídos no envio. Compartilhar só evidência adequada ao destino. Se o material for privado, parar antes de publicar.
- **Burocracia.** Deixar de fora Issues, documento de TDD, percentual universal de cobertura, robô obrigatório, PR por ajuste visual e instalações automáticas. Um PR grande demais para explicar em uma demonstração pede divisão.
- **Validação pendente.** Antes de adotar, simular um LITE de texto, um FULL de cálculo com sugestão não bloqueante e um FULL com falha persistente. Esperar, respectivamente, commit direto, revisão encerrada sem nova rodada e bloqueio sem merge. Nenhum desses fluxos foi executado nesta análise.

## 7. Diferenças entre a cópia de trabalho e a pública

Em 21/12/2026, comparei os caminhos e identificadores de conteúdo dos arquivos versionados em `skills/start/` por leitura da árvore Git da cópia de trabalho e da [árvore pública fixada](https://github.com/ba-lison/.Start/tree/8ecb82f19bea5984d0b8aa9b43a4b77256545c15/skills/start) via `gh api`. Conferi linha a linha os dois arquivos diferentes. São 24 arquivos de cada lado, 22 idênticos e nenhum exclusivo. Todos os modelos coincidem.

| Arquivo | Cópia de trabalho `3fe109a` | Público `8ecb82f` |
|---|---|---|
| [SKILL.md](https://github.com/ba-lison/.Start/blob/8ecb82f19bea5984d0b8aa9b43a4b77256545c15/skills/start/SKILL.md#L66) | Linha 66, GF-06. O usuário define o escopo e o agente decide a implementação dentro dos limites. | Linha 66. Reserva também arquitetura, dados, interfaces e dependências ao usuário. |
| [references/guardrails-e-decisoes.md](https://github.com/ba-lison/.Start/blob/8ecb82f19bea5984d0b8aa9b43a4b77256545c15/skills/start/references/guardrails-e-decisoes.md#L7-L28) | Linhas 7–20. D-01 e D-12 pedem esclarecimento do que não se pode inferir. Omite D-02, D-03, D-04 e D-08. Delega alternativas técnicas dentro do escopo. | Linhas 7–28. Exige confirmação de escopo, inferências do legado, arquitetura e dados, interfaces, dependências e escolhas técnicas relevantes. Só dispensa consulta para detalhe interno dentro do escopo, já convencional, sem efeito externo e reversível sem custo. |

As duas cópias continuam como estavam. A proposta segue a divisão de responsabilidades da v4 de trabalho.
