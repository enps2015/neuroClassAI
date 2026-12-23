# Diretrizes Permanentes de Engenharia — NeuroClass AI

Este documento define as regras de trabalho para agentes de IA e desenvolvedores que atuem neste repositório. Em caso de conflito entre uma especificação histórica e o código atual, registre a divergência e consulte o dossiê técnico antes de alterar a arquitetura.

## 1. Preservação e compreensão do produto

- Preserve os módulos homologados da Fase 1 (extração de PDF, persistência, Quadro Didático e demais componentes) salvo necessidade demonstrada e aprovada.
- Mantenha o catálogo de demonstração (DEMO_MATERIALS) isolado dos dados do estudante.
- Antes de iniciar uma tarefa, leia o README, o dossiê técnico e os documentos diretamente relacionados ao módulo afetado.
- Diferencie sempre: planejado, implementado, testado isoladamente, validado ponta a ponta e validado com usuários.

## 2. Desenvolvimento incremental e foco

- Priorize a experiência principal do estudante e os critérios de aceite observáveis.
- Não crie novas fases, subfases, serviços, abstrações ou dependências sem uma necessidade concreta e proporcional.
- Antes de codificar, identifique os arquivos afetados, contratos de dados, testes relevantes e riscos de regressão.
- Não refatore módulos fora do escopo autorizado.

## 3. Segurança de credenciais — BYOK

O fluxo normal do estudante é BYOK pela interface:

1. A chave Gemini é inserida manualmente na interface da aplicação.
2. O frontend a mantém em memória de execução (inMemoryApiKey); não deve persistir a chave em localStorage, sessionStorage, cookies ou IndexedDB.
3. As requisições do frontend enviam a chave ao backend local pelo cabeçalho x-gemini-api-key.
4. O backend resolve a credencial por requisição e a utiliza para chamar o Gemini.

Regras obrigatórias:

- Não documente nem implemente o fluxo BYOK como se a chave nunca passasse pelo navegador: ela passa pela memória do frontend e pelo cabeçalho HTTP.
- Não persista a chave nem a grave em logs, relatórios, issues, screenshots, fixtures reais ou commits.
- Não solicite ao usuário que compartilhe uma chave em chat ou issue.
- Em produção, o modo deve ser byok-only; a chave central GEMINI_API_KEY não pode funcionar como fallback.
- O modo administrado com chave de servidor só é permitido em desenvolvimento/self-hosted não produtivo quando explicitamente habilitado por ALLOW_MANAGED_KEY_MODE=true, AI_KEY_MODE=managed e GEMINI_API_KEY. Nunca habilite esse modo em produção.
- Nunca instrua o estudante comum a criar ou editar .env como substituto da entrada de chave pela interface.

## 4. Testes, tipagem e evidências

- Execute os testes relevantes à alteração e registre os comandos exatos e os resultados.
- Execute npm test, npm run lint e npm run build quando o escopo permitir; identifique quais comandos foram efetivamente executados.
- npm run lint é tsc --noEmit; não o chame de ESLint.
- O dossiê registra 66 erros de tipagem em uma execução histórica de 16/11/2026. Não assuma que a contagem atual é a mesma: reproduza o comando antes de atualizar o status.
- O script npm test executa somente os arquivos listados em package.json. Verifique e execute separadamente as suítes especializadas que não estejam nessa lista.
- Não declare build, testes, CI, segurança ou homologação como aprovados sem evidência observável.
- Resultados de testes unitários/mocks não equivalem a validação de chamadas reais, validação ponta a ponta ou avaliação com usuários.

## 5. Rigor epistemológico e comunicação

- Citações estruturalmente válidas não provam sustentação semântica.
- Ausência de alertas Tier 1 não comprova correção.
- Resultado Tier 2 é avaliação de modelo, não certificação científica.
- Não use pontuação/confiança interna do modelo como prova de verdade.
- Diferencie explicitamente fato observado, interpretação, hipótese e recomendação.
- Não generalize métricas de datasets pequenos ou construídos para a confiabilidade geral da aplicação.

## 6. Governança do Git

- Desenvolva em branches temáticas (feat/*, fix/*, chore/*, docs/*).
- Não faça commit, push, merge ou alteração de branch sem autorização explícita do proprietário.
- Não faça force push.
- Prefira commits pequenos, coerentes e descritivos.
- Antes de qualquer commit, inspecione git status, diffs staged/unstaged e arquivos untracked; não inclua segredos nem alterações alheias à tarefa.

## 7. Proibição de ações destrutivas

Sem autorização expressa e específica, não execute:
- git reset --hard
- git clean -fd
- git checkout ou git restore para descartar trabalho
- git stash que possa ocultar modificações existentes
- git push --force
- exclusão arbitrária de arquivos, dependências ou dados do usuário.

Diante de incerteza, preserve o estado e peça orientação antes de uma ação irreversível.

## 8. Fonte documental e precedência

- README.md: visão rápida, instalação e status resumido.
- docs/NEUROCLASS_AI_PROJECT_DOSSIER.md: documento canônico de arquitetura, inventário, limitações, resultados e handoff.
- docs/relatorios/: registros históricos; cada relatório descreve a situação na data indicada e pode conter decisões posteriormente substituídas.
- docs/planos/: especificações e intenções arquiteturais; um plano não prova que a funcionalidade foi implementada.
- O código e os testes atuais devem ser inspecionados antes de tratar uma declaração histórica como configuração vigente.
