# Design System — MacBook Neo
> Extraído de `inspire/MacBook Neo - Apple (BR).html`

## Arquivos

| Arquivo | Descrição |
|---------|-----------|
| `css/tokens.css` | Tokens puros (CSS custom properties) — importe primeiro |
| `css/design-system.css` | Componentes, utilitários e layout |

---

## Paleta de Cores

### Fundos
| Token | Valor | Uso |
|-------|-------|-----|
| `--ds-bg-0` | `#000000` | Hero, seções escuras principais |
| `--ds-bg-1` | `#1d1d1f` | Seções escuras intermediárias |
| `--ds-bg-2` | `#f5f5f7` | Seções claras alternadas |
| `--ds-bg-3` | `#ffffff` | Cards, seções brancas |

### Texto
| Token | Valor | Uso |
|-------|-------|-----|
| `--ds-text-on-dark-1` | `#f5f5f7` | Texto principal sobre fundo escuro |
| `--ds-text-on-dark-2` | `#a1a1a6` | Texto secundário sobre fundo escuro |
| `--ds-text-on-light-1` | `#1d1d1f` | Texto principal sobre fundo claro |
| `--ds-text-on-light-2` | `#6e6e73` | Texto secundário sobre fundo claro |

### Ação
| Token | Valor | Uso |
|-------|-------|-----|
| `--ds-action` | `#0071e3` | Links, botões primários, CTAs |
| `--ds-action-hover` | `#0077ed` | Estado hover |
| `--ds-action-pressed` | `#006edb` | Estado pressionado |

### Produto (cores do MacBook Neo)
| Token | Valor | Nome |
|-------|-------|------|
| `--ds-silver` | `#e3e4e6` | Prateado |
| `--ds-blush` | `#f2b8c6` | Blush |
| `--ds-citrus` | `#f4c542` | Amarelo-Cítrico |
| `--ds-indigo` | `#3d3a6e` | Índigo |

---

## Tipografia

**Fonte:** SF Pro (system font — `-apple-system, BlinkMacSystemFont`)

### Escala
| Token | px | Uso |
|-------|----|-----|
| `--ds-text-12` | 12px | Eyebrow / labels |
| `--ds-text-14` | 14px | Caption / botões |
| `--ds-text-17` | 17px | Corpo principal |
| `--ds-text-22` | 22px | Headline pequena |
| `--ds-text-28` | 28px | Headline card |
| `--ds-text-45` | 45px | Title de seção |
| `--ds-text-72` | 72px | Display |
| `--ds-text-112` | 112px | Mega headline (Hero) |

### Classes de tipografia prontas
- `.headline-mega` — Hero, clamp(56px → 112px)
- `.headline-display` — Headline grande, clamp(45px → 72px)
- `.headline-section` — Header de seção, clamp(34px → 56px)
- `.headline-card` — Headline de card, clamp(28px → 34px)
- `.eyebrow` — Label eyebrow, 12px uppercase tracking-wider
- `.body-large` — Corpo grande, 18px
- `.gradient-text` + `.gradient-text--blue` / `--warm` — Texto com gradiente animado

---

## Espaçamento

Tokens de `--ds-s-4` (4px) a `--ds-s-120` (120px).

**Seções:**
- Mobile: 72px (`--section-spacing-sm`)
- Tablet: 80–96px (`--section-spacing-md`)
- Desktop: 96–120px (`--section-spacing-lg`)

---

## Componentes

### Botões
```html
<!-- Primário azul -->
<a href="#" class="btn btn--primary">Comprar</a>

<!-- Secundário ghost -->
<a href="#" class="btn btn--secondary">Saiba mais</a>

<!-- Para fundo escuro -->
<a href="#" class="btn btn--dark">Ver detalhes</a>

<!-- Link com seta -->
<a href="#" class="btn btn--link">Comparar modelos</a>

<!-- Tamanho grande -->
<a href="#" class="btn btn--primary btn--lg">Começar</a>
```

### Card
```html
<div class="card card--dark">
  <div class="card__media">
    <img src="..." alt="...">
  </div>
  <div class="card__caption">
    <p class="card__eyebrow">Performance</p>
    <h3 class="card__headline">Até 22h de bateria.</h3>
    <p class="card__body">O dia todo. A noite toda.</p>
  </div>
</div>
```

### Bento Grid
```html
<div class="bento">
  <div class="bento__item bento__item--tall bento__item--dark">
    <div class="bento__content">...</div>
  </div>
  <div class="bento__item">
    <div class="bento__content">...</div>
  </div>
  <div class="bento__item bento__item--wide">
    <div class="bento__content">...</div>
  </div>
</div>
```

### Navigation
```html
<nav class="nav">
  <a href="#" class="nav__logo"><!-- SVG logo --></a>
  <ul class="nav__links">
    <li><a href="#" class="nav__link">Visão geral</a></li>
    <li><a href="#" class="nav__link">Técnicas</a></li>
    <li><a href="#" class="btn btn--primary btn--sm">Comprar</a></li>
  </ul>
</nav>
```

### Seletor de cor de produto
```html
<ul class="color-nav" role="radiogroup" aria-label="Cor">
  <li class="color-nav__item">
    <button class="color-nav__swatch color-nav__swatch--silver is-active" aria-label="Prateado"></button>
  </li>
  <li class="color-nav__item">
    <button class="color-nav__swatch color-nav__swatch--blush" aria-label="Blush"></button>
  </li>
  <li class="color-nav__item">
    <button class="color-nav__swatch color-nav__swatch--citrus" aria-label="Amarelo-Cítrico"></button>
  </li>
  <li class="color-nav__item">
    <button class="color-nav__swatch color-nav__swatch--indigo" aria-label="Índigo"></button>
  </li>
</ul>
```

---

## Breakpoints

| Nome | Largura | Equivalente Apple |
|------|---------|-------------------|
| small | `max-width: 734px` | iPhone / mobile |
| medium | `max-width: 1068px` | iPad / tablet |
| large | `max-width: 1440px` | MacBook |
| xlarge | `min-width: 1441px` | Desktop grande |

---

## Como usar

```html
<!-- No <head> -->
<link rel="stylesheet" href="assets/css/tokens.css">
<link rel="stylesheet" href="assets/css/design-system.css">
```

---

## Padrões a evitar (anti-patterns)

- Não usar emojis como ícones — usar SVG (Heroicons, Lucide)
- Não usar `transform: scale` em hover de botões (causa layout shift)
- Não usar `border-white/10` em modo claro (invisível)
- Sempre incluir `cursor: pointer` em elementos clicáveis
- Respeitar `prefers-reduced-motion` para animações
- Não esconder conteúdo atrás da nav fixa (adicionar `padding-top: var(--ds-nav-height)`)
