# 04 · API ServeRest

Testes de API no [ServeRest](https://github.com/ServeRest/ServeRest), API brasileira criada para estudo de testes, **rodando localmente**.

## Missões
- [ ] Projeto Playwright com `webServer: { command: 'npx serverest@latest', port: 3000 }` no `playwright.config.js`
- [ ] Usuários e login: 200, 400, 401
- [ ] Produtos com token
- [ ] Coleção do Postman em `postman/` + execução com Newman
- [ ] Validação do formato das respostas (schema)

## Como rodar
```bash
npm ci
npx playwright test
npx newman run postman/serverest.postman_collection.json
```
