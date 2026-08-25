# Padrões de Código C# / .NET

Convenções obrigatórias para código C#/.NET novo no projeto.

## Índice

- [Idioma](#idioma)
- [Nomenclatura](#nomenclatura)
- [Async/Await](#asyncawait)
- [Fields e Nullable](#fields-e-nullable)
- [DTOs](#dtos)
- [SOLID e Abstrações](#solid-e-abstrações)
- [Segurança](#segurança)
- [Legado](#legado)

## Idioma

Inglês em identificadores; comentários explicam **por que**, não **o que**.

## Nomenclatura

- PascalCase: classes, métodos, propriedades, interfaces, enums
- camelCase: locais e parâmetros
- `_camelCase`: campos privados
- Interfaces com prefixo `I` (`ICustomerRepository`)
- Evitar `Helper`, `Utils`, `Manager`, `Functions` — nomear pela responsabilidade
- Métodos com verbos claros (`CreateCustomer`, `ValidatePayment`); métodos assíncronos terminam em `Async`

## Async/Await

Sempre em I/O; nunca `.Result` / `.Wait()`.

## Fields e Nullable

`readonly` quando o campo não muda após construção. Nullable Reference Types habilitado. `var` quando o tipo é evidente pelo contexto.

## DTOs

`CreateXRequest`, `UpdateXRequest`, `XResponse`, `XDto` conforme finalidade.

## SOLID e Abstrações

Só aplicar quando resolvem um problema real; não criar interface/repository/service só por padrão.

## Segurança

Validar entrada externa; queries parametrizadas ou ORM; nunca secrets em código; nunca PII em log; autorização sempre no backend; exceções tratadas; dependências atualizadas; testes para regras de negócio críticas.

## Legado

Não refatorar código legado só para adequar ao padrão; aplicar em código novo ou alterações relevantes.
