# LGPD

## O que é a LGPD

A **Lei Geral de Proteção de Dados** (Lei nº 13.709/2018) é a legislação brasileira que regula o tratamento de dados pessoais por empresas e pessoas físicas. Entrou em vigor em setembro de 2020 e as sanções administrativas passaram a ser aplicadas a partir de agosto de 2021.

Todo site que coleta dados de usuários brasileiros — mesmo que o servidor esteja fora do Brasil — está sujeito à LGPD. Isso inclui formulários de contato, cookies de analytics, pixels de rastreamento e qualquer mecanismo que identifique ou rastreie visitantes.

**Dados pessoais cobertos pela LGPD:**
- Nome, e-mail, telefone coletados em formulários
- Endereço IP (considerado dado pessoal)
- Cookies de analytics e rastreamento (Google Analytics, Facebook Pixel, etc.)
- Dados de localização
- Qualquer dado que permita identificar uma pessoa direta ou indiretamente

**Consequências do não cumprimento:**
- Advertência com prazo para adequação
- Multa de até 2% do faturamento anual (limite de R$ 50 milhões por infração)
- Publicização da infração (dano reputacional)
- Bloqueio ou eliminação dos dados tratados irregularmente

---

## O que a skill cria

### politica-de-privacidade.html

A skill verifica se o arquivo existe. Se não existir, cria uma página completa de política de privacidade com:

- Mesmo sistema visual do site (cores e fontes extraídas do `style.css`) ou CSS inline autocontido
- `<meta name="robots" content="noindex, follow">` para evitar indexação da página
- Tag canonical apontando para a própria URL
- Link visível no rodapé do site principal

A política é gerada com base no conteúdo real do projeto — nome do negócio, serviços, ferramentas identificadas no HTML (Google Analytics, Facebook Pixel, formulários de contato, webhooks, etc.).

**Padrões técnicos obrigatórios:**

```html
<head>
  <meta name="robots" content="noindex, follow">
  <link rel="canonical" href="https://DOMINIO-PENDENTE.com.br/politica-de-privacidade.html">
</head>
```

`noindex` garante que a página não apareça nos resultados do Google. `follow` permite que o Google siga os links da página para rastrear o restante do site.

---

## Os 10 itens obrigatórios da política de privacidade

A skill garante que todos os itens abaixo estejam presentes:

### 1. Quem somos
Identificação do controlador dos dados: nome do negócio, CNPJ se disponível, endereço e canal de contato para assuntos relacionados à privacidade.

### 2. Quais dados coletamos
Lista explícita de todos os dados coletados: campos de formulário (nome, e-mail, telefone), dados técnicos (IP, cookies), dados de comportamento (Analytics, Pixel).

### 3. Como usamos os dados
Finalidades de uso de cada tipo de dado: responder solicitações, enviar comunicações, melhorar o site, cumprir obrigações legais.

### 4. Base legal
O artigo da LGPD que legitima cada tratamento. Bases legais mais comuns em sites:
- **Consentimento** (Art. 7º, I) — para cookies não essenciais e marketing
- **Legítimo interesse** (Art. 7º, IX) — para analytics básico
- **Cumprimento de contrato** (Art. 7º, V) — para processamento de pedidos ou agendamentos
- **Obrigação legal** (Art. 7º, II) — para retenção de notas fiscais e registros contábeis

### 5. Compartilhamento
Com quem os dados são compartilhados: Google (Analytics), Meta (Facebook Pixel), serviços de e-mail marketing, sistema de agendamento, processador de pagamentos. Cada terceiro deve ser listado com sua finalidade.

### 6. Armazenamento e prazo
Onde os dados ficam armazenados (servidor nacional/internacional, nome do provedor se relevante) e por quanto tempo são mantidos antes da exclusão automática.

### 7. Cookies
Tipos de cookies utilizados:
- **Essenciais** — necessários para o funcionamento do site (sessão, preferências)
- **Analytics** — rastreamento de comportamento (Google Analytics)
- **Marketing** — rastreamento para publicidade (Facebook Pixel, Google Ads)

Como o usuário pode gerenciar ou desativar os cookies (configurações do browser, links para ferramentas de opt-out).

### 8. Direitos do titular
Listagem completa dos direitos garantidos pela LGPD (Art. 18):
- Confirmação de que seus dados são tratados
- Acesso aos dados armazenados
- Correção de dados incompletos ou desatualizados
- Anonimização, bloqueio ou eliminação de dados desnecessários
- Portabilidade dos dados para outro fornecedor
- Eliminação dos dados tratados com base no consentimento
- Revogação do consentimento

### 9. Contato
Canal específico para exercício dos direitos acima: e-mail de contato ou formulário dedicado. O prazo de resposta deve ser indicado (máximo 15 dias corridos, conforme recomendação da ANPD).

### 10. Alterações
Como o usuário será notificado de mudanças na política: data de atualização visível no topo da página, notificação por e-mail (se o site coletar e-mails), aviso na própria página.

---

## Banner de consentimento (LGPD)

### O que a skill cria

Um banner de consentimento de cookies fixo no rodapé da página, conforme exigido para sites que usam cookies não essenciais.

### Comportamento

1. **Primeira visita:** o banner aparece fixo no rodapé
2. **Aceite:** o banner some e a preferência é salva em `localStorage`
3. **Visitas seguintes:** o banner não reaparece (a preferência foi salva)
4. **Limpeza de dados do browser:** o banner reaparece (a preferência foi perdida)

### Como o localStorage é usado

```javascript
// Verificar se já aceitou
if (!localStorage.getItem('lgpd-aceito')) {
  document.getElementById('lgpd-banner').style.display = 'flex';
}

// Ao clicar em "Aceitar"
function aceitarLGPD() {
  localStorage.setItem('lgpd-aceito', 'true');
  document.getElementById('lgpd-banner').style.display = 'none';
}
```

`localStorage` é uma API do browser que armazena dados no dispositivo do usuário — sem enviar nada ao servidor. A preferência persiste entre sessões até que o usuário limpe os dados do browser.

### Identidade visual

A skill extrai as variáveis CSS de cores e fontes do `style.css` do projeto e aplica no banner, garantindo coerência visual com o restante do site. O CSS do banner é adicionado ao `style.css` existente e o JS ao `main.js` existente — sem criar arquivos separados.

### Requisitos mínimos do banner

- Texto claro sobre o uso de cookies
- Link direto para `politica-de-privacidade.html`
- Botão de aceite visível e acessível (mínimo 44×44px)
- Não bloquear o acesso ao conteúdo da página
- Posicionamento que não prejudique a leitura do conteúdo principal

### Exemplo de estrutura HTML

```html
<div id="lgpd-banner" class="lgpd-banner" role="dialog" aria-label="Aviso de cookies">
  <p>
    Usamos cookies para melhorar sua experiência.
    Ao continuar navegando, você concorda com nossa
    <a href="politica-de-privacidade.html">Política de Privacidade</a>.
  </p>
  <button onclick="aceitarLGPD()">Aceitar</button>
</div>
```

---

## Checklist de conformidade LGPD

Ao concluir a etapa LGPD, a skill garante que os seguintes itens estejam presentes no projeto:

- [ ] `politica-de-privacidade.html` com os 10 itens obrigatórios
- [ ] `noindex, follow` na política de privacidade
- [ ] Canonical correto na política de privacidade
- [ ] Link para a política visível no rodapé do site
- [ ] Banner de consentimento de cookies no `index.html`
- [ ] Banner com link para a política de privacidade
- [ ] Banner usa `localStorage` para persistir a preferência
- [ ] CSS e JS do banner integrados aos arquivos existentes
