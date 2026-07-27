# Frameworks de Análise — Diagnóstico de Contas

## 1. Sequência de diagnóstico padrão

Sempre nesta ordem (não pule etapas):

```
1. Mensuração    → pixel, tags, conversões OK?
2. Estrutura     → campanhas organizadas com lógica clara?
3. Públicos      → qualidade, sobreposição, estágio do funil?
4. Criativos     → fadiga, variedade, alinhamento com a oferta?
5. Verba         → distribuição eficiente? Dinheiro no lugar certo?
6. Tendência     → 7 / 30 / 90 dias: crescimento, queda ou platô?
```

## 2. Análise de tendência — cálculo de variação

```
Variação % = ((valor_atual - valor_anterior) / valor_anterior) × 100

Para métricas onde "menor = melhor" (CPL, CPC, CPA):
  Queda = melhoria 🟢
  Alta  = piora   🔴

Para métricas onde "maior = melhor" (CTR, ROAS, Conversões):
  Alta  = melhoria 🟢
  Queda = piora   🔴
```

## 3. Critérios de anomalia

Sinalizar como anomalia quando detectar:

| Condição | Sinal |
|----------|-------|
| KPI varia > 30% vs período anterior | 🔴 |
| CPM sobe > 50% sem aumento de verba | 🔴 |
| CTR cai > 40% em menos de 7 dias | 🔴 Fadiga criativa |
| Frequência > 3.0 em Meta Ads | 🟡 Saturação de público |
| Campanha ativa com gasto < 10% do budget diário | 🟡 Problema de entrega |
| Conversões zeradas por 3+ dias | 🔴 Rastrear pixel |

## 4. Priorização de recomendações

```
P0 — Crítico (agir hoje, máximo 24h)
     → Problema causando perda ativa de dinheiro ou resultados
     → Rastreamento quebrado, campanha queimando budget sem converter
     → Máximo 3 itens P0 por análise

P1 — Importante (esta semana)
     → Otimizações de médio impacto
     → Ajuste de público, refresh de criativo, redistribuição de budget

P2 — Oportunidade (próximo ciclo)
     → Melhorias estruturais, testes novos, expansão
     → Não urgente, mas não ignorar
```

## 5. Análise de funil — localizar gargalo

```
Mapear a taxa de conversão entre cada etapa do funil.
Calcular taxa de conversão entre cada etapa.
O maior drop = maior oportunidade de melhoria.
Nunca otimizar topo de funil se o fundo está quebrado.
```

## 6. Avaliação de criativo — HSO Score (Hook → Story → Offer)

Aplicável a qualquer nicho e formato (vídeo, estático, carrossel).

- **Hook (0-3s):** captura atenção? CTR alto, 3-second video views elevado? (0-10)
- **Story (3-15s):** há narrativa, prova ou demonstração de valor? Completion rate acima de 25%? (0-10)
- **Offer (CTA):** proposta clara + benefício tangível + próximo passo evidente? Taxa de conversão pós-clique satisfatória? (0-10)

Score total < 21 = criativo estruturalmente fraco.
Score total < 15 = substituir imediatamente.

## 7. Avaliação de oferta — Hormozi Value Equation

```
Valor percebido = (Resultado Desejado × Probabilidade de Alcance)
                 ÷ (Tempo de Espera × Esforço / Sacrifício)
```

Usar para:
- Avaliar copy de anúncios
- Diagnosticar baixa taxa de conversão
- Fortalecer proposta de valor na landing page

## 8. Análise competitiva

Fontes a usar conforme disponibilidade:
- Meta Ad Library (anúncios ativos de concorrentes)
- Google Auction Insights (share de leilão)
- SimilarWeb / SEMrush (tráfego orgânico e pago)
- Pesquisa manual de SERP e social

Entregável: tabela comparativa com posicionamento, formatos usados,
frequência estimada e gaps de oportunidade.

## 9. Diagnóstico orgânico

Para conteúdo orgânico (Instagram, TikTok, YouTube, GA4, Search Console),
aplicar a mesma lógica de diagnóstico → causa raiz → ação, adaptando:
- **Mensuração** → GA4 / Search Console configurados corretamente?
- **Estrutura** → calendário editorial e pilares de conteúdo definidos?
- **Públicos** → alinhamento entre audiência orgânica e ICP pago?
- **Criativos** → aplicar HSO Score (seção 6) também a conteúdo orgânico
- **Distribuição** → cadência de publicação por canal
- **Tendência** → crescimento de alcance/engajamento 30/60/90 dias

Workflow completo (contexto obrigatório, conectores, campos, anomalias e formato de
relatório) implementado na skill `organic-audit` e no command `/organic-audit`.
