# NeuroClass AI — Planos e Especificações Arquiteturais

Esta pasta contém os **3 planos Markdown versionados** no repositório. Todos os três arquivos estão disponíveis no GitHub; nenhum deles deve ser indicado como existente apenas no workspace local.

## Inventário

| Arquivo | Versão | Papel | Situação |
|---|---:|---|---|
| [fase1_implementation_plan.md](./fase1_implementation_plan.md) | v1.0 | Plano original da Fase 1: extração, chunking e estruturação. | Histórico; versionado. |
| [fase1_implementation_plan_revisado.md](./fase1_implementation_plan_revisado.md) | v2.0 | Revisão arquitetural com ênfase em integridade epistemológica e prevenção de alucinação. | Histórico; versionado. |
| [fase1_implementation_plan_revisado2.md](./fase1_implementation_plan_revisado2.md) | v2.2 | Especificação arquitetural revisada do grafo conceitual, contratos e rastreabilidade. | Referência histórica/canônica da especificação da Fase 1; versionado. |

## Relação com o código atual

Os planos registram decisões e requisitos na época em que foram escritos. **Eles não são, isoladamente, uma declaração da configuração atual do software.** Em particular, instruções antigas sobre credenciais no backend devem ser lidas como decisões históricas de projeto. Para o fluxo vigente de chave Gemini, prevalecem o código atual, o [README principal](../../README.md), o [AGENTS.md](../../AGENTS.md) e a seção BYOK do [dossiê técnico](../NEUROCLASS_AI_PROJECT_DOSSIER.md).

A implementação pedagógica C.R.E.A.R. descrita no código atual utiliza a sequência **Contextualizar → Relacionar → Explicar → Aplicar → Recuperar**.

Para homologações, auditorias e resultados experimentais, consulte o [índice de relatórios](../relatorios/README.md).
