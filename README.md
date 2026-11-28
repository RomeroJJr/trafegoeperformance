# Tráfego & Performance

Site de Romero Júnior: tráfego pago, sites, landing pages e WhatsApp automatizado, com aba de orçamento (`#orcamento`).

## Executar localmente

Com Python 3 instalado, na raiz do repositório:

```bash
python -m http.server 8000 --directory dist
```

Abra http://localhost:8000 no navegador. Para abrir já montada, sem a animação dos agentes: http://localhost:8000/#pronto

## Arquivos

- `dist/index.html`: a página inteira (HTML, CSS e JS num arquivo só).
- `dist/assets/romero.webp`: foto recortada do hero.

## Ajustes rápidos

- Preços: objeto `PRECOS` no script do `index.html` (`null` mostra "Sob orçamento").
- Desligar a animação dos agentes: `var semAgentes = true` no script do `<head>`.
