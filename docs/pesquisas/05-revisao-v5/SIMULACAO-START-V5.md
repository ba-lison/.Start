# .Start 5.0.0 — simulação em papel

> Simulação em papel feita durante a escrita da v5. Os caminhos partem de [`skills/start/`](../../../skills/start/SKILL.md).

Os cinco casos são hipotéticos. Nenhum produto foi alterado, testado, revisado por outro agente ou publicado para encenar esses exemplos. Os resultados, autorizações e números de PR abaixo são fictícios. As referências partem de `skills/start/`.

## A. LITE de texto com commit direto

| Passo | Resultado esperado | Regra e origem |
|---|---|---|
| 1 | A pessoa pede trocar "Gravar" por "Salvar" na ajuda. O agente verifica o Git e propõe LITE porque a mudança é pequena e sem lógica nova. | Passos 0 e 1, `SKILL.md:23-31` e `SKILL.md:41` |
| 2 | A pessoa prefere receber uma explicação. Aprova o texto, a prova e a gravação local. A principal permite commit direto. O índice registra `direta`, `nao_desenvolvedor` e automático desligado. | GP-05/07/11–13, `references/guardrails-e-decisoes.md:46-60` e `references/modos-entrada.md:10-17` |
| 3 | O agente confere a palavra na ajuda, compara com o botão e executa a checagem de documentação. O texto corresponde. Não cria teste artificial. | GF-04, `references/guardrails-e-decisoes.md:67` e `references/guardrails-e-decisoes.md:73-78` |
| 4 | Outro agente, em sessão limpa, recebe alteração, critério e prova. Lê e relata que nada impede a entrega. Se só houvesse o mesmo modelo, o relato indicaria revisão mais fraca. | GF-14, `references/revisao-e-integracao.md:7-10` e `references/contrato-subagente.md:53-63` |
| 5 | O responsável registra a prova no handoff e faz um commit local na `main`. Sem PR, envio ou nova lista. | GF-07/11, `SKILL.md:68` e `SKILL.md:73`, `references/modos-entrada.md:19-20` e `references/revisao-e-integracao.md:35` |
| 6 | O agente informa o resultado confirmado abaixo. Não pede permissão para juntar algo que já entrou. | GP-12, `templates/full/DELIVERY.md:26-41` e `references/revisao-e-integracao.md:35` |

> **O QUE FOI FEITO**
> Troquei "Gravar" por "Salvar" na ajuda.
>
> **COMO CONFERI**
> Comparei a instrução com o botão e conferi a página de ajuda.
>
> **O REVISOR ACHOU**
> Nenhum problema nessa alteração. A revisão por agente tem limites. Experimentar o produto continua valendo.
>
> **SE DER PROBLEMA**
> Se a palavra não combinar com o botão em outra tela, podemos restaurar o texto anterior.
>
> A alteração já está na versão principal deste computador. Nada foi enviado.

## B. FULL de cálculo com uma sugestão menor

| Passo | Resultado esperado | Regra e origem |
|---|---|---|
| 1 | Em produto com vários módulos, a pessoa prefere a explicação. O agente propõe FULL com PR por Sprint curta, abre uma branch local e mantém o merge automático desligado. | GP-07/11–13, `SKILL.md:42`, `references/guardrails-e-decisoes.md:48-58` e `references/fases-full.md:25-26` |
| 2 | A pessoa aprova as prioridades em ordem. Primeiro a exatidão, depois a aparência. O critério exige que 1.200 mm + 800 mm apareçam como 2,00 m, preservando entradas em metros. O plano liga esse critério à conversão e à prova na tela. | GF-06, `templates/full/PRD.md:14-18`, `references/fases-full.md:36-42` e `references/fases-full.md:50-62` |
| 3 | O teste reproduz o erro de escala antes da mudança. Após a correção, o teste mostra 2,00 m e o caso em metros continua certo. O agente confere quem usa a conversão, a tela, a compilação e os testes integrados. | GF-04, `references/guardrails-e-decisoes.md:68` e `references/guardrails-e-decisoes.md:75-77`, `references/fases-full.md:70-73` e `references/fases-full.md:81` |
| 4 | Rodada 1/3 da entrega. Um agente de outro fabricante, em sessão limpa, vê só a mudança, os critérios e as provas. Relata um achado **menor**. Lado a lado, o espaço antes de "m" na última linha é um pouco maior. O total e a leitura estão corretos. | GF-14, `references/contrato-subagente.md:53-63` e `references/revisao-e-integracao.md:7-19` |
| 5 | O responsável registra a sugestão uma vez em `.memory/TASKS/PENDENCIAS_FUTURAS.md`. Zero bloqueios. A revisão termina na rodada 1. Se o número fosse 2,01 m, mesmo uma diferença **média** bloquearia por violar o critério. | GF-08/09, `references/revisao-e-integracao.md:18-28` |
| 6 | O agente fecha o commit da Sprint, mostra destino e efeitos e recebe autorização específica para enviar e abrir o PR 12. A versão confere, os testes do repositório passam, não há conflito nem aprovação formal pendente. | GF-07/11/13, `references/fases-full.md:81-83` e `references/revisao-e-integracao.md:37-44` |
| 7 | O agente considera a mudança pronta e apresenta o bloco abaixo. O sim anterior não cobria juntar. | GP-12/13, `references/revisao-e-integracao.md:10` e `references/revisao-e-integracao.md:46`, `templates/full/DELIVERY.md:26-41` |
| 8 | A pessoa responde "Sim, pode juntar a correção 12 à versão principal". O agente reconfirma as versões, permissões e provas, junta e verifica a entrada na principal. Só então libera a próxima entrega. | GF-13, `references/revisao-e-integracao.md:39-50` e `references/fases-full.md:83` |

### O que a pessoa recebe no passo 7

> **O QUE FOI FEITO**
> A correção 12 faz a soma aparecer em metros na versão principal assim que você autorizar.
>
> **COMO CONFERI**
> Somei 1.200 mm e 800 mm. A tela mostrou 2,00 m. Repeti com 1,20 m e 0,80 m e obtive o mesmo total.
>
> **O REVISOR ACHOU**
> Um detalhe menor. Compare as duas últimas linhas do total. Na última, o espaço antes do "m" é um pouco maior. Guardei o ajuste para depois. A revisão por agente tem limites. Vale experimentar com suas medidas.
>
> **SE DER PROBLEMA**
> Se o total aparecer na escala errada, podemos voltar à versão anterior sem alterar os desenhos.
>
> **Posso juntar?**

## C. FULL com falha persistente

| Passo | Resultado esperado | Regra e origem |
|---|---|---|
| 1 | A entrega deve exportar todas as linhas visíveis, na mesma ordem. O limite aprovado é três. Mesmo com merge automático expressamente autorizado para esta entrega, as provas continuam obrigatórias. | GP-04/13, `references/guardrails-e-decisoes.md:45` e `references/guardrails-e-decisoes.md:54-57`, GF-13, `references/revisao-e-integracao.md:39-48` |
| 2 | Rodada 1/3. Ao comparar a prévia de três linhas com o arquivo de duas, o revisor independente aponta a última linha ausente. Achado grave e bloqueante. A evidência indica que a última linha ficou fora do intervalo. | GF-14 e GF-09, `references/revisao-e-integracao.md:7-9` e `references/revisao-e-integracao.md:14-24` |
| 3 | Rodada 2/3. O executor corrige o limite do intervalo e a prova ainda mostra duas linhas. O registro agora mostra três linhas lidas, mas duas após o filtro. Há hipótese nova verificável. Outro parecer em sessão limpa mantém o bloqueio e o mesmo contador. | GF-09, `references/revisao-e-integracao.md:14` e `references/revisao-e-integracao.md:29-30`, `references/guardrails-e-decisoes.md:82-84` |
| 4 | Rodada 3/3. O executor corrige o filtro. A prova mostra três linhas antes da gravação, mas apenas duas no arquivo. O revisor confirma a falha. Limite atingido, mesmo se houver outra hipótese. | GF-09, `SKILL.md:70-71` e `references/revisao-e-integracao.md:29-30` |
| 5 | O agente marca `BLOCKED`, registra as três tentativas em `.memory/TASKS/BLOQUEIO_BUILD001_S01_CLOSE.md` e oferece pausa ou redefinição do escopo. Preserva o trabalho. Sem quarto disparo, envio, PR ou merge. | GF-09/13, `references/guardrails-e-decisoes.md:85`, `templates/core/BLOQUEIO.md:9-24` e `references/revisao-e-integracao.md:41-48` |

Sem a nova evidência do passo 3, a repetição do erro sem hipótese nova encerraria a tentativa já na segunda rodada (GF-09, `SKILL.md:71`).

## D. FULL SIMPLE com branch local e sem GitHub

| Passo | Resultado esperado | Regra e origem |
|---|---|---|
| 1 | O projeto roda só neste computador. A pessoa aprova FULL SIMPLE com `GP-11 = direta` e `GP-07 = branch_por_sprint`. A Sprint começa em uma branch local separada da `main`. | GP-07/11, `references/guardrails-e-decisoes.md:48-56` e `references/fases-full.md:21-26` |
| 2 | A Sprint entrega um relatório em ordem de data. As provas incluem datas repetidas e virada do ano. O revisor independente confere a mudança e não encontra bloqueios. O responsável registra o parecer e fecha o commit local `C`. | GF-04/11/14, `references/fases-full.md:81-82` e `references/revisao-e-integracao.md:7-10` |
| 3 | O responsável confirma base, versão `C`, destino `main`, provas, ausência de conflitos e possibilidade de voltar atrás. O commit ainda está na branch. Nenhum PR é exigido. | GF-13, `references/revisao-e-integracao.md:35` e `references/revisao-e-integracao.md:39-44` |
| 4 | O resumo identifica a versão, como a ordem foi testada, o parecer e como voltar atrás. A pessoa responde "Sim, pode juntar a versão C à principal deste computador". Só então o agente reconfirma a base e a versão e faz o merge local de `C`. | GF-07/13, `SKILL.md:68`, `references/revisao-e-integracao.md:46-50` e `templates/full/DELIVERY.md:26-41` |
| 5 | A conferência hipotética `git merge-base --is-ancestor C main` retorna 0. A principal contém a versão revisada. Só agora a próxima Sprint é liberada, sem envio ou PR. | GF-13, `references/revisao-e-integracao.md:50-54` e `references/fases-full.md:83` |

## E. Parecer de Sprint com quatro achados

| Passo | Resultado esperado | Regra e origem |
|---|---|---|
| 1 | Com `GP-02 = 0`, o responsável entrega o contrato preenchido, a mudança, os critérios e as provas. A pessoa cola o bloco em outro chat autorizado, limpo e do mesmo modelo. A espera mantém a rodada 1/3. | GF-14, `references/revisao-e-integracao.md:8-9` e `references/revisao-e-integracao.md:56-60` |
| 2 | O revisor responde "Quatro achados, nenhum bloqueante. Revisão mais fraca, mesmo modelo. Detalhes em duas partes". O resumo cabe em GP-03 mesmo se configurado para 200 caracteres. | GF-10 e GP-03, `SKILL.md:72`, `references/guardrails-e-decisoes.md:44` e `references/contrato-subagente.md:62-63` |
| 3 | O revisor inclui as duas partes abaixo na mesma rodada. Se a pessoa trouxer só a primeira, o responsável pede a segunda. Não encerra com o resumo nem abre outra rodada. | GF-09/14, `references/revisao-e-integracao.md:9-14` e `references/contrato-subagente.md:62-63` |
| 4 | O responsável recebe o parecer completo e confere as provas. Os critérios exigem os totais corretos e todos os itens visíveis. As quatro sugestões preservam esses critérios. Registra cada uma uma vez na memória e encerra a revisão na rodada 1/3. | GF-08/09, `references/revisao-e-integracao.md:16-28` |

**Parecer simulado, parte 1/2**

1. **Médio, não bloqueia.** Na prévia, abra a ajuda da coluna "Total". A captura mostra que o texto repete o título antes da explicação. Exige leitura extra, mas a fórmula e o resultado estão corretos.
2. **Menor, não bloqueia.** Compare a primeira e a última linha na captura da tabela. A margem à esquerda varia dois pixels. Os valores permanecem inteiros e legíveis.

**Parecer simulado, parte 2/2**

3. **Médio, não bloqueia.** Na tela de impressão, leia o rodapé. A prévia mostra a data por extenso e a tabela usa números. O formato muda, mas é o mesmo dia e todos os itens aparecem.
4. **Menor, não bloqueia.** Compare os ícones de impressão da barra e do menu nas duas capturas. A espessura do traço varia um pouco. A função é reconhecível e as provas mostram a mesma saída.

## Verificações locais reais

O comando abaixo conferiu 31 links relativos nos arquivos Markdown da skill. Todos apontavam para arquivos existentes.

```powershell
$links = 0
Get-ChildItem -LiteralPath skills/start -Recurse -File -Filter '*.md' | ForEach-Object {
  $file = $_
  $body = Get-Content -LiteralPath $file.FullName -Raw -Encoding UTF8
  foreach ($m in [regex]::Matches($body, '\]\((?![a-z]+:|#)([^)#]+)(?:#[^)]*)?\)')) {
    $path = Join-Path $file.DirectoryName $m.Groups[1].Value
    if (!(Test-Path -LiteralPath $path -PathType Leaf)) { throw "Link inválido em $file para $path" }
    $links++
  }
}
"Links relativos válidos = $links"
```

Para conferir o conjunto da entrega contra a base anterior à análise, usei `git diff --stat 3fe109a` após incluir os arquivos novos no índice. Conferi também os espaços com `git diff --cached --check`. A simulação não substitui a revisão independente da skill.
