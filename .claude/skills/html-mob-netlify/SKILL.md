---
name: html-mob-netlify
description: "Converte qualquer HTML (fragmento de artifact ou documento completo) em um index.html autossuficiente, otimizado para mobile e pronto para deploy no Netlify via drag and drop. Use quando o usuário pedir 'exporta esse HTML pro Netlify', 'gera o index.html mobile', 'pronto pra arrastar no Netlify', 'transforma o artifact em site', ou disparar /html-mob-netlify. Também após produzir uma proposta, LP, dashboard ou apresentação em HTML que precise virar página publicável."
---

# SKILL: HTML Mobile → Netlify

## Objetivo

Empacotar um HTML existente como um **`index.html` único, autossuficiente e mobile-first**, pronto para publicar no Netlify arrastando a pasta (drag and drop). Preserva design e tipografia da origem — mobile é adaptação de densidade/escala, nunca redesenho.

---

## Entradas

1. **HTML de origem** (caminho do arquivo). Pode ser:
   - **Fragmento de artifact** — começa com `<title>`/`<style>`, sem `<!DOCTYPE>`/`<html>`/`<head>`/`<body>`.
   - **Documento completo** — já tem `<html>`/`<head>`/`<body>`.
2. **Slug de destino** (opcional). Se não informado, derivar do nome do arquivo/cliente.

Se o caminho não for informado, perguntar qual arquivo empacotar.

---

## Processo

### 1. Ler o HTML de origem por completo
Identificar se é fragmento ou documento completo (define se você embrulha ou só ajusta o `<head>`).

### 2. Checar autossuficiência (robustez offline / CSP)
Procurar dependências externas e **eliminá-las** — o alvo é um pacote que funciona sem rede:
- `<link rel="stylesheet" href="http...">` e `<script src="http...">` → inline.
- `@import` externo e `url(https://fonts...)` → trocar por `@font-face` **data URI** ou stack de fontes de sistema.
- `<img src="http...">` → embutir como data URI ou baixar para a pasta do deploy.

Se achar dependência que não dá pra resolver, avisar o usuário antes de seguir.

### 3. Montar o documento completo
Garantir um `<head>` com, no mínimo:
```html
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<meta name="theme-color" content="[cor de destaque da página]">
<title>[título da página]</title>
```
- Material de cliente/proposta: incluir também `<meta name="robots" content="noindex, nofollow">`.
- **Origem = fragmento:** embrulhar em `<!DOCTYPE html><html lang="pt-BR"><head>…</head><body>…conteúdo…</body></html>`, movendo o `<title>` do fragmento para o `<head>`.
- **Origem = documento:** só inserir os metas que faltarem (não duplicar `charset`/`viewport`).

### 4. Polimento mobile — injetar por último (vence no cascade)
Adicionar um `<style>` **imediatamente antes de `</body>`**:
```css
html,body{overflow-x:hidden;}
@media (max-width:600px){
  /* reduzir padding do container/card; encolher hero/h1 e subtítulo;
     colapsar grids multi-coluna para 1 coluna;
     reduzir padding de células de tabela; tabelas largas em wrapper overflow-x:auto */
}
```
- Colapsar qualquer grid de 2+ colunas para 1 no mobile.
- Toda tabela larga deve estar dentro de um container com `overflow-x:auto` (o corpo da página nunca rola de lado).
- Alvos de toque (links/botões) ≥ 40px.
- Não mexer em cores/tipografia da identidade — só densidade e escala.

### 5. Salvar no destino
- Pasta `[projeto]/netlify-[slug]/index.html` — **um `index.html` por deploy**, na raiz da pasta.
- Assets locais (imagens que não deu pra embutir) ficam na mesma pasta, com caminho relativo válido.

### 6. Verificar visualmente (OBRIGATÓRIO)
- Subir server local: `python -m http.server [porta]` na pasta do deploy.
- Renderizar via Playwright a **390px** de largura, `fullPage`. (Playwright bloqueia `file://` — sempre via `http://localhost`.)
- Conferir: acentos corretos (charset), **sem scroll horizontal**, grids colapsados, tabelas legíveis, tema claro e escuro OK.
- Ao fim: apagar screenshots/temporários e parar o server.

### 7. Entregar instruções de deploy
Passar ao usuário:
1. Abrir **app.netlify.com** → aba **Sites** → arrastar a **pasta inteira** `netlify-[slug]/` para a área de deploy. (Ou usar o **Netlify Drop**: app.netlify.com/drop.)
2. O Netlify publica o `index.html` na raiz automaticamente.
3. Material privado (proposta/cliente): manter o link **não indexado** (`noindex` já incluído) e compartilhar só com quem precisa.

---

## Regras inegociáveis

- **Um `index.html` autossuficiente por deploy** — zero dependência de CDN externo.
- **Preservar o design e a tipografia** da origem; mobile é adaptação, não redesenho.
- **Sempre verificar a 390px** antes de entregar.
- **Não hospedar/publicar você mesmo** — a skill só gera o pacote e instrui o drag and drop; o deploy é ação do usuário.
- Versionar o resultado em `clients/[slug]/outputs/netlify-[slug]/` (ou pasta equivalente do projeto), nunca em `/tmp`.
