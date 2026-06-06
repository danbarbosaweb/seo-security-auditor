# AI Crawlers e GEO

## O que são AI Crawlers

AI Crawlers são robôs de rastreamento utilizados por empresas de inteligência artificial para coletar conteúdo da web e alimentar seus modelos de linguagem (LLMs). Funcionam de forma semelhante ao Googlebot — percorrem páginas, leem o conteúdo e o armazenam para processamento.

A diferença é o destino: enquanto o Googlebot indexa páginas para exibir nos resultados de busca, os AI Crawlers usam o conteúdo para treinar e atualizar modelos de linguagem como ChatGPT, Claude, Gemini e Perplexity.

---

## GEO — Generative Engine Optimization

O SEO tradicional otimiza para que páginas apareçam nos resultados do Google. O **GEO (Generative Engine Optimization)** é a prática de otimizar conteúdo para que negócios sejam citados e recomendados por inteligências artificiais generativas.

Quando um usuário pergunta ao ChatGPT "qual o melhor dentista em [cidade]?" ou "recomende um restaurante japonês em [bairro]", a IA responde com base no conteúdo que seus crawlers coletaram da web.

Estar bem representado nessa base de dados é o que determina se um negócio será citado ou ignorado.

### Por que isso importa agora

- Pesquisas por voz e chat com IAs crescem consistentemente
- Ferramentas como ChatGPT Search, Perplexity e Google AI Overview já respondem perguntas locais
- Negócios que não são rastreados por AI Crawlers ficam invisíveis nessas respostas
- A janela para "entrar" nessa base ainda está aberta — quanto antes melhor

---

## Os 11 AI Crawlers configurados

A skill configura o `robots.txt` para permitir explicitamente os seguintes crawlers:

| User-agent | IA representada | Empresa |
|-----------|----------------|---------|
| `GPTBot` | ChatGPT (treinamento) | OpenAI |
| `ChatGPT-User` | ChatGPT Browse / plugins | OpenAI |
| `OAI-SearchBot` | ChatGPT Search | OpenAI |
| `Google-Extended` | Gemini / AI Overview | Google |
| `ClaudeBot` | Claude | Anthropic |
| `anthropic-ai` | Claude (crawler principal) | Anthropic |
| `PerplexityBot` | Perplexity AI | Perplexity |
| `Applebot-Extended` | Apple Intelligence / Siri | Apple |
| `Bytespider` | Doubao / TikTok AI | ByteDance |
| `CCBot` | Common Crawl (base para múltiplos LLMs) | Common Crawl |
| `cohere-ai` | Command / Coral | Cohere |

**Por que configurar explicitamente?**

Alguns desses crawlers respeitam apenas permissões explícitas no `robots.txt`. Sem a configuração, eles podem interpretar a ausência de regras como ambiguidade e optar por não rastrear — especialmente em implementações mais conservadoras.

A configuração explícita também sinaliza que o site está atualizado e consciente das práticas modernas de rastreamento.

---

## Estrutura no robots.txt

```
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

## O que é llms.txt

O `llms.txt` é um arquivo de texto criado na raiz do site que fornece **contexto estruturado sobre o negócio em formato legível por LLMs**. Foi proposto como padrão aberto para ajudar modelos de linguagem a entender e citar corretamente sites.

Enquanto o `robots.txt` diz aos crawlers **o que podem ou não rastrear**, o `llms.txt` diz às IAs **quem é o negócio e o que ele faz**.

### Analogia

| Arquivo | Audiência | Propósito |
|---------|-----------|-----------|
| `robots.txt` | Crawlers (Google, Bing, IAs) | O que rastrear |
| `sitemap.xml` | Crawlers | Quais páginas existem |
| `llms.txt` | Modelos de linguagem | Quem é o negócio |

### Estrutura do arquivo

A skill gera o `llms.txt` com base no conteúdo real do projeto — nunca com dados genéricos:

```markdown
# [Nome do Negócio]

> [Descrição em 1 linha]

## Sobre
[contexto extraído do HTML do site]

## Serviços
[lista de serviços encontrados no HTML]

## Diferenciais
[diferenciais mencionados no conteúdo]

## Localização e Contato
[cidade, telefone, redes sociais encontrados no HTML]

## Público-Alvo
[perfil inferido do conteúdo]

## Keywords Relevantes
[keywords geradas com base no conteúdo]
```

### Por que o llms.txt é importante

1. **Controle da narrativa** — você define como o negócio deve ser descrito, em vez de deixar a IA inferir por conta própria
2. **Precisão das citações** — LLMs têm menos margem para inventar ou distorcer informações quando há uma fonte estruturada
3. **Visibilidade em respostas geradas** — um `llms.txt` claro aumenta a probabilidade de o negócio aparecer em respostas relevantes
4. **Padronização futura** — à medida que o padrão se consolida, sites sem `llms.txt` podem ter desvantagem

---

## Benefícios do conjunto robots.txt + llms.txt

| Configuração | Resultado |
|---|---|
| `robots.txt` com AI Crawlers permitidos | O negócio **pode** ser rastreado e indexado por IAs |
| `llms.txt` com contexto estruturado | O negócio **é descrito corretamente** quando citado por IAs |
| Sem nenhuma configuração | O negócio pode ser ignorado ou citado incorretamente |

A combinação das duas configurações é o mínimo necessário para uma presença adequada no ecossistema de IA generativa.
