# DELIVERY — Comandos Reais, Git e Entrega ([NOME DO PROJETO])

> propósito: registrar como rodar, verificar, empacotar, publicar e recuperar este projeto sem adivinhação
> ler quando: antes de rodar testes, builds, empacotamento ou release
> atualizar quando: Fase 03 ou quando mudar comando/pipeline real

## 1. Comandos Reais (Marcar `hipótese:` se ainda não testado)
- **Setup:** `[comando]`
- **Lint / Typecheck:** `[comando]`
- **Testes:** `[comando]`
- **Build:** `[comando]`
- **Empacotamento / Artefato:** `[comando | N/A]`

## 2. Git, Versionamento e Ambientes
- **Perfil:** `[SIMPLE | STANDARD | CRITICAL]`
- **Integração e branch:** [GP-11, GP-07, base, destino e tamanho da entrega]
- **Condições para juntar:** [verificações automáticas, proteções, efeitos externos e autorizações aplicáveis]
- **Formato de commit:** `<tipo>(<escopo>): <descrição> [UNIDADE]`
- **Versionamento / Tags:** `[SemVer / arquivo VERSION / package.json]`

## 3. Deploy, Verificação Pós-Entrega e Rollback
- **Destino / Ambiente:** `[local | npm/PyPI | Vercel/Cloudflare/VPS | instalador desktop]`
- **Smoke test pós-entrega:** `[como validar que subiu funcionando]`
- **Procedimento de rollback:** [comando ou passo exato para reverter sem perda de dados]

## 4. Resumo para a pessoa (GP-12)

Identifique a entrega e o destino sem termos técnicos. Antes de um merge manual, peça o sim. Após commit direto na principal ou merge automático autorizado, envie o bloco com o resultado confirmado no lugar da pergunta.

```text
O QUE FOI FEITO
[O que mudou para você.]
COMO CONFERI
[Exemplo que testei, resultado e limite da prova.]
O REVISOR ACHOU
[Grave, médio ou menor, onde olhar, efeito e o que ficou para depois. Se nada, diga isso. Indique revisão mais fraca se usou o mesmo modelo.]
A revisão por agente tem limites. Experimentar o produto continua valendo.
SE DER PROBLEMA
[O que você vai notar e como podemos voltar atrás.]
Posso juntar?
```
