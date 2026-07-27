# Protocolo de Benchmarking

## Regra fundamental
Benchmarks são sempre contextuais.
Um CPL de $50 pode ser excelente em um setor e catastrófico em outro.
NUNCA compare métricas entre setores diferentes sem normalização.

## Hierarquia de fontes de benchmark

### Tier 1 — Dados da própria conta (mais confiável)
- Use 90 dias de histórico como baseline
- Calcule: média, mediana, P25, P75
- Classifique campanhas ativas em quartis

### Tier 2 — Relatórios setoriais recentes
- WordStream Google Ads Benchmarks (por setor)
- Meta Business Insights
- Google Think with Google
- Nielsen, Statista, eMarketer (por mercado)
- Relatórios regionais quando disponíveis

### Tier 3 — Proxies e estimativas
- Use apenas quando Tier 1 e 2 não estiverem disponíveis
- Sempre sinalizar no relatório: "estimativa baseada em proxy"
- Explicitar a lógica de cálculo

## Estrutura de entregável de benchmark

Tabela obrigatória:
| Métrica | Benchmark Mercado | Conta Atual | Variação % | Status 🟢🟡🔴 | Fonte |

## Quando construir benchmark do zero

Se não há dados setoriais disponíveis:
1. Identifique 3-5 concorrentes ou players similares
2. Use ferramentas de inteligência (SimilarWeb, SEMrush, Meta Ad Library)
3. Estime métricas por proxy (ex: volume de busca × CTR médio = tráfego estimado)
4. Documente metodologia e limitações claramente

## Atualização de benchmarks
- Benchmarks de mídia paga: revisar a cada 90 dias (mercado muda rápido)
- Benchmarks de setor: revisar semestralmente
- Benchmarks da própria conta: atualizar automaticamente a cada relatório
