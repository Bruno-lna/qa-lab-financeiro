# QA Lab Financeiro

[![Testes](https://github.com/Bruno-lna/qa-lab-financeiro/actions/workflows/testes.yml/badge.svg)](https://github.com/Bruno-lna/qa-lab-financeiro/actions/workflows/testes.yml)

Portfólio de **automação de testes para o setor financeiro**: testes de interface com Playwright, testes de API, Java com RestAssured, BDD e **IA aplicada a testes**.

Sou analista de QA com experiência em homologação de software bancário, testes manuais e BDD. Este repositório registra a minha transição para QA Automation: cada pasta é um projeto, e cada commit é uma missão concluída.

> Todos os dados usados aqui são **fictícios**. Nenhum dado de cliente, de produção ou de empresa entra neste repositório.

## Stack

| Área | Ferramentas |
|---|---|
| Linguagens | JavaScript, Java |
| Testes de interface (E2E) | Playwright |
| Testes de API | Playwright Request, Postman, Newman, RestAssured, JUnit 5 |
| BDD | Gherkin |
| IA aplicada a testes | Engenharia de prompt, Playwright MCP, Test Agents, testes de chatbot |
| CI/CD e performance | GitHub Actions, k6 |

## Projetos

| # | Pasta | O que demonstra | Status |
|---|---|---|---|
| 1 | [01-logica-javascript](01-logica-javascript) | Lógica com regras bancárias: tarifas, centavos, limite do Pix, LGPD | Em construção |
| 2 | [02-laboratorio-banco-cerrado](02-laboratorio-banco-cerrado) | Testes E2E e de API escritos no laboratório, contra um internet banking simulado | Em construção |
| 3 | [03-parabank-playwright](03-parabank-playwright) | Suíte E2E no ParaBank (banco de demonstração da Parasoft) com Page Objects | Planejado |
| 4 | [04-api-serverest](04-api-serverest) | Testes de API no ServeRest com Playwright, Postman e Newman | Planejado |
| 5 | [05-java-restassured](05-java-restassured) | A mesma API testada em Java com JUnit 5 e RestAssured | Planejado |
| 6 | [06-bdd-gherkin](06-bdd-gherkin) | Cenários Gherkin com valores-limite | Planejado |
| 7 | [07-ia-aplicada](07-ia-aplicada) | Prompts versionados, geração de testes com IA, healer e QA de chatbot | Planejado |
| 8 | [08-ci-e-performance](08-ci-e-performance) | Pipeline no GitHub Actions e teste de carga com k6 | Planejado |

## Como os testes são organizados

- **Pirâmide de testes:** mais testes de API (rápidos e estáveis), poucos E2E nos fluxos críticos (login, Pix, extrato).
- **Valores-limite** em toda regra com limite ou horário.
- **Localizadores semânticos** (`getByRole`, `getByLabel`), sem esperas fixas.
- **Bugs** documentados em [docs/bugs](docs/bugs) no formato: Título, Caminho, Resultado Atual, Resultado Esperado.

## Como rodar

Cada pasta tem o próprio README com os comandos. Requisitos gerais: Node.js LTS e, para o projeto 5, Java 17+ e Maven.

```bash
cd 03-parabank-playwright
npm ci
npx playwright install
npx playwright test
npx playwright show-report
```

## Documentação

- [Plano de testes](docs/plano-de-testes.md)
- [Modelo de bug](docs/bugs/MODELO.md)
- [Diário de bordo](docs/diario-de-bordo.md): o que aprendi em cada semana

## Contato

[LinkedIn](https://www.linkedin.com/) · [GitHub](https://github.com/Bruno-lna)
