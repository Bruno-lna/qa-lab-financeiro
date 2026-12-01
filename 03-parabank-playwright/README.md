# 03 · ParaBank com Playwright

Suíte E2E no [ParaBank](https://parabank.parasoft.com/parabank/index.htm), banco de demonstração da Parasoft, feito para estudo de testes.

## Missões
- [ ] Criar o projeto: `npm init playwright@latest` (nesta pasta)
- [ ] Login válido e inválido
- [ ] Transferência entre contas verificando os saldos
- [ ] Page Objects em `pages/`
- [ ] Bugs encontrados em `../docs/bugs`

## Cuidados
O site público às vezes fica instável e apaga os dados periodicamente. Os testes devem **criar a própria massa** (cadastro de usuário no começo) e nunca depender de dados antigos.

## Como rodar
```bash
npm ci
npx playwright install
npx playwright test
```
