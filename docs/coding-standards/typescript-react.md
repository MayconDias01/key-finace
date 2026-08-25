# Padrões de Código TypeScript / React

Convenções obrigatórias para código TypeScript/React novo no projeto.

## Índice

- [Idioma](#idioma)
- [Nomenclatura](#nomenclatura)
- [Componentes e Props](#componentes-e-props)
- [Estado](#estado)
- [API](#api)
- [Erros](#erros)
- [Acessibilidade](#acessibilidade)
- [Segurança](#segurança)
- [Testes](#testes)

## Idioma

Inglês em identificadores.

## Nomenclatura

`PascalCase` para componentes e tipos; `camelCase` para funções e variáveis; `SCREAMING_SNAKE_CASE` para constantes globais.

## Componentes e Props

Função + hooks, sem classes. Props tipadas com `interface` ou `type`; evitar `any`.

## Estado

Local com `useState`/`useReducer`; global só quando necessário (Zustand ou Context).

## API

Cliente gerado do OpenAPI (`openapi-typescript` ou `orval`); não escrever fetch à mão.

## Erros

Tratados na borda (React Query/fetch layer); UI mostra estados de loading/error/empty.

## Acessibilidade

Semântica HTML, `aria-*` quando necessário, contraste WCAG AA mínimo.

## Segurança

Sanitizar renderização de HTML; nunca colocar token em `localStorage` sem justificativa; CSP configurado no servidor.

## Testes

Vitest + Testing Library; testar comportamento, não implementação.
