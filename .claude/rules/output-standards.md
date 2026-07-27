# Padrões de Output

## Cabeçalho obrigatório em todo relatório

```
## Análise — [Cliente] | [Plataforma] | [DD/MM a DD/MM/AAAA]
*Gerado em: [data e hora] | Moeda: [moeda] | Fonte: [Windsor.ai / Meta Ads MCP / CSV manual]*
```

## Formatos por tipo de entregável

| Entregável | Formato |
|---|---|
| Relatório de performance | HTML (dark theme preferencial), Markdown ou PDF — Chart.js para gráficos em HTML |
| Plano de mídia | Markdown (exportável para PDF/PPTX) — 10 seções obrigatórias (ver `media-planning.md`) |
| Benchmark competitivo | Tabela com semáforo — colunas: Métrica \| Benchmark \| Conta \| Variação \| Status \| Fonte |
| Diagnóstico de conta | P0 / P1 / P2 (ver `analysis-frameworks.md` seção 4) |

## Estrutura padrão de relatório de performance

```
1. Resumo Executivo (2-3 linhas máximo)
2. Tabela de performance por campanha (com semáforo)
3. Diagnóstico (P0 / P1 / P2)
4. Próximos passos numerados
5. Oferta de execução (quando aplicável)
```

## Tabela de performance

| Campanha | Gasto | Impressões | CTR | [KPI principal] | vs Anterior | Status |
|----------|-------|------------|-----|-----------------|-------------|--------|

- Ordenar por gasto decrescente
- Incluir totais na última linha
- Variação: usar +X% 🟢 ou -X% 🔴 conforme direção da métrica

## Diagnóstico por prioridade

```markdown
### 🔴 P0 — Crítico (agir hoje)
1. **[Problema]** → Causa: [raiz] → Ação: [o que fazer] → Impacto: [estimado]

### 🟡 P1 — Atenção (esta semana)
1. **[Problema]** → Causa: [raiz] → Ação: [o que fazer]

### 🟢 P2 — Oportunidade (próximo ciclo)
1. **[Oportunidade]** → Ação: [o que fazer] → Potencial: [estimado]
```

## Oferta de execução (bloco padrão)

```markdown
---
**Posso executar esta ação diretamente:**
→ [Descrição da ação] em [plataforma]

Confirma? (sim / não / ajustar parâmetros)
---
```

## Sinalização de estimativas

Sempre distinguir:
- ✅ Dado verificado — extraído diretamente da plataforma via MCP
- 📊 Estimativa — baseada em benchmark de mercado ou extrapolação
- ⚠️ Ponto cego — dado não disponível via MCP, requer verificação manual

## Adaptação por audiência

### Cliente não-técnico
- Traduzir toda métrica para impacto no negócio (R$, vendas, leads)
- Evitar jargão (CPM, CPA) sem explicação entre parênteses
- Começar pelo "o que isso significa para você", depois o dado

### Cliente técnico
- Usar terminologia de plataforma sem explicação
- Incluir granularidade maior (segmentações, lances, estrutura de campanha)
- Foco em alavancas de otimização, não em conceitos básicos
