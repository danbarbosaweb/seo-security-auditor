# Segurança

A etapa de segurança (Etapa 5) cria ou atualiza o arquivo `.htaccess` na raiz do projeto. O `.htaccess` é um arquivo de configuração do servidor Apache que, por ser lido a cada requisição, permite aplicar regras de segurança, compressão e cache sem precisar alterar a configuração global do servidor.

---

## O que é o .htaccess e por que é importante

O `.htaccess` (HyperText Access) é um arquivo de configuração por diretório. Quando um usuário acessa o site, o Apache lê este arquivo e aplica as regras definidas antes de servir qualquer conteúdo.

**Sem `.htaccess`:**
- O servidor expõe sua versão (Apache 2.4.x), facilitando ataques direcionados
- Páginas podem ser carregadas em iframes de outros domínios (clickjacking)
- Conteúdo é servido sem compressão (arquivos maiores, carregamento lento)
- Assets estáticos são baixados novamente a cada visita (sem cache)
- Headers de segurança ausentes reprovam auditorias como Mozilla Observatory e Security Headers

**Com `.htaccess` configurado:**
- Headers de segurança presentes em todas as respostas
- Compressão automática reduz o tamanho dos arquivos transferidos
- Assets estáticos são cacheados no browser do visitante
- Informações técnicas do servidor ficam ocultas

---

## Headers de segurança implementados

### HSTS — HTTP Strict Transport Security

```apache
Header always set Strict-Transport-Security "max-age=31536000; includeSubDomains; preload"
```

**O que faz:** instrui o browser a acessar o domínio **somente via HTTPS** pelos próximos 365 dias (31.536.000 segundos). Mesmo que o usuário digite `http://`, o browser redireciona automaticamente para `https://` sem fazer a requisição HTTP.

**Por que importa:** impede ataques de downgrade (forçar o site a responder via HTTP inseguro) e ataques man-in-the-middle em redes públicas.

`includeSubDomains` aplica a regra também para subdomínios. `preload` habilita o domínio a ser incluído na lista HSTS Preload do Google Chrome.

---

### X-Content-Type-Options

```apache
Header always set X-Content-Type-Options "nosniff"
```

**O que faz:** impede que o browser "adivinhe" o tipo de conteúdo de uma resposta ignorando o header `Content-Type` declarado. Sem este header, um arquivo JavaScript disfarçado de imagem poderia ser executado pelo browser.

**Por que importa:** previne ataques de MIME type sniffing, onde arquivos maliciosos são disfarçados como tipos inofensivos.

---

### X-Frame-Options

```apache
Header always set X-Frame-Options "SAMEORIGIN"
```

**O que faz:** controla se a página pode ser carregada dentro de um `<iframe>`. `SAMEORIGIN` permite iframes apenas do mesmo domínio — sites externos não conseguem incorporar a página.

**Por que importa:** impede ataques de **clickjacking** — técnica onde um site malicioso incorpora a página em um iframe invisível e sobrepõe elementos falsos para enganar o usuário a clicar em ações não intencionais (transferências, confirmações, etc.).

---

### X-XSS-Protection

```apache
Header always set X-XSS-Protection "1; mode=block"
```

**O que faz:** ativa o filtro XSS (Cross-Site Scripting) nativo de browsers mais antigos. Quando detecta um ataque XSS, bloqueia o carregamento da página em vez de tentar sanitizar.

**Por que importa:** embora browsers modernos não dependam mais deste header (usam CSP), ele ainda é verificado por scanners de segurança (Qualys, Tenable, Nessus) e sua ausência pode reprovar auditorias de conformidade.

---

### Referrer-Policy

```apache
Header always set Referrer-Policy "strict-origin-when-cross-origin"
```

**O que faz:** controla quais informações do URL atual são enviadas no header `Referer` quando o usuário navega para outro site.

- Em navegação **para o mesmo domínio**: envia a URL completa (origem + caminho)
- Em navegação **para domínio externo via HTTPS**: envia apenas a origem (`https://dominio.com.br`)
- Em navegação **para domínio externo via HTTP**: não envia o header `Referer`

**Por que importa:** impede que URLs internas com parâmetros sensíveis (tokens, IDs, dados de formulário na URL) sejam expostas a sites externos no header de requisição.

---

### Permissions-Policy

```apache
Header always set Permissions-Policy "camera=(), microphone=(), geolocation=(), payment=()"
```

**O que faz:** desabilita explicitamente o acesso a APIs sensíveis do browser que o site não utiliza.

| API | O que controla |
|-----|---------------|
| `camera=()` | Acesso à câmera do dispositivo |
| `microphone=()` | Acesso ao microfone |
| `geolocation=()` | Acesso à localização GPS |
| `payment=()` | Web Payments API |

**Por que importa:** mesmo que scripts maliciosos sejam injetados na página (via XSS ou supply chain), eles não conseguem acessar câmera, microfone ou localização do visitante sem uma permissão explícita.

---

### Remoção do X-Powered-By

```apache
Header always unset X-Powered-By
Header unset X-Powered-By
```

**O que faz:** remove o header `X-Powered-By` das respostas HTTP. Por padrão, alguns servidores enviam headers como `X-Powered-By: PHP/8.1.0` ou `X-Powered-By: Express`.

**Por que importa:** expor a tecnologia e versão usada no servidor facilita ataques direcionados — um atacante que sabe que o servidor usa PHP 8.1.0 pode buscar vulnerabilidades conhecidas para essa versão específica.

---

### ServerSignature e ServerTokens

```apache
ServerSignature Off
ServerTokens Prod
```

**O que faz:**
- `ServerSignature Off` remove a assinatura do Apache nas páginas de erro (404, 500, etc.) que normalmente exibem `Apache/2.4.58 (Ubuntu) Server at dominio.com.br`
- `ServerTokens Prod` faz com que o header `Server` nas respostas HTTP mostre apenas `Apache`, sem versão ou sistema operacional

**Por que importa:** assim como o X-Powered-By, a versão do Apache exposta facilita ataques direcionados. Com estas configurações, o servidor revela apenas que usa Apache — sem detalhes que possam ser explorados.

---

## Compressão GZIP

```apache
<IfModule mod_deflate.c>
  AddOutputFilterByType DEFLATE text/html text/css application/javascript application/json image/svg+xml
</IfModule>
```

**O que faz:** ativa a compressão GZIP para os tipos de conteúdo listados. O servidor comprime os arquivos antes de enviá-los ao browser, que os descomprime ao receber.

**Ganhos típicos de compressão:**

| Tipo | Redução de tamanho |
|------|-------------------|
| HTML | 70–80% |
| CSS | 70–80% |
| JavaScript | 60–70% |
| JSON | 70–80% |

**Por que importa:** arquivos menores chegam mais rápido ao usuário, reduzindo o TTFB (Time to First Byte) e melhorando a nota no PageSpeed Insights. Imagens WebP já são comprimidas e não se beneficiam do GZIP.

---

## Cache de assets estáticos

```apache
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

**O que faz:** instrui o browser do visitante a armazenar estes arquivos em cache local por um período definido. Nas visitas seguintes, o browser carrega os arquivos do cache em vez de baixá-los novamente do servidor.

**Política de cache aplicada:**

| Tipo | Expiração | Justificativa |
|------|-----------|---------------|
| Imagens WebP | 1 ano | Imagens raramente mudam; usar nomes versionados quando mudar |
| Vídeo WebM/MP4 | 1 ano | Idem |
| CSS | 1 mês | Pode mudar em atualizações, mas não frequentemente |
| JavaScript | 1 mês | Idem |
| HTML | 1 hora | Conteúdo pode ser atualizado com mais frequência |

**Por que importa:** um visitante que retorna ao site carrega apenas o HTML atualizado. Imagens, CSS e JS são servidos do cache local em milissegundos, tornando o carregamento significativamente mais rápido em visitas recorrentes.
