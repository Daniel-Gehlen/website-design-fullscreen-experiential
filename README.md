### 📄 About (English)
**Fullscreen Experiential Website** - An immersive cinematic prototype built with HTML5 and CSS3. Features full-viewport gradient background simulating video, transparent floating logo with text-stroke effect, animated CTA button with pulse, subtle corner menu, decorative floating particles, and smooth scroll indicators. Implements CSS animations (float, pulse, gradient shifts), backdrop filters, and responsive design. Perfect for movie sites, luxury brands, and immersive experiences.

---

### 📚 README.md

```markdown
# 🎬 Immerse - Design Fullscreen / Experiencial

![Versão](https://img.shields.io/badge/versão-1.0.0-blue)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)
![Animações](https://img.shields.io/badge/animações-CSS-FFD700)
![Responsivo](https://img.shields.io/badge/responsivo-sim-success)

## 📋 Sobre o Projeto

Este é um protótipo funcional de um site com **Design Fullscreen / Experiencial**, desenvolvido a partir de um diagrama ASCII art. O projeto demonstra um layout imersivo com imagens/vídeos em tela cheia, elementos flutuantes e animações, típico de sites de filmes, produtos de luxo e experiências interativas.

### 🎯 Características do Design

- Background em tela cheia (simulando vídeo/imagem)
- Elementos sobrepostos com transparência
- Logo flutuante com efeito de contorno
- Botão CTA com animação pulse
- Menu sutil no canto superior direito
- Elementos decorativos flutuantes
- Indicador de scroll animado
- Experiência cinematográfica e imersiva

## 🏗️ Estrutura do Site

```
+--------------------------------------------------------------------+
|                                                                    |
|                                                                    |
|                                                                    |
|                                                                    |
|              [VÍDEO/IMAGEM DE FUNDO                                |
|                  EM TELA CHEIA]                                    |
|                                                                    |
|                                                                    |
|           LOGO TRANSPARENTE (SUPERPOSTO)                           |
|                                                                    |
|                                                                    |
|           [BOTÃO CTA FLUTUANTE]                                    |
|                                                                    |
|                                                                    |
|                                                                    |
|                                                                    |
|                                                                    |
|      MENU SUTIL NO CANTO                                           |
|                                                                    |
+--------------------------------------------------------------------+
```

## ✨ Funcionalidades Implementadas

### Background Fullscreen

- ✅ Gradiente animado simulando vídeo/cinema
- ✅ Cores: azul escuro (#000428) a azul médio (#004e92)
- ✅ Animação gradient de 15s em loop
- ✅ Overlay escuro radial para destacar conteúdo

### Logo Transparente Superposto

- ✅ Título "IMMERSE" em **120px** no desktop
- ✅ Efeito `-webkit-text-stroke` com contorno branco
- ✅ Texto transparente com sombra dourada
- ✅ Animação flutuante (float) de 6s
- ✅ Subtítulo "CINEMATIC EXPERIENCE" com blur e borda

### Botão CTA Flutuante

- ✅ Botão "EXPLORAR" em dourado (#ffd700)
- ✅ Padding: 20px 60px, border-radius 60px
- ✅ Animações: fadeInUp + pulse (3s infinito)
- ✅ Efeito hover: escala 1.1 + sombra branca
- ✅ Cursor pointer com feedback visual

### Menu Sutil no Canto

- ✅ Posição: topo direito (40px da borda)
- ✅ 3 links: HISTÓRIA, GALERIA, CONTATO
- ✅ Efeito hover: borda dourada + translateY
- ✅ Backdrop-filter: blur(5px) no fundo
- ✅ Opacidade reduz no scroll (0.3)

### Elementos Flutuantes Decorativos

- ✅ 5 partículas (✦ e ✧) espalhadas pela tela
- ✅ Animação `floatRandom` de 15s a 30s
- ✅ Movimento em trajetória circular
- ✅ Opacidade variável entre 0.1 e 0.2
- ✅ Totalmente decorativos (pointer-events: none)

### Indicador de Scroll

- ✅ "▼ DESCUBRA MAIS ▼" centralizado no fundo
- ✅ Animação bounce infinita (2s)
- ✅ Fundo semitransparente com blur
- ✅ Clique leva à seção secundária (smooth scroll)

### Seção Secundária

- ✅ Para demonstrar continuidade do site
- ✅ Título gradiente dourado-branco
- ✅ Texto explicativo sobre design experiencial
- ✅ Altura: 50vh, fundo preto (#111)

### Rodapé

- ✅ Copyright e créditos
- ✅ Design minimalista, texto em cinza escuro
- ✅ Referência ao diagrama ASCII art

### Animações CSS

- ✅ `@keyframes float` - movimento vertical suave
- ✅ `@keyframes pulse` - escala suave no botão
- ✅ `@keyframes fadeInUp/Down` - entrada de elementos
- ✅ `@keyframes bounce` - indicador de scroll
- ✅ `@keyframes floatRandom` - partículas flutuantes
- ✅ `@keyframes gradient` - fundo dinâmico

## 🎨 Paleta de Cores

| Cor | Hexadecimal | Uso |
|-----|-------------|-----|
| Azul Escuro | `#000428` | Fundo gradiente |
| Azul Médio | `#004e92` | Fundo gradiente |
| Dourado | `#ffd700` | Botão, detalhes, sombras |
| Branco | `#ffffff` | Textos, contornos |
| Branco 0.7 | `rgba(255,255,255,0.7)` | Menu, subtítulo |
| Preto | `#000000` | Fundo base |
| Cinza | `#444` | Rodapé |

## 📱 Responsividade

O layout se adapta mantendo a experiência imersiva:

- **Desktop (1200px+):** Logo 120px, botão grande, menu horizontal
- **Tablet (768px - 1199px):**
  - Logo reduz para 60px
  - Botão com padding 15px 40px
  - Menu mantém horizontal
- **Mobile (< 768px):**
  - Logo 40px, letter-spacing reduzido
  - Menu vira coluna no canto direito
  - Botão em tamanho adequado para toque

## 🔗 Links e Navegação

| Elemento | Ação (alerta) |
|----------|---------------|
| Botão CTA "EXPLORAR" | "Iniciar experiência imersiva" |
| Menu HISTÓRIA | "História" |
| Menu GALERIA | "Galeria" |
| Menu CONTATO | "Contato" |
| Scroll Indicator | Scroll suave para seção secundária |

## 🚀 Como Executar

1. Clone este repositório
2. Abra o arquivo `index.html` em qualquer navegador moderno
3. Visualize em tela cheia para melhor experiência
4. Observe as animações e elementos flutuantes
5. Clique no botão CTA e menu para interagir
6. Role a página para ver o indicador de scroll

## 💻 Tecnologias Utilizadas

- **HTML5 semântico** - Estrutura imersiva
- **CSS3 Avançado:**
  - **Viewport units** (vh, vw) para tela cheia
  - **Animações keyframes** (6 animações diferentes)
  - **Gradientes lineares** e radiais
  - **Text-stroke** para logo transparente
  - **Backdrop-filter** para efeito glassmorphism
  - **Transforms** e transitions
  - **Flexbox** para centralização
  - **Media queries** para responsividade
- **JavaScript mínimo** - Scroll opacity e smooth scroll
- **Tipografia** - Montserrat, Helvetica Neue

## 📊 Animações Detalhadas

| Animação | Elemento | Duração | Efeito |
|----------|----------|---------|--------|
| float | Logo | 6s | Movimento vertical |
| pulse | Botão CTA | 3s | Escala suave |
| fadeInDown | Logo | 1.5s | Entrada |
| fadeInUp | Botão | 1.5s | Entrada atrasada |
| bounce | Scroll indicator | 2s | Salto vertical |
| floatRandom | Partículas | 15-30s | Trajetória circular |
| gradient | Background | 15s | Mudança de cor |

## 📌 Casos de Uso

Este template é ideal para:

- **Sites de filmes** - Trailers, estreias, campanhas
- **Produtos de luxo** - Relógios, joias, automóveis
- **Experiências imersivas** - Realidade virtual, eventos
- **Landing pages criativas** - Campanhas publicitárias
- **Portfólios de arte** - Artistas visuais
- **Marcas de moda** - Desfiles, coleções especiais
- **Jogos** - Páginas de lançamento

## 🧩 Diferenciais

- ✅ **Background animado** simulando vídeo sem performance pesada
- ✅ **Logo transparente** com text-stroke (efeito premium)
- ✅ **Botão com dupla animação** (entrada + pulse contínuo)
- ✅ **Menu que reduz opacidade no scroll** (UX inteligente)
- ✅ **Partículas flutuantes** com trajetórias únicas
- ✅ **Indicador de scroll** funcional e animado
- ✅ **Seção secundária** para demonstrar continuidade
- ✅ **ASCII art demonstrativo** integrado ao design
- ✅ **Sem dependências externas** - CSS puro

## 🧪 Validação do ASCII Art

| Elemento ASCII | Implementação |
|----------------|---------------|
| VÍDEO/IMAGEM DE FUNDO EM TELA CHEIA | ✅ Gradiente animado full-viewport |
| LOGO TRANSPARENTE SUPERPOSTO | ✅ "IMMERSE" com text-stroke |
| BOTÃO CTA FLUTUANTE | ✅ Botão dourado com pulse |
| MENU SUTIL NO CANTO | ✅ 3 links no topo direito |
| Elementos sobrepostos | ✅ Partículas flutuantes |

## 👨‍💻 Autor

Desenvolvido como demonstração de design fullscreen/experiencial baseado em diagrama ASCII art por Daniel Gehlen.

---

## 📝 Notas de Versão

### v1.0.0 (24/02/2026)

- ✅ Implementação completa do design ASCII art
- ✅ Background gradiente animado (fullscreen)
- ✅ Logo transparente com animação float
- ✅ Botão CTA com pulse e efeitos hover
- ✅ Menu sutil no canto superior direito
- ✅ 5 partículas flutuantes decorativas
- ✅ Indicador de scroll com smooth scroll
- ✅ Seção secundária de conteúdo
- ✅ Rodapé minimalista
- ✅ Design responsivo (3 breakpoints)
- ✅ 6 animações CSS diferentes
- ✅ Todos elementos interativos

### Próximas Melhorias (Sugestões)

- [ ] Vídeo real em vez de gradiente (YouTube/Vimeo embed)
- [ ] Parallax no scroll
- [ ] Mais elementos flutuantes (3D)
- [ ] Efeitos de mouse (partículas seguem cursor)
- [ ] Transições entre seções
- [ ] Áudio ambiente (com controle)
- [ ] Modo tela cheia com toggle
- [ ] Galeria de imagens em lightbox

---

**📅 Última atualização:** 24 de Fevereiro de 2026
