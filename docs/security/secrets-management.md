# Gestão de Segredos

Como segredos são armazenados e protegidos em cada ambiente.

## Local

`dotnet user-secrets`.

## Produção

Variáveis de ambiente.

## Regra

Segredos nunca em `appsettings` versionado; `.gitignore` protege `.env` e `appsettings.Development.json` com dados sensíveis.

## Fase Posterior

AWS Secrets Manager (com ADR).
