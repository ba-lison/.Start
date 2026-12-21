<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/readme/capa-escuro.png">
  <img src="assets/readme/capa-claro.png" alt=".Start" width="100%">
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

Na revisão e na entrega da mudança:

- O agente que executou não revisa. Outro agente, em uma conversa nova e sem o histórico da execução, recebe a mudança, os critérios e as provas. Se os dois usam o mesmo modelo de IA, o resumo registra que a revisão é mais fraca. Sem revisor independente, a entrega para.
- Por padrão, o agente informa o que fez, como conferiu, o que o revisor apontou e o que fazer em caso de problema, e pede aprovação para juntar. No trabalho pequeno salvo direto na versão principal, o resumo é entregue depois.
- A opção de juntar sem novo pedido (<code>GP-13</code>) vem desligada. Quando a pessoa a autoriza, indicando para quais entregas vale, o agente aceita o pedido para juntar a mudança (PR) e envia o resumo em seguida.

Cada objetivo tem no máximo três tentativas com verificação. Se o mesmo erro volta sem uma hipótese nova, o agente para antes. Em cálculo, regra de negócio ou erro que dá para reproduzir, quando o teste roda de forma confiável, ele é escrito antes da solução e precisa falhar primeiro. O nome disso é TDD.

No <code>FULL</code> com GitHub, o agente recomenda um PR por Sprint (um bloco curto de trabalho). A entrega também pode ser por tarefa, conforme o combinado. No <code>LITE</code>, a mudança revisada vai direto para a versão principal quando o projeto permite.

No perfil padrão, a pessoa decide pelo resultado. No perfil de desenvolvedor, o agente entrega também a diferença de código e os testes. A revisão independente vale nos dois perfis.

## Começar a usar

1. **Instalar a skill.** Requer Node.js com npm/npx disponível ([página oficial de download](https://nodejs.org/)). No terminal:

       npx skills add ba-lison/.Start

2. **Abrir a pasta do projeto no agente** e digitar <code>/start</code> (no Codex, <code>$start</code>). A pasta pode estar vazia.
3. **Descrever o que se quer com um exemplo do resultado.** Por exemplo:

   > Quero um programa que some as medidas que eu digitar. Com 1.200 mm e 800 mm, tem que mostrar 2,00 m.

Antes de criar ou alterar arquivos, o agente lê o que existe, recomenda um trilho e aguarda confirmação.

### Outras formas de instalar

Também é possível copiar a pasta <code>skills/start</code> para o diretório de skills do agente. O [guia de uso](https://github.com/ba-lison/.Start/blob/main/docs/COMO-USAR.md) mostra os caminhos para Claude Code, Codex, Cursor, Antigravity/Gemini e OpenCode, incluindo o compartilhamento por <code>.agents/skills</code>.

### Projetos que já existem

Sem digitar o comando, também é possível pedir ao agente para iniciar ou continuar um projeto com a skill. Ao adotar um código existente, o agente inspeciona o código, as instruções e o estado do Git. Ao continuar, confere o repositório e o último registro de passagem. Vindo da v4, mostra lado a lado as regras que mudam e só migra com aprovação.

O .Start orienta o agente. Ele não isola arquivos nem cria uma barreira técnica contra alterações: permissões e proteções continuam dependendo do ambiente usado.

## Demonstração e recursos

### Dois trilhos

| Trilho | Indicado para | Memória do projeto |
| --- | --- | --- |
| **LITE** | Trabalho pequeno e de baixo risco: texto, script curto, protótipo. | Três arquivos: <code>00_INDEX.md</code>, <code>DECISIONS.md</code> e <code>HANDOFF.md</code>. |
| **FULL** | Produtos com vários módulos, entregas que dependem umas das outras ou operação de maior risco. | Requisitos (PRD), desenho técnico (SDD), plano, tarefas e provas, criados conforme a necessidade. |

### Como uma entrega termina

1. **O resultado é combinado**, por exemplo: “ao somar 1.200 mm e 800 mm, mostrar 2,00 m”.
2. **O agente constrói e comprova.** A prova muda com o tipo de mudança:

   | Tipo de mudança | Como é comprovada |
   | --- | --- |
   | Regra de negócio, cálculo, API ou erro que dá para reproduzir | Quando há execução confiável do teste, ele é escrito antes do código (TDD): primeiro falha, depois passa. |
   | Texto, documentação ou aparência | Conferência contra o combinado, exemplos executados ou a tela. |
   | Integração com programa de CAD | Aplicativo, versão, desenho de referência, ação e resultado observado. |

3. **Outro agente revisa** e classifica cada achado conforme o quanto a pessoa percebe:

   | Gravidade | Quando aparece | O que acontece |
   | --- | --- | --- |
   | **Grave** | Em um segundo de uso. | Bloqueia a entrega. |
   | **Médio** | Prestando atenção. | Fica anotado para depois. |
   | **Menor** | Só comparando lado a lado. | Fica anotado para depois. |

   Um achado médio ou menor também bloqueia quando descumpre o que foi combinado ou cria risco.

4. **A pessoa recebe a explicação.** Exemplo ilustrativo, tirado da [simulação em papel](https://github.com/ba-lison/.Start/blob/main/docs/pesquisas/05-revisao-v5/SIMULACAO-START-V5.md):

   > **O que foi feito:** a soma agora aparece em metros.<br>
   > **Como conferi:** somei 1.200 mm e 800 mm e a tela mostrou 2,00 m.<br>
   > **O revisor achou:** um detalhe menor de espaçamento, guardado para depois.<br>
   > **Se der problema:** podemos voltar à versão anterior sem alterar os desenhos.<br>
   > **Posso juntar?**

### Fluxo de entrada

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/readme/fluxo-escuro.png">
  <img alt="Diagrama de cinco passos em sequência: diagnóstico só de leitura, escolha do trilho LITE ou FULL, prova, revisão por outro agente e explicação em linguagem comum. As condições de LITE, FULL e rodadas estão na lista abaixo." src="assets/readme/fluxo-claro.png" width="100%">
</picture>

1. **Diagnóstico:** só leitura, antes de mudar algo.
2. **Trilho:** LITE ou FULL, conforme o risco.
3. **Prova:** teste, conferência ou tela.
4. **Revisão:** outro agente, em sessão limpa.
5. **Explicação:** em linguagem comum.

- **LITE:** salvar a mudança na versão principal, quando permitido.
- **FULL:** com GitHub, o agente recomenda um PR por Sprint curta, mas a entrega também pode ser por tarefa, conforme o combinado; sem GitHub, o padrão é uma branch separada e juntar a mudança no computador após aprovação; na entrega por tarefa direto na versão principal, cada tarefa é revisada antes de ser salva.
- **Rodadas:** no máximo três por objetivo; depois o agente para e pergunta.

Os modos de entrada cobrem projeto novo (<code>NOVO</code>), código existente sem memória (<code>ADOTAR</code>), projeto com <code>.memory/</code> ativa (<code>CONTINUAR</code>) e estruturas anteriores (<code>MIGRAR</code>, incluindo a v4). Em cada caso, o agente lê só os arquivos de apoio daquele momento.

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

Os materiais de pesquisa mantêm as fontes consultadas para fundamentar as regras. Problemas e sugestões são registrados nas issues do repositório: https://github.com/ba-lison/.Start/issues.

### Dúvidas

**É preciso saber programar?** Não. A pessoa descreve o que espera ver e experimenta o resultado.

**É preciso ter GitHub?** Não. Sem ele, o trabalho fica no próprio computador, em commits (pontos salvos no histórico) e branches (linhas separadas de trabalho). Envio, PR, publicação e instalação de dependências dependem de autorização.

**E se a ferramenta não abrir um segundo agente?** O agente entrega um texto para colar em uma conversa nova, e a resposta é trazida de volta. Sem revisão independente, a entrega não entra.

**A v5 foi usada em um projeto real?** Não há uso registrado. Antes da publicação, ela passou por [revisão por leitura e simulação em papel](https://github.com/ba-lison/.Start/tree/main/docs/pesquisas/05-revisao-v5). A revisão por agente tem limites, e o resultado ainda precisa ser experimentado.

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
