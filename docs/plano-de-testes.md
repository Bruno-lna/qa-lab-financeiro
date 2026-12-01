# Plano de testes

## Escopo
Fluxos críticos de um internet banking: autenticação, Pix, transferências e extrato, mais as APIs que os sustentam.

## Fora do escopo
Dados reais, ambientes de produção e sistemas de empresas.

## Estratégia
| Nível | O que cobre | Ferramenta |
|---|---|---|
| API | Regras de negócio, autenticação, contratos | Playwright Request, Postman, RestAssured |
| E2E | Fluxos críticos do cliente | Playwright |
| Exploratório | Usabilidade e casos não previstos | Manual, com charters |
| Performance | Picos de uso (ex.: Black Friday) | k6 |

## Técnicas
- Análise de valor-limite (ex.: R$ 999,99 / R$ 1.000,00 / R$ 1.000,01 no Pix noturno)
- Partição de equivalência
- Tabela de decisão para regras com horário e valor

## Critérios de entrada e saída
- Entrada: ambiente disponível e massa de dados fictícia criada pelo próprio teste
- Saída: testes críticos passando no pipeline e bugs registrados em `docs/bugs`

## Riscos
- Sites de demonstração públicos podem ficar instáveis ou apagar dados: os testes criam a própria massa.
