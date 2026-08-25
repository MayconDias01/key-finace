# Checklist de Code Review

Itens obrigatórios de verificação em toda revisão de código.

## Segurança

- Toda entrada externa validada (FluentValidation no backend, schema no frontend)
- Toda escrita/leitura de DB via EF Core parametrizado
- Autorização por policy verificada no backend em cada endpoint
- Rate limiting habilitado em endpoints públicos
- Headers de segurança configurados (HSTS, CSP, X-Content-Type-Options, Referrer-Policy, X-Frame-Options)
- Segredos jamais versionados
- Logs jamais contêm PII, senha, token, valor financeiro individual
- Mudanças relevantes em dados financeiros são auditadas (quem, quando, valor antes/depois)

## Arquitetura

- Regra de dependência entre camadas respeitada (`Domain` não depende de `Application`/`Infrastructure`/`Api`)

## Overengineering

Cada decisão deve ser defensável em code review sênior. Overengineering é falha grave — sem abstrações que não resolvem um problema real.
