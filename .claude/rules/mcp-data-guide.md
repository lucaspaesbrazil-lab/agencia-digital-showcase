# Guia de Uso — MCP Tools para Extração de Dados

## Windsor.ai

### Connector IDs por plataforma

| Plataforma | connector_id |
|------------|-------------|
| Meta Ads (Facebook/Instagram) | `facebook` |
| Google Ads | `google_ads` |
| TikTok Ads | `tiktok` |
| LinkedIn Ads | `linkedin` |
| Google Analytics 4 | `googleanalytics4` |
| Google Search Console | `google_search_console` |
| Amazon Ads | `amazon_ads` |
| Microsoft Ads | `microsoft_ads` |

Listar todos disponíveis: `get_connectors`

---

### Campos recomendados por objetivo

#### Visão geral de performance (Meta Ads)
```
dimensions: ["campaign_name", "adset_name"]
fields: [
  "spend", "impressions", "reach", "clicks",
  "ctr", "cpm", "cpc",
  "actions_landing_page_view",
  "cost_per_action_type_landing_page_view",
  "roas",  # ou "purchase_roas" se e-commerce
  "frequency"
]
```

#### Diagnóstico de CPL / geração de leads
```
dimensions: ["campaign_name", "adset_name"]
fields: [
  "spend", "impressions", "clicks", "ctr", "cpm", "cpc",
  "actions_lead", "cost_per_lead",
  "actions_onsite_conversion_lead_grouped",
  "frequency", "reach"
]
```

#### E-commerce / ROAS
```
dimensions: ["campaign_name", "adset_name"]
fields: [
  "spend", "impressions", "clicks", "ctr", "cpm",
  "purchase_roas", "actions_purchase",
  "action_values_purchase",
  "cost_per_action_type_purchase",
  "add_to_cart", "initiate_checkout"
]
```

#### Google Ads — Performance geral
```
dimensions: ["campaign_name", "ad_group_name"]
fields: [
  "spend", "impressions", "clicks", "ctr", "cpc",
  "conversions", "cost_per_conversion",
  "conversion_value", "roas",
  "average_cpm", "quality_score"
]
```

#### TikTok Ads
```
dimensions: ["campaign_name", "adgroup_name"]
fields: [
  "spend", "impressions", "clicks", "ctr", "cpm", "cpc",
  "conversions", "cost_per_conversion",
  "video_views", "video_completion_rate"
]
```

---

### Parâmetros de data

```python
# Período atual vs anterior — sempre comparar
date_range = {
  "start": "YYYY-MM-DD",
  "end": "YYYY-MM-DD"
}

# Períodos mais comuns
# Últimos 7 dias: hoje-7 até ontem
# Últimos 30 dias: hoje-30 até ontem
# Este mês: primeiro dia do mês atual até ontem
# Semana passada: segunda-feira a domingo da semana anterior
```

---

## Meta Ads MCP

### Fluxo básico de consulta

```
1. ads_get_ad_accounts()
   → lista todas as contas disponíveis com IDs

2. ads_get_ad_entities(account_id, entity_type="CAMPAIGN")
   → lista campanhas com status, objetivo, budget

3. ads_insights_performance_trend(account_id, date_preset="last_7d")
   → tendência de performance nos últimos 7 dias

4. ads_insights_anomaly_signal(account_id)
   → anomalias detectadas automaticamente pela plataforma
```

### Benchmarks de leilão
```
ads_insights_auction_ranking_benchmarks(account_id)
→ posição no leilão vs competidores no setor
```

### Contexto do anunciante
```
ads_insights_advertiser_context(account_id)
→ histórico de verba, saúde da conta, recomendações Meta
```

---

## Padrão de filtros por conta

Sempre filtrar por conta para evitar dados cruzados entre clientes:

```python
# Windsor.ai
filters = { "account_id": "ACT_XXXXXXXXX" }  # Meta: prefixo ACT_
filters = { "account_id": "XXXXXXXXX" }       # Google Ads: sem prefixo

# Meta Ads MCP — account_id é parâmetro direto
ads_get_ad_entities(account_id="act_XXXXXXXXX", ...)
```

---

## Boas práticas

1. **Sempre usar `get_fields` antes de `get_data`** para confirmar que os campos existem no conector
2. **Limitar granularidade** — nível campanha para visão geral, nível ad set para diagnóstico, nível ad apenas quando necessário
3. **Comparar dois períodos** — sempre puxar período atual E período anterior para calcular variação
4. **Filtrar por conta** — obrigatório quando há múltiplas contas no mesmo conector
5. **Frequência** — campo crítico em Meta Ads; acima de 3.0 indica fadiga de audiência

---

## Ações de escrita (Meta Ads MCP)

Até aqui este guia cobre apenas leitura. As tools abaixo escrevem diretamente na conta
do cliente — dinheiro real em jogo. Toda skill que escreve (`ads-analyst`,
`performance-optimizer`, ou qualquer outra futura) deve seguir este protocolo, para
manter uma fonte única de verdade em vez de cada skill reinventar a regra.

### Tools disponíveis

| Tool | Uso |
|------|-----|
| `ads_update_entity` | Atualizar campos de uma entidade — budget (diário/lifetime), nome, etc. |
| `ads_activate_entity` | Pausar/ativar campanha, ad set ou ad |
| `ads_create_campaign` / `ads_create_ad_set` / `ads_create_ad` / `ads_create_creative` | Criar novas entidades |

### Protocolo obrigatório (nesta ordem, sem pular etapas)

1. **Apresentar a proposta com valor exato antes → depois** (ex: "budget diário de
   R$50 para R$70, +40%") — nunca uma ação vaga tipo "vou otimizar o budget"
2. **Aguardar confirmação explícita e nominal do usuário** — se várias ações forem
   propostas juntas, um "sim" genérico não cobre todas; confirme item a item ou peça
   confirmação explícita de que o "sim" vale para o conjunto
3. **Executar** a ação via a tool correspondente
4. **Ler de volta o estado** (`ads_get_ad_entities`) para confirmar que a mudança foi
   aplicada como esperado
5. **Logar** — em `clients/[caminho]/profile.md` → "Histórico de ações executadas" e,
   quando a skill for `performance-optimizer`, também em
   `clients/[caminho]/performance/monitoring-log.md`

### Proibições

- Nunca combinar múltiplas ações distintas numa única confirmação sem listar cada uma
- Nunca executar uma ação de escrita a partir de um disparo agendado/não interativo
  (rotina `schedule`, `/loop` sem usuário presente) — sempre parar antes da execução e
  aguardar o próximo turno com humano presente
- Nunca pausar campanha sem checar tendência dos últimos 3 dias (ver
  `analysis-frameworks.md` §3) nem ajustar budget sem valor explícito confirmado

### Comportamentos da API a considerar (aprendido em produção, 2026-07-21)

- **`ads_update_entity` com campo de budget força o status da entidade para `PAUSED`**
  como efeito colateral, mesmo que só o budget tenha sido alterado — a API do Meta faz
  isso, não é bug do MCP. Sempre que o campo alterado incluir `daily_budget` ou
  `lifetime_budget`, planeje reativar com `ads_activate_entity` logo em seguida (passo
  4 do protocolo — "ler de volta o estado" — é o que revela isso) e confirme no relato
  ao cliente que a entidade voltou a `ACTIVE` no valor novo.
- **O classificador de auto mode pode bloquear uma ação de escrita específica mesmo
  com aprovação prévia do usuário** (ex.: pausar uma campanha foi negado numa sessão
  mesmo após confirmação explícita, enquanto editar o budget da mesma campanha foi
  permitido). Quando isso acontecer: não insista tentando contornar via outra tool;
  ofereça uma alternativa dentro do que foi aprovado (ex.: reduzir bastante o budget em
  vez de pausar) e avise o usuário no relatório que aquela ação específica ficou
  pendente de permissão manual dele.
