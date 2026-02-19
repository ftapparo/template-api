# Modelo API

![Node](https://img.shields.io/badge/node-20%2B-339933?logo=node.js&logoColor=white)
![npm](https://img.shields.io/badge/npm-10%2B-CB3837?logo=npm&logoColor=white)
![TypeScript](https://img.shields.io/badge/typescript-5.8.2-3178C6?logo=typescript&logoColor=white)
![Express](https://img.shields.io/badge/express-4.21.1-000000?logo=express&logoColor=white)
![Swagger UI](https://img.shields.io/badge/swagger--ui--express-5.0.1-85EA2D?logo=swagger&logoColor=000)
![ESLint](https://img.shields.io/badge/eslint-9.15.0-4B32C3?logo=eslint&logoColor=white)

Modelo de API em Node.js + TypeScript para iniciar novos projetos com estrutura limpa, padrão reutilizável e documentação integrada.

## Sobre

Este repositório foi criado para servir como base pública de novas APIs.  
A ideia é reduzir tempo de bootstrap e manter consistência técnica entre projetos.

## Como usar este modelo

Você pode usar de duas formas:

1. Clique em **Use this template** no GitHub para criar um novo repositório.
2. Faça um **Fork** deste repositório.

Depois, clone o repositório criado para sua máquina.

## Stack técnica (versões usadas)

- Node.js 20+
- TypeScript `5.8.2`
- Express `4.21.1`
- swagger-ui-express `5.0.1`
- dotenv `16.5.0`
- ts-node-dev `2.0.0`
- ESLint `9.15.0`
- Jest `30.0.5`
- Supertest `7.1.4`

## Requisitos

- Node.js 20+
- npm 10+

## Instalação

```bash
npm install
```

## Execução local

```bash
npm run dev
```

## Build e execução de produção

```bash
npm run build
npm start
```

## Testes

```bash
npm run test
npm run test:watch
npm run test:coverage
```

## Instruções para LLMs (Codex/Copilot)

Este projeto possui um guia oficial para assistentes de código:

- `docs/llm-style-guide.md` -> fonte única de verdade (arquitetura, padrões, swagger e naming)
- `AGENTS.md` -> entrada para agentes
- `.github/copilot-instructions.md` -> entrada para GitHub Copilot (VSCode)

Se você alterar padrões do modelo, atualize primeiro `docs/llm-style-guide.md`.

## Contribuições

Contribuições são bem-vindas para evoluir o modelo.

Fluxo recomendado:

1. Faça um Fork do projeto
2. Crie uma branch para sua melhoria (`feat/minha-melhoria`)
3. Commit suas alterações
4. Abra um Pull Request com descrição clara do que foi alterado

## Autor

Projeto mantido por **Flavio**.

Se você encontrou este repositório publicamente, pode usar como base para seus projetos.