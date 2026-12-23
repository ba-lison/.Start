# HANDOFF — [UNIDADE]

> propósito: passagem de bastão verificável da unidade no trilho FULL (imutável após o merge da entrega)
> ler quando: abertura do próximo chat (junto com `git status` e `git log -n 3`)
> atualizar quando: fechamento da unidade (`DONE`, `PAUSED` ou `BLOCKED`)
> data: YYYY-MM-DD
> estado: [DONE | PAUSED | BLOCKED]
> branch: [branch]

## Resultado e Arquivos Tocados
- **Objetivo da unidade:** [1 linha]
- **O que foi entregue:** [resumo direto]
- **Arquivos criados/editados:** [lista de caminhos]

## Verificação Comprovada
- `[requisito e critério]` → [teste que falhou pelo motivo previsto e depois passou | prova direta e motivo] → [comando, resultado e limites]
- **Parecer:** [rodada n/GP-04 · teste k, quem testou, força do teste, versão e principal testadas, resultado e link no PR. Sem GitHub, o parecer aqui | previsto no fechamento]
- **Entrega:** [branch, base, destino, PR #n ou local, commit aprovado e próximo passo]

## Decisões e Pendências do Chat
- **Decisões registradas:** `[nenhuma | DEC-xxx]`
- **Pendências fora de escopo anotadas:** `[nenhuma | PEND-xxx]`

## Se `PAUSED` ou `BLOCKED` (Onde Parei & Contador de Rodadas)
- [passo, rodada n/GP-04, versão e motivo. Construção que não passou na própria prova: o que foi tentado]

## Próxima Unidade e Prompt de Retomada
- **Próxima unidade:** `[ID — arquivo]`

```text
Continue o projeto em modo CONTINUAR (skill `start`): leia `.memory/00_INDEX.md` e `.memory/TASKS/HANDOFF_[UNIDADE].md`, confira `git status`/`HEAD`, avise e siga a próxima unidade (`[PRÓXIMA_UNIDADE]`).
```
