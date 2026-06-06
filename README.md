# SEO Security Auditor

Skill para Claude Code que transforma projetos web exportados do Open Design / Claude Design em projetos organizados, seguros e otimizados para SEO — prontos para entrega ao cliente.

Cobre **Landing Pages** e **Sites com múltiplas páginas**. Executa 12 etapas em ordem: análise, instalação de sub-skills, organização de código, imagens, segurança, SEO técnico, robots.txt, sitemap.xml, llms.txt, LGPD, og-image e CLAUDE.md.

---

## O que a skill faz

| Área | O que é entregue |
|------|-----------------|
| **Código** | Separa HTML monolítico em `index.html` + `style.css` + `main.js` |
| **Imagens** | Converte para WebP, aplica nomenclatura SEO, ALTs descritivos, `loading` e `fetchpriority` corretos |
| **Segurança** | Cria `.htaccess` com headers de segurança, GZIP e cache de assets |
| **SEO Técnico** | Metatags completas, Open Graph, Twitter Cards, Schema.org JSON-LD, canonical, hierarquia de headings |
| **Crawlers** | `robots.txt` com 11 AI Crawlers configurados (OpenAI, Google Gemini, Claude, Perplexity e outros) |
| **Sitemap** | `sitemap.xml` adequado ao tipo de projeto com hreflang pt-BR |
| **LLMs** | `llms.txt` gerado com o conteúdo real do negócio |
| **LGPD** | `politica-de-privacidade.html` + banner de consentimento com localStorage |
| **Documentação** | `CLAUDE.md` com stack, tokens de design, mapa de imagens, keywords e estado do SEO |

---

## Estrutura do repositório

```
seo-security-auditor/
├── SKILL.md                    ← skill principal (instale este arquivo)
├── README.md
├── .agents/
│   ├── seo-technical-auditor.md   ← sub-skill de auditoria técnica
│   └── ai-seo-optimizer.md        ← sub-skill de otimização SEO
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

A skill faz as perguntas iniciais, lê o projeto e executa as 12 etapas automaticamente.

> **Alternativa sem slash command:** copie `SKILL.md`, `seo-technical-auditor.md` e `ai-seo-optimizer.md` para a pasta `.agents/` do projeto e referencie diretamente com `use .agents/SKILL.md`.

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

Após as respostas, a skill executa as 12 etapas em ordem e exibe um **aviso final** com as ações manuais necessárias antes do deploy (substituição de domínio placeholder, og-image etc.).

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
