# Cliente de API

Como o frontend consome a API backend.

## Geração

Cliente gerado a partir de OpenAPI/Swagger (`openapi-typescript` ou `orval`) — não escrever fetch à mão.

## Tratamento de Erros

Tratado na borda (camada de fetch/React Query); UI mostra estados de loading/error/empty.
