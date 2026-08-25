# Visão Geral da Arquitetura

Descreve a arquitetura macro do Key-Finance e as decisões estruturais do sistema.

## Índice

- [Estilo Arquitetural](#estilo-arquitetural)
- [Camadas](#camadas)
- [Padrões Táticos (DDD)](#padrões-táticos-ddd)
- [Diagramas](#diagramas)

## Estilo Arquitetural

Clean Architecture. A regra de dependência é fixa: `Domain` nunca depende de `Application`/`Infrastructure`/`Api`; `Application` depende só de `Domain`; `Infrastructure` implementa contratos definidos em `Application`/`Domain`; `Api` é a camada de composição.

## Camadas

- `KeyFinance.Domain`
- `KeyFinance.Application`
- `KeyFinance.Infrastructure`
- `KeyFinance.Api`

## Padrões Táticos (DDD)

Ver [domain-model.md](../backend/domain-model.md) para Aggregates, Entities, Value Objects e Domain Events. Casos de uso via MediatR, validação via FluentValidation, fluxo esperado via Result pattern (sem exceções para controle de fluxo).

## Diagramas

> TODO: definir
