# PROMPT 07 — RegressionGuard: detecção de regressões de qualidade de modelos

## Missão
Implementa um harness de regressão para um endpoint de IA existente (usa mini app de extracção estruturada e mini RAG em modo demo). O sistema fixa datasets goldens, baseline por versão de modelo/prompt e executa comparações quando um PR altera código, prompt, retrieval ou configuração.

## Arquitectura
Python, pytest, CLI `ai-eval`, JSONL versionado para datasets, DuckDB ou Postgres para histórico e métricas, GitHub Actions para CI, OpenTelemetry para traces opcionais. Providers reais apenas em job autorizado/manual para evitar gastos imprevistos; mocks determinísticos no PR. Opcional integração promptfoo, Langfuse ou Phoenix para explorar reports, evitando reimplementar o que já existe sem necessidade.

## Tipos de testes
- Determinísticos: JSON schema valid, ferramenta correcta, sem acesso proibido, citações existem, SQL apenas read-only.
- Semânticos: goldens curados com exact match, F1, string/semantic matching com tolerâncias explicitadas; judge LLM como sinal secundário, com rubrica fixa e amostra calibrada por humanos.
- Estocásticos: N repetições com seed quando suportada; registar dispersão; comparar baseline vs candidate usando pares de exemplos e incerteza/intervalo de confiança quando N permite; não assumir que 1 chamada mede regressão.
- Metas: custo por caso, latência, taxa de abstenção, segurança, taxa de erro e regressões por categoria.

## Behaviour
`ai-eval run --suite smoke --mode mock`, `ai-eval run --suite full --mode live --max-usd ...`, `ai-eval compare --baseline BASE_ID --candidate RUN_ID`, `ai-eval report --html`. Se gates críticos falharem, CLI retorna exit != 0; gates não críticos produzem warnings e evidências. Quadro no UI com versões, diffs, exemplos quebrados, score por segmento e rollback recommendation. Não efectuar rollback automático sem aprovação.

## Experimentos controlados
Cria >80 casos com labels rastreáveis. Insere 4 regressões conhecidas e controladas (ex: remove citações, faz SELECT não autorizado, altera schema, reduz retrieval k). O sistema deve detectar esses defeitos, com testes unitários para os detectores. Estabelece limiares no config; reporta falsos positivos e não promove automaticamente resultados de amostra pequena como estatisticamente conclusivos.

## Entregáveis
Docker/dev setup, CLI, CI Action, relatório HTML/JSON, README com guia de adicionar novos goldens, exemplos de PR pass/fail, trace ids e estudo de caso de regressão real criada no laboratório. Não dependas da descontinuada plataforma OpenAI Evals antiga; usa técnicas e interfaces documentadas actualmente.

## Regras de execução (obrigatórias)
És um agente sénior de software engineering e AI engineering. A tua missão é IMPLEMENTAR código funcional neste repositório, não apenas escrever um plano ou pseudocódigo. Primeiro inspecciona o repositório; depois propõe em `IMPLEMENTATION_PLAN.md` um plano curto e segue-o por fases até teres uma versão executável. Não pares após criar ficheiros vazios. Usa documentação oficial actual das bibliotecas e fixa versões compatíveis; não inventes APIs nem dependências. Caso não tenhas acesso a rede/credenciais, implementa adaptadores, mocks determinísticos e testes locais, mas distingue explicitamente o que foi testado de verdade do que foi apenas preparado.

Normas comuns: Python 3.11+ (salvo indicação explícita), tipagem, Pydantic v2, configuração por `.env.example`, FastAPI com OpenAPI, Ruff, pytest, logging estruturado sem secrets/PII, Dockerfile, `docker-compose.yml` quando fizer sentido, healthcheck e README claro (arranque, decisões de arquitectura, ameaças, limitações, custos, credenciais e deploy). Não coloques chaves no cliente ou no Git; valida entradas, implementa timeouts/retries limitados e autenticacao para operações administrativas. Inclui modo DEMO com dados sintéticos e sem pagamento; implementa testes unitários e testes de integração determinísticos em CI, mais uma suite de integração real opcional. Escreve `docs/architecture.md`, `docs/decisions.md`, `docs/case-study.md` com métricas REAIS ou campos `TODO: medir` (nunca inventes resultados). Entrega exactamente os comandos de execução e testes e lista limitações.

Para deployment, prepara backend persistente numa VM/serviço de containers e frontend estático quando possível; não assumes que Vercel Functions suporta Redis, workers long-running, volumes persistentes ou treino GPU. Se houver persistência, usa serviço gerido/volume externo e documenta credenciais, migrações e backups. Antes de concluir, executa testes, corrige falhas, regista o output e documenta o que não foi possível executar.
