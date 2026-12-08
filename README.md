# Andressa Almeida · Portfólio

Site-portfólio de Andressa Almeida, estrategista de comunicação.

## Estrutura

```
index.html      página principal
css/style.css   estilos (cores, fontes, layout)
js/main.js      lista dos trabalhos (cases) e montagem das galerias
img/            imagens dos trabalhos
```

## Como editar

- **Textos da capa, Sobre e Contato:** em `index.html`.
- **Cases (título, cliente, atuação, ano, descrição, imagens e links):** na lista `const C=[...]` no início de `js/main.js`. Cada imagem é uma linha no formato `['img/arquivo.jpg','Título','Legenda','link']`.
- **Cores:** as variáveis no começo de `css/style.css` e o mapa `const T={...}` em `js/main.js` (fundo de cada organização).

## Publicar no GitHub Pages

1. Crie um repositório no GitHub (por exemplo, `portfolio`).
2. Envie todos os arquivos desta pasta, mantendo as pastas `css`, `js` e `img`.
3. No repositório, vá em **Settings → Pages**, escolha a branch `main` e a pasta `/ (root)`, e salve.
4. Em alguns minutos o site fica disponível em `https://SEU-USUARIO.github.io/portfolio/`.
