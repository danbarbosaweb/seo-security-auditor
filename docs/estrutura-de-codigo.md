# Estrutura de Código

## O que é um HTML monolítico exportado do Open Design / Claude Design

Ferramentas de design como o Open Design e o Claude Design exportam projetos em formato HTML único — um arquivo `.html` que contém tudo embutido: o HTML da estrutura, o CSS de estilo dentro de tags `<style>` e o JavaScript funcional dentro de tags `<script>`. Esse formato é adequado para visualização rápida, mas impróprio para produção.

**Exemplo de HTML monolítico:**

```html
<!DOCTYPE html>
<html>
<head>
  <style>
    body { margin: 0; }
    .hero { background: #1a2340; }
    /* centenas de linhas de CSS */
  </style>
</head>
<body>
  <!-- HTML da página -->
  <script>
    document.addEventListener('DOMContentLoaded', function() {
      // JavaScript funcional
    });
  </script>
</body>
</html>
```

**Problemas do formato monolítico:**
- Um único arquivo com milhares de linhas dificulta manutenção
- O browser não consegue cachear CSS e JS separadamente
- Ferramentas de auditoria (Lighthouse, PageSpeed) penalizam CSS render-blocking inline
- Impossibilita reutilização de estilos entre páginas

---

## Como a skill separa o código

A separação acontece na **Etapa 3** da execução, somente se o HTML for monolítico. Se o projeto já tiver `style.css` e `main.js` externos, a etapa é pulada.

### Passo 1 — Extração do CSS

Todo o conteúdo dentro de `<style>...</style>` é extraído para `style.css`:

```
index.html  →  <style> ... </style>  →  style.css
```

O bloco `<style>` é removido do HTML e substituído por:

```html
<link rel="stylesheet" href="style.css">
```

A tag `<link>` é posicionada no `<head>`, antes do fechamento `</head>`.

### Passo 2 — Extração do JavaScript

Todo o conteúdo dentro de `<script>...</script>` inline é extraído para `main.js`:

```
index.html  →  <script> ... </script>  →  main.js
```

O bloco `<script>` inline é removido do HTML e substituído por:

```html
<script src="main.js" defer></script>
```

O atributo `defer` garante que o script só executa após o HTML ser completamente carregado, sem bloquear a renderização.

### Resultado

```
antes:          depois:
index.html  →   index.html   (HTML estrutural limpo)
                style.css    (todos os estilos)
                main.js      (todo o JavaScript)
```

---

## Padrões de código aplicados

Após a separação, a skill aplica os seguintes padrões em todo o código:

### Indentação

- 2 espaços em HTML, CSS e JavaScript
- Nunca tabs

### Links externos

Todos os links que apontam para domínios externos recebem obrigatoriamente:

```html
<a href="https://..." target="_blank" rel="noopener noreferrer">texto</a>
```

- `target="_blank"` abre em nova aba
- `rel="noopener"` impede que a página de destino acesse `window.opener` (vulnerabilidade de segurança)
- `rel="noreferrer"` remove o header `Referer` ao navegar para o link externo

### Comentários de seção no HTML

Cada seção principal do HTML recebe um comentário delimitador:

```html
<!-- ── HERO ── -->
<section id="hero">
  ...
</section>

<!-- ── SOBRE ── -->
<section id="sobre">
  ...
</section>
```

Isso facilita a navegação no código sem adicionar comentários óbvios que apenas descrevem o que o código já mostra.

### Animações CSS

Se o arquivo `style.css` definir uma variável de easing como `--ease`, todas as animações e transições CSS devem referenciá-la:

```css
:root {
  --ease: cubic-bezier(0.2, 0, 0, 1);
}

.card {
  transition: transform 0.3s var(--ease);
}
```

---

## O que nunca é alterado

A skill garante que as seguintes partes do projeto **não são tocadas** durante a etapa de organização de código:

| O que não muda | Por quê |
|---------------|---------|
| Textos de títulos, parágrafos e CTAs | Conteúdo de negócio — é responsabilidade do cliente |
| Copy de vendas e descrições de serviços | Idem |
| Layout, cores e tipografia | Definidos pelo design — não são responsabilidade da skill |
| Estrutura e ordem das seções | Idem |
| Lógica de JavaScript (webhooks, formulários) | Integrações do cliente — não devem ser alteradas |
| `DESIGN-HANDOFF.md` e `DESIGN-MANIFEST.json` | Documentação de design — preservada integralmente |

A separação em HTML + CSS + JS é uma refatoração **estrutural** que não altera o resultado visual nem o comportamento funcional da página.
