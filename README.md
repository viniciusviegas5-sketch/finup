# FinUp

App gratuito de finanças pessoais. Você anota gastos falando ou escrevendo, e acompanha gastos fixos, parcelas, fatura do cartão, metas e relatórios.

- Funciona direto no navegador e pode ser instalado no celular.
- Os dados ficam salvos só no aparelho de cada pessoa, sem servidor e sem conta.
- Para usar em outro aparelho: Ajustes → "Copiar código" num aparelho e "Colar código" no outro.

## Publicar no GitHub Pages

1. Crie um repositório público chamado `finup`.
2. Envie todos os arquivos desta pasta (`index.html`, `manifest.webmanifest`, `sw.js` e a pasta `icons`).
3. No repositório, vá em Settings → Pages → Branch: `main`, pasta `/ (root)` → Save.
4. Em cerca de 1 minuto o app fica no ar em `https://SEU-USUARIO.github.io/finup/`.

Ao atualizar o app, troque o número em `const CACHE = 'finup-v1'` no `sw.js` (por exemplo, para `finup-v2`) para que os celulares baixem a versão nova.
