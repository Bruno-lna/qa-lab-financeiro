# 08 · CI/CD e performance

- O pipeline real deste repositório está em [`.github/workflows/testes.yml`](../.github/workflows/testes.yml) e roda a cada push.
- `k6/carga-pix.js`: teste de carga com usuários virtuais e thresholds, **sempre contra o ServeRest local**, nunca contra servidores públicos.

```bash
npx serverest@latest &
k6 run k6/carga-pix.js
```
