<div align="center">

<img src="assets/Logo.svg" alt="TechNews" width="260">

### Portal de notícias sobre tecnologia, feito com HTML e CSS puros

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css&logoColor=white)
![CSS Grid](https://img.shields.io/badge/CSS_Grid-1D4ED8?style=for-the-badge)

[Sobre](#-sobre-o-projeto) •
[Preview](#-preview) •
[Tecnologias](#-tecnologias-e-técnicas) •
[Estrutura](#-estrutura-do-projeto) •
[Como executar](#-como-executar)

</div>

---

## 📰 Sobre o projeto

O **TechNews** é a página inicial de um portal de notícias de tecnologia, com tema escuro e layout editorial. O objetivo é praticar a construção de um layout com várias seções e hierarquias visuais diferentes usando apenas **HTML semântico** e **CSS moderno**, sem frameworks, bibliotecas ou JavaScript.

## 🖼 Preview

![Página completa do TechNews](assets/screenshots/preview-completo.png)

## 🧩 Seções da página

### Cabeçalho e destaques

Menu principal com logo centralizado, barra de categorias e um mosaico com uma manchete em destaque ao lado de quatro cards. O texto fica sobre a imagem, com um degradê que garante a leitura.

![Cabeçalho e destaques](assets/screenshots/destaques.png)

### Mais lidas da semana

Quatro notícias em colunas, cada uma com a etiqueta de categoria sobre a imagem.

![Mais lidas da semana](assets/screenshots/mais-lidas.png)

### Inteligência Artificial e "Viu isso aqui?"

Duas colunas: à esquerda, matérias com resumo; à direita, um anúncio e uma lista compacta de notícias.

![Destaques de IA e barra lateral](assets/screenshots/ia-e-lateral.png)

## 🚀 Tecnologias e técnicas

| Recurso | Onde foi usado |
| --- | --- |
| **HTML semântico** | `header`, `nav`, `main`, `section`, `article`, `aside`, `figure` e `figcaption` |
| **CSS Grid** | Estrutura geral da página e das seções |
| **`grid-template-areas`** | Posicionamento de destaques, mais lidas, IA e barra lateral |
| **Variáveis CSS** | Cores e tipografia centralizadas no `:root` |
| **CSS Nesting nativo** | Estilos aninhados sem pré-processador |
| **Seletor `:has()`** | Espaçamento diferente para os cards menores |
| **Pseudo-elemento `::before`** | Degradê sobre as imagens dos destaques |
| **Classes utilitárias** | `.grid`, `.gap-16`, `.text-xl` e outras reaproveitáveis |
| **Google Fonts** | Fonte [Archivo](https://fonts.google.com/specimen/Archivo) |

### Organização do layout

```css
main {
    grid-template-columns: 2fr 1.5fr;
    grid-template-areas:
        "featured featured"
        "weekly   weekly"
        "ai       aside";
}
```

## 🎨 Guia de estilo

| Cor | Hex | Variável |
| --- | --- | --- |
| ![](https://img.shields.io/badge/-0F172A-0F172A?style=flat-square) Fundo | `#0F172A` | `--bg-color` |
| ![](https://img.shields.io/badge/-1E293B-1E293B?style=flat-square) Bordas | `#1E293B` | `--stroke-color` |
| ![](https://img.shields.io/badge/-60A5FA-60A5FA?style=flat-square) Destaque claro | `#60A5FA` | `--brand-color-light` |
| ![](https://img.shields.io/badge/-1D4ED8-1D4ED8?style=flat-square) Destaque escuro | `#1D4ED8` | `--brand-color-dark` |
| ![](https://img.shields.io/badge/-F1F5F9-F1F5F9?style=flat-square) Texto principal | `#F1F5F9` | `--text-color-primary` |
| ![](https://img.shields.io/badge/-CBD5E1-CBD5E1?style=flat-square) Texto secundário | `#CBD5E1` | `--text-color-secondary` |

## 📁 Estrutura do projeto

```text
.
├── index.html          # Marcação da página
├── styles/
│   ├── index.css       # Ponto de entrada: importa os demais
│   ├── global.css      # Reset, variáveis e layout principal
│   ├── utility.css     # Classes utilitárias
│   ├── header.css      # Cabeçalho e navegação
│   └── sections.css    # Seções de notícias e barra lateral
├── assets/
│   ├── icons/          # Ícones em SVG
│   ├── images/         # Imagens das notícias
│   ├── screenshots/    # Capturas de tela deste README
│   ├── Logo.svg
│   └── Ads.png
```

## 💻 Como executar

Não é preciso instalar dependências nem compilar nada.

```bash
git clone https://github.com/liposoprogramador/fullstack-projeto-portal-de-noticias.git
cd fullstack-projeto-portal-de-noticias
```

Depois, abra o arquivo `index.html` no navegador. No VS Code, também é possível usar a extensão **Live Server**.

> Use uma versão recente do navegador, pois o projeto depende de CSS Nesting e `:has()`.

## 🔭 Próximos passos

- [ ] Tornar o layout responsivo para tablets e celulares (hoje ele é pensado para telas de 1280px ou mais)
- [ ] Criar as páginas das categorias e das notícias
- [ ] Implementar o menu e a busca
- [ ] Publicar com GitHub Pages

## 👤 Autor

Desenvolvido por [@liposoprogramador](https://github.com/liposoprogramador).

---

<div align="center">

As notícias são fictícias e usadas apenas para fins de estudo.

</div>
