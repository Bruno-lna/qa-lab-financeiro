# 07 · IA aplicada a testes

Como uso IA para testar melhor, e como testo sistemas de IA.

| Pasta / arquivo | O que mostra |
|---|---|
| `prompts/` | Prompts de teste versionados: casos de teste, massa sintética |
| `relatorios/chatbot-ce.md` | Testes de um chatbot bancário: prompt injection, alucinação, vazamento |
| QA Autopilot | Gerador de casos de teste com IA (link quando publicado) |
| Playwright MCP | Demonstração da IA dirigindo o navegador, com relatório |

## Regras que sigo
1. Nenhum dado real vai para uma IA externa. Uso dados sintéticos.
2. Todo código gerado por IA é lido, executado e revisado.
3. A IA pode consertar localizadores, mas nunca enfraquecer asserções.
