# Imagens

A etapa de imagens (Etapa 4) é uma das mais importantes para performance e SEO. Ela cobre conversão de formato, nomenclatura, organização, atributos de acessibilidade e atributos de carregamento.

---

## Conversão para WebP

### Por que WebP

WebP é o formato de imagem moderno recomendado pelo Google para a web. Em comparação com JPG e PNG:

| Formato | Compressão típica | Transparência | Suporte |
|---------|------------------|---------------|---------|
| JPG | Referência | Não | Universal |
| PNG | 2–5× maior que JPG | Sim | Universal |
| **WebP** | **25–35% menor que JPG** | **Sim** | **96%+ dos browsers** |

Imagens menores reduzem o tempo de carregamento da página, melhoram o LCP (Largest Contentful Paint) e impactam diretamente a nota no PageSpeed Insights.

### Como a skill converte

- Todos os arquivos JPG, PNG e GIF são convertidos para `.webp`
- Qualidade padrão: **85** (equilíbrio entre tamanho e nitidez)
- Após a conversão, todas as referências `src=` no HTML são atualizadas automaticamente

### Exceção: og-image

A imagem `og-image` (usada no compartilhamento social) permanece em JPG:

```html
<meta property="og:image" content="https://dominio.com.br/img/og-image.jpg">
```

Redes sociais como Facebook e WhatsApp têm suporte mais amplo para JPG e o preview de link não depende do formato WebP.

---

## Nomenclatura SEO (kebab-case)

### Por que o nome do arquivo importa para SEO

O Google usa o nome do arquivo como sinal para entender o contexto da imagem. Nomes descritivos em kebab-case ajudam o ranqueamento na busca de imagens e reforçam a relevância da página para as keywords.

### Padrão aplicado

```
[servico-ou-assunto]-[cidade]-[nome-negocio].webp
```

**Exemplos:**

| Nome original | Nome após a skill |
|--------------|-------------------|
| `img1.jpg` | `implantes-dentarios-sao-paulo-clinica.webp` |
| `foto.png` | `fachada-restaurante-centro-sp.webp` |
| `banner_home.jpg` | `banner-advocacia-trabalhista-bh.webp` |
| `DSC_0042.jpg` | `advogado-trabalhista-belo-horizonte.webp` |

### Regras de nomenclatura

- Apenas letras minúsculas, números e hífens
- Sem acentos: `ç` → `c`, `ã` → `a`, `é` → `e`
- Sem espaços — usar hífens como separador
- Sem underscores (`_`)
- Sem nomes genéricos: `img`, `foto`, `image`, `banner`, `photo`
- Extensão sempre `.webp` (exceto `og-image.jpg`)

---

## Organização na pasta /img

Todas as imagens do projeto devem estar na pasta `/img/`. Ao encontrar imagens fora desta pasta, a skill as move e atualiza todos os `src=` no HTML.

```
projeto/
└── img/
    ├── logo-negocio.webp
    ├── hero-servico-cidade.webp
    ├── tratamento-1-cidade.webp
    └── og-image.jpg
```

---

## ALT texts descritivos

### Por que o alt importa

O atributo `alt` tem duas funções simultâneas:

1. **Acessibilidade** — leitores de tela usam o alt para descrever a imagem a usuários com deficiência visual
2. **SEO** — o Google lê o alt para entender o contexto da imagem, reforçando a relevância da página

### Como a skill escreve ALTs

A skill lê o contexto da imagem no HTML (seção onde ela aparece, conteúdo ao redor) e gera um alt que:

- Descreve o que a imagem mostra de forma objetiva
- Inclui o contexto do negócio quando relevante
- Inclui localização quando relevante para SEO local
- É único em relação aos outros ALTs da página
- Tem no máximo 125 caracteres

**Exemplos:**

| Situação | Alt gerado |
|----------|-----------|
| Foto do profissional na seção "Sobre" | `"Dra. [Nome], cirurgiã-dentista especializada em implantes em [Cidade]-SP"` |
| Foto de um tratamento na grade de serviços | `"Procedimento de lentes de contato dental realizado na clínica em [Cidade]"` |
| Logo no header | `"Logo [Nome do Negócio] — [Nicho] em [Cidade]"` |
| Imagem decorativa de fundo | `""` (alt vazio — imagem sem conteúdo informativo) |

### O que nunca é aceito

```html
alt="foto"
alt="imagem"
alt="img1"
alt="banner"
alt=""   ← somente válido em imagens puramente decorativas
```

---

## Atributos de performance

### fetchpriority e loading

O browser carrega todas as imagens por padrão. Para controlar a ordem e o momento do carregamento, a skill aplica dois atributos:

#### `loading="lazy"`

Instrui o browser a **adiar** o carregamento da imagem até que ela esteja próxima do viewport (área visível da tela). Reduz o tempo de carregamento inicial da página.

```html
<img src="img/servico-cidade.webp" alt="..." loading="lazy">
```

Aplicado em: todas as imagens que não são visíveis no carregamento inicial.

#### `loading="eager"` + `fetchpriority="high"`

Instrui o browser a **priorizar** o carregamento desta imagem. Usado na imagem LCP (Largest Contentful Paint) — a maior imagem visível no carregamento inicial, geralmente o hero.

```html
<img src="img/hero-servico-cidade.webp" alt="..."
     loading="eager" fetchpriority="high">
```

Aplicado em: imagem hero, logo no header quando visível no carregamento inicial.

#### `width` e `height`

Declarar as dimensões reais da imagem evita o CLS (Cumulative Layout Shift) — o "pulo" que a página dá enquanto as imagens carregam. O browser reserva o espaço correto antes da imagem carregar.

```html
<img src="img/hero.webp" alt="..."
     width="1200" height="600"
     loading="eager" fetchpriority="high">
```

### Tabela de referência

| Posição da imagem | `loading` | `fetchpriority` | `width`/`height` |
|-------------------|-----------|-----------------|-----------------|
| Hero (acima do fold) | `eager` | `high` | Obrigatório |
| Logo no header | `eager` | `high` | Obrigatório |
| Todas as demais | `lazy` | — | Obrigatório |

---

## Varredura de imagens não utilizadas

### O que acontece

A skill compara:

- Todos os arquivos em `/img/`
- Todas as referências `src=` e `srcset=` encontradas no HTML

Qualquer arquivo em `/img/` que não seja referenciado em nenhum ponto do HTML é **movido** para `/img-nao-usadas/`.

```
img/foto-antiga.webp  →  img-nao-usadas/foto-antiga.webp
```

### Por que mover e não deletar

Imagens que parecem não utilizadas podem ser referenciadas por CSS (`background-image: url(...)`) ou por JavaScript dinâmico. A pasta `/img-nao-usadas/` age como arquivo — os arquivos são preservados mas ficam fora da pasta principal, reduzindo ruído.

O `robots.txt` gerado pela skill já inclui:

```
Disallow: /img-nao-usadas/
```

Garantindo que crawlers não indexem essas imagens.
