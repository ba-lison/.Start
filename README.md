<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/readme/capa-escuro.png">
  <img src="assets/readme/capa-claro.png" alt=".Start: framework para o seu time de agentes de IA. Desenho à mão de uma pessoa trabalhando na prancheta e outra, separada, conferindo uma tela." width="100%">
</picture>

<h1 align="center">.Start</h1>

<p align="center">Uma skill que serve de framework para o seu time de agentes de IA. Com ela, você constrói software sem saber programar.</p>

<p align="center">
  <img alt="formato: skill" src="https://img.shields.io/badge/formato-skill-16295C?style=flat-square&amp;labelColor=131721">
  <a href="https://github.com/ba-lison/.Start/blob/main/LICENSE"><img alt="licença: MIT" src="https://img.shields.io/badge/licen%C3%A7a-MIT-16295C?style=flat-square&amp;labelColor=131721"></a>
</p>

<p align="center">
  <a href="#começar-a-usar">Começar a usar</a> &nbsp; / &nbsp;
  <a href="#demonstração-e-recursos">Recursos</a> &nbsp; / &nbsp;
  <a href="#documentação-e-ajuda">Documentação</a>
</p>

---

## Contexto

Na construção de software com um agente de IA, quem não programa pode se deparar com estas situações:

- Uma conversa nova pode não ter acesso ao que foi combinado anteriormente.
- Tentativas de correção podem se repetir sem um limite definido.
- O agente que escreve o código pode ser o mesmo que avalia o resultado.
- Conferir uma mudança pela leitura do código exige saber programar.
- Uma mudança pode entrar na versão principal do programa sem ter sido revisada.

## O que o .Start faz

O .Start é uma skill (um conjunto de instruções que o agente segue) para pessoas sem experiência em programação que constroem software com agentes de IA.

A pessoa decide o que o produto faz. O agente cuida das escolhas técnicas e mostra como o resultado foi comprovado. Por padrão, não é preciso ler código nem usar o terminal no dia a dia. Ao voltar a um projeto, o agente retoma do que ficou registrado. Quando as tentativas se esgotam ou há um bloqueio, as instruções mandam o agente parar e pedir uma decisão.

## Como funciona

O combinado fica na pasta <code>.memory/</code> do projeto. Antes de continuar, o agente lê essa memória e confere o estado dos arquivos. Trabalho pequeno e de baixo risco segue o trilho <code>LITE</code>. Produto com várias partes ou de risco maior segue o trilho <code>FULL</code>, dividido em etapas.

Na primeira conversa, você combina o que será feito, quantas rodadas de correção cabem (a sugestão é 3) e se o agente pode abrir outros agentes sozinho. Esse sim vale para criar uma branch (uma linha separada de trabalho), editar os arquivos combinados, salvar, enviar a branch, abrir o PR (o pedido para juntar a mudança à versão principal) e comentar e corrigir nele. Ele também diz o que vai enviar, para onde, se o repositório é público e se o envio dispara algo fora dele. Se o envio publicar para clientes ou custar dinheiro, pede um sim próprio antes. Depois disso, o normal é um único pedido, o do merge, que junta a mudança à versão principal.

Na entrega da mudança:

- O agente trabalha numa branch separada e abre um PR, no <code>LITE</code> e no <code>FULL</code>. Nada vai direto para a versão principal.
- Outro agente, numa conversa nova e sem o histórico, testa de verdade e escreve o parecer no PR: a versão testada, os passos, o esperado, o que apareceu e o resultado. Se os dois usam o mesmo modelo de IA, o parecer registra que o teste é mais fraco.
- Se o teste reprova, um terceiro agente corrige no mesmo PR e um quarto testa de novo, até aprovar ou acabar o limite combinado.
- Com o parecer aprovado, o agente explica o resultado em linguagem simples e pergunta se pode fazer o merge.

O agente ainda para e pergunta antes de gastar dinheiro, mexer com senha ou segurança, apagar, mover ou substituir algo que já era seu, publicar para clientes, instalar algo não combinado ou mudar o pedido. Se as rodadas acabam sem aprovação, ele para e explica o que falhou, o que foi tentado e o que ficou guardado. Em cálculo, regra de negócio ou erro que dá para reproduzir, quando o teste roda de forma confiável, ele é escrito antes da solução e precisa falhar primeiro. O nome disso é TDD.

No <code>FULL</code>, o padrão é um PR por Sprint (um bloco curto de trabalho), ou um por tarefa, conforme o combinado.

No perfil padrão, a pessoa decide pelo resultado. No perfil de desenvolvedor, o agente entrega também a diferença de código e os testes. O teste por outro agente vale nos dois perfis.

## Começar a usar

1. **Instalar a skill.** Requer Node.js com npm/npx disponível ([página oficial de download](https://nodejs.org/)). No terminal:

       npx skills add ba-lison/.Start

2. **Abrir a pasta do projeto no agente** e digitar <code>/start</code> (no Codex, <code>$start</code>). A pasta pode estar vazia.
3. **Descrever o que se quer com um exemplo do resultado.** Por exemplo:

   > Quero um programa que some as medidas que eu digitar. Com 1.200 mm e 800 mm, tem que mostrar 2,00 m.

Antes de criar ou alterar arquivos, o agente lê o que existe, recomenda um trilho, combina o pedido, as rodadas e os ajudantes e aguarda o seu sim.

### Outras formas de instalar

Também é possível copiar a pasta <code>skills/start</code> para o diretório de skills do agente. O [guia de uso](https://github.com/ba-lison/.Start/blob/main/docs/COMO-USAR.md) mostra os caminhos para Claude Code, Codex, Cursor, Antigravity/Gemini e OpenCode, incluindo o compartilhamento por <code>.agents/skills</code>.

### Projetos que já existem

Sem digitar o comando, também é possível pedir ao agente para iniciar ou continuar um projeto com a skill. Ao adotar um código existente, o agente inspeciona o código, as instruções e o estado do Git. Ao continuar, confere o repositório e o último registro de passagem. Vindo da v4, mostra lado a lado as regras que mudam e só migra com aprovação. Vindo da 5.0, mostra em poucas linhas o que muda e pede um sim.

O .Start orienta o agente. Ele não isola arquivos nem cria uma barreira técnica contra alterações: permissões e proteções continuam dependendo do ambiente usado.

## Demonstração e recursos

### Dois trilhos

| Trilho | Indicado para | Memória do projeto |
| --- | --- | --- |
| **LITE** | Trabalho pequeno e de baixo risco: texto, script curto, protótipo. | Três arquivos: <code>00_INDEX.md</code>, <code>DECISIONS.md</code> e <code>HANDOFF.md</code>. |
| **FULL** | Produtos com vários módulos, entregas que dependem umas das outras ou operação de maior risco. | Requisitos (PRD), desenho técnico (SDD), plano, tarefas e provas, criados conforme a necessidade. |

### Como uma entrega termina

1. **O resultado é combinado**, por exemplo: “ao clicar em Detalhes, abrir a página do item”.
2. **O agente constrói e comprova.** A prova muda com o tipo de mudança:

   | Tipo de mudança | Como é comprovada |
   | --- | --- |
   | Regra de negócio, cálculo, API ou erro que dá para reproduzir | Quando há execução confiável do teste, ele é escrito antes do código (TDD): primeiro falha, depois passa. |
   | Texto, documentação ou aparência | Conferência contra o combinado, exemplos executados ou a tela. |
   | Integração com programa de CAD | Aplicativo, versão, desenho de referência, ação e resultado observado. |

3. **Outro agente testa e escreve o parecer no PR.** Cada achado é classificado conforme o quanto a pessoa percebe:

   | Gravidade | Quando aparece | O que acontece |
   | --- | --- | --- |
   | **Grave** | Em um segundo de uso. | Reprova a entrega. |
   | **Médio** | Prestando atenção. | Fica anotado para depois. |
   | **Menor** | Só comparando lado a lado. | Fica anotado para depois. |

   Um achado médio ou menor também reprova quando descumpre o que foi combinado ou cria risco. Exemplo ilustrativo de parecer reprovado:

   > **Passos:** abrir a lista e clicar em Detalhes no item 12.<br>
   > **Esperado:** a página do item 12.<br>
   > **Observado:** a página do item 1.<br>
   > **Resultado:** REPROVADO.

   Um agente novo corrige no mesmo PR, e outro testa a versão nova.

4. **A pessoa recebe a explicação.** Exemplo ilustrativo, depois do parecer aprovado:

   > **O que foi feito:** o botão Detalhes agora abre a página do item.<br>
   > **Como foi testado:** outro agente clicou em Detalhes no item 12 e a página do item 12 abriu.<br>
   > **O que ficou para depois:** um detalhe menor de espaçamento no título.<br>
   > **Se der problema:** dá para desfazer o merge e voltar à versão anterior.<br>
   > **Posso fazer o merge?**

### Fluxo de uma entrega

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/readme/fluxo-escuro.png">
  <img alt="Diagrama do fluxo: conversa inicial, branch e PR, teste por outro agente e merge, que só acontece com parecer aprovado. Se o teste reprova, um agente novo corrige e a versão volta ao teste. A lista abaixo repete o conteúdo." src="assets/readme/fluxo-claro.png" width="100%">
</picture>

1. **Conversa inicial:** o pedido, como testar, as rodadas, os ajudantes e o que vai ser enviado.
2. **Branch e PR:** o trabalho fica fora da versão principal.
3. **Teste:** outro agente testa de verdade e escreve o parecer.
4. **Merge:** só com o parecer aprovado, o agente pergunta "Posso fazer o merge?". Se a versão principal mudou depois do teste, ele atualiza a branch e pede um novo teste antes.

Se o teste reprova, um agente novo corrige e a versão corrigida volta ao passo 3.

- **LITE e FULL:** toda mudança vai por branch separada e PR. Sem GitHub, a branch fica no computador. O merge só acontece com o seu sim.
- **FULL:** um PR por Sprint curta (padrão) ou por tarefa.
- **Rodadas:** você escolhe no início (a sugestão é 3). Se acabarem sem aprovação, o agente para e explica.

Os modos de entrada cobrem projeto novo (<code>NOVO</code>), código existente sem memória (<code>ADOTAR</code>), projeto com <code>.memory/</code> ativa (<code>CONTINUAR</code>) e estruturas anteriores (<code>MIGRAR</code>, incluindo a v4). Em cada caso, o agente lê só os arquivos de apoio daquele momento.

## Documentação e ajuda

### Guias e referências

- [Instalação, uso e convivência com workspaces](https://github.com/ba-lison/.Start/blob/main/docs/COMO-USAR.md)
- [Instruções principais da skill](https://github.com/ba-lison/.Start/blob/main/skills/start/SKILL.md)
- [Modos de entrada](https://github.com/ba-lison/.Start/blob/main/skills/start/references/modos-entrada.md)
- [Guardrails e decisões](https://github.com/ba-lison/.Start/blob/main/skills/start/references/guardrails-e-decisoes.md)
- [Etapas do trilho FULL](https://github.com/ba-lison/.Start/blob/main/skills/start/references/fases-full.md)
- [Revisão e integração](https://github.com/ba-lison/.Start/blob/main/skills/start/references/revisao-e-integracao.md)
- [Exemplo histórico de memória FULL (formato antigo, só como referência)](https://github.com/ba-lison/.Start/blob/main/docs/exemplos/full-sdd/README.md)
- [Biblioteca de pesquisas](https://github.com/ba-lison/.Start/blob/main/docs/pesquisas/README.md)

Os materiais de pesquisa mantêm as fontes consultadas para fundamentar as regras. Problemas e sugestões são registrados nas issues do repositório: https://github.com/ba-lison/.Start/issues.

### Dúvidas

**É preciso saber programar?** Não. A pessoa descreve o que espera ver e experimenta o resultado.

**É preciso ter GitHub?** Não. Sem ele, o mesmo fluxo roda no computador: a mudança fica numa branch, o parecer fica no registro de passagem e o merge acontece com o seu sim. Com GitHub, o agente usa o acesso ao GitHub que já funciona no seu computador, sem token manual, segunda conta nem configuração. Projeto só no computador não depende disso. Com uma conta só, o parecer fica como comentário no PR, porque o GitHub não deixa ninguém aprovar o próprio PR. Em repositório público, o agente pode oferecer a regra que obriga PR na versão principal. Lá ela é gratuita e só entra com o seu sim.

**E se eu não quiser que o agente abra outros agentes?** Ele passa uma frase curta, como “/start revise o PR 12”, para você colar numa conversa nova. Depois é só voltar à conversa principal. Sem teste por outro agente, a entrega não entra.

**A v5 foi usada em um projeto real?** Não há uso registrado. Antes da publicação, ela passou por [revisão por leitura e simulação em papel](https://github.com/ba-lison/.Start/tree/main/docs/pesquisas/05-revisao-v5). A revisão por agente tem limites, e o resultado ainda precisa ser experimentado.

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
