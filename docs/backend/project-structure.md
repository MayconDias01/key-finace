# Estrutura do Projeto Backend

Organização de pastas e camadas do backend .NET.

## Camadas

- `KeyFinance.Domain`
- `KeyFinance.Application`
- `KeyFinance.Infrastructure`
- `KeyFinance.Api`

Regra de dependência: `Domain` independente; `Application` depende só de `Domain`; `Infrastructure` implementa contratos de `Application`/`Domain`; `Api` é composição.

## Convenções de Pastas

> TODO: definir
