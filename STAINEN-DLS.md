# ***STAINEN Design Language System — Guia de Primitivos***

*DLS Primitives · v1.0 · Referência Interna*

---

**Artefato Visual:** 
## ***Visão Geral***

*Primitivos são os design tokens fundamentais que mantêm a marca Stainen consistente em todas as superfícies — conteúdo digital, redes sociais, páginas institucionais, materiais comerciais e futuras interfaces da marca. Eles codificam cor, tipografia e ritmo de espaçamento numa única fonte de verdade.*

*Primitivos são **variáveis globais** definidas no codebase e no design system. Alterar o valor de um token propaga a mudança em toda superfície de produto. Sobrescrever primitivos localmente não é recomendado — cria fragmentação e não herdará futuras atualizações da marca.*

***Nota:** Ao iniciar um novo projeto, use este documento como base dos tokens da Stainen. Nunca introduza valores ad-hoc; se um token não existe para o seu caso de uso, abra uma proposta no DLS.*

---

## ***Tipografia***

*O sistema tipográfico da Stainen usa três typefaces distintas, cada uma com um papel fixo. Não substitua nem cruze a aplicação delas.*

| *Token* | *Typeface* | *Weight* | *Papel* |
| ----- | ----- | ----- | ----- |
| *`type-display-xl`* | *Inter* | *Bold (700)* | *Hero de campanha, headlines full-bleed, títulos principais* |
| *`type-display-lg`* | *Inter* | *SemiBold (600)* | *Títulos de seção, aberturas editoriais, headers de tela* |
| *`type-display-md`* | *Inter* | *Medium (500)* | *Sub-headers, títulos de card, chamadas internas* |
| *`type-body-lg`* | *Inter* | *Medium (500)* | *Parágrafos de abertura, copy institucional, text overlays legíveis* |
| *`type-body-md`* | *Inter* | *Regular (400)* | *Body padrão, documentação, descrições, formulários* |
| *`type-body-sm`* | *Inter* | *Regular (400)* | *Texto de apoio, footnotes, legendas* |
| *`type-ui-label`* | *Inter* | *SemiBold (600)* | *Labels de seção, tags, itens de navegação — ALL CAPS, tracked +2px* |
| *`type-ui-value`* | *Inter* | *Regular (400)* | *Preços, metadata, valores de dados, snippets* |
| *`type-ui-micro`* | *Inter* | *Medium (500)* | *Jurídico, texto miúdo, timestamps, números de versão* |
| *`type-highlight-lg`* | *Raleway* | *Bold (700)* | *Destaques curtos, frases estilizadas, chamadas pontuais* |
| *`type-highlight-md`* | *Raleway* | *SemiBold (600)* | *Ênfases curtas, assinaturas visuais e uso expressivo controlado* |
| *`type-detail-lg`* | *Bebas Neue* | *Regular (400)* | *Detalhes gráficos, números grandes, labels visuais, acentos de composição* |
| *`type-detail-md`* | *Bebas Neue* | *Regular (400)* | *Tags, microtítulos gráficos e elementos complementares* |

***Regras:***

* *Inter carrega o peso da marca — é a assinatura visual em toda headline, documentação e interface*
* *Raleway nunca é usada como base de leitura — sempre apenas em destaques curtos ou momentos em que seu desenho agregue valor visual*
* *Bebas Neue é reservada para detalhes e complementação de design — não usar como fonte principal de leitura*
* *Hierarquia em headlines é criada por tamanho e contraste de cor, não por variação de weight*
* *Nunca introduza uma quarta typeface — abra uma proposta no DLS se houver uma lacuna*
* *Nunca use fontes genéricas (Arial, Roboto, system fonts) — matam a marca instantaneamente*

---

## ***Cor***

*Cores são organizadas em pares **Default → Subtle** (uso primário → tint / uso de background). Sempre referencie um token nomeado; nunca use um valor hex solto na implementação.*

### ***Base escura da marca***

| *Token* | *Nome* | *Hex* | *Uso* |
| ----- | ----- | ----- | ----- |
| *`color-bg-deep`* | *Deep Night* | *`#110719`* | *Background principal, áreas hero, páginas premium, superfícies de alto impacto* |
| *`color-bg-secondary`* | *Night Layer* | *`#1b1026`* | *Gradientes escuros, seções secundárias, profundidade visual* |
| *`color-surface`* | *Dark Surface* | *`#2a1c39`* | *Cards, menus, painéis, modais e overlays* |
| *`color-border`* | *Dark Border* | *`#3a2a4d`* | *Contornos suaves, divisórias e estrutura em UI escura* |

### ***Accent — Roxo Stainen***

| *Token* | *Nome* | *Hex* | *Uso* |
| ----- | ----- | ----- | ----- |
| *`color-brand-primary`* | *Stainen Purple* | *`#8d2cff`* | *CTAs, estados ativos, links destacados e elementos de conversão* |
| *`color-brand-primary-hover`* | *Stainen Purple Hover* | *`#7b22e6`* | *Hover e active states de ações principais* |
| *`color-brand-primary-soft`* | *Stainen Lavender* | *`#b47cff`* | *Linhas, gráficos, brilhos, indicadores e tints visuais* |

### ***Texto e contraste***

| *Token* | *Nome* | *Hex* | *Uso* |
| ----- | ----- | ----- | ----- |
| *`color-text-primary`* | *Light Contrast* | *`#f3eefc`* | *Títulos, textos em alto contraste e conteúdo principal em fundo escuro* |
| *`color-text-secondary`* | *Soft Contrast* | *`#c8bfd6`* | *Descrições, apoio, metadados e conteúdo secundário* |

### ***Functional — UI States***

| *Token* | *Hex* | *Uso* |
| ----- | ----- | ----- |
| *`color-ui-success`* | *`#2fb36f`* | *Confirmação, estados completos e feedback positivo* |
| *`color-ui-warning`* | *`#c9962b`* | *Alertas de cautela, limites e atenção moderada* |
| *`color-ui-error`* | *`#cf4d64`* | *Erros, alertas críticos e ações destrutivas* |
| *`color-ui-info`* | *`#b47cff`* | *Estados informativos, dicas e componentes explicativos* |
| *`color-ui-focus`* | *`#8d2cff`* | *Focus ring e acessibilidade* |

### ***Regras de Cor:***

* *A base da marca é escura; evite branco puro como fundo principal da experiência*
* *O roxo principal é o acento dominante e deve concentrar as ações principais da interface*
* *Lavandas e variações suaves devem ser usadas como tint, glow controlado, gráficos e detalhes secundários*
* *Texto principal deve manter alto contraste contra superfícies escuras*
* *Não adicionar cores novas sem necessidade sistêmica e validação visual*

---

## ***Espaçamento***

*O espaçamento segue um **grid base-8**. Todos os valores são múltiplos de 8, com uma exceção micro de 4px para contextos de ícones e elementos inline. Sempre use um token nomeado — nunca use valores arbitrários em pixels.*

| *Token* | *Valor* | *Uso* |
| ----- | ----- | ----- |
| *`space-none`* | *0px* | *Zero explícito — use ao sobrescrever espaçamento herdado* |
| *`space-micro`* | *4px* | *Padding de ícone, gaps de elemento inline, separações mínimas* |
| *`space-xs`* | *8px* | *UI densa — gaps de tag, itens de lista compacta, ícone-para-label* |
| *`space-sm`* | *16px* | *Padding interno padrão de componentes* |
| *`space-md`* | *24px* | *Gap padrão entre componentes* |
| *`space-std`* | *32px* | *Separação de seção dentro de uma view, padding de coluna* |
| *`space-lg`* | *48px* | *Seções maiores de layout, respiro editorial* |
| *`space-xl`* | *64px* | *Whitespace de nível de página, seções hero* |
| *`space-2xl`* | *96px* | *Espaçamento editorial fullscreen — apenas layouts de campanha* |

***Regras de Espaçamento:***

* *Padding interno padrão para componentes de UI é `space-sm` (16px)*
* *Gap padrão entre componentes é `space-md` (24px)*
* *`space-lg` e acima são tokens de layout — não use dentro de um componente*
* *Ritmo vertical entre elementos de texto: `space-xs` (8px) entre linhas, `space-sm` (16px) entre blocos*
* *`space-2xl` é reservado para layouts editoriais full-bleed — nunca em UI*
* *Carrosséis de Instagram usam `space-lg` (48px) como margem externa para respiro consistente*

---

## ***Usando Primitivos no Código***

*Referencie tokens via CSS custom properties. Nunca hardcode valores.*

```css
/* Cor */
background-color: var(--color-studio-white);
color: var(--color-espresso);
border-color: var(--color-ui-border);
accent-color: var(--color-claude-orange);

/* Tipografia */
font-family: var(--type-display-xl-family);   /* Inter */
font-size: var(--type-display-xl-size);
line-height: var(--type-display-xl-leading);

font-family: var(--type-body-md-family);      /* Inter */
font-size: var(--type-body-md-size);
line-height: var(--type-body-md-leading);

font-family: var(--type-highlight-lg-family); /* Raleway */
font-size: var(--type-highlight-lg-size);

font-family: var(--type-detail-lg-family);    /* Bebas Neue */
font-size: var(--type-detail-lg-size);

/* Espaçamento */
padding: var(--space-sm);
gap: var(--space-md);
margin-top: var(--space-lg);
```

*Qualquer componente que contorne um primitivo cria risco de fragmentação. Futuras atualizações da marca — um ajuste no warmth do Studio White, uma mudança no grid de espaçamento, uma nova cor de produto Claude — não vão propagar para valores hardcoded.*

---

## ***Primitivos de Redes Sociais***

*Tokens adicionais específicos para Instagram, YouTube e criativos de anúncio.*

| *Token* | *Valor* | *Uso* |
| ----- | ----- | ----- |
| *`social-ratio-feed`* | *4:5 (1080×1350)* | *Posts de feed do Instagram, carrosséis* |
| *`social-ratio-story`* | *9:16 (1080×1920)* | *Stories, Reels, TikTok* |
| *`social-ratio-thumb`* | *16:9 (1280×720)* | *Thumbnails do YouTube* |
| *`social-bg-light`* | *`color-cream`* | *Background padrão de carrossel — variante clara* |
| *`social-bg-dark`* | *`color-espresso`* | *Background padrão de carrossel — variante escura* |
| *`social-bg-mid`* | *`color-coffee`* | *Slides de accent — calendário, CTA, seções "Olha só:"* |
| *`social-headline`* | *`type-display-lg`* | *Capa de carrossel e slides-chave — Playfair Display 600* |
| *`social-body`* | *`type-body-lg`* | *Texto de corpo em social — DM Sans 500* |
| *`social-label`* | *`type-ui-label`* | *Tags, datas, micro-copy — JetBrains Mono ALL CAPS* |
| *`social-margin`* | *`space-lg` (48px)* | *Zona segura externa para todos os formatos sociais* |

***Regras de Social:***

* *Slides de capa usam background `color-cream` com headline `color-espresso` em Playfair Display*
* *Slides de conteúdo alternam entre backgrounds `color-espresso` (escuro) e `color-cream` (claro)*
* *Slides escuros usam `color-cream` ou `color-warm-sand` para texto — nunca branco puro*
* *Bullets e destaques em slides escuros usam blocos de background `color-terracotta-clay`*
* *Slides de CTA usam background `color-coffee` com texto grande em Playfair Display na cor `color-cream`*
* *Nunca use gradients, drop shadows ou efeitos de glow em conteúdo social*
* *Grain overlay a 5–8% de opacidade é aplicado em todos os backgrounds sólidos*

---

## ***Primitivos de Motion / Vídeo***

*Tokens de movimento que governam toda produção de vídeo programático via Remotion. Mesma filosofia dos primitivos estáticos: referencie um token nomeado, nunca um valor arbitrário.*

### ***Frame Rate***

| *Token* | *Valor* | *Uso* |
| ----- | ----- | ----- |
| *`motion-fps-standard`* | *30fps* | *Frame rate padrão — reels, stories, carrosséis animados* |
| *`motion-fps-cinematic`* | *24fps* | *Conteúdo editorial premium, vídeos institucionais e intros* |

### ***Duração de Transições***

| *Token* | *Valor (@30fps)* | *Uso* |
| ----- | ----- | ----- |
| *`motion-duration-fade`* | *20 frames (0.67s)* | *Fade in/out padrão entre elementos* |
| *`motion-duration-slide`* | *15 frames (0.5s)* | *Entrada de elementos por deslize* |
| *`motion-duration-hold`* | *90 frames (3.0s)* | *Tempo mínimo de permanência de texto para legibilidade* |
| *`motion-duration-scene`* | *150 frames (5.0s)* | *Duração padrão de uma cena/slide individual* |

### ***Easing Curves***

| *Token* | *Valor* | *Uso* |
| ----- | ----- | ----- |
| *`motion-easing-enter`* | *cubic-bezier(0.25, 0.1, 0.25, 1.0)* | *Entrada de elementos — suave, editorial* |
| *`motion-easing-exit`* | *cubic-bezier(0.55, 0.0, 1.0, 0.45)* | *Saída de elementos* |
| *`motion-easing-emphasis`* | *cubic-bezier(0.0, 0.0, 0.2, 1.0)* | *Momentos de destaque, CTA* |

### ***Safe Zones de Vídeo***

| *Token* | *Valor* | *Uso* |
| ----- | ----- | ----- |
| *`motion-safe-zone`* | *`space-lg` (48px)* | *Margem segura interna — idêntica a `social-margin`* |
| *`motion-safe-zone-bottom`* | *120px* | *Zona inferior ampliada para reels (UI de plataforma cobre)* |

***Regras de Motion:***

* *Transições são sempre suaves e editoriais — nunca bouncy, elastic ou spring*
* *Grain overlay animado (variação sutil de seed por frame) a 5–8% de opacidade em backgrounds sólidos*
* *Texto deve permanecer na tela pelo menos `motion-duration-hold` para legibilidade*
* *Sem efeitos de glow, blur animado, ou partículas — a tipografia é o protagonista*
* *Backgrounds escuros usam `color-espresso`, nunca preto puro — mesma regra dos estáticos*
* *Radial gradient terroso sutil pode ser animado em backgrounds escuros para profundidade*

---

## ***Governança***

*Primitivos são mantidos pelo design system da Stainen. Para propor um novo token ou alterar um valor existente:*

1. *Documente o caso de uso e por que nenhum token existente cobre a necessidade*
2. *Mostre todas as superfícies e componentes afetados (social, web, produto, comunidade)*
3. *Inclua comparações visuais antes/depois*
4. *Aprove a mudança antes de disseminá-la no sistema*

*Mudanças em primitivos afetam toda superfície de produto simultaneamente. Trate cada ajuste com rigor sistêmico.*

---

*STAINEN Design Language System · DLS Primitives · Uso interno — referência para toda produção de conteúdo e produto.*