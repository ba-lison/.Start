# Revisão e integração

Leia antes de entregar em qualquer trilho e ao retomar um PR. Este arquivo é a única fonte do ciclo de entrega. Os outros arquivos apontam para cá.

## 1. Papéis

- **Coordenador:** a conversa com a pessoa. Faz a conversa inicial, mantém `.memory/`, publica pelos auxiliares, explica o resultado e faz o merge.
- **A, quem constrói:** o coordenador ou um auxiliar.
- **B, quem testa:** outro agente, em sessão limpa, que não construiu nada nessa entrega.
- **C, quem corrige, e D, quem testa de novo:** agentes que ainda não participaram do PR. Cada rodada nova usa um par novo.

Para testar, prefira outro fabricante autorizado. Se só houver um modelo, outra sessão limpa dele vale, e o parecer declara "teste mais fraco, mesmo modelo". Não envie dados a um provedor sem permissão. Quem constrói pode rodar os próprios testes, mas isso não substitui o teste de B (GF-14).

## 2. Ciclo da entrega

1. **Branch.** Antes de editar qualquer arquivo, inclusive `.memory/`, crie a branch da entrega a partir da principal atualizada (GP-07). Nada vai direto para a principal. Em repositório sem nenhum commit, crie antes a principal com um commit vazio.
2. **A constrói e abre o PR.** Faz a mudança com a prova de GF-04, faz os commits (GF-11), envia só essa branch, abre o PR para a principal e registra no handoff a branch, a base e o número do PR. A descrição diz, em linguagem simples, o que muda, como testar, os riscos e como voltar atrás. Antes de enviar, confira todo o conteúdo publicado, inclusive memória e histórico (GF-03). Sem GitHub, a branch local faz o papel do PR, e o handoff, o dos comentários.
3. **B testa de verdade.** Recebe só o PR ou a branch, os critérios combinados e as provas de A. Não muda o código: testa numa cópia descartável (outra worktree ou clone temporário), roda o que for preciso e confere o resultado que a pessoa pediu. Exemplo: clicar em Detalhes e ver a página do item certo, e não só confirmar que o clique disparou. Escreve o parecer no PR (seção 3).
4. **APROVADO.** Siga a seção 4.
5. **REPROVADO.** O parecer diz o que falhou e como reproduzir. C corrige no mesmo PR, com commits novos na mesma branch, sem push forçado. D testa a versão nova e escreve outro parecer. Repita com um par novo até aprovar ou acabar o limite (seção 5).
6. **INCOMPLETO.** Faltou ambiente, acesso ou material. Não gasta rodada. Resolva o que faltou e peça novo teste. Se depender da pessoa (senha, acesso, custo), pare e explique.

Com auxiliares (`GP-02 = sim`), o coordenador abre cada papel pelo [contrato](contrato-subagente.md), faz os commits e envios do auxiliar e publica o parecer no PR sem mudar o texto. Sem auxiliares, siga a seção 6.

## 3. Parecer

Use o formato do [contrato de teste](contrato-subagente.md). O parecer vai como comentário no PR. Com uma conta só, o GitHub não deixa aprovar o próprio PR, então o resultado fica escrito no comentário, e isso basta para este fluxo. Sem GitHub, ou se não conseguir comentar, quem testa grava o parecer completo em `.memory/_rascunho/PARECER_r<n>.md` na pasta do projeto, fora da cópia de teste e sem commit. O coordenador publica esse texto sem mudança: no PR ou, sem GitHub, no handoff da branch, num commit só com o parecer e o estado.

Gravidade pela percepção da pessoa:
- **Grave:** percebe em um segundo de uso. Reprova.
- **Médio** (aparece prestando atenção) e **menor** (só comparando lado a lado): viram pendência, a não ser que violem um critério combinado ou causem regressão, risco concreto, mudança fora do escopo ou falta de prova obrigatória. Nesses casos, reprovam. Exemplo: um arredondamento discreto que muda o total contratado reprova; espaçamento sem efeito no combinado não reprova.
- Falha sem sinal visual, como exposição de dados, pode ser grave pelo efeito. Indique o cenário e a prova técnica.

Pendência anota-se uma vez em `.memory/TASKS/PENDENCIAS_FUTURAS.md` (FULL) ou em `.memory/00_INDEX.md` (LITE). Achado refutado ou duplicado leva motivo curto e sai. Zero bloqueios aprova; não peça outra passada só por sugestões. Issue só para bug ou tarefa fora do escopo do PR, e só se a pessoa quiser. Problema do PR fica no PR.

## 4. Merge (GF-13)

1. Com o parecer APROVADO, mostre o [resumo de entrega](../templates/full/DELIVERY.md) com o número do PR e pergunte "Posso fazer o merge?". O merge sempre pergunta. Antes, confira se ele dispara sozinho um efeito externo, como publicar para clientes por uma automação de deploy. Se dispara, a pergunta diz isso com clareza, e o mesmo sim cobre os dois. Se não couber em linguagem simples, divida a entrega.
2. Com o sim, confira logo antes do merge: depois do commit aprovado só entraram os registros do próprio parecer e do estado (`git diff <aprovado> <atual>`); a principal atualizada não avançou desde a base do parecer (`git merge-base <principal> <atual>`); o destino é o combinado; não há conflito; as verificações obrigatórias passaram; os efeitos do merge são os citados na pergunta. Respeite as proteções existentes e nunca as contorne.
3. Se algo mudou, não junte. Código, outro arquivo do produto ou outra mudança em `.memory/` (por exemplo, um critério em `DECISIONS.md`) fazem uma versão nova, testada na rodada seguinte. Se só a principal avançou, traga-a para a branch com merge, sem push forçado, e peça novo teste da versão atualizada. Sem conflito, esse teste não gasta rodada, porque a entrega não mudou. Com conflito, resolvê-lo é correção e conta como rodada. Com o novo APROVADO, pergunte de novo.
4. Junte só o commit conferido: `gh pr merge <n> --match-head-commit <sha>`, com o método que o repositório aceita (`--merge`, `--squash` ou `--rebase`). Se o PR mudou depois da conferência, o comando falha: volte ao item 2. Sem GitHub, `git merge --no-ff <sha>` na principal.
5. Confirme: com GitHub, `gh pr view <n> --json state` mostra `MERGED`, em qualquer método. Sem GitHub, `git merge-base --is-ancestor <sha> <principal>` sai com 0. Conte à pessoa o que mudou.

O número do PR e o commit aprovado ficam no handoff, dentro da branch, antes do merge. O merge fica registrado no Git e no PR. Não escreva na principal depois dele.

`GP-13` (merge sem perguntar) foi aposentado na 5.1. O ID fica reservado como histórico, e uma autorização antiga não vale. Não ligue fila de merge automático na plataforma.

## 5. Limite de rodadas (GF-09)

Uma rodada é uma versão construída ou corrigida mais o teste independente dela. A rodada 1 é A e B. Mostre `Rodada n/<GP-04>`. Não zere a contagem por achado, agente, chat ou commit. Esperar resposta ou teste remoto (`PAUSED`) não gasta rodada, nem o novo teste só por avanço da principal (seção 4).

- Erro repetido não encerra o ciclo antes do limite, porque o agente novo é a hipótese nova. Se quem constrói ou corrige não consegue fazer a própria prova passar e repete o erro sem hipótese nova, encerra a rodada como REPROVADO e conta o que tentou.
- Risco grave, segurança ou falta de permissão param na hora, sem esperar o limite.
- Acabou o limite sem aprovação: marque `BLOCKED`, [registre o bloqueio](../templates/core/BLOQUEIO.md) e explique em português simples o que falhou, o que foi tentado e o que está preservado (branch, PR aberto, nada revertido). Ofereça opções, como mais rodadas, reduzir o pedido ou pausar. Nunca peça rodadas extras antes disso. Sem merge.

## 6. Sem auxiliares

Com `GP-02 = nao`, ou se a ferramenta não abrir outra sessão, cada papel roda numa conversa nova, sem histórico, aberta pela pessoa na pasta do projeto. Dê uma frase curta para colar: "/start teste o PR 12" ou "/start corrija o PR 12" (no Codex, `$start`). Sem GitHub, cite a branch: "/start teste a branch `corrige-detalhes`" ou "/start corrija a branch `corrige-detalhes`". O `/start` aciona a skill mesmo antes de a principal ter `.memory/`. A conversa nova faz o papel inteiro e acha o resto no PR e na branch. Quem testa grava o parecer como na seção 3. Quem corrige parte do último parecer, faz os commits na branch da entrega, envia a branch quando há GitHub e anota no handoff a rodada e o commit novo. Enquanto isso, use `PAUSED`. Quando a pessoa voltar, leia o PR, o handoff ou o arquivo do parecer, publique o parecer local como na seção 3 e siga o ciclo. Sem nenhuma sessão independente possível, `BLOCKED`.

## 7. Retomada e proteção da principal

Ao retomar, confira no Git e no PR a branch, a versão, o último parecer e o saldo de rodadas. PR fechado sem merge não libera a próxima entrega. Não repita envio nem merge.

Não exija token manual, segunda conta nem configuração. Em repositório público, ofereça uma vez, na conversa inicial, a regra que obriga PR na principal com 0 aprovações. Lá ela é gratuita e só entra com o sim da pessoa. Não ofereça onde o plano não inclui o recurso e nunca sugira tornar um projeto público para ganhá-lo.
