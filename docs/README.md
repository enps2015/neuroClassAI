# NeuroClass AI — Índice da Documentação Técnica

Este índice descreve os artefatos efetivamente versionados no repositório oficial. Contagens verificadas na árvore Git da branch main em 23/12/2026: **43 relatórios Markdown**, **3 planos Markdown**, **48 capturas visuais** e **1 JSON bruto do Golden Dataset**.

## Documentos canônicos

- **[Dossiê técnico e handoff](./NEUROCLASS_AI_PROJECT_DOSSIER.md)** — visão do produto, arquitetura, requisitos, histórico, estado da implementação, testes, limitações e backlog.
- [JSON bruto do Golden Dataset (21 casos)](./evidence/golden_dataset_run_1794846178874.json) — respostas reais do experimento executado via BYOK, incluindo comparação com o gabarito.
- [README principal](../README.md) — apresentação, execução local e status resumido.
- [Diretrizes para agentes e desenvolvedores](../AGENTS.md) — governança, BYOK, testes e regras de alteração.

## Inventários versionados

| Categoria | Quantidade | Índice |
|---|---:|---|
| Planos e especificações | 3 | [docs/planos](./planos/README.md) |
| Relatórios técnicos e auditorias | 43 | [docs/relatorios](./relatorios/README.md) |
| Evidências visuais (PNG) | 48 | [docs/evidencias](./evidencias/README.md) |
| Evidência do experimento Gemini | 1 JSON | [Golden Dataset](./evidence/golden_dataset_run_1794846178874.json) |

Os 43 relatórios, os 3 planos e as 48 imagens acima estão presentes no GitHub. Não devem ser descritos como arquivos exclusivamente preservados no workspace local.

## Como interpretar o acervo

- **Relatórios:** são registros históricos datados. Uma homologação relatada em um documento prova o que foi registrado naquele ciclo, não o estado atual nem a ausência de regressões posteriores.
- **Planos:** registram intenções, arquitetura proposta e critérios. Não são evidência suficiente de implementação.
- **Capturas:** demonstram estados de interface específicos, não substituem testes automatizados ou validação funcional.
- **Dossiê:** é a referência consolidada para distinguir planejado, implementado, testado, validado e pendente.

## Estrutura

```text
docs/
├── NEUROCLASS_AI_PROJECT_DOSSIER.md
├── README.md
├── evidence/
│   └── golden_dataset_run_1794846178874.json
├── planos/
│   ├── README.md
│   └── 3 planos versionados
├── relatorios/
│   ├── README.md
│   └── 43 relatórios versionados
└── evidencias/
    ├── README.md
    └── 48 capturas versionadas
```
