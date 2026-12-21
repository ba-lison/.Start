<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/readme/capa-escuro.png">
  <img src="assets/readme/capa-claro.png" alt=".Start" width="100%">
</picture>

<h1 align="center">.Start</h1>

<p align="center">Peça software em português, sem precisar ler código. Um agente constrói, outro confere e você recebe a explicação em linguagem simples.</p>

<p align="center">
  <img alt="formato: skill" src="https://img.shields.io/badge/formato-skill-16295C?style=flat-square&amp;labelColor=131721">
  <img alt="idioma: pt-BR" src="https://img.shields.io/badge/idioma-pt--BR-16295C?style=flat-square&amp;labelColor=131721">
  <a href="https://github.com/ba-lison/.Start/blob/main/LICENSE"><img alt="licença: MIT" src="https://img.shields.io/badge/licen%C3%A7a-MIT-16295C?style=flat-square&amp;labelColor=131721"></a>
</p>

<p align="center">
  <a href="#comece-agora">Começar a usar</a> &nbsp; / &nbsp;
  <a href="#demonstração-e-recursos">Ver recursos</a> &nbsp; / &nbsp;
  <a href="#documentação-e-ajuda">Documentação</a>
</p>

---

## O problema

Você sabe o que o programa precisa fazer. Pede a um agente de IA, ele escreve o código e começam as dúvidas:

- A conversa nova não lembra o que foi combinado, e você explica tudo de novo.
- Ele tenta consertar, erra, tenta outra vez, e ninguém diz quando parar.
- Quem escreveu o código é o mesmo que diz que está certo.
- Você não sabe revisar código, então pode ficar difícil conferir.
- A mudança entra no programa antes de outra pessoa ou agente olhar.

## O que o .Start resolve

O .Start é uma skill (um conjunto de instruções que o agente segue) para quem não programa e quer construir o próprio software.

Você decide o que o produto faz. O agente cuida das escolhas técnicas, mostra como comprovou o resultado e, por padrão, não exige que você leia código nem use o terminal no dia a dia. Quando voltar ao projeto, ele retoma do que ficou registrado. O .Start orienta o agente a parar e perguntar quando esgota as tentativas ou encontra um bloqueio.

## Como resolve

O combinado fica na pasta <code>.memory/</code>, dentro do seu projeto. Antes de continuar, o agente lê essa memória e confere o estado real dos arquivos. Trabalho pequeno e de baixo risco vai pelo <code>LITE</code>. Produto com várias partes vai pelo <code>FULL</code>, dividido em etapas.

Antes de a mudança entrar no programa:

- Quem executa não revisa. Outro agente, numa conversa limpa, recebe só a mudança, os critérios e as provas. Se for o mesmo modelo de IA, o resumo avisa que a revisão é mais fraca. Sem revisor independente, a entrega para.
- Juntar é levar a mudança para a versão principal do programa. Por padrão, o agente conta o que fez, como conferiu, o que o revisor achou e o que fazer se der problema, e pede o seu sim. No trabalho pequeno salvo direto na versão principal, o resumo chega depois.
- Juntar sem novo pedido vem desligado. Se você autorizar antes, dizendo para quais entregas vale (opção <code>GP-13</code>), o agente aceita o pedido para juntar a mudança (PR) e envia o resumo logo depois.

Durante o trabalho, são no máximo três tentativas com verificação por objetivo. Se o mesmo erro voltar sem uma ideia nova, o agente para antes. Em cálculo, regra de negócio ou erro que dá para reproduzir, quando o teste roda de forma confiável, ele escreve o teste primeiro e o vê falhar antes de fazer a solução. O nome disso é TDD.

No <code>FULL</code> com GitHub, o agente recomenda um PR por Sprint (um bloco curto de trabalho). A entrega também pode ser por tarefa, conforme o combinado. No <code>LITE</code>, a mudança revisada vai direto para a versão principal quando o projeto permite.

O padrão é você decidir pelo resultado. Se quiser revisar o código, o agente entrega também a diferença e os testes. A revisão independente vale nos dois casos.

## Comece agora

1. **Instale a skill.** No terminal, tendo o Node.js com npm/npx disponível ([baixe o Node.js na página oficial](https://nodejs.org/pt-br/download)):

       npx skills add ba-lison/.Start

2. **Abra a pasta do projeto no seu agente** e digite <code>/start</code> (no Codex, <code>$start</code>). Pode ser uma pasta vazia.
3. **Conte o que você quer com um exemplo do resultado.** Assim:

   > Quero um programa que some as medidas que eu digitar. Com 1.200 mm e 800 mm, tem que mostrar 2,00 m.

Antes de criar ou alterar qualquer arquivo, o agente lê o que existe, recomenda um trilho e espera a sua confirmação.

## Demonstração e recursos

### Dois trilhos

| Trilha | Indicada para | Memória do projeto |
| --- | --- | --- |
| **LITE** | Trabalho pequeno e de baixo risco: texto, script curto, protótipo. | Três arquivos: <code>00_INDEX.md</code>, <code>DECISIONS.md</code> e <code>HANDOFF.md</code>. |
| **FULL** | Produtos com vários módulos, entregas que dependem umas das outras ou operação de maior risco. | Requisitos (PRD), desenho técnico (SDD), plano, tarefas e provas, criados conforme a necessidade. |

### Como uma entrega termina

1. **Você combina o resultado**, por exemplo: “ao somar 1.200 mm e 800 mm, mostrar 2,00 m”.
2. **O agente constrói e comprova.** A prova muda com o tipo de mudança:

   | Tipo de mudança | Como é comprovada |
   | --- | --- |
   | Regra de negócio, cálculo, API ou erro que dá para reproduzir | Quando há execução confiável do teste, ele é escrito antes do código (TDD): primeiro falha, depois passa. |
   | Texto, documentação ou aparência | Conferência contra o combinado, exemplos executados ou a tela. |
   | Integração com programa de CAD | Aplicativo, versão, desenho de referência, ação e resultado observado. |

3. **Outro agente revisa** e classifica cada achado por quanto a pessoa percebe:

   | Gravidade | Quando aparece | O que acontece |
   | --- | --- | --- |
   | **Grave** | Em um segundo de uso. | Bloqueia a entrega. |
   | **Médio** | Prestando atenção. | Fica anotado para depois. |
   | **Menor** | Só comparando lado a lado. | Fica anotado para depois. |

   Um achado médio ou menor também bloqueia quando descumpre o que foi combinado ou cria risco.

4. **Você recebe a explicação.** Exemplo ilustrativo, tirado da [simulação em papel](https://github.com/ba-lison/.Start/blob/main/docs/pesquisas/05-revisao-v5/SIMULACAO-START-V5.md):

   > **O que foi feito:** a soma agora aparece em metros.<br>
   > **Como conferi:** somei 1.200 mm e 800 mm e a tela mostrou 2,00 m.<br>
   > **O revisor achou:** um detalhe menor de espaçamento, guardado para depois.<br>
   > **Se der problema:** podemos voltar à versão anterior sem alterar os desenhos.<br>
   > **Posso juntar?**

### Fluxo de entrada

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/readme/fluxo-escuro.png">
  <img alt="Diagrama de cinco passos em sequência: diagnóstico só de leitura, escolha do trilho LITE ou FULL, prova, revisão por outro agente e explicação em linguagem simples. As condições de LITE, FULL e rodadas estão na lista abaixo." src="assets/readme/fluxo-claro.png" width="100%">
</picture>

1. **Diagnóstico:** só leitura, antes de mudar algo.
2. **Trilho:** LITE ou FULL, conforme o risco.
3. **Prova:** teste, conferência ou tela.
4. **Revisão:** outro agente, em sessão limpa.
5. **Explicação:** em linguagem simples.

- **LITE:** salvar a mudança na versão principal, quando permitido.
- **FULL:** com GitHub, o agente recomenda um PR por Sprint curta, mas a entrega também pode ser por tarefa, conforme o combinado; sem GitHub, juntar a mudança no computador, com o seu sim.
- **Rodadas:** no máximo três por objetivo; depois o agente para e pergunta.

Os modos de entrada cobrem projeto novo (<code>NOVO</code>), código existente sem memória (<code>ADOTAR</code>), projeto com <code>.memory/</code> ativa (<code>CONTINUAR</code>) e estruturas anteriores (<code>MIGRAR</code>, incluindo a v4). Em cada caso, o agente lê só os arquivos de apoio daquele momento.

## Começar a usar

### Outras formas de instalar

Os três passos rápidos estão em [Comece agora](#comece-agora). Também dá para copiar a pasta <code>skills/start</code> para o diretório de skills do agente. O [guia de uso](https://github.com/ba-lison/.Start/blob/main/docs/COMO-USAR.md) mostra os caminhos para Claude Code, Codex, Cursor, Antigravity/Gemini e OpenCode, incluindo o compartilhamento por <code>.agents/skills</code>.

### Projetos que já existem

Em linguagem natural, também é possível pedir para iniciar ou continuar um projeto com a skill. Ao adotar um código existente, o agente inspeciona o código, as instruções e o estado do Git. Ao continuar, confere o repositório e o último registro de passagem. Vindo da v4, mostra lado a lado as regras que mudam e só migra com a sua aprovação.

O .Start orienta o agente. Ele não isola arquivos nem cria uma barreira técnica contra alterações: permissões e proteções continuam dependendo do ambiente usado.

## Documentação e ajuda

### Guias e referências

- [Instalação, uso e convivência com workspaces](https://github.com/ba-lison/.Start/blob/main/docs/COMO-USAR.md)
- [Instruções principais da skill](https://github.com/ba-lison/.Start/blob/main/skills/start/SKILL.md)
- [Modos de entrada](https://github.com/ba-lison/.Start/blob/main/skills/start/references/modos-entrada.md)
- [Guardrails e decisões](https://github.com/ba-lison/.Start/blob/main/skills/start/references/guardrails-e-decisoes.md)
- [Etapas do trilho FULL](https://github.com/ba-lison/.Start/blob/main/skills/start/references/fases-full.md)
- [Revisão e integração](https://github.com/ba-lison/.Start/blob/main/skills/start/references/revisao-e-integracao.md)
- [Exemplo de memória FULL preenchida](https://github.com/ba-lison/.Start/blob/main/docs/exemplos/full-sdd/README.md)
- [Biblioteca de pesquisas](https://github.com/ba-lison/.Start/blob/main/docs/pesquisas/README.md)

Os materiais de pesquisa mantêm as fontes consultadas para fundamentar as regras. Para relatar um problema ou sugerir uma melhoria, use as issues do repositório: https://github.com/ba-lison/.Start/issues.

### Dúvidas

**Preciso saber programar?** Não. Você precisa dizer o que espera ver e experimentar o resultado.

**Preciso de GitHub?** Não. Sem ele, o trabalho fica em commits e branches no seu computador. Envio, PR, publicação e instalação de dependências só acontecem com a sua autorização.

**E se minha ferramenta não abrir um segundo agente?** O agente entrega um texto para você colar em uma conversa nova e trazer a resposta. Sem revisão independente, a entrega não entra.

**A v5 já foi usada em um projeto real?** Não há uso registrado. Antes da publicação, ela passou por [revisão por leitura e simulação em papel](https://github.com/ba-lison/.Start/tree/main/docs/pesquisas/05-revisao-v5). Comece por um projeto pequeno; a revisão por agente tem limites e experimentar o produto continua valendo.

### Créditos e materiais de terceiros

Os materiais de pesquisa mantêm a atribuição a seus autores e fontes originais. A escala de gravidade por percepção foi inspirada em [viktorkav/templo-do-veu](https://github.com/viktorkav/templo-do-veu) (MIT).

## Autoria e licença

Desenvolvido por [Alison Cruz](https://github.com/ba-lison) · **BALISON**.

Distribuído sob a [licença MIT](LICENSE).

---

<p align="center">
  <a href="https://github.com/ba-lison">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/readme/assinatura-escuro.svg">
      <img src="assets/readme/assinatura-claro.svg" alt="Alison · BALISON" width="280">
    </picture>
  </a>
  <br>
  <sub>Tecnologia com traço humano.</sub>
</p>
