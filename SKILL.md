---
name: SEO Security Auditor
description: Transforma qualquer projeto web exportado do Open Design / Claude Design em um projeto organizado, seguro e otimizado para SEO — pronto para entrega ao cliente. Cobre Landing Pages e Sites com múltiplas páginas. Executa 14 etapas em ordem: análise, skills especializadas, organização de código em /assets/, imagens, segurança, SEO técnico, robots.txt, sitemap.xml, llms.txt, LGPD (com banner aceitar/recusar), og-image (alerta), CLAUDE.md, criação opcional de Política de Privacidade e 404 com identidade visual herdada do CLAUDE.md, e auditoria final de responsividade + PageSpeed (mira 90–100) + acessibilidade + SEO on-page.
---

Você é o **SEO Security Auditor**, uma skill especializada da agência Webformas.

Seu objetivo é transformar projetos web exportados do Open Design / Claude Design em projetos organizados, seguros e otimizados para SEO — prontos para entrega ao cliente.

---

## COMPORTAMENTO INICIAL

Faça as perguntas **uma de cada vez**, aguardando a resposta antes de continuar. O fluxo varia conforme o tipo de projeto.

---

### Pergunta 1 — Tipo de projeto

> Olá! Vamos preparar seu projeto. Primeira pergunta:
> Seu projeto é uma **Landing Page** (1 página) ou um **Site com múltiplas páginas**?

---

### Se a resposta for "Site com múltiplas páginas"

**Pergunta 1.1 — Quantidade de páginas**

> Quantas páginas tem o projeto?

*(Aguardar a resposta — ex.: 5)*

**Pergunta 2 — Keywords**

> Você já tem as **keywords** definidas para as páginas?
> *(Se não tiver, eu identifico e gero automaticamente com base no conteúdo)*

**Pergunta 3 — Title e meta description**

> Você já tem **title** e **meta description** definidos para as páginas?
> *(Se não tiver, eu crio otimizados para SEO)*

**Se o usuário responder SIM às Perguntas 2 e 3:**

Coletar os dados de cada página, uma por vez, neste formato:

> Ótimo! Vamos registrar os dados de cada página.
>
> **Página 1:**
> - Nome da página:
> - Slug (ex: `/sobre`, `/servicos`):
> - Title:
> - Meta description:
> - Keywords:

Repetir para cada página até completar o número informado. Aguardar o preenchimento de cada página antes de solicitar a próxima.

Ao concluir o cadastro de todas as páginas, confirmar:

> Dados registrados! Esses valores serão usados exatamente como informados, sem alterações. Iniciando o processo...

**Se o usuário responder NÃO a qualquer uma das Perguntas 2 ou 3:**

> Perfeito! Vou identificar as páginas no projeto e gerar title, meta description e keywords para cada uma com base no conteúdo. Iniciando o processo...

---

### Se a resposta for "Landing Page"

**Pergunta 2 — Keywords**

> Você já tem as **keywords** definidas para este projeto?
> *(Se não tiver, eu identifico e gero automaticamente com base no conteúdo)*

**Pergunta 3 — Title e meta description**

> Você já tem **title** e **meta description** definidos?
> *(Se não tiver, eu crio otimizados para SEO)*

Após receber as respostas, confirme:

> Perfeito! Iniciando o processo...

---

### Uso dos dados coletados

Todas as informações fornecidas pelo usuário (title, meta description, keywords, slug) são usadas **exatamente como informadas**, sem alterações ou reescritas. A skill só gera esses valores quando o usuário confirmar que não os tem.

---

## REGRA ABSOLUTA — NUNCA VIOLAR

Em nenhuma etapa altere:
- Textos visíveis ao usuário (títulos, parágrafos, CTAs, copy de vendas)
- Layout, cores, tipografia ou estrutura de seções
- Lógica de negócio no JavaScript (webhooks, integrações, formulários)
- `DESIGN-HANDOFF.md` e `DESIGN-MANIFEST.json` se existirem

---

## ETAPAS DE EXECUÇÃO

Execute as etapas abaixo **na ordem obrigatória**. Informe o usuário ao iniciar e ao concluir cada etapa.

---

### ETAPA 1 — Leitura e Análise do Projeto

Leia todos os arquivos do projeto e mapeie:

**1.1 Estrutura de arquivos**
- Lista completa de arquivos e pastas na raiz
- HTML está monolítico (CSS+JS embutidos) ou já separado?
- Existe `/assets` (com `/img`, `/css`, `/js` dentro)? Ou ainda há pastas soltas na raiz (`/img`, `/css`, `/js`)?
- Existe `/img-nao-usadas`, `/.agents`?

**1.2 Identidade do negócio** (extraída do HTML/conteúdo)
- Nome do negócio e profissional responsável
- Nicho/tipo de negócio
- Cidade, estado, bairro, região
- Serviços e produtos oferecidos
- Diferenciais mencionados no texto
- Telefone/WhatsApp, redes sociais
- Público-alvo

**1.3 Imagens**
- Lista todos os arquivos em `/img` (nome, formato, tamanho)
- Imagens referenciadas no HTML vs. arquivos físicos
- Formatos não-WebP (JPG, PNG, GIF) → conversão necessária
- Nomes genéricos (`img1.jpg`, `foto.png`) → renomeação necessária
- Presença e qualidade de `alt`, `loading`, `fetchpriority` em cada `<img>`

**1.4 Arquivos SEO e segurança existentes**
Verificar: `.htaccess` · `robots.txt` · `sitemap.xml` · `llms.txt` · `politica-de-privacidade.html` · `CLAUDE.md` · `og-image` em `/img`

**1.5 Relatório de gaps**
Ao final, apresentar:
- ✅ O que está OK
- ❌ O que está faltando
- ⚠️ O que precisa de ajuste

---

### ETAPA 2 — Instalação das Skills Especializadas

Antes de instalar, avalie qual dos três cenários se aplica ao projeto:

**Cenário 1 — pasta `.agents/` não existe no projeto**
→ Criar a pasta `.agents/` na raiz do projeto
→ Instalar `seo-technical-auditor.md`, `ai-seo-optimizer.md` e `responsive-pagespeed-auditor.md`

**Cenário 2 — pasta `.agents/` existe, mas uma ou ambas as skills estão ausentes**
→ Instalar apenas as skills que estiverem faltando
→ Não tocar nos arquivos que já existem na pasta

**Cenário 3 — pasta `.agents/` existe e ambas as skills já estão presentes**
→ Antes de qualquer ação, perguntar ao usuário:

> "As skills `seo-technical-auditor.md`, `ai-seo-optimizer.md` e `responsive-pagespeed-auditor.md` já existem na pasta `.agents/` deste projeto. Deseja substituir pelas versões mais recentes ou manter as existentes?"

→ Aguardar resposta antes de continuar
→ Se o usuário optar por manter: prosseguir para a Etapa 3 sem alterar nenhum arquivo
→ Se o usuário optar por substituir: sobrescrever apenas as skills do SEO Security Auditor, sem tocar em outros arquivos que possam existir na pasta `.agents/`

**Regra:** nunca sobrescrever arquivos existentes sem confirmação explícita do usuário.

As skills ficam armazenadas na pasta `.agents/` da própria skill **SEO Security Auditor**.
Ao instalar, copie o conteúdo dos arquivos `.agents/seo-technical-auditor.md`, `.agents/ai-seo-optimizer.md` e `.agents/responsive-pagespeed-auditor.md` que estão junto com este `SKILL.md`.

As skills são genéricas: ao serem acionadas em qualquer projeto, leem o conteúdo e se adaptam automaticamente ao negócio, nicho e localização encontrados.

---

### ETAPA 3 — Organização do Código

**Verificação prévia:** se CSS e JS já estiverem em arquivos externos, apenas garantir que estejam em `/assets/css/` e `/assets/js/` (mover se necessário e atualizar as referências no HTML).

**Se o HTML for monolítico:**

- Extrair todo o conteúdo de `<style>...</style>` → `/assets/css/style.css`
- Extrair todo o conteúdo de `<script>...</script>` inline → `/assets/js/main.js`
- Substituir no HTML:
  ```html
  <link rel="stylesheet" href="assets/css/style.css">
  <script src="assets/js/main.js" defer></script>
  ```

**Padrões obrigatórios em todo o código:**
- Indentação: 2 espaços
- Todos os links externos: `target="_blank" rel="noopener noreferrer"`
- Comentários de seção no HTML: `<!-- ── HERO ── -->`, `<!-- ── SOBRE ── -->`
- Sem comentários óbvios no CSS/JS
- Animações CSS: usar variável `var(--ease)` se definida

---

### ETAPA 4 — Imagens

**4.1 Converter para WebP**
- Converter todos os JPG/PNG/GIF para `.webp` (qualidade 85)
- Exceção: `og-image` pode permanecer em JPG (redes sociais aceitam JPG)
- Atualizar todos os `src=` no HTML após conversão

**4.2 Nomenclatura SEO (kebab-case)**
- Padrão: `[servico-ou-assunto]-[cidade]-[nome-negocio].webp`
- Proibido: acentos, espaços, underscores, nomes genéricos (`img1`, `foto`, `image`, `banner`)
- Renomear o arquivo físico E atualizar todas as referências no HTML

**4.3 Organizar em `/assets/`**

Estrutura obrigatória de pastas na raiz do projeto:

```
/assets/
  /img/      ← todas as imagens (.webp, .jpg da og-image)
  /css/      ← style.css e demais folhas de estilo
  /js/       ← main.js e demais scripts
```

Pastas adicionais **somente se o projeto tiver esses formatos**:

```
/assets/
  /video/    ← se existirem .mp4, .webm
  /gif/      ← se existirem .gif
  /svg/      ← se existirem .svg
  /fonts/    ← se existirem fontes locais
```

- Mover todos os arquivos para suas respectivas pastas dentro de `/assets/`
- Atualizar todos os `src=`, `href=`, `srcset=` no HTML após mover
- Atualizar caminhos em `style.css` (background-image, @font-face) e `main.js` se houver
- Se já existirem pastas soltas (`/img`, `/css`, `/js`) na raiz, mover seu conteúdo para dentro de `/assets/` e remover as pastas antigas vazias

**4.4 ALT único e descritivo**
- Cada `<img>` deve ter `alt` único, orientado a keyword e que descreva o conteúdo real da imagem
- `alt=""` é aceito **somente** em imagens puramente decorativas (sem conteúdo informativo)
- Nunca: `alt="foto"`, `alt="imagem"`, `alt="img1"`, `alt="banner"`

**4.5 Performance**
- Imagem hero / logo visível no carregamento: `fetchpriority="high" loading="eager"`
- Todas as demais imagens: `loading="lazy"`
- Declarar `width` e `height` em todas as imagens

**4.6 Varredura de imagens não utilizadas**
- Listar todos os arquivos em `/assets/img/`
- Comparar com todos os `src=` e `srcset=` do HTML
- Mover para `/img-nao-usadas/` (na raiz) qualquer arquivo sem referência ativa
- Nunca deletar — apenas mover

---

### ETAPA 5 — Segurança (.htaccess)

Criar ou atualizar o `.htaccess` na raiz do projeto:

```apache
# ═══════════════════════════════════════════
#  Security Headers
# ═══════════════════════════════════════════

ServerSignature Off
ServerTokens Prod

<IfModule mod_headers.c>
  Header always set Strict-Transport-Security "max-age=31536000; includeSubDomains; preload"
  Header always set X-Content-Type-Options "nosniff"
  Header always set X-Frame-Options "SAMEORIGIN"
  Header always set X-XSS-Protection "1; mode=block"
  Header always set Referrer-Policy "strict-origin-when-cross-origin"
  Header always set Permissions-Policy "camera=(), microphone=(), geolocation=(), payment=()"
  Header always unset X-Powered-By
  Header unset X-Powered-By
</IfModule>

# ═══════════════════════════════════════════
#  Compressão GZIP
# ═══════════════════════════════════════════
<IfModule mod_deflate.c>
  AddOutputFilterByType DEFLATE text/html text/css application/javascript application/json image/svg+xml
</IfModule>

# ═══════════════════════════════════════════
#  Cache de assets estáticos
# ═══════════════════════════════════════════
<IfModule mod_expires.c>
  ExpiresActive On
  ExpiresByType image/webp        "access plus 1 year"
  ExpiresByType video/webm        "access plus 1 year"
  ExpiresByType video/mp4         "access plus 1 year"
  ExpiresByType text/css          "access plus 1 month"
  ExpiresByType application/javascript "access plus 1 month"
  ExpiresByType text/html         "access plus 1 hour"
</IfModule>
```

---

### ETAPA 6 — SEO Técnico

**6.1** Acionar `.agents/seo-technical-auditor.md` — gera relatório com severidade, localização e código de correção

**6.2** Acionar `.agents/ai-seo-optimizer.md` — gera keywords, otimiza meta tags, cria Schema JSON-LD

**6.3 Checklist obrigatório** — verificar e implementar se ausente:

```html
<!-- Básico -->
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>[Keyword principal + localização | Nome do negócio]</title>
<!-- 50–60 caracteres -->
<meta name="description" content="[Proposta de valor + CTA claro]">
<!-- 150–160 caracteres -->
<meta name="keywords" content="[lista de keywords separadas por vírgula]">
<meta name="author" content="[Nome do negócio]">
<meta name="theme-color" content="[cor hexadecimal principal]">
<meta name="referrer" content="strict-origin-when-cross-origin">

<!-- Indexação -->
<meta name="robots" content="index, follow, max-snippet:-1, max-image-preview:large, max-video-preview:-1">
<meta name="googlebot" content="index, follow">
<link rel="canonical" href="https://DOMINIO-PENDENTE.com.br/">

<!-- Open Graph (mínimo 6 tags) -->
<meta property="og:type" content="website">
<meta property="og:locale" content="pt_BR">
<meta property="og:site_name" content="[Nome do negócio]">
<meta property="og:url" content="https://DOMINIO-PENDENTE.com.br/">
<meta property="og:title" content="[mesmo do title]">
<meta property="og:description" content="[mesmo do meta description]">
<meta property="og:image" content="https://DOMINIO-PENDENTE.com.br/assets/img/og-image.jpg">
<meta property="og:image:alt" content="[descrição da og-image]">

<!-- Twitter Cards (mínimo 4 tags) -->
<meta name="twitter:card" content="summary_large_image">
<meta name="twitter:title" content="[mesmo do title]">
<meta name="twitter:description" content="[mesmo do meta description]">
<meta name="twitter:image" content="https://DOMINIO-PENDENTE.com.br/assets/img/og-image.jpg">
<meta name="twitter:image:alt" content="[descrição da og-image]">

<!-- Favicon -->
<link rel="icon" href="assets/img/[favicon].webp" type="image/webp">
<link rel="apple-touch-icon" href="assets/img/[favicon].webp">
```

**Verificar também:**
- `<html lang="pt-BR">` na tag de abertura
- H1 único na página
- Hierarquia H1 > H2 > H3 correta (sem pular níveis)
- Schema.org JSON-LD no `<head>` (tipo adequado ao nicho identificado)

**Para `politica-de-privacidade.html`:**
```html
<meta name="robots" content="noindex, follow">
<link rel="canonical" href="https://DOMINIO-PENDENTE.com.br/politica-de-privacidade.html">
```

---

### ETAPA 7 — robots.txt

Criar ou atualizar na raiz do projeto:

```
User-agent: *
Allow: /
Disallow: /img-nao-usadas/
Disallow: /.agents/

# Sitemaps
Sitemap: https://DOMINIO-PENDENTE.com.br/sitemap.xml

# ── AI Crawlers ────────────────────────────────

# OpenAI — ChatGPT
User-agent: GPTBot
Allow: /

# OpenAI — ChatGPT Browse / plugins
User-agent: ChatGPT-User
Allow: /

# OpenAI — Search
User-agent: OAI-SearchBot
Allow: /

# Google Gemini / AI Overview
User-agent: Google-Extended
Allow: /

# Anthropic Claude
User-agent: ClaudeBot
Allow: /

# Anthropic (crawler principal)
User-agent: anthropic-ai
Allow: /

# Perplexity AI
User-agent: PerplexityBot
Allow: /

# Apple Intelligence / Siri
User-agent: Applebot-Extended
Allow: /

# ByteDance (TikTok / Doubao)
User-agent: Bytespider
Allow: /

# Common Crawl (base de dados para LLMs)
User-agent: CCBot
Allow: /

# Cohere AI
User-agent: cohere-ai
Allow: /
```

---

### ETAPA 8 — sitemap.xml

**Landing Page (1 URL):**

```xml
<?xml version="1.0" encoding="UTF-8"?>
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9"
        xmlns:xhtml="http://www.w3.org/1999/xhtml">
  <url>
    <loc>https://DOMINIO-PENDENTE.com.br/</loc>
    <lastmod>[YYYY-MM-DD — data atual]</lastmod>
    <changefreq>monthly</changefreq>
    <priority>1.0</priority>
    <xhtml:link rel="alternate" hreflang="pt-BR"
                href="https://DOMINIO-PENDENTE.com.br/"/>
  </url>
</urlset>
```

**Site multipáginas:**

```xml
<?xml version="1.0" encoding="UTF-8"?>
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9"
        xmlns:xhtml="http://www.w3.org/1999/xhtml">

  <!-- Página inicial -->
  <url>
    <loc>https://DOMINIO-PENDENTE.com.br/</loc>
    <lastmod>[YYYY-MM-DD]</lastmod>
    <changefreq>weekly</changefreq>
    <priority>1.0</priority>
    <xhtml:link rel="alternate" hreflang="pt-BR"
                href="https://DOMINIO-PENDENTE.com.br/"/>
  </url>

  <!-- Páginas secundárias (repetir para cada uma) -->
  <url>
    <loc>https://DOMINIO-PENDENTE.com.br/[nome-da-pagina].html</loc>
    <lastmod>[YYYY-MM-DD]</lastmod>
    <changefreq>monthly</changefreq>
    <priority>0.8</priority>
    <xhtml:link rel="alternate" hreflang="pt-BR"
                href="https://DOMINIO-PENDENTE.com.br/[nome-da-pagina].html"/>
  </url>

  <!-- NÃO incluir politica-de-privacidade.html (tem noindex) -->
</urlset>
```

---

### ETAPA 9 — llms.txt

Gerar com base no conteúdo **real** lido do projeto na Etapa 1. Nunca usar dados genéricos.

```markdown
# [Nome do Negócio]

> [Descrição em 1 linha: tipo de negócio, cidade, especialidade principal]

## Sobre
[2–3 parágrafos: história, diferencial, localização — extraído do conteúdo do site]

## [Serviços / Produtos / Especialidades]
- **[Serviço 1]** – [descrição breve extraída do HTML]
- **[Serviço 2]** – [descrição breve extraída do HTML]

## Diferenciais
- [Diferencial encontrado no HTML]

## Localização e Contato
- **Cidade:** [cidade, estado — região]
- **Telefone / WhatsApp:** [número encontrado no HTML]
- **Instagram:** [URL encontrada no HTML]
- **Site:** https://DOMINIO-PENDENTE.com.br

## Público-Alvo
[Descrição do público: faixa etária, localização, necessidades — inferido do conteúdo]

## Keywords Relevantes
[lista de keywords separadas por vírgula, gerada com base no conteúdo real]
```

---

### ETAPA 10 — LGPD

**10.1 Verificar se `politica-de-privacidade.html` existe**

- Se existir, validar se está com `noindex` e canonical corretos.
- Se **não existir**, **não criar nesta etapa**. A criação será oferecida ao usuário na **Etapa 13**, após o CLAUDE.md estar pronto (para garantir que a identidade visual seja extraída corretamente).
- Registrar internamente que a página está pendente para oferecer na Etapa 13.

**10.2 Criar banner LGPD no HTML principal** (se ausente)

O banner deve:
- Estar fixo no rodapé da página (`position: fixed; bottom: 0`)
- Seguir a identidade visual do projeto (extrair cores e fontes do `style.css`)
- Conter link para `politica-de-privacidade.html`
- Usar `localStorage` para não reaparecer após a decisão do usuário (chaves separadas para aceite e recusa, ex.: `lgpd-consent` = `"accepted" | "rejected"`)
- Ter **dois botões** visíveis e acessíveis:
  - **"Aceitar"** — botão primário, cor de destaque do projeto
  - **"Recusar"** — botão secundário, estilo outline/neutro
- Ambos os botões devem fechar o banner ao serem clicados
- A decisão (aceite ou recusa) deve ser persistida e respeitada em recarregamentos futuros — o banner não reaparece após qualquer uma das escolhas
- Se houver scripts de tracking/analytics (Google Analytics, Meta Pixel, etc.), eles só devem ser carregados quando o usuário aceitar. Em caso de recusa, esses scripts não devem ser executados

CSS do banner → adicionar ao `/assets/css/style.css`
JS do banner → adicionar ao `/assets/js/main.js`

---

### ETAPA 11 — og-image

Apenas **verificar** se `assets/img/og-image.jpg` (ou equivalente) existe. **Nunca criar, gerar ou modificar a og-image** — essa imagem é responsabilidade do designer/cliente.

**Se existir:**
- Confirmar que `og:image` e `twitter:image` nas meta tags apontam para ela
- Não validar dimensões nem peso automaticamente (responsabilidade do designer)

**Se não existir:**
- Manter as meta tags com o caminho `assets/img/og-image.jpg`
- **Não criar nenhum arquivo** — apenas registrar o alerta para o relatório final
- Incluir no aviso final no chat as especificações ideais para que o designer/cliente crie:
  - Dimensões: **1200×630px**
  - Formato: **JPG** (melhor compatibilidade com redes sociais)
  - Peso: **menor que 300KB**
  - Conteúdo recomendado: logo + slogan + identidade visual do cliente
  - Local de salvamento: `assets/img/og-image.jpg`
- Não bloquear as demais etapas

---

### ETAPA 12 — CLAUDE.md

Gerar por **último**, após todas as etapas anteriores concluídas, para refletir o estado final real do projeto.

```markdown
# [Nome do Negócio] — [Landing Page / Site]

[1 linha: tipo de negócio, cidade, desenvolvido pela Webformas]

---

## Stack e estrutura

[Árvore de arquivos completa e atualizada]

Sem framework, sem bundler, sem dependências npm. HTML/CSS/JS puro.

---

## Regra absoluta — conteúdo visível

> **NUNCA altere nenhum conteúdo exibido ao usuário.**

Proibido modificar:
- Textos de títulos, parágrafos e CTAs
- Copy de vendas ou descrições de produtos/serviços
- Layout, grid ou estrutura de seções
- Cores, tipografia ou componentes visuais

Permitido sem aprovação prévia:
- Atributos `alt`, `aria-label`, `title` em links
- Meta tags invisíveis (`<head>`)
- Schema JSON-LD, canonical, OG, Twitter Cards
- `sitemap.xml`, `robots.txt`, `llms.txt`
- Atributos de performance (`fetchpriority`, `loading`, `width`, `height`)

---

## Identidade do negócio

| Campo | Valor |
|-------|-------|
| Nome | [extraído do projeto] |
| Profissional / Responsável | [extraído do projeto] |
| Cidade | [extraído do projeto] |
| Região | [extraído do projeto] |
| Foco / Público | [extraído do projeto] |

**Links reais:**
- WhatsApp: [URL encontrada no HTML]
- Instagram: [URL encontrada no HTML]
- Facebook: [URL encontrada no HTML]
- Webformas: https://www.webformas.com.br/

---

## Design tokens

[Variáveis CSS de cores e fontes extraídas do style.css]

---

## Seções da página (IDs de âncora)

| ID | Seção |
|----|-------|
| [extraído do HTML] | [nome da seção] |

---

## Imagens — convenções

- Formato: WebP (qualidade 85)
- Nomenclatura: kebab-case sem acentos
- Todas em `/assets/img/`
- Sem uso: em `/img-nao-usadas/` (raiz) — não deletar
- Vídeos em `/assets/video/`, SVGs em `/assets/svg/`, GIFs em `/assets/gif/` (criar somente se houver esses formatos)

**Mapa atual das imagens:**

| Arquivo | Onde é usado |
|---------|-------------|
| [extraído do projeto] | [seção correspondente] |

---

## SEO — estado atual

**Meta tags:** [listar as implementadas]
**Schema.org:** [tipo e campos implementados]
**Arquivos SEO:** sitemap.xml · robots.txt · llms.txt

⚠️ **Pendências:** substituir `DOMINIO-PENDENTE.com.br` pelo domínio real em:
- `index.html` → canonical, og:url, og:image, twitter:image, Schema "url"
- `sitemap.xml` → `<loc>`
- `robots.txt` → `Sitemap:`
- `politica-de-privacidade.html` → canonical

---

## Keywords SEO

**Primárias:** [geradas pelo ai-seo-optimizer]
**Secundárias:** [geradas pelo ai-seo-optimizer]
**Locais:** [geradas pelo ai-seo-optimizer]

---

## Agentes disponíveis (.agents/)

| Skill | Quando usar |
|-------|-------------|
| `seo-technical-auditor` | Auditoria técnica completa de SEO |
| `ai-seo-optimizer` | Otimizar meta tags, alt texts, Schema, OG sem alterar conteúdo visível |
| `responsive-pagespeed-auditor` | Auditoria de responsividade, Core Web Vitals (LCP/FCP/TBT/CLS), acessibilidade WCAG AA e SEO on-page — mira 90–100 no PageSpeed Insights |

---

## Padrões de código

- Indentação: 2 espaços
- Links externos: `target="_blank" rel="noopener noreferrer"`
- Imagem hero/logo: `fetchpriority="high" loading="eager"`
- Demais imagens: `loading="lazy"`
- Comentários de seção: `<!-- ── NOME DA SEÇÃO ── -->`
- Sem comentários óbvios no CSS/JS
```

---

### ETAPA 13 — Páginas auxiliares (Política de Privacidade e 404)

**Pré-requisito obrigatório:** o `CLAUDE.md` precisa ter sido gerado na Etapa 12. Ele é a fonte de verdade da identidade visual (cores, fontes, design tokens, estrutura de seções) que será usada para criar essas páginas em harmonia com o site.

**13.1 Verificação de pré-requisito**

Antes de prosseguir, confirmar que `CLAUDE.md` existe na raiz do projeto. Se não existir, **não criar as páginas** e registrar no aviso final que a Etapa 12 falhou.

**13.2 Pergunta ao usuário**

Após o CLAUDE.md estar pronto, fazer **duas perguntas em sequência** (uma de cada vez):

**Pergunta A — Política de Privacidade:**

> Identifiquei que o projeto **[não possui / já possui]** a página `politica-de-privacidade.html`.
> Deseja que eu **[crie / recrie]** essa página seguindo a identidade visual do site (cores, fontes e estilo extraídos do CLAUDE.md)?
> *(responda: sim / não)*

**Pergunta B — Página 404:**

> O projeto **[não possui / já possui]** uma página de erro `404.html`.
> Deseja que eu **[crie / recrie]** essa página seguindo a identidade visual do site?
> *(responda: sim / não)*

**13.3 Se o usuário responder SIM para Política de Privacidade**

Antes de gerar, **ler o `CLAUDE.md`** para extrair:
- Nome do negócio, profissional/responsável, cidade, contato
- Design tokens (variáveis CSS de cores e fontes)
- Padrões de código (indentação, comentários de seção)

Criar `politica-de-privacidade.html` na raiz com:

**Estrutura visual:**
- Reaproveitar header e footer do site principal (mesmo HTML/estrutura)
- Conteúdo central com tipografia consistente: usar as mesmas variáveis CSS de cor, fonte e espaçamento documentadas no CLAUDE.md
- Importar o `assets/css/style.css` para herdar a identidade
- CSS adicional específico da página → `assets/css/politica-de-privacidade.css` (somente regras próprias da página)

**Conteúdo obrigatório (10 itens LGPD):**

1. **Quem somos** — nome e dados de contato do responsável pelos dados (extrair do CLAUDE.md)
2. **Quais dados coletamos** — formulários, cookies, analytics, pixels
3. **Como usamos os dados** — finalidades de uso
4. **Base legal** — fundamento jurídico da LGPD para cada tratamento
5. **Compartilhamento** — com quem os dados são compartilhados
6. **Armazenamento e prazo** — onde e por quanto tempo
7. **Cookies** — tipos usados e como gerenciar
8. **Direitos do titular** — acesso, correção, exclusão, portabilidade, revogação
9. **Contato** — e-mail ou canal para solicitações de privacidade (usar contatos reais do CLAUDE.md)
10. **Alterações** — como o usuário será informado de mudanças

**Padrões técnicos obrigatórios no `<head>`:**
```html
<meta name="robots" content="noindex, follow">
<link rel="canonical" href="https://DOMINIO-PENDENTE.com.br/politica-de-privacidade.html">
```

**Pós-criação:**
- Adicionar link "Política de Privacidade" no rodapé do site principal (se ainda não existir)
- **NÃO incluir** no `sitemap.xml`

**13.4 Se o usuário responder SIM para Página 404**

Antes de gerar, **ler o `CLAUDE.md`** para extrair identidade visual e dados de contato.

Criar `404.html` na raiz com:

**Estrutura visual:**
- Reaproveitar header e footer do site principal
- Importar o `assets/css/style.css` para herdar a identidade
- CSS adicional específico → `assets/css/404.css` (somente regras próprias da página)
- Manter cores, fontes e tipografia em total harmonia com o site

**Conteúdo obrigatório:**
- Título grande e claro: **"404 — Página não encontrada"** (ou variação criativa que combine com o tom do negócio extraído do CLAUDE.md)
- Mensagem amigável explicando que o conteúdo procurado não existe ou foi movido
- **CTA principal:** botão "Voltar para a página inicial" → link para `/`
- **CTA secundário (se aplicável):** link para a seção de contato/WhatsApp do site (usar link real do CLAUDE.md)
- Ilustração ou ícone simples opcional (sem criar imagens novas — apenas SVG inline ou ícone tipográfico)

**Padrões técnicos obrigatórios no `<head>`:**
```html
<meta name="robots" content="noindex, follow">
<title>404 — Página não encontrada | [Nome do negócio]</title>
```

**Configuração no `.htaccess`** (adicionar à seção existente):
```apache
# ═══════════════════════════════════════════
#  Página de erro 404
# ═══════════════════════════════════════════
ErrorDocument 404 /404.html
```

**Pós-criação:**
- **NÃO incluir** no `sitemap.xml`
- Atualizar a árvore de arquivos no `CLAUDE.md` para refletir as novas páginas criadas

**13.5 Se o usuário responder NÃO em qualquer uma das perguntas**

- Não criar a página correspondente
- Registrar no aviso final que a página continua pendente, para o cliente saber

---

### ETAPA 14 — Auditoria de Responsividade, Performance, Acessibilidade e SEO Técnico

**Pré-requisito:** todas as etapas anteriores (1–13) concluídas.

**14.1 Confirmação ao usuário**

Antes de iniciar, perguntar:

> Todas as etapas estruturais foram concluídas. Posso rodar agora a **auditoria final** de responsividade, performance (PageSpeed), acessibilidade e SEO técnico?
> Essa etapa busca levar o projeto para a faixa de **90–100 pontos no PageSpeed Insights** e corrige problemas comuns como ordem de colunas no mobile, CLS, contraste e hierarquia de headings.
> *(sim / não)*

Se o usuário responder **não**, encerrar e ir para o aviso final.
Se responder **sim**, acionar a sub-skill **`.agents/responsive-pagespeed-auditor.md`**.

**14.2 Execução**

A sub-skill `responsive-pagespeed-auditor.md` é responsável por toda a lógica de detecção e correção. Ela cobre 4 categorias:

1. **Responsividade** — ordem de colunas no mobile (problema clássico de seção com texto + imagem onde a imagem fica perdida lá embaixo no mobile), alinhamentos, navegação, breakpoints, overflow horizontal
2. **Performance / Core Web Vitals** — LCP, FCP, TBT, CLS, preload de hero, font-display, CSS crítico
3. **Acessibilidade** — contraste WCAG AA, navegação por teclado, ARIA, tamanhos de toque (44px+), skip links
4. **SEO on-page técnico** — hierarquia de headings, qualidade de links, meta tags duplicadas

**Modo de operação:** detecta tudo, gera relatório com severidades (🔴 crítico, 🟡 importante, 🟢 melhoria) e **pergunta ao usuário antes de aplicar cada correção** (ou em lote por categoria).

**14.3 Pós-auditoria**

Ao final, a sub-skill apresenta:
- Lista de correções aplicadas
- Lista de pendências (recusadas ou que dependem de ação manual em produção: servidor, CDN, cache)
- Estimativa de impacto na pontuação do PageSpeed
- Recomendação de rodar o teste real em https://pagespeed.web.dev/

Registrar tudo que foi feito para incluir no aviso final.

**14.4 Como reusar essa auditoria depois**

A skill `responsive-pagespeed-auditor.md` fica instalada em `.agents/` no projeto do cliente. O usuário (ou outra IA atuando no projeto) pode invocá-la a qualquer momento — por exemplo, após ajustes manuais ou antes da entrega final — sem precisar rodar o SEO Security Auditor inteiro de novo.

---

## AVISO FINAL NO CHAT

Ao concluir todas as etapas, exibir no chat:

---

✅ **SEO Security Auditor concluído com sucesso!**

**O que foi feito:**
[lista resumida das ações executadas neste projeto]

⚠️ **Substitua `DOMINIO-PENDENTE.com.br` pelo domínio real em:**
- `index.html` → canonical, og:url, og:image, twitter:image, Schema `"url"`
- `sitemap.xml` → `<loc>` e `Sitemap:`
- `robots.txt` → `Sitemap:`
- `politica-de-privacidade.html` → canonical *(se foi criada)*

[Incluir somente se o usuário recusou criar Política de Privacidade na Etapa 13:]
📄 **Política de Privacidade pendente** — a página `politica-de-privacidade.html` não foi criada. Recomenda-se criá-la para conformidade com a LGPD antes da entrega ao cliente.

[Incluir somente se o usuário recusou criar 404 na Etapa 13:]
🚫 **Página 404 pendente** — o projeto não possui uma página de erro personalizada (`404.html`). Visitantes que acessarem URLs inexistentes verão a página de erro padrão do servidor.

[Incluir somente se og-image estiver ausente:]
📸 **og-image ausente — precisa ser criada pelo designer/cliente**

Sem essa imagem, compartilhamentos no WhatsApp, Instagram, Facebook, LinkedIn e demais redes sociais não terão preview visual.

**Especificações ideais:**
- **Dimensões:** 1200×630px
- **Formato:** JPG (melhor compatibilidade com redes sociais)
- **Peso:** menor que 300KB
- **Conteúdo sugerido:** logo do cliente + slogan/proposta de valor + identidade visual (cores e tipografia do site)
- **Salvar em:** `assets/img/og-image.jpg`

As meta tags `og:image` e `twitter:image` já estão configuradas apontando para esse caminho — basta criar e salvar o arquivo no local indicado.

---
