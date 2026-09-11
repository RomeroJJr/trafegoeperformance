# Tráfego & Performance

Site de Romero Júnior, com apresentação de serviços, simulador, FAQ e contato.

## Executar localmente

Com Python 3 instalado, na raiz do repositório:

```bash
python -m http.server 8000 --directory dist
```

Abra http://localhost:8000 no navegador.

## Arquivos

- `dist/index.html`: conteúdo da página.
- `dist/style.css`: estilos, responsividade e animações.
- `dist/app.js`: interações e simulador.
- `dist/assets/`: vídeo e imagem usados no site.

O projeto é estático e não exige instalação de dependências ou compilação. Para hospedar, publique o conteúdo de `dist`.

Esta é uma cópia do site no GitHub. Alterações neste repositório não são publicadas automaticamente no Sites.
