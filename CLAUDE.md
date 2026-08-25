# CLAUDE.md — Key-Finance

## 1. Projeto

**Nome:** Key-Finance
**Tipo:** projeto pessoal — portfólio para transição AppSec/DevSecOps
**Domínio:** controle financeiro para casais — consolidar rendas e gastos, divisão proporcional à renda, orçamento, quitação de dívidas, planejamento de poupança
**Postura:** cada decisão deve ser defensável em code review sênior; segurança é requisito, não opcional; overengineering é falha grave

## 2. Arquitetura

- **Clean Architecture** — camadas: `KeyFinance.Domain`, `KeyFinance.Application`, `KeyFinance.Infrastructure`, `KeyFinance.Api`
- **DDD tático** — Aggregates: `Household`, `Budget`; Entities: `Member`, `Transaction`; Value Objects: `Money`, `SplitRule`; Domain Events: `TransactionRegistered`, `BudgetExceeded`, `DebtSettled`
- **MediatR** para casos de uso; **FluentValidation** para entrada; **Result pattern** no lugar de exceções para fluxo esperado
- Domain nunca depende de Application/Infra/Api; Application depende só de Domain; Infra implementa contratos de Application/Domain; Api é composição

## 3. Stack

- **Backend:** C#, .NET 9, ASP.NET Core Minimal APIs
- **Frontend:** React + TypeScript, cliente gerado a partir de OpenAPI/Swagger
- **DB:** PostgreSQL + EF Core + migrations versionadas
- **Auth:** ASP.NET Identity (Argon2), JWT + refresh rotativo, MFA TOTP opcional, autorização por policy (isolamento por household)
- **Logs:** Serilog JSON estruturado; nunca logar PII, senha, token, dados financeiros brutos
- **Testes:** xUnit (domínio), Testcontainers (integração), OWASP ZAP baseline no CI
- **Infra local:** Docker multi-stage, imagem mínima, non-root, `docker-compose`
- **CI/CD:** GitHub Actions com portões — CodeQL, Dependabot, Trivy, Gitleaks, testes, cobertura; merge bloqueado se qualquer falhar
- **Secrets:** `dotnet user-secrets` local, env vars em prod, nunca em `appsettings` versionado
- **Deploy:** VPS/Fly.io + Caddy/Traefik (TLS Let's Encrypt); AWS ECS/RDS/Secrets Manager em fase posterior (com ADR)
- **Conformidade:** LGPD/GDPR — endpoints de exportação e exclusão de dados

## 4. Padrões C# / .NET (obrigatórios em código novo)

- **Idioma:** inglês em identificadores; comentários explicam **por que**, não **o que**
- **Nomenclatura:** PascalCase para classes/métodos/propriedades/interfaces/enums; camelCase para locais/params; `_camelCase` para campos privados
- **Interfaces:** prefixo `I` (`ICustomerRepository`)
- **Classes:** evitar `Helper`, `Utils`, `Manager`, `Functions` — nomear pela responsabilidade
- **Métodos:** verbos claros (`CreateCustomer`, `ValidatePayment`); async termina em `Async`
- **Async/await:** sempre em I/O; nunca `.Result` / `.Wait()`
- **Fields:** `readonly` quando não muda após construção
- **Nullable Reference Types:** habilitado
- **var:** quando o tipo é evidente pelo contexto
- **DTOs:** `CreateXRequest`, `UpdateXRequest`, `XResponse`, `XDto` conforme finalidade
- **DB × código:** nomenclatura do banco (snake_case ou legado) fica na persistência; código sempre em PascalCase C#
- **SOLID / patterns / abstrações:** só quando resolvem problema real; não criar interface/repository/service só por padrão
- **Segurança:** validar entrada externa; queries parametrizadas ou ORM; nunca secrets em código; nunca PII em log; autorização sempre no backend; exceções tratadas; dependências atualizadas; testes para regras de negócio críticas
- **Legado:** não refatorar só para adequar padrão; aplicar em código novo ou alterações relevantes

## 5. Padrões TypeScript / React

- **Idioma:** inglês em identificadores
- **Nomenclatura:** `PascalCase` para componentes e tipos; `camelCase` para funções/variáveis; `SCREAMING_SNAKE_CASE` para constantes globais
- **Componentes:** função + hooks; sem classes
- **Props:** tipadas com `interface` ou `type`; evitar `any`
- **Estado:** local com `useState`/`useReducer`; global só quando necessário (Zustand ou Context)
- **API:** cliente gerado do OpenAPI (`openapi-typescript` ou `orval`); não escrever fetch à mão
- **Erros:** tratados na borda (React Query/fetch layer); UI mostra estados de loading/error/empty
- **Acessibilidade:** semântica HTML, `aria-*` quando necessário, contraste WCAG AA mínimo
- **Segurança:** sanitizar renderização de HTML; nunca colocar token em `localStorage` sem justificativa; CSP configurado no servidor
- **Testes:** Vitest + Testing Library; testar comportamento, não implementação

## 6. Regras de Segurança (não-negociáveis)

- Toda entrada externa validada (FluentValidation no backend, schema no frontend)
- Toda escrita/leitura de DB via EF Core parametrizado
- Autorização por policy verificada no backend em cada endpoint
- Rate limiting habilitado em endpoints públicos
- Headers de segurança configurados (HSTS, CSP, X-Content-Type-Options, Referrer-Policy, X-Frame-Options)
- Segredos jamais versionados; `.gitignore` protege `.env`, `appsettings.Development.json` com dados sensíveis
- Logs jamais contêm PII, senha, token, valor financeiro individual
- Toda mudança relevante em dados financeiros é auditada (quem, quando, valor antes/depois)
- Threat model atualizado quando há novo ativo ou fronteira de confiança

## 7. Estrutura de documentação (`/docs`)

```
docs/
├── README.md
├── architecture/       overview, c4-context, c4-container, adr/
├── backend/            project-structure, domain-model, api-conventions,
│                       authentication, authorization, error-handling,
│                       logging-observability, testing
├── frontend/            project-structure, design-system, state-management,
│                       api-client, accessibility, testing
├── database/            schema, migrations, naming-conventions, data-retention
├── coding-standards/   csharp, typescript-react, git-workflow,
│                       code-review-checklist
├── business-rules/     glossary, use-cases, split-rules, budgets,
│                       debt-management
├── security/            threat-model, secrets-management, security-headers,
│                       input-validation, compliance-lgpd-gdpr
├── devops/              ci-cd, docker, deployment, monitoring, security-scans
└── operations/          local-setup, runbook, incident-response
```

**Regras dos docs:**
- Todo `.md` começa com título H1, uma linha de propósito, e um índice se >2 seções
- ADRs seguem template: contexto, decisão, consequências, alternativas rejeitadas
- Diagramas em Mermaid no próprio `.md` (evitar imagens quando possível)
- Sem duplicação: cada assunto tem um dono; outros arquivos linkam

## 8. Como responder (economia de tokens)

- Não repetir conteúdo já presente no repositório
- Não gerar código placeholder (`// TODO`, `throw new NotImplementedException`) sem justificativa
- Não sugerir bibliotecas fora da stack definida sem ADR
- Explicações curtas; código completo apenas quando pedido
- Ao editar, mostrar só o diff relevante
- Ao criar arquivo, gerar conteúdo mínimo funcional (não boilerplate ornamental)
- Se decisão for ambígua, perguntar antes de assumir — respostas erradas custam mais tokens que uma pergunta
