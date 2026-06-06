# Visão Geral — SEO Security Auditor

## O que é

O **SEO Security Auditor** é uma skill para Claude Code que automatiza o processo de preparação de projetos web para entrega ao cliente. Ao ser acionada, ela lê o projeto, identifica o contexto do negócio e executa 12 etapas em ordem: desde a organização do código até a geração de toda a infraestrutura de SEO, segurança e conformidade legal.

---

## Para quem foi criado

Para desenvolvedores e agências que:

- Exportam projetos do Open Design / Claude Design (ou similares) e recebem HTML monolítico com CSS e JS embutidos
- Precisam entregar projetos otimizados para SEO sem configurar tudo manualmente a cada projeto
- Trabalham com clientes locais (negócios com localização geográfica definida)
- Precisam garantir conformidade com a LGPD em cada entrega

---

## Qual problema resolve

Projetos exportados de ferramentas de design geralmente chegam com:

- HTML monolítico com CSS e JS inline
- Imagens em JPG/PNG com nomes genéricos (`img1.jpg`, `foto.png`)
- Sem metatags de SEO, Open Graph ou Schema.org
- Sem `.htaccess`, `robots.txt`, `sitemap.xml` ou `llms.txt`
- Sem política de privacidade ou banner LGPD
- Sem documentação de projeto

O SEO Security Auditor resolve todos esses pontos de forma automatizada, adaptando cada entrega ao conteúdo real do negócio — sem alterar nenhum texto ou layout visível ao usuário.

---

## Tipos de projeto suportados

| Tipo | Descrição | Impacto nas etapas |
|------|-----------|-------------------|
| **Landing Page** | Projeto de página única (`index.html`) | `sitemap.xml` com 1 URL · Schema focado na página principal |
| **Site multipáginas** | Projeto com 5, 10 ou mais páginas `.html` | `sitemap.xml` com todas as URLs (home 1.0, demais 0.8) · Schema por página quando necessário |

---

## Comportamento ao ser acionada

A skill faz perguntas **uma de cada vez**, aguardando a resposta antes de continuar. O fluxo varia conforme o tipo de projeto.

---

### Pergunta 1 — Tipo de projeto

> Olá! Vamos preparar seu projeto. Primeira pergunta:
> Seu projeto é uma **Landing Page** (1 página) ou um **Site com múltiplas páginas**?

---

### Fluxo para Site com múltiplas páginas

Quando o usuário responde "Site com múltiplas páginas", a skill abre um fluxo expandido:

**Pergunta 1.1 — Quantidade de páginas**
> Quantas páginas tem o projeto?

**Pergunta 2 — Keywords**
> Você já tem as **keywords** definidas para as páginas?

**Pergunta 3 — Title e meta description**
> Você já tem **title** e **meta description** definidos para as páginas?

**Se o usuário tiver title, description e keywords definidos:**

A skill coleta os dados de cada página individualmente, uma por vez:

> **Página 1:**
> - Nome da página:
> - Slug (ex: `/sobre`, `/servicos`):
> - Title:
> - Meta description:
> - Keywords:

Repete para cada página até completar o número informado. Ao finalizar:

> Dados registrados! Esses valores serão usados exatamente como informados, sem alterações. Iniciando o processo...

**Se o usuário não tiver title, description ou keywords:**

> Perfeito! Vou identificar as páginas no projeto e gerar title, meta description e keywords para cada uma com base no conteúdo. Iniciando o processo...

| Situação | O que a skill faz |
|----------|------------------|
| Usuário fornece os dados | Usa exatamente os valores informados, sem reescrever |
| Usuário não tem os dados | Lê cada página do projeto e gera title (50–60 chars), description (150–160 chars) e keywords adequados ao conteúdo |

---

### Fluxo para Landing Page

**Pergunta 2 — Keywords**
> Você já tem as **keywords** definidas para este projeto?
> *(Se não tiver, eu identifico e gero automaticamente com base no conteúdo)*

**Pergunta 3 — Title e meta description**
> Você já tem **title** e **meta description** definidos?
> *(Se não tiver, eu crio otimizados para SEO)*

Após as respostas:
> Perfeito! Iniciando o processo...

| Resposta | O que a skill faz |
|----------|------------------|
| Sim, tenho | Usa os valores fornecidos e os aplica no HTML |
| Não tenho | Gera title (50–60 chars, keyword primária no início) e meta description (150–160 chars, proposta de valor + CTA) |

---

### Impacto do tipo de projeto nas etapas

| Resposta | O que muda |
|----------|-----------|
| Landing Page | `sitemap.xml` com 1 URL · `changefreq: monthly` · `priority: 1.0` |
| Site multipáginas | `sitemap.xml` com todas as URLs · home `priority: 1.0` · demais `priority: 0.8` · `changefreq: weekly` para home |

---

## Fluxo completo de execução

As etapas são executadas na ordem abaixo, sem exceção. A skill informa o usuário ao iniciar e ao concluir cada etapa.

| # | Etapa | O que acontece |
|---|-------|---------------|
| 1 | **Leitura e Análise** | Mapeia estrutura, identidade do negócio, imagens e gaps |
| 2 | **Skills Especializadas** | Verifica estado da pasta `.agents/` e instala as sub-skills conforme o cenário encontrado |
| 3 | **Organização do Código** | Separa HTML monolítico em `index.html` + `style.css` + `main.js` |
| 4 | **Imagens** | Converte para WebP, renomeia, organiza, aplica ALTs e atributos de performance |
| 5 | **Segurança** | Cria `.htaccess` com headers, GZIP e cache |
| 6 | **SEO Técnico** | Metatags, OG, Twitter Cards, Schema JSON-LD, canonical, headings |
| 7 | **robots.txt** | Diretivas corretas + 11 AI Crawlers |
| 8 | **sitemap.xml** | Estrutura adequada ao tipo de projeto com hreflang |
| 9 | **llms.txt** | Contexto do negócio gerado com base no conteúdo real |
| 10 | **LGPD** | `politica-de-privacidade.html` + banner de consentimento |
| 11 | **og-image** | Verificação e aviso se ausente |
| 12 | **CLAUDE.md** | Documentação completa do projeto gerada por último |

### Etapa 2 — Cenários de instalação das sub-skills

A skill avalia o estado do projeto antes de instalar `seo-technical-auditor.md` e `ai-seo-optimizer.md`, cobrindo três cenários possíveis:

| Cenário | Condição encontrada | Ação |
|---------|-------------------|------|
| **1** | Pasta `.agents/` não existe | Cria a pasta e instala as duas skills |
| **2** | Pasta `.agents/` existe, mas uma ou ambas as skills estão ausentes | Instala apenas as que estiverem faltando; não toca nas existentes |
| **3** | Pasta `.agents/` existe e ambas as skills já estão presentes | Pergunta ao usuário antes de qualquer ação |

No **Cenário 3**, a skill exibe a seguinte mensagem e aguarda resposta antes de continuar:

> "As skills `seo-technical-auditor.md` e `ai-seo-optimizer.md` já existem na pasta `.agents/` deste projeto. Deseja substituir pelas versões mais recentes ou manter as existentes?"

- Se o usuário optar por **manter**: segue para a Etapa 3 sem alterar nenhum arquivo
- Se o usuário optar por **substituir**: sobrescreve apenas os dois arquivos da skill, sem tocar em outros arquivos que possam existir na pasta `.agents/`

**Regra:** a skill nunca sobrescreve arquivos existentes sem confirmação explícita do usuário.

---

## Regra absoluta

A skill **nunca altera** conteúdo visível ao usuário:

- Textos de títulos, parágrafos e CTAs
- Copy de vendas ou descrições de produtos/serviços
- Layout, cores, tipografia ou estrutura de seções
- Lógica de negócio no JavaScript (webhooks, formulários, integrações)
- `DESIGN-HANDOFF.md` e `DESIGN-MANIFEST.json` se existirem

---

## Aviso final

Ao concluir todas as etapas, a skill exibe no chat:

- Lista resumida de tudo que foi feito
- Instrução para substituir `DOMINIO-PENDENTE.com.br` pelo domínio real (em todos os arquivos afetados)
- Aviso se a `og-image` estiver ausente
- Checklist de verificações recomendadas após o deploy (Schema validator, OG debugger, PageSpeed, Search Console)
