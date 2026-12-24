# Como usar o `.Start` (v5.1.0)

> Versão atual: `5.1.0` (skill agnóstica em `skills/start/`). As versões anteriores estão nas tags Git `v5.0.0`, `v4.0.0` (skill) e `v3.0.0` (pasta `.start/`).

## Como uma entrega acontece na v5.1

A v5 é feita para quem não tem experiência em programação. Você diz o resultado que espera; o agente cuida das escolhas técnicas.

- **Uma conversa inicial.** O agente combina o que será feito e como vai testar, quantas rodadas de correção cabem (sugere 3, aceita qualquer número inteiro a partir de 1: 1, 2, 3...) e se pode abrir outros agentes sozinho. Diz também o que vai enviar, para onde, se o repositório é público e se o envio dispara algo fora dele. Se o envio publicar para clientes ou custar dinheiro, pede um sim só para isso. Pergunta também se você quer ver o código. O padrão é não desenvolvedor: ninguém pede que você leia código.
- **Branch e PR sempre.** No `LITE` e no `FULL`, o agente trabalha numa branch separada e abre um PR. Nada vai direto para a versão principal, nem a memória `.memory/`. Sem GitHub, o mesmo fluxo roda numa branch no computador.
- **Quem executa não confere.** Outro agente, em sessão limpa, testa de verdade sem mudar o código e escreve o parecer no PR, com versão, passos, esperado, observado e o resultado (`APROVADO`, `REPROVADO` ou `INCOMPLETO`). Com uma conta só no GitHub, o parecer fica como comentário, porque o GitHub não deixa aprovar o próprio PR.
- **Reprovou.** Um agente novo corrige no mesmo PR e outro novo testa, até aprovar ou acabar o limite. Acabou o limite: o agente para e explica o que falhou, o que foi tentado e o que ficou guardado, com opções. Se quem constrói não consegue fazer a própria prova passar, isso não gasta rodada e essa versão não vira commit nem é enviada: fica só nos arquivos da pasta do projeto, com o que foi tentado anotado. Um agente novo continua dali, depois de perguntar se você mexeu nesses arquivos, e se ele também não conseguir, o agente para, explica e não apaga nada. Cada teste gera o seu parecer, e vale o mais recente da versão atual.
- **Sem agentes auxiliares.** Se você preferir, o agente passa uma frase curta, como "/start revise o PR 12", para você colar numa conversa nova.
- **Um pedido no fim.** Com o parecer aprovado, o agente explica o resultado e pergunta "Posso fazer o merge?". Ele ainda para antes de gastar dinheiro, mexer com senha ou segurança, apagar, mover ou substituir algo que já era seu, publicar para clientes, instalar algo não combinado ou mudar o pedido. O merge sempre pede o seu sim. Se o merge também publicar algo, a pergunta diz isso. Se a versão principal mudou depois do teste, o agente atualiza a branch e pede um novo teste antes de juntar. Se não houver como voltar atrás, ele não junta e explica. Entre a última conferência e o merge, outro commit ainda pode entrar na versão principal; o agente confere depois e, se entrou, pede um teste dela.
- **Prova por tipo de mudança.** Cálculo, regra de negócio, API e erro reproduzível usam teste antes do código (TDD) quando há execução confiável do teste. Texto e aparência são conferidos direto. Integração com CAD registra aplicativo, desenho de referência e resultado.
- **O que reprova.** Problema grave no uso normal reprova. Mudança fora do pedido e falta de prova obrigatória também. Médio (prestando atenção) e menor (só comparando) ficam anotados, a não ser que descumpram o combinado, quebrem algo que já funcionava ou criem risco. Caso raro também fica anotado e não segura o merge, a não ser que o teste prove um estrago sem volta, como apagar um arquivo ou vazar uma senha.

Vindo da 5.0: na primeira conversa, o agente mostra o que muda e pede um sim antes de atualizar as regras, sem perder decisões. Uma autorização antiga de merge sem perguntar (`GP-13`) deixa de valer. Vindo da v4: o agente entra no modo `MIGRAR`, mostra as regras lado a lado e só grava depois da sua aprovação.

---

## 1. Instalar a Skill

### Opção A — Instalação rápida via CLI (`skills`)
```bash
npx skills add ba-lison/.Start
```

### Opção B — Instalação manual agnóstica (Zero duplicação)
Copie `skills/start` para `.claude/skills/start` (no projeto ou na sua pasta global `~/.claude/skills/start`) e aponte `.agents/skills` para ela:

**Windows (PowerShell — sem Admin):**
```powershell
New-Item -ItemType Directory -Force -Path ".agents" | Out-Null
cmd /c mklink /J ".agents\skills" ".claude\skills"
```

**macOS / Linux:**
```bash
mkdir -p .agents && ln -s ../.claude/skills .agents/skills
```

*(Compatível com Claude Code, Codex, Cursor, Antigravity/Gemini, OpenCode e `Brain.OS`).*

---

## 2. Usar no Dia a Dia

Abra o agente na pasta do seu projeto de código e chame:

```text
/start
```
*(No Codex: `$start` · Ou em linguagem natural: `"Vamos iniciar este projeto com a skill start"` / `"Continue o projeto"`).*

O agente faz um diagnóstico **100% somente-leitura** antes de tocar em qualquer arquivo e detecta o cenário sozinho:

| Cenário encontrado | Modo | O que o agente faz |
| :--- | :--- | :--- |
| Pasta limpa | **`NOVO`** | Recomenda `LITE` ou `FULL`, combina tudo numa conversa e cria `.memory/` + `AGENTS.md` na branch da primeira entrega |
| Código existente sem `.memory/` | **`ADOTAR`** | Diagnostica stack, comandos reais, Git e riscos sem mexer no código existente |
| `.memory/` já ativa | **`CONTINUAR`** | Confere `git status`/`HEAD` contra o último handoff, retoma revisão ou PR pendente e anuncia a próxima entrega |
| Projeto antigo (v4, `.start/` v3 ou `docs/` v2) | **`MIGRAR`** | Mostra as diferenças, pede aprovação e migra sem apagar arquivos (cópias do formato antigo ficam preservadas) |

---

## 3. Skills Complementares Recomendadas (Uso Standalone)

A skill `start` funciona sozinha e pode ser combinada com estas duas skills abertas:

| Skill | Repositório | Como ajuda no fluxo do `.Start` |
| :--- | :--- | :--- |
| **Ponytail** | [`DietrichGebert/ponytail`](https://github.com/DietrichGebert/ponytail) | Mantém o agente em modo sênior enxuto: menor código que resolve o problema completo, zero abstração prematura e declaração explícita de riscos ao final de cada entrega. |
| **Graphify** | [`Graphify-Labs/graphify`](https://github.com/Graphify-Labs/graphify) | Mapeia relações e arquitetura de código via AST (`--no-viz`), para apoiar o diagnóstico somente-leitura no modo `ADOTAR` em repositórios médios e grandes. |

---

## 4. Convivência com `Brain.OS`

Se você usa o `Brain.OS` para organizar o workspace da empresa:
- `iniciar-brain` cuida da **raiz do cérebro/operação** (`_contexto/`, `marca/`, `_raw/`).
- `start` cuida da **engenharia dentro da pasta de cada projeto de código** (ex: `projetos/meu-produto/`). Se você chamar `/start` na raiz do cérebro por engano, a própria skill detecta e pergunta em qual subpasta de projeto deve iniciar.
