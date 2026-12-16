# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Visão geral

Página pessoal de Vitor Machado (`www.vitormach.dev`), servida pelo GitHub Pages a partir do branch `master` (build automático do Jekyll; não há `_site` versionado nem workflow em `.github/`). Não há Gemfile, testes, lint ou etapa de build local — qualquer push para `master` publica o site.

O layout atual é o segundo redesenho de 2026: editorial, papel/carvão quentes, títulos em serifa, identidade tirada do próprio Vitor (a marca ◇ e a epidemia SIR do fundo do hero — um easter egg, sem legenda — vêm do doutorado em lógica; a galeria e a panorâmica do Contact são fotos dele no Unsplash). A especificação viva do design — tokens, componentes, princípios de interação e regras para edição assistida por IA — está em **`DESIGN.md`**. Leia antes de mexer no visual.

## Comandos

Não há toolchain instalado localmente e **não dá para rodar o Jekyll nesta máquina**: o Ruby do sistema é 2.6 e o Jekyll exige 3.0+. Para pré-visualizar, duas rotas:

```sh
# 1. Instalar um Ruby moderno e o Jekyll (rota oficial)
gem install jekyll && jekyll serve      # http://localhost:4000

# 2. Renderizador Liquid mínimo (rota usada nos redesenhos)
# LiquidJS (npm i liquidjs js-yaml, fora do repo) com jekyllInclude: true e
# dynamicPartials: false; carrega _config.yml, _data/ e o front matter de _jobs/ como site.jobs,
# define relative_url/absolute_url e cospe um index.html servido por
# python3 -m http.server. Suficiente para conferir layout; não é o Jekyll.
```

Validação visual sem navegador interativo: o Chrome headless já instalado serve.
Atenção: **`timeout` não existe no macOS**; use `perl -e 'alarm shift; exec @ARGV' 45 <cmd>`.
O Chrome no macOS tem largura mínima de janela de ~500px — para testar 320/375px, use o Chrome headless via DevTools Protocol (`Emulation.setDeviceMetricsOverride`, com `setEmulatedMedia` para tema e `prefers-reduced-motion`), ou carregue a página num `<iframe>` dessa largura. Node 24 já tem `WebSocket` nativo, então um script CDP não precisa de dependência.

## Arquitetura

**Single-page.** `index.html` é só front matter apontando para `_layouts/default.html`, que monta a página concatenando includes nesta ordem: `head` → `icons` → `tech-sprite` → `nav` → `hero` → `about` → `knowledge` (Stack) → `experience` (Experience) → `projects` (Projects) → `academic` → `contact` → `footer` → `js`. Toda a edição de conteúdo acontece em `_includes/*.html`, `_jobs/` e `_data/`; `index.html` praticamente nunca muda.

**Sem frameworks, sem build.** Não há Bootstrap, jQuery, Sass nem bundler. CSS escrito à mão com custom properties, JS puro. A única dependência de terceiro em runtime é o GA4. Fontes, ícones e logos são servidos do próprio domínio. **Não reintroduza CDNs** — é uma decisão explícita (`DESIGN.md` §1, §6).

**CSS é gerado por Liquid, não é estático.** `_includes/css/main.css` contém tags Liquid (`#{{ site.color.primary }}`) e por isso vive em `_includes/`, sendo injetado inline dentro de um `<style>` no fim de `_includes/head.html`. Consequências:

- As cores do site vêm de `_config.yml` → `color:` (hex sem `#`). Trocar a paleta é editar só o `_config.yml`.
- Os campos `*-rgb` são o mesmo valor em decimal, usados nos `rgba()`. **Mantenha-os em sincronia com o hex ao lado** — o filtro `hex_to_rgb` foi removido justamente porque plugins customizados não rodam no GitHub Pages.
- Há três variantes de coral com papéis distintos (`--accent` decorativo, `--accent-ink` para texto, `--accent-solid` para fundo de botão) porque o coral puro não passa em WCAG AA em alguns contextos. A tabela de contraste está em `DESIGN.md` §2.2. Não colapse as três em uma.
- `style.css` + `_layouts/style.css` são a rota alternativa (folha externa com o mesmo include). O `<link>` para ela em `head.html` está **comentado** — o inline é o caminho ativo. Se reativar um, desative o outro.

**`baseurl` é `""`, não `"/"`.** Com `"/"`, `| prepend: site.baseurl` produz `//img/...`, que o navegador lê como URL protocolo-relativa e tenta buscar em `https://img/...`. Use sempre `| relative_url` e `| absolute_url`, nunca `| prepend: site.baseurl`.

**Experiência profissional vem de `_jobs/`**, uma coleção declarada no `_config.yml` com `output: false`. Cada arquivo é um emprego, sem corpo — só front matter. `_includes/experience.html` itera `site.jobs | sort: "date" | reverse` gerando uma linha do tempo. Campos: `title`, `date` (só ordena), `thumbnail` (resolvido contra `img/portfolio/`; PNG recortado e com fundo transparente — se ausente, o item fica sem cartão de logo), `logo-ratio` e `logo-scale` (equilibram o tamanho visual dos logos; ver `DESIGN.md` §3 e §6), `alt`, `description`, `client`, `project-start-date`, `project-end-date` (os anos da linha do tempo saem da última palavra desses dois; `Present` vira "now"), `category` (o cargo), `highlights` (lista de projetos, um por linha) e `stack` e `link` (opcionais).

**Não volte a usar `_posts/` para os empregos.** Era assim até dezembro de 2026, e cada post com `layout: default` gerava uma cópia inteira da home numa URL própria, com espaço no caminho (o `category` entra no permalink: `/software%20architect/2025/08/01/ferreiracosta/`), título próprio e `canonical` apontando para si mesma — seis páginas duplicadas indexáveis competindo com a home. `output: false` faz os documentos existirem só como dados.

**Projetos pessoais vêm de `_data/projects.yml`** (seção Projects, `_includes/projects.html`): MicBoost, DoomDeckLauncher e Top Gear 2 Recomp, os que o Vitor quer divulgar — não acrescente outro repositório dele sem ele pedir. Ícones em `img/projects/` (WebP de 192px tirados dos próprios repositórios; `icon_fill: true` arredonda a arte que ocupa o quadrado inteiro). Links com `://` abrem em nova aba; os demais passam por `relative_url`. Abaixo dos cartões, "Latest on the blog": o `js/main.js` lê `/blog/feed.xml` quando a seção chega a 800px da tela e lista os três posts mais recentes (só links do próprio domínio, montados com `textContent`). Sem JS ou com o feed fora do ar, a lista fica `hidden` e resta o link para o blog.

**Tecnologias vêm de `_data/tech.yml`**, em três níveis: `ai` (cartão de texto em destaque — o Devicon não tem logo de OpenAI/Claude), `featured` (8 tiles grandes, com `note`) e `more` (11 chips pequenos). Cada item aponta por `id` para um `<symbol id="tech-…">` em `_includes/tech-sprite.html`, que hoje só contém os 19 usados. `mono: true` marca a arte preto-e-branco (hoje só Next.js), que herda a cor do texto via `currentColor` — sem isso ela sumiria em um dos temas. Valores com vírgula dentro de `{ … }` precisam de aspas.

**Fotos vêm de `_data/photos.yml`** (`gallery` no About, `contact` na panorâmica), arquivos em `img/photos/` em duas larguras cada. As da galeria abrem num visualizador em tela cheia com legenda (título, lugar, câmera e EXIF do Unsplash, também no YAML) e têm uma terceira largura, `-2400`, que só é pedida quando a foto é aberta — não a coloque em `srcset` de miniatura nem em preload.

**Ícones.** Dois sprites, ambos inline no HTML:
- `_includes/icons.html` — UI e redes sociais, monocromáticos com `currentColor`.
- `_includes/tech-sprite.html` — logos de tecnologia, referenciados por `<use href="#tech-x">`.

**Não volte a extrair o sprite de tecnologias para um arquivo `.svg` externo.** Com `<use href="arquivo.svg#id">` o Chrome resolve o documento externo de forma assíncrona e falha de verdade: medi 32 de 32 ícones vazios em 1 de cada 5 recargas. Inline resolve, e o total transferido é o mesmo, com uma requisição a menos.

Duas regras do sprite inline que parecem inofensivas de mexer e não são:
- **O `<svg>` do sprite usa `.sprite` (`position:absolute; width:0; height:0`), nunca `display:none`.** Fora da render tree, o Chrome não resolve *paint servers*: os símbolos com gradiente (Node, Angular, Python, Azure) pintam vazio. Fills sólidos continuam funcionando, o que esconde o estrago.
- **Os 11 gradientes ficam num `<defs>` único logo depois da tag `<svg>`**, e não espalhados dentro dos `<symbol>`.

Ao regerar o sprite a partir do [Devicon](https://github.com/devicons/devicon) (MIT), outras armadilhas já documentadas em `DESIGN.md` §6: não arredonde coordenadas de `path` (os flags de arco vêm colados aos números e uma regex de limpeza os come); **classifique a arte por croma, não por luminância** (vermelho e azul saturados são tão escuros quanto preto); e confira cada logo **nos dois temas** — AWS usa a variante `plain-wordmark` porque a `original` desaparece no fundo escuro.

Se for editar o include por script, **não ancore no primeiro `<svg` do arquivo**: o comentário de cabeçalho contém um exemplo de uso, e já inseri um `<defs>` inteiro dentro do comentário por causa disso.

**JS.** `js/main.js`, ~750 linhas, sem dependências: tema (com script bloqueante no `<head>` para não piscar, e a troca em círculo por View Transition), menu mobile, scrollspy, reveal on scroll, os nós da linha do tempo, os últimos posts do blog, o visualizador de fotos da galeria e a rede em canvas do hero (modelo SIR num grafo aleatório; pausa fora da viewport). Tudo degrada sem JS e desliga sob `prefers-reduced-motion`. O parallax das fotos e o preenchimento da linha do tempo são CSS puro (`animation-timeline: view()`).

**Imagens.** `img/photo.webp` no hero (quadrada, recortada em 4:5). Fotos da galeria e do Contact em `img/photos/`, a partir dos originais do Unsplash do Vitor. Sem encoder WebP na máquina (`sips`, ImageIO, `cwebp` e ImageMagick não servem): a conversão é feita com o Chrome headless, desenhando a imagem num `<canvas>` e lendo `toDataURL('image/webp', 0.8)` (receita completa em `DESIGN.md` §6).

**Fontes.** Auto-hospedadas em `fonts/`, subsets latin e latin-ext em `woff2`: Newsreader (títulos; só 500 romana e 400 itálica, estáticas no tamanho óptico 72), Geist (texto, variável) e Geist Mono (rótulos e metadados). O `unicode-range` faz o navegador baixar só o subset que a página usa.

**Metadados e SEO.** O `head.html` serve todas as páginas: título, descrição e imagem vêm do front matter (`title`, `description`, `image`, `image_alt`) com fallback no `_config.yml`. Toda imagem social tem 1200×630 e usa `summary_large_image`. A da home é `img/social.png`, gerada no Chrome headless a partir de `_design/social-card.html` (o `_` impede o Jekyll de publicá-la; o comentário no topo tem o comando). Só a home (`page.url == "/"`) leva o JSON-LD `Person`, com `sameAs` tirado de `site.social`. `robots: noindex` no front matter vira a meta tag correspondente. `sitemap.txt` é um sitemap em texto, listado no `robots.txt`; o Cloudflare (robots.txt gerenciado) acrescenta os content signals dele acima do nosso arquivo.

**Outras páginas deste repo**, cada uma com layout próprio mas o mesmo `head.html`, tokens e controle de tema:
- `micboost/` — página de produto (`_layouts/product.html`, `_includes/css/product.css`; ver `DESIGN.md` §7).
- `alchemy-rush/privacy/` — política de privacidade do jogo Alchemy Rush! (`_layouts/legal.html`, `css/legal.css`); `app-ads.txt` na raiz é do mesmo jogo (AdMob).
- `404.html` — página de erro (`_layouts/error.html`, `css/error.css`, `noindex`). O GitHub Pages a serve em qualquer endereço inexistente, em qualquer profundidade: links e assets dela precisam ser absolutos.
- `cabana-triangular/` — app/PWA autocontido (HTML, service worker e assets próprios), um presente pessoal; não usa nada do tema e fica fora do sitemap.
- `capivai/` — build do jogo Capivai! (repositório `capivai`, `npm run build` com `base: './'`, copiado de `dist/`). Autocontido, fora do sitemap e com `noindex` até o lançamento. Para atualizar, substitua a pasta inteira pelo novo `dist/`.

**Conteúdo estático fora do Jekyll.** `ppal/` contém quatro apresentações reveal.js autocontidas (`masters`, `qualif`, `socnet`, `socnet-diffusion`) — HTML/CSS/JS próprios, copiados as-is pelo Jekyll e linkadas do cartão "Talks & slides" do Academic. Não compartilham nada com o tema do site; edite-as isoladamente.

**Outras seções do domínio não estão neste repo.** `/blog`, `/darkenizer` etc. (listados em `sitemap.txt`) são outros repositórios servidos sob o mesmo domínio via `CNAME`.

**Cache do Cloudflare.** O domínio passa pelo Cloudflare, que guarda as páginas por até um dia (`cache-control: max-age=86400`). Depois de cada publicação, quando o build do GitHub Pages terminar (`gh api repos/vittau/vittau.github.io/pages/builds/latest` com `status: built` no commit publicado), limpe o cache das URLs alteradas (páginas e imagens; o prefixo inteiro, como `/micboost/`, quando o plano permitir) e confira com `curl -sI` que a resposta nova está sendo entregue.

**Analytics.** GA4 (`G-NSNV8ZR1NV`) inline em `_includes/js.html`.
