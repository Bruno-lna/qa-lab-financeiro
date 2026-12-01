# 02 · Laboratório: Banco Cerrado

Testes escritos no **QA Lab Financeiro**, contra o *Banco Cerrado*, um internet banking fictício com login, Pix, extrato e API, que tem **defeitos escondidos** de propósito.

Cada teste daqui foi validado de duas formas:
1. passa na versão correta do sistema;
2. **falha** na versão com defeito. Ou seja, o teste realmente protege a regra.

> Estes testes rodam no simulador do laboratório, não num site público. Os projetos 3 e 4 rodam em sistemas reais.

| Arquivo | O que cobre | Defeito que pega |
|---|---|---|
| `tests/login.spec.js` | Login válido | |
| `tests/login-invalido.spec.js` | Mensagem de erro de login | |
| `tests/bloqueio.spec.js` | Bloqueio após 3 tentativas | |
| `tests/pix.spec.js` | Pix de ponta a ponta com saldo | |
| `tests/pix-noturno.spec.js` | Valor-limite do Pix noturno | limite noturno |
| `tests/saldo.spec.js` | Débito do saldo após o Pix | saldo não debitado |
| `tests/api-login.spec.js` | API de login | |
| `tests/api-pix.spec.js` | API do Pix: 401 e 422 | |
| `tests/login.page.spec.js` | Page Object Model | |
| `tests/lgpd.spec.js` | CPF mascarado no extrato | CPF exposto |
| `tests/pix-revisado.spec.js` | Teste gerado por IA, revisado | |
| `tests/pix-noturno-gerado.spec.js` | Teste do Generator (IA) a partir do critério de aceite | limite noturno |
| `tests/pix-v2.spec.js` | Teste curado após mudança de interface (healer) | |
| `tests/regressao.spec.js` | Suíte de regressão final | os três |
