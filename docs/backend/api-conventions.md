# Convenções de API

Padrões para desenho e nomenclatura de endpoints da API.

## Índice

- [Estilo](#estilo)
- [Casos de Uso](#casos-de-uso)
- [Validação](#validação)
- [DTOs](#dtos)
- [Tratamento de Erros](#tratamento-de-erros)
- [Documentação](#documentação)

## Estilo

ASP.NET Core Minimal APIs.

## Casos de Uso

MediatR.

## Validação

FluentValidation na entrada.

## DTOs

`CreateXRequest`, `UpdateXRequest`, `XResponse`, `XDto` conforme finalidade.

## Tratamento de Erros

Result pattern — ver [error-handling.md](error-handling.md).

## Documentação

OpenAPI/Swagger, fonte do cliente gerado no frontend.
