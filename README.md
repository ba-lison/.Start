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
  <a href="#começar-a-usar">Começar a usar</a> &nbsp; / &nbsp;
  <a href="#demonstração-e-recursos">Ver recursos</a> &nbsp; / &nbsp;
  <a href="#documentação-e-ajuda">Documentação</a>
</p>

---

## Sobre o projeto

Quem não programa consegue pedir software a um agente de IA, mas tem dificuldade para saber se o que voltou funciona. O agente que escreveu o código é o mesmo que diz que está pronto, e a conversa seguinte começa sem lembrar o que foi combinado.

O .Start é uma skill para pessoas sem experiência em programação. Você descreve o que precisa e decide o que entra no produto. O agente cuida das escolhas técnicas, comprova o resultado e guarda o combinado em <code>.memory/</code>, dentro do repositório. Por padrão, o dia a dia não exige ler código nem usar o terminal.

Na versão 5:

- **Quem executa não revisa.** Outro agente, em uma sessão limpa, confere a mudança, os critérios e as provas. Se for o mesmo modelo, o resumo avisa que a revisão é mais fraca. Sem revisor independente, a entrega para.
- **Seu perfil é combinado no começo.** O padrão é <code>nao_desenvolvedor</code>: você decide pelo resultado. Em <code>desenvolvedor</code>, recebe também a diferença de código e os testes. A revisão independente vale nos dois.
- **Explicação antes de juntar.** Por padrão, para levar uma branch ou um PR à versão principal, o agente conta o que foi feito, como conferiu, o que o revisor achou e o que fazer se der problema, e pede o seu sim. O merge automático de PR vem desligado; se você o autorizar antes, com escopo definido (<code>GP-13</code>), o agente junta o PR sem novo pedido e envia o resumo logo depois.

## Demonstração e recursos

### Dois trilhos

| Trilha | Indicada para | Memória do projeto |
| --- | --- | --- |
| **LITE** | Trabalho pequeno e de baixo risco: texto, script curto, protótipo. | Três arquivos: <code>00_INDEX.md</code>, <code>DECISIONS.md</code> e <code>HANDOFF.md</code>. |
| **FULL** | Produtos com vários módulos, entregas que dependem umas das outras ou operação de maior risco. | Estrutura modular para contexto, guardrails, PRD, SDD, builds, sprints, tarefas e releases. |

No LITE, escopo e regras são confirmados em um bloco curto, a implementação pode seguir na mesma conversa e a mudança revisada vira um commit direto na versão principal, se o repositório permitir. No FULL, o trabalho avança por unidades (onboarding, PRD, plano, tarefas e release) e, com GitHub, cada Sprint curta vira um pedido de integração (PR). Sem GitHub, a branch local só entra na principal depois do seu sim.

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

   Um achado médio ou menor também bloqueia quando descumpre o que foi combinado ou cria risco. São no máximo três rodadas por objetivo; depois disso o agente para e pergunta.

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

- **LITE:** commit direto na versão principal, quando permitido.
- **FULL:** um PR por Sprint curta com GitHub; sem GitHub, merge local com o seu sim.
- **Rodadas:** no máximo três por objetivo; depois o agente para e pergunta.

Os modos de entrada cobrem projeto novo (<code>NOVO</code>), código existente sem memória (<code>ADOTAR</code>), projeto com <code>.memory/</code> ativa (<code>CONTINUAR</code>) e estruturas anteriores (<code>MIGRAR</code>, incluindo a v4). Em cada caso, o agente lê só os arquivos de apoio daquele momento.

## Começar a usar

### Instalar e iniciar

A forma rápida indicada no repositório usa a CLI <code>skills</code>:

    npx skills add ba-lison/.Start

Também é possível instalar manualmente copiando a pasta <code>skills/start</code> para o diretório de skills do agente. O [guia de uso](https://github.com/ba-lison/.Start/blob/main/docs/COMO-USAR.md) mostra os caminhos para Claude Code, Codex, Cursor, Antigravity/Gemini e OpenCode, incluindo a opção de compartilhamento agnóstico por <code>.agents/skills</code>.

Abra a pasta do projeto de software no agente e acione <code>/start</code>; no Codex, use <code>$start</code>. Em linguagem natural, também é possível pedir para iniciar ou continuar um projeto com a skill. O primeiro passo é um diagnóstico somente de leitura. O agente resume o que encontrou, recomenda LITE ou FULL, pergunta se você quer revisar o código e pede confirmação antes de criar ou alterar arquivos. Ao adotar um repositório, a inspeção inclui código, instruções existentes e estado do Git. Ao continuar, confere o repositório e o último handoff.

Vindo da v4: o agente mostra lado a lado as regras que mudam e só migra com a sua aprovação.

Após a confirmação, os arquivos de memória ficam no próprio projeto. Eles registram o contexto e as decisões daquele produto; a instalação da skill fornece o método. O .Start orienta o agente e não cria isolamento de arquivos ou uma barreira técnica contra alterações: permissões e proteções continuam dependendo do ambiente usado.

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
