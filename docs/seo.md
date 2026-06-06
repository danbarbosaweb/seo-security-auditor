# SEO Técnico

A etapa de SEO Técnico (Etapa 6) implementa todos os elementos necessários para que o Google e outros mecanismos de busca entendam, indexem e ranqueiem corretamente o projeto. Ela também aciona as duas sub-skills especializadas instaladas na Etapa 2.

---

## Sub-skills especializadas

### seo-technical-auditor

Realiza uma auditoria técnica completa do projeto. Analisa:

- Estrutura de headings (H1 único, hierarquia correta)
- Presença e qualidade de todas as metatags
- Atributos de performance nas imagens
- Schema markup
- Acessibilidade básica
- Links internos e externos
- Densidade de keywords

Gera um relatório com severidade por item:
- 🔴 **Crítico** — impacta indexação ou ranqueamento diretamente
- 🟡 **Importante** — melhoria significativa recomendada
- 🟢 **Melhoria** — otimização opcional

Finaliza com um **Score SEO Técnico de 0 a 100**.

### ai-seo-optimizer

Lê o conteúdo real do projeto e:

- Identifica nicho, localização e público-alvo
- Gera keywords primárias, secundárias/LSI e locais/geo — **somente quando o usuário não forneceu keywords no início**
- Aplica title e meta description — **usa exatamente os valores fornecidos pelo usuário no início; só cria quando o usuário não os tem**
- Gera Schema JSON-LD completo adequado ao nicho
- Otimiza alt texts com base nas keywords identificadas
- Aguarda confirmação antes de aplicar qualquer alteração

> **Prioridade de dados:** informações fornecidas pelo usuário nas perguntas iniciais (title, meta description, keywords, slug) são aplicadas sem reescritas. O optimizer só entra em modo de geração quando o usuário confirmou que não possui esses dados.

---

## Metatags implementadas

### Checklist completo

Todas as metatags abaixo são verificadas e implementadas se ausentes:

```html
<!-- Básico -->
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>[Keyword principal + localização | Nome do negócio]</title>
<meta name="description" content="[Proposta de valor + CTA]">
<meta name="keywords" content="[lista de keywords]">
<meta name="author" content="[Nome do negócio]">
<meta name="theme-color" content="[cor hexadecimal principal]">
<meta name="referrer" content="strict-origin-when-cross-origin">

<!-- Indexação -->
<meta name="robots" content="index, follow, max-snippet:-1, max-image-preview:large, max-video-preview:-1">
<meta name="googlebot" content="index, follow">
<link rel="canonical" href="https://DOMINIO-PENDENTE.com.br/">
```

### Regras de otimização

**Meta title:**
- 50–60 caracteres (contando espaços)
- Keyword primária no início
- Separador: ` | ` (pipe com espaços)
- Nome do negócio ao final

**Meta description:**
- 150–160 caracteres
- Proposta de valor clara
- CTA implícito ou explícito (Agende, Consulte, Conheça, Saiba mais)
- Keyword primária ou secundária incluída naturalmente

**Robots:**
- `max-snippet:-1` permite que o Google use snippets de qualquer tamanho
- `max-image-preview:large` permite preview de imagem em tamanho grande nos resultados
- `max-video-preview:-1` permite preview de vídeo sem limite de duração

**Canonical:**
- Aponta sempre para a URL canônica da página (sem parâmetros, sem trailing slash duplicado)
- Usa o placeholder `DOMINIO-PENDENTE.com.br` que deve ser substituído antes do deploy

---

## Open Graph

O Open Graph controla como a página aparece quando compartilhada em redes sociais (Facebook, WhatsApp, LinkedIn, Telegram).

```html
<meta property="og:type" content="website">
<meta property="og:locale" content="pt_BR">
<meta property="og:site_name" content="[Nome do negócio]">
<meta property="og:url" content="https://DOMINIO-PENDENTE.com.br/">
<meta property="og:title" content="[mesmo do title]">
<meta property="og:description" content="[mesmo do meta description]">
<meta property="og:image" content="https://DOMINIO-PENDENTE.com.br/img/og-image.jpg">
<meta property="og:image:alt" content="[descrição da og-image]">
```

**Mínimo obrigatório:** 6 tags (`og:type`, `og:locale`, `og:site_name`, `og:url`, `og:title`, `og:description`, `og:image`)

---

## Twitter Cards

Controla como a página aparece quando compartilhada no X (Twitter).

```html
<meta name="twitter:card" content="summary_large_image">
<meta name="twitter:title" content="[mesmo do title]">
<meta name="twitter:description" content="[mesmo do meta description]">
<meta name="twitter:image" content="https://DOMINIO-PENDENTE.com.br/img/og-image.jpg">
<meta name="twitter:image:alt" content="[descrição da og-image]">
```

**Mínimo obrigatório:** 4 tags (`twitter:card`, `twitter:title`, `twitter:description`, `twitter:image`)

`summary_large_image` exibe a imagem em tamanho grande no card — mais visível e com maior taxa de clique do que `summary`.

---

## Schema.org JSON-LD

O Schema.org é uma linguagem de marcação estruturada que o Google usa para entender o contexto de uma página e exibi-la em formatos especiais nos resultados (rich results): endereço, horário, avaliações, perguntas frequentes.

A skill identifica o nicho do negócio e aplica o Schema correto:

| Nicho identificado | @type |
|---|---|
| Dentista / clínica odontológica | `["Dentist", "LocalBusiness"]` |
| Clínica médica / saúde | `["MedicalBusiness", "LocalBusiness"]` |
| Restaurante / alimentação | `["Restaurant", "LocalBusiness"]` |
| Advogado / escritório jurídico | `["LegalService", "LocalBusiness"]` |
| Contabilidade | `["AccountingService", "LocalBusiness"]` |
| Salão de beleza / barbearia | `["BeautySalon", "LocalBusiness"]` |
| Academia / personal | `["SportsActivityLocation", "LocalBusiness"]` |
| Imobiliária / corretor | `["RealEstateAgent", "LocalBusiness"]` |
| Negócio genérico | `"LocalBusiness"` |

**Campos obrigatórios implementados:**

```json
{
  "@context": "https://schema.org",
  "@type": "[tipo identificado]",
  "name": "...",
  "description": "...",
  "url": "https://DOMINIO-PENDENTE.com.br",
  "telephone": "...",
  "address": {
    "@type": "PostalAddress",
    "streetAddress": "...",
    "addressLocality": "...",
    "addressRegion": "SP",
    "postalCode": "...",
    "addressCountry": "BR"
  },
  "geo": {
    "@type": "GeoCoordinates",
    "latitude": "...",
    "longitude": "..."
  },
  "areaServed": ["..."],
  "sameAs": ["..."]
}
```

**FAQPage Schema:** implementado automaticamente quando o HTML contiver seção de perguntas frequentes.

---

## Hierarquia de headings

O Google usa a hierarquia de headings para entender a estrutura e os tópicos da página.

**Regras aplicadas:**

- **H1**: único por página, contém a keyword primária
- **H2**: títulos das seções principais
- **H3**: subtópicos dentro das seções
- Nunca pular níveis (ex.: H1 → H3 sem H2)

```html
<h1>Implantes Dentários em [Cidade] | Clínica [Nome]</h1>

  <h2>Nossos Tratamentos</h2>
    <h3>Implantes Dentários</h3>
    <h3>Lentes de Contato Dental</h3>

  <h2>Sobre a Clínica</h2>
  <h2>Diferenciais</h2>
```

---

## sitemap.xml

O sitemap informa ao Google quais páginas existem no site e quando foram atualizadas pela última vez.

### Landing Page (1 URL)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9"
        xmlns:xhtml="http://www.w3.org/1999/xhtml">
  <url>
    <loc>https://DOMINIO-PENDENTE.com.br/</loc>
    <lastmod>2026-06-04</lastmod>
    <changefreq>monthly</changefreq>
    <priority>1.0</priority>
    <xhtml:link rel="alternate" hreflang="pt-BR"
                href="https://DOMINIO-PENDENTE.com.br/"/>
  </url>
</urlset>
```

### Site multipáginas

- Página inicial: `priority 1.0`, `changefreq weekly`
- Páginas de serviço/conteúdo: `priority 0.8`, `changefreq monthly`
- `politica-de-privacidade.html`: **omitida** (tem `noindex`)

O `hreflang="pt-BR"` informa ao Google que o conteúdo é em português brasileiro, evitando conflito com versões em outros idiomas.

---

## llms.txt

O `llms.txt` é um arquivo de texto na raiz do site que fornece contexto estruturado sobre o negócio para que LLMs (modelos de linguagem) como ChatGPT, Claude e Perplexity entendam quem é o negócio, quais serviços oferece e como o citar corretamente.

É o equivalente do `robots.txt`, mas voltado para inteligências artificiais em vez de crawlers de busca tradicionais.

**Conteúdo gerado com base no projeto real:**

```markdown
# [Nome do Negócio]
> [Descrição em 1 linha]

## Sobre
## Serviços
## Diferenciais
## Localização e Contato
## Público-Alvo
## Keywords Relevantes
```

Cada seção é preenchida com informações extraídas do HTML — nunca com dados genéricos.

Ver documentação completa em [docs/ai-crawlers.md](ai-crawlers.md).
