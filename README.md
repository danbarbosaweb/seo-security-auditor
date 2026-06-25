# SEO Security Auditor

Skill para Claude Code que transforma projetos web exportados do Open Design / Claude Design em projetos organizados, seguros e otimizados para SEO — prontos para entrega ao cliente.

Cobre **Landing Pages** e **Sites com múltiplas páginas**. Executa **14 etapas** em ordem: análise, instalação de sub-skills, organização de código em `/assets/`, imagens, segurança, SEO técnico, robots.txt, sitemap.xml, llms.txt, LGPD, og-image (alerta), CLAUDE.md, criação opcional de Política de Privacidade e 404, e auditoria final de responsividade + PageSpeed.

---

## O que a skill faz

| Área | O que é entregue |
|------|-----------------|
| **Código** | Separa HTML monolítico em `index.html` + CSS + JS, tudo organizado em `/assets/css/` e `/assets/js/` |
| **Estrutura de pastas** | Cria `/assets/` com subpastas `/img/`, `/css/`, `/js/` (e `/video/`, `/svg/`, `/gif/`, `/fonts/` apenas se o projeto tiver esses formatos) |
| **Imagens** | Converte para WebP, aplica nomenclatura SEO em kebab-case, ALTs descritivos, `loading` e `fetchpriority` corretos |
| **Segurança** | Cria `.htaccess` com headers de segurança, GZIP, cache de assets e `ErrorDocument 404` |
| **SEO Técnico** | Metatags completas, Open Graph, Twitter Cards, Schema.org JSON-LD, canonical, hierarquia de headings |
| **Crawlers** | `robots.txt` com 11 AI Crawlers configurados (OpenAI, Google Gemini, Claude, Perplexity e outros) |
| **Sitemap** | `sitemap.xml` adequado ao tipo de projeto com hreflang pt-BR |
| **LLMs** | `llms.txt` gerado com o conteúdo real do negócio |
| **LGPD** | Banner de consentimento com **dois botões (Aceitar / Recusar)** + persistência via `localStorage` |
| **og-image** | Apenas **alerta** com especificações ideais (1200×630px, JPG, <300KB) — a imagem fica a cargo do designer |
| **Documentação** | `CLAUDE.md` com stack, design tokens, mapa de imagens, keywords e estado do SEO |
| **Página de Política de Privacidade** | Criação **opcional ao final**, com identidade visual herdada do `CLAUDE.md` e os 10 itens LGPD |
| **Página 404** | Criação **opcional ao final**, com header/footer do site, CTA para home/contato e configuração no `.htaccess` |
| **Auditoria de Responsividade & PageSpeed** | Etapa final que mira **90–100 no PageSpeed Insights** — corrige ordem de colunas no mobile, Core Web Vitals (LCP/FCP/TBT/CLS), acessibilidade WCAG AA e SEO on-page |

---

## Novidades desta versão

🆕 **Nova estrutura `/assets/`** — código organizado em pastas semânticas por tipo (img, css, js, video, svg, gif, fonts) em vez de pastas soltas na raiz.

🆕 **Banner LGPD com Aceitar e Recusar** — agora segue boas práticas de consentimento explícito. Scripts de tracking só carregam quando o usuário aceita.

🆕 **og-image não é mais criada automaticamente** — a skill apenas alerta com as especificações ideais. A criação fica a cargo do designer/cliente para preservar identidade visual.

🆕 **Etapa 13 — Páginas auxiliares opcionais** — ao final, a skill pergunta se você quer que ela crie a página de **Política de Privacidade** e uma página **404**. Ambas são geradas com base no `CLAUDE.md`, herdando 100% da identidade visual do site.

🆕 **Etapa 14 — Auditoria de Responsividade + PageSpeed** — auditoria final completa que mira **90–100 no PageSpeed Insights**. Cobre:
- **Responsividade** — incluindo a correção clássica de ordem de colunas no mobile (texto + imagem onde a imagem deveria aparecer primeiro)
- **Core Web Vitals** — LCP, FCP, TBT, CLS com correções concretas (preload de hero, CSS crítico, font-display, etc.)
- **Acessibilidade WCAG AA** — contraste, navegação por teclado, ARIA, área de toque 44px+, skip links
- **SEO on-page técnico** — hierarquia de headings, qualidade de links, meta tags duplicadas

A nova sub-skill `responsive-pagespeed-auditor.md` fica instalada em `.agents/` do projeto e pode ser **reinvocada a qualquer momento** (ex: após ajustes manuais), sem precisar rodar todo o fluxo de novo.

---

## Estrutura do repositório

```
seo-security-auditor/
├── SKILL.md                    ← skill principal (instale este arquivo)
├── README.md
├── .agents/
│   ├── seo-technical-auditor.md          ← auditoria técnica de SEO
│   ├── ai-seo-optimizer.md               ← otimização de meta/Schema/OG
│   └── responsive-pagespeed-auditor.md   ← responsividade + PageSpeed + a11y + SEO on-page
└── docs/
    ├── overview.md
    ├── estrutura-de-codigo.md
    ├── imagens.md
    ├── seo.md
    ├── seguranca.md
    ├── ai-crawlers.md
    └── lgpd.md
```

---

## Estrutura final esperada no projeto do cliente

```
projeto-cliente/
├── index.html
├── politica-de-privacidade.html    (opcional, criado na Etapa 13)
├── 404.html                        (opcional, criado na Etapa 13)
├── robots.txt
├── sitemap.xml
├── llms.txt
├── .htaccess
├── CLAUDE.md
├── assets/
│   ├── img/                ← .webp + og-image.jpg
│   ├── css/                ← style.css + estilos das páginas auxiliares
│   ├── js/                 ← main.js
│   ├── video/              (apenas se houver)
│   ├── svg/                (apenas se houver)
│   ├── gif/                (apenas se houver)
│   └── fonts/              (apenas se houver)
├── img-nao-usadas/         ← imagens órfãs (nunca deletadas, só movidas)
└── .agents/
    ├── seo-technical-auditor.md
    ├── ai-seo-optimizer.md
    └── responsive-pagespeed-auditor.md
```

---

## Instalação

### Passo 1 — Clone o repositório

```bash
git clone https://github.com/danbarbosaweb/seo-security-auditor.git
```

---

### Passo 2 — Instale o comando global `/seo-security-auditor`

Copie o `SKILL.md` para a pasta de comandos globais do Claude Code:

**Mac / Linux:**
```bash
mkdir -p ~/.claude/commands
cp seo-security-auditor/SKILL.md ~/.claude/commands/seo-security-auditor.md
```

**Windows (PowerShell):**
```powershell
New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\.claude\commands"
Copy-Item "seo-security-auditor\SKILL.md" "$env:USERPROFILE\.claude\commands\seo-security-auditor.md"
```

Feito isso, o comando `/seo-security-auditor` fica disponível em **qualquer projeto** que você abrir no Claude Code.

---

### Passo 3 — Prepare o projeto web que será otimizado

Abra o Claude Code na raiz do projeto web e execute:

```
/seo-security-auditor
```

A skill faz as perguntas iniciais, lê o projeto e executa as 14 etapas automaticamente.

> **Alternativa sem slash command:** copie `SKILL.md` e todas as sub-skills de `.agents/` para a pasta `.agents/` do projeto e referencie diretamente com `use .agents/SKILL.md`.

---

## Como usar

Ao ser acionada, a skill faz perguntas **uma de cada vez** antes de iniciar:

**1.** Tipo de projeto: Landing Page ou Site com múltiplas páginas

**Se for site multipáginas:**
- Quantas páginas tem o projeto?
- Você já tem keywords definidas?
- Você já tem title e meta description definidos?
  - **Se sim:** a skill coleta nome, slug, title, meta description e keywords de cada página individualmente — e os aplica exatamente como informado, sem alterações
  - **Se não:** a skill lê o conteúdo de cada página e gera tudo automaticamente

**Se for Landing Page:**
- Keywords: você já tem ou quer que a skill gere automaticamente
- Title e meta description: você já tem ou quer que a skill crie otimizados

Após as respostas, a skill executa as 14 etapas em ordem. No final ela faz mais 3 perguntas opcionais:

- Quer criar `politica-de-privacidade.html`?
- Quer criar `404.html`?
- Quer rodar a auditoria final de responsividade + PageSpeed?

E exibe um **aviso final** com as ações manuais necessárias antes do deploy (substituição de domínio placeholder, og-image, páginas pendentes etc.).

---

## Reinvocando a auditoria de PageSpeed depois

A sub-skill `responsive-pagespeed-auditor.md` fica em `.agents/` do projeto e pode ser chamada a qualquer momento — útil quando você fez ajustes manuais e quer revalidar o impacto antes de fazer deploy:

```
use .agents/responsive-pagespeed-auditor.md
```

Ela detecta problemas, classifica por severidade (🔴 crítico / 🟡 importante / 🟢 melhoria) e **pergunta antes de aplicar cada correção**.

---

## Requisitos

- [Claude Code](https://claude.ai/code) instalado e configurado
- Projeto web em HTML/CSS/JS puro (sem framework obrigatório)
- Servidor Apache (para o `.htaccess` funcionar em produção)
- Acesso de escrita aos arquivos do projeto

---

## Documentação

| Arquivo | Conteúdo |
|---------|----------|
| [docs/overview.md](docs/overview.md) | Visão geral, fluxo completo e tipos de projeto |
| [docs/estrutura-de-codigo.md](docs/estrutura-de-codigo.md) | Separação de HTML monolítico e padrões de código |
| [docs/imagens.md](docs/imagens.md) | WebP, nomenclatura SEO, ALTs e performance |
| [docs/seo.md](docs/seo.md) | Metatags, Schema.org, sitemap, llms.txt |
| [docs/seguranca.md](docs/seguranca.md) | .htaccess, headers de segurança e cache |
| [docs/ai-crawlers.md](docs/ai-crawlers.md) | GEO, AI Crawlers e llms.txt |
| [docs/lgpd.md](docs/lgpd.md) | Política de privacidade e banner de consentimento |

---

## Licença

MIT
