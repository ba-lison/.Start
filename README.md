<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/readme/capa-escuro.png">
  <img src="assets/readme/capa-claro.png" alt=".Start: framework para o seu time de agentes de IA. Desenho à mão de uma pessoa trabalhando na prancheta e outra, separada, conferindo uma tela." width="1280">
</picture>

<h1 align="center">.Start</h1>

<p align="center">Você pede um programa à IA, ela diz que está pronto e o botão abre a página errada. Com o .Start, um agente constrói, outro testa de verdade e a mudança só entra na versão principal depois do seu sim. É uma skill: você instala, digita <code>/start</code> e descreve o que quer.</p>

<p align="center">
  <img src="https://img.shields.io/badge/Formato-skill-2347B0?style=flat-square" alt="Formato: skill">
  <a href="LICENSE"><img src="https://img.shields.io/badge/Licen%C3%A7a-MIT-525A68?style=flat-square" alt="Licença MIT"></a>
</p>

<p align="center">
  <a href="#começar-a-usar">Começar a usar</a> &nbsp; / &nbsp;
  <a href="#demonstração-e-recursos">Ver recursos</a> &nbsp; / &nbsp;
  <a href="#documentação-e-ajuda">Documentação</a>
</p>

---

## Sobre o projeto

Quem constrói software com IA sem saber programar conhece estas situações:

- O agente diz que terminou, e o erro só aparece quando você usa.
- Numa conversa nova, você precisa explicar o projeto inteiro outra vez.
- A correção de um erro cria outro, e ninguém sabe a hora de parar.
- Para conferir o trabalho, você teria que ler o código.

O **.Start** é um conjunto de instruções que o seu agente de IA passa a seguir. Você decide o que o produto faz e experimenta o resultado. As escolhas técnicas ficam com o agente.

O que muda:

- **Quem constrói não aprova.** Outro agente, que não viu a construção, usa o resultado e escreve um parecer.
- **O projeto lembra do combinado.** Decisões, pendências e o ponto em que o trabalho parou ficam na pasta `.memory/`. A próxima conversa começa dali.
- **As tentativas têm limite.** Você escolhe quantas rodadas cabem, e a sugestão é 3. Se acabarem, o agente para, conta o que falhou e mostra as opções.

## Demonstração e recursos

### Dois caminhos: LITE e FULL

O agente olha o projeto e recomenda o caminho mais simples que dá conta do risco. Você confirma antes de começar.

<p align="center">
  <picture>
    <source media="(max-width: 799px) and (prefers-color-scheme: dark)" srcset="assets/readme/caminhos-celular-escuro.png">
    <source media="(max-width: 799px)" srcset="assets/readme/caminhos-celular-claro.png">
    <source media="(prefers-color-scheme: dark)" srcset="assets/readme/caminhos-escuro.png">
    <img src="assets/readme/caminhos-claro.png" alt="Diagrama. No LITE, a conversa inicial pede o seu sim, a mudança passa por um ciclo completo, pede outro sim e fica pronta. No FULL, depois da conversa e do seu sim vêm os requisitos e o plano, e cada Sprint passa pelo ciclo completo e pede o seu sim até o produto ficar pronto." width="900">
  </picture>
</p>

| | LITE | FULL |
| --- | --- | --- |
| **Serve para** | Texto, script curto, protótipo | Produto com vários módulos ou risco maior |
| **Antes de construir** | Uma conversa | Uma conversa, os requisitos, o desenho técnico e o plano |
| **Entrega** | Uma mudança por vez | Por padrão, uma Sprint por vez: etapa curta que já dá para ver funcionando |
| **Memória do projeto** | Três arquivos | Também guarda requisitos, plano, tarefas e histórico |

### O ciclo de cada entrega

Os dois caminhos usam o mesmo ciclo.

<p align="center">
  <picture>
    <source media="(max-width: 799px) and (prefers-color-scheme: dark)" srcset="assets/readme/ciclo-celular-escuro.png">
    <source media="(max-width: 799px)" srcset="assets/readme/ciclo-celular-claro.png">
    <source media="(prefers-color-scheme: dark)" srcset="assets/readme/ciclo-escuro.png">
    <img src="assets/readme/ciclo-claro.png" alt="Diagrama. Um agente constrói fora da versão principal e testa o que fez. Outro agente, que não viu a construção, testa. Se reprovar, um agente novo corrige e outro testa de novo. Se aprovar, o agente pergunta se pode fazer o merge e, com o seu sim, a mudança entra na versão principal. A sugestão é de 3 rodadas." width="900">
  </picture>
</p>

O trabalho acontece numa *branch*, uma linha separada da versão principal. Com GitHub, a mudança ganha uma página própria, o *PR*, onde fica o parecer do teste. O *merge* junta a mudança à versão principal.

Um parecer reprovado é assim (exemplo ilustrativo):

> **Passos:** abrir a lista e clicar em Detalhes no item 12.<br>
> **Esperado:** a página do item 12.<br>
> **Observado:** a página do item 1.<br>
> **Resultado:** REPROVADO

Depois da correção e do novo teste, você recebe:

> **O que foi feito:** o botão Detalhes agora abre a página do item.<br>
> **Como foi testado:** outro agente clicou em Detalhes no item 12, e a página do item 12 abriu.<br>
> **Se der problema:** dá para desfazer e voltar à versão anterior.<br>
> **Posso fazer o merge?**

### Quando o agente para e te chama

Além do sim do começo e do merge, ele pergunta antes de gastar dinheiro, mexer com senha ou segurança, apagar, mover ou substituir algo seu, publicar para clientes, instalar algo que não foi combinado ou mudar o que você pediu.

### O que já foi testado

A versão 5.1 passou por esse mesmo tipo de ciclo: um agente fez, outro testou, e cada reprovação virou correção. Os pareceres estão no [PR 2](https://github.com/ba-lison/.Start/pull/2).

Em projetos de teste no Windows, o ciclo foi do pedido ao merge com uma reprovação no meio. As respostas da pessoa e a abertura dos PRs foram simuladas.

Ainda faltam um projeto real, um repositório privado no GitHub e o uso por alguém que não conheça a skill.

## Começar a usar

1. Instale a skill. O comando precisa do [Node.js](https://nodejs.org/):

```bash
npx skills add ba-lison/.Start
```

2. Abra a pasta do projeto no seu agente e digite `/start` (no Codex, `$start`). A pasta pode estar vazia.
3. Descreva o que você quer, com um exemplo do resultado:

> Quero um programa que some as medidas que eu digitar. Com 1.200 mm e 800 mm, tem que mostrar 2,00 m.

O agente lê o que existe, diz o que vai entregar e como vai testar, e só começa depois do seu sim.

**Já tem um projeto?** Use o mesmo comando. O agente confere o código e o ponto em que o trabalho parou. Se o projeto usa uma versão antiga do .Start, ele mostra o que muda e pede o seu sim antes de atualizar.

Para instalar sem o comando, copie a pasta `skills/start`. O [guia de uso](docs/COMO-USAR.md#1-instalar-a-skill) mostra onde colocar.

## Documentação e ajuda

[Guia de uso](docs/COMO-USAR.md) · [Instruções da skill](skills/start/SKILL.md) · [Ciclo de entrega](skills/start/references/revisao-e-integracao.md) · [Etapas do FULL](skills/start/references/fases-full.md) · [Pesquisas](docs/pesquisas/README.md)

Encontrou um problema? Abra uma [issue](https://github.com/ba-lison/.Start/issues).

### Dúvidas

**É preciso saber programar?** Não. Você descreve o que espera ver e experimenta o resultado. Se quiser ver o código, peça na conversa inicial.

**É preciso ter GitHub?** Não. Sem ele, a branch, o parecer e o merge ficam no seu computador.

**E se eu não quiser que o agente abra outros agentes?** Ele te passa uma frase curta, como “/start revise o PR 12”, para colar numa conversa nova. Sem o teste de outro agente, a mudança não entra.

**Quanto custa?** A skill é gratuita. O agente de IA pode ter custo, conforme o programa e o plano que você escolher. Mais rodadas significam mais uso.

**O .Start bloqueia o que o agente pode fazer?** Ele orienta o agente. Quem bloqueia são as permissões do programa que você usa.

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
