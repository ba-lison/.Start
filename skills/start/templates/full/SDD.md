# SDD-[NNN] — Desenho técnico (Software Design Document) — [TÍTULO]

> propósito: traduzir o `PRD-[NNN]` em componentes, contratos, dados e estratégia de verificação
> ler quando: planejamento e execução das Tasks da Build
> atualizar quando: Fase 03 ou revisão arquitetural aprovada (`DEC-xxx` / `ADR`)
> status: [DRAFT | APPROVED]
> cobre_prd: `.memory/prd/PRD-[NNN].md`

## 1. Visão de Componentes e Fronteiras
- [módulos/camadas responsabilidades claras, sem over-engineering]

## 2. Contratos, Interfaces e Modelo de Dados
- **APIs / CLIs / Eventos:** [assinaturas principais]
- **Banco / Arquivos / Schema:** [tabelas, formatos e migração se houver]

## 3. Decisões Técnicas e Riscos
- **Decisões vinculadas:** `[DEC-xxx / ADR-NNNN]`
- **Riscos técnicos e mitigação:** [curto e prático]

## 4. Estratégia de Testes e Verificação
- `[RF ou RNF / CA]` → [componente ou contrato] → [teste antes do código ou prova direta, motivo e onde verificar]
