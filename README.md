# NeuroClass AI

Plataforma educacional multimodal de aprendizagem assistida por IA, fundamentada em princípios de neurociência, aprendizagem ativa e no ciclo pedagógico **C.R.E.A.R.**: **Contextualizar, Relacionar, Explicar, Aplicar e Recuperar**.

A proposta é transformar documentos do próprio estudante — especialmente PDFs, apostilas e artigos — em um ambiente de estudo com leitura, recuperação contextual de evidências, tutoria, anotações e atividades metacognitivas. O repositório contém uma implementação avançada, mas ainda não representa um produto validado em produção com uma amostra representativa de estudantes.

## 1. Arquitetura em resumo

- **Frontend:** React 19, TypeScript, Vite, Tailwind CSS, Motion e Lucide.
- **Documentos:** PDF.js, extração de texto e estrutura documental (TOC), miniaturas e fluxo de OCR local via Tesseract.js.
- **Persistência local:** IndexedDB (idb) e adaptadores para workspace/pasta local, conforme suporte do navegador.
- **Recuperação:** BM25 lexical, componentes de busca vetorial densa local com Transformers.js/ONNX Runtime Web e fusão RRF. A busca densa ainda requer validação de desempenho em hardware modesto.
- **Tutor:** backend Node.js/Express com SDK oficial @google/genai, contexto recuperado e contrato de citações estruturais [C1], [C2].
- **Aprendizagem:** Caderno de Estudos, módulos de autoexplicação, ciclo C.R.E.A.R., domínio cognitivo e repetição espaçada FSRS.
- **Voz:** reconhecimento de fala (STT) e síntese de voz (TTS), com limitações descritas no dossiê.
- **Confiabilidade:** checagens determinísticas Tier 1 e avaliação semântica Tier 2 sob demanda, ainda experimental.

Consulte o [dossiê técnico e handoff](docs/NEUROCLASS_AI_PROJECT_DOSSIER.md) para inventário por componente, limitações e histórico.

## 2. Requisitos de ambiente

- Node.js >=20.19.0 (o relatório de ambiente registra homologação em Node 24).
- npm >=10.
- Navegador moderno com IndexedDB, Web Workers e ES2022.

O projeto utiliza npm como gerenciador de pacotes. O package-lock.json é a referência de resolução de dependências.

## 3. Instalação e execução local

```bash
git clone https://github.com/enps2015/neuroClassAI.git
cd neuroClassAI
npm install
npm run dev
```

Acesse http://localhost:3000.

Para build e execução do bundle:

```bash
npm run build
npm start
```

## 4. Chave Gemini — fluxo BYOK implementado

O fluxo normal de uso pelo estudante é **Bring Your Own Key (BYOK)**:

1. O estudante insere a própria chave Gemini pela interface da aplicação (Configurações/Conectar Gemini).
2. O frontend mantém a chave em uma variável de memória de execução (inMemoryApiKey), sem persistência intencional em localStorage, sessionStorage, cookies ou IndexedDB.
3. As chamadas ao backend local enviam a chave no cabeçalho HTTP x-gemini-api-key.
4. O backend resolve a chave por requisição e encaminha a chamada ao Gemini.

Consequências e limites:
- Ao recarregar a página ou encerrar a sessão, a chave em memória é perdida e precisa ser informada novamente.
- A chave transita pelo contexto do navegador e pelo cabeçalho de requisição; extensões com permissões amplas ou ferramentas de inspeção do próprio navegador podem ter acesso a dados da sessão.
- Em produção, o servidor exige BYOK e não usa GEMINI_API_KEY como fallback.
- Existe um modo administrado opcional apenas em desenvolvimento/self-hosted não produtivo. Ele exige habilitação explícita por configuração (ALLOW_MANAGED_KEY_MODE=true, AI_KEY_MODE=managed e GEMINI_API_KEY). Não é o fluxo normal do estudante e não pode ser habilitado em produção.
- Nunca cole credenciais em issues, chats, logs ou commits. Nunca versione arquivos .env.

O arquivo .env.example é referência de configuração de ambiente e não substitui o fluxo BYOK da interface descrito acima.

## 5. Testes e comandos de validação

```bash
npm test
npm run lint
npm run build
```

**Importante:** o script npm test executa a lista explícita de arquivos definida em package.json; não executa automaticamente todo arquivo *.test.ts do repositório. As suítes especializadas de RAG/citações/fundamentação possuem comando adicional documentado no dossiê.

O comando npm run lint executa tsc --noEmit (checagem de tipos, não ESLint). O dossiê registra uma execução histórica com 66 erros de tipagem em 16/11/2026; a quantidade atual só deve ser declarada após nova execução.

No estado documental desta revisão (23/12/2026), não foi encontrado workflow em .github/workflows/ nem check obrigatório configurado para main. Portanto, não se deve presumir que os comandos acima tenham sido executados automaticamente no GitHub Actions para cada commit.

## 6. Status e limites conhecidos

- **Fase 1:** existe relatório de homologação datado de 06/11/2026. Isso registra a homologação daquele ciclo; não equivale a certificação de produção ou validação contínua.
- **Fase 2:** os módulos de aprendizagem cognitiva estão presentes no código e possuem relatórios/testes próprios. A jornada integral do estudante ainda requer validação ponta a ponta reproduzível e testes com usuários reais.
- **Tier 1:** valida referências estruturais e executa alertas determinísticos limitados. Ausência de alerta não prova correção científica.
- **Tier 2:** protótipo experimental opt-in. No Golden Dataset de 21 casos, houve concordância exata de status em 13/21 (61,9%), de relacionamento em 12/21 (57,1%) e concordância integral em 11/21 (52,4%). A análise binária SUPPORTED versus não-SUPPORTED coincidiu com o gabarito nos 21 casos dessa amostra construída; isso não demonstra 100% de confiabilidade geral nem imunidade contra alucinações.
- **Busca vetorial, OCR e voz:** têm limitações de desempenho/escopo registradas no dossiê. A integração nativa duplex Gemini Live não está implementada.

Não anunciar o NeuroClass AI como infalível, certificado contra alucinações ou validado em produção com base nos testes atuais.

## 7. Documentação e evidências

- [Dossiê técnico completo e handoff](docs/NEUROCLASS_AI_PROJECT_DOSSIER.md)
- [Índice geral da documentação](docs/README.md)
- [Índice dos planos](docs/planos/README.md)
- [Índice dos 43 relatórios técnicos](docs/relatorios/README.md)
- [Índice das 48 evidências visuais](docs/evidencias/README.md)
- [JSON bruto do Golden Dataset — 21 casos](docs/evidence/golden_dataset_run_1794846178874.json)

A documentação registra o que foi projetado, o que aparece implementado no código, o que foi testado e o que continua sem validação suficiente. Relatórios históricos descrevem o estado observado na data de sua emissão e não substituem a inspeção do código atual.
