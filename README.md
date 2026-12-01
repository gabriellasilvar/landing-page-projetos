Landing Page | Projeto de estudo

Landing page de portfólio criada para praticar HTML e CSS. Todo o conteúdo é fictício: os textos, a foto e os projetos exibidos são apenas de exemplo, usados para treinar a construção de uma página completa.

**Veja online:** [gabriellasilvar.github.io/landing-page-projetos](https://gabriellasilvar.github.io/landing-page-projetos/)

---

## Pré-visualização

![Página inicial no computador](img/preview-desktop.png)

---

## Sobre o projeto

A página tem cinco partes:

- **Menu:** fixo no topo, com links para as seções (Home, Sobre e Projetos).
- **Home:** título de boas-vindas, uma frase de apresentação e o botão "Veja meus projetos", que rola até a seção de projetos.
- **Sobre:** apresentação profissional, com foto.
- **Projetos:** galeria com os projetos e o botão "Faça um orçamento".
- **Rodapé:** nome e direitos reservados.

O fundo roxo com o aro luminoso na Home e a continuação nas outras seções foram criados especialmente para este projeto.

## Recursos

- Layout responsivo com `flex` e media queries
- Menu fixo (`position: sticky`)
- Rolagem suave entre as seções
- Efeitos de hover nos links, botões e imagens
- Fundo em degradê roxo contínuo entre as seções

## Tecnologias

- HTML5
- CSS3
- [Google Fonts](https://fonts.google.com/) (Poppins)

## Estrutura de pastas

```
landing-page-projetos/
├── index.html
├── style.css
├── img/
│   ├── background-roxo.png
│   ├── background-roxo-continuacao.png
│   ├── background-roxo-continuacao2.png
│   ├── jovem-programadora-jpg.webp
│   ├── logo.png
│   ├── seta.png
│   ├── projeto1.png
│   ├── projeto2.png
│   ├── projeto3.png
│   └── preview-desktop.png
└── README.md
```

## Como rodar o projeto

1. Clone o repositório:

   ```bash
   git clone https://github.com/gabriellasilvar/landing-page-projetos.git
   ```

2. Entre na pasta:

   ```bash
   cd landing-page-projetos
   ```

3. Abra o arquivo `index.html` no navegador (ou use a extensão Live Server do VS Code).

## O que aprendi

- Estruturar uma página com HTML semântico (`nav`, `section`, `footer`)
- Posicionar elementos com Flexbox
- Usar imagens de fundo com `cover` e combinar seções sem emenda visível
- Tornar o layout responsivo com media queries
- Publicar um projeto no GitHub e no GitHub Pages


