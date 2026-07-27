# Régua de Otimização — Thresholds Genéricos

Usado pela skill `performance-optimizer` para classificar campanhas/adsets em bandas e
gerar propostas de ação. Generaliza em % do benchmark do cliente — nunca em valor
absoluto — para funcionar com qualquer nicho, moeda ou porte de conta.

## 1. Princípio: bandas relativas, nunca absolutas

Toda banda é calculada como razão entre a métrica atual e os campos "Benchmark bom" /
"Benchmark crítico" que já existem na tabela "KPIs acordados" de todo `profile.md`
(ver `clients/_template/profile.md`). Um CPL de R$50 pode estar excelente ou péssimo
dependendo só do benchmark daquele cliente — nunca compare valores absolutos entre
clientes ou nichos (ver `.claude/rules/benchmarks-protocol.md`).

## 2. Direção da métrica

Antes de aplicar qualquer banda, confirme a direção (ver `analysis-frameworks.md` §2):

- **Menor = melhor**: CPL, CPA, CPC, CPM → queda é melhoria
- **Maior = melhor**: CTR, ROAS, conversões, taxa de conversão → alta é melhoria

## 3. Tabela de bandas default — métricas "menor = melhor" (CPL, CPA, CPC)

Razão = valor atual ÷ "Benchmark bom" do cliente:

| Faixa (razão sobre benchmark) | Sinal | Ação sugerida |
|---|---|---|
| ≤ 0,47 × bom | 🟢🟢 Excelente | propor +40% budget |
| 0,47 – 0,67 × bom | 🟢 Muito bom | propor +25% budget |
| 0,67 – 0,87 × bom | 🟢 Bom | propor +10% budget |
| 0,87 – 1,0 × bom | 🟡 Dentro da meta, sem folga | manter |
| 1,0 × bom – 1,0 × crítico | 🟡 Acima da meta | propor -15% budget |
| 1,0 – 1,5 × crítico | 🔴 Crítico | propor -30% budget |
| > 1,5 × crítico | 🔴🔴 Grave | propor -50% budget; propor pausa se zero conversão + gate da seção 6 atingido |

## 4. Tabela de bandas default — métricas "maior = melhor" (ROAS, CTR, conversões)

Banda espelhada — razão = valor atual ÷ "Benchmark bom":

| Faixa (razão sobre benchmark) | Sinal | Ação sugerida |
|---|---|---|
| ≥ 2,13 × bom | 🟢🟢 Excelente | propor +40% budget |
| 1,5 – 2,13 × bom | 🟢 Muito bom | propor +25% budget |
| 1,15 – 1,5 × bom | 🟢 Bom | propor +10% budget |
| 1,0 – 1,15 × bom | 🟡 Dentro da meta, sem folga | manter |
| 1,0 × bom – 1,0 × crítico (abaixo do bom) | 🟡 Abaixo da meta | propor -15% budget |
| 0,67 – 1,0 × crítico | 🔴 Crítico | propor -30% budget |
| < 0,67 × crítico | 🔴🔴 Grave | propor -50% budget; propor pausa se zero conversão + gate atingido |

## 5. Piso mínimo de amostra (gate)

Nunca gerar proposta de ajuste de budget sem amostra suficiente — sinalizar como
"amostra insuficiente" em vez disso.

Default: agir só se, na janela analisada, **conversões ≥ 5 OU spend ≥ piso
configurável**. Não há um piso universal em R$ (dependeria de moeda/porte) — o piso de
spend default é um placeholder de referência (na prática, algo próximo de um CPL-alvo
diário do cliente) que **deve ser sobrescrito por cliente** em `clients/[caminho]/performance/thresholds.md`
assim que houver dado suficiente para calibrar.

## 6. Protocolo "zero conversões por N dias"

Default N = 3 dias consecutivos (consistente com `analysis-frameworks.md` §3 —
"Conversões zeradas por 3+ dias → 🔴 Rastrear pixel"), condicionado a spend acima do
piso mínimo da seção 5 (senão pode ser só falta de volume, não problema).

- Zero conversões por ≥ N dias + spend > piso → **propor pausa** (nunca pausar sozinho)
- Antes de propor, verificar mensuração (pixel/tag) per `analysis-frameworks.md` §1 —
  zero conversões pode ser rastreamento quebrado, não necessariamente performance ruim

## 7. Tetos de segurança

- Nunca propor variação de budget > 50% num único ciclo, mesmo que a banda calculada
  sugira mais — aplicar o teto e registrar que a banda real era mais agressiva
- Nunca propor alta de budget em 2 ciclos consecutivos para a mesma entidade sem antes
  reconfirmar que a métrica se manteve na banda boa após a mudança do ciclo anterior
  (evita escalar budget em cima de uma melhora que ainda não se sustentou)

## 8. Overrides por cliente

`clients/[caminho]/performance/thresholds.md` sobrescreve qualquer constante deste
arquivo para aquele cliente específico (piso de amostra, N dias do gate de pausa,
percentuais de banda, teto de variação por ciclo). A skill `performance-optimizer`
sempre checa o override antes de aplicar o default. Não criar esse arquivo por
antecipação para cliente novo — só quando houver override real a documentar.
