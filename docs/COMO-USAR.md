# Como usar o `.Start` (v5.0.0)

> Versão atual: `5.0.0` (skill agnóstica em `skills/start/`). As versões anteriores estão nas tags Git `v4.0.0` (skill) e `v3.0.0` (pasta `.start/`).

## O que mudou na v5.0 para quem usa

A v5 é feita para quem não tem experiência em programação. Você diz o resultado que espera; o agente cuida das escolhas técnicas.

- **Perfil.** No primeiro contato, o agente pergunta se você também quer revisar o código (a revisão por outro agente acontece sempre). O padrão é não desenvolvedor: ninguém pede que você leia código. No perfil desenvolvedor, você recebe também a diferença e os testes.
- **Quem executa não revisa.** Outro agente, em sessão limpa, confere cada entrega. Se a ferramenta não abrir outra sessão, o agente entrega um texto para você colar em uma conversa nova. Sem revisor independente, a entrega para.
- **Explicação antes de juntar.** Por padrão, o agente conta o que foi feito, como conferiu, o que o revisor achou e o que fazer se der problema, e pede o seu sim. No commit direto, o resumo chega depois, com o resultado. O merge automático de PR vem desligado; se você o autorizar antes, com escopo definido (`GP-13`), o agente junta o PR sem novo pedido e envia o resumo logo depois.
- **Prova por tipo de mudança.** Cálculo, regra de negócio, API e erro reproduzível usam teste antes do código (TDD) quando há execução confiável do teste. Texto e aparência são conferidos direto. Integração com CAD registra aplicativo, desenho de referência e resultado.
- **Entrega por trilho.** No `LITE`, commit direto na versão principal quando permitido. No `FULL` com GitHub, o agente recomenda um pedido de integração (PR) por Sprint curta, e a entrega também pode ser por tarefa, conforme o combinado; sem GitHub, o padrão é uma branch separada até a revisão, com merge local após o seu sim; se a entrega for por tarefa direto na versão principal, cada tarefa é revisada antes do commit e o resumo chega depois.
- **Gravidade dos achados.** Grave (percebe em um segundo de uso) bloqueia. Médio (prestando atenção) e menor (só comparando) ficam anotados, a não ser que descumpram o combinado ou criem risco. São no máximo três rodadas por objetivo.

Vindo da v4: ao abrir o projeto, o agente entra no modo `MIGRAR`, mostra as regras lado a lado e só grava depois da sua aprovação.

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
| Pasta limpa | **`NOVO`** | Recomenda `LITE` ou `FULL`, pergunta se você quer revisar o código, confirma as regras em 1 bloco e cria `.memory/` + `AGENTS.md` |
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
