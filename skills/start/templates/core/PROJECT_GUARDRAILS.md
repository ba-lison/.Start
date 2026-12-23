# GUARDRAILS DO PROJETO — [NOME DO PROJETO]

> propósito: parâmetros operacionais e regras extras aprovadas pelo usuário neste projeto
> ler quando: início de todo chat no trilho FULL
> atualizar quando: aprovação no onboarding ou alteração explícita autorizada pelo usuário (`DEC-xxx`)
> status: [DRAFT | APPROVED]
> aprovado_em: YYYY-MM-DD
> decisao_aprovacao: DEC-001

## Parâmetros Ativos (`GP`)
- `GP-01` **tamanho_do_pr:** `Sprint`
- `GP-02` **agentes_auxiliares:** `[sim | nao]`
- `GP-03` **max_caracteres_relatorio:** `500` (execução ou resumo do parecer, sem limitar o parecer completo)
- `GP-04` **rodadas_por_entrega:** `[inteiro a partir de 1; sugerido 3]`
- `GP-05` **commit_local:** `automatico_ao_concluir`
- `GP-06` **acoes_remotas:** `combinado_no_inicio`
- `GP-07` **branch_de_trabalho:** `[branch_por_entrega | worktree_por_entrega]`
- `GP-08` **areas_protegidas:** `nenhuma além de segredos (.env*, *.pem, *.key, credentials*)`
- `GP-09` **idioma_registros:** `pt-BR`
- `GP-10` **gatilho_pausa_chat:** `compactacao_ou_40_msgs`
- `GP-11` **integracao:** `[pr | local]`
- `GP-12` **perfil_usuario:** `nao_desenvolvedor`
- `GP-13` **merge_sem_perguntar:** `desligado` [só a pedido da pessoa, com DEC de escopo e validade]

## Endurecimentos de Guardrails Fixos (`GF`) e Regras Extras (`GX`)
- `[nenhuma regra extra | GX-01: descrição e origem]`

## Itens Adicionais de Decisão Obrigatória (`D-Pxx`)
- `[nenhum além de D-01..D-12 | D-P01: descrição]`
