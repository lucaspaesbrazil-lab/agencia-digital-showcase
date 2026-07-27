Execute uma auditoria completa da conta de mídia paga informada.

Antes de começar, confirme:
- Cliente, canal, período de análise
- Objetivo principal da conta (leads, vendas, awareness?)
- Setor / nicho, país, moeda
- Localização dos dados (CSV em data/raw/[cliente]/ ou dados informados inline)

Sequência obrigatória (conforme analysis-frameworks.md):
1. **Mensuração** — pixel, tags, eventos, conversões configuradas corretamente?
2. **Estrutura** — campanhas / grupos / anúncios organizados com lógica clara?
3. **Públicos** — qualidade, tamanho, sobreposição, estágio do funil?
4. **Criativos** — variedade, fadiga, alinhamento com a jornada do cliente?
5. **Distribuição de verba** — onde o dinheiro está indo vs. onde deveria ir?
6. **Tendência histórica** — 30 / 60 / 90 dias: crescimento, queda ou estagnação?

Para cada item encontrado:
- Problema → Causa raiz → Ação recomendada → Impacto estimado
- Priorização: P0 (crítico, 24h) / P1 (importante, semana) / P2 (melhoria, mês)

Entregável final salvo em outputs/audits/[cliente]-[data].md

Contexto da auditoria: $ARGUMENTS
