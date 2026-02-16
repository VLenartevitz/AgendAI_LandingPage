# AgendAI — Landing Page

Landing page do **AgendAI**, sistema de agendamentos para profissionais e negócios (professores, clínicas, prestadores de serviço).

## Como ver a página

Abra o arquivo `index.html` no navegador ou use um servidor local:

```bash
# Com Python
python -m http.server 8000

# Com Node (npx)
npx serve .
```

Depois acesse `http://localhost:8000` (ou a porta indicada).

## Estrutura

- **index.html** — estrutura da página (hero, para quem é, como funciona, benefícios, CTA)
- **styles.css** — estilos (cor principal `#66C4D9`)
- **script.js** — menu mobile

A logo na página está em SVG no próprio HTML. Se quiser usar a sua logo em PNG, coloque em `assets/logo.png` e substitua o `<svg class="logo-icon">` por `<img src="assets/logo.png" alt="AgendAI" class="logo-icon">`.
