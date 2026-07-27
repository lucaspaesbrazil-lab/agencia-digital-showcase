# [Nome do cliente]

## Contas ativas

| Plataforma | Account ID | Nome da conta | Status |
|------------|------------|---------------|--------|
| Meta Ads   | act_XXXXX  | ...           | ativo  |
| Google Ads | XXXXXXXXX  | ...           | ativo  |

## Contexto do negócio

- **Nicho:** [setor / subnicho]
- **Localização:** [país, região]
- **Moeda:** [BRL / USD / EUR]
- **Objetivo principal:** [leads / vendas / mensagens / tráfego]
- **Produto / serviço:** [descrição breve]

## KPIs acordados

| Métrica | Meta | Benchmark bom | Benchmark crítico |
|---------|------|---------------|-------------------|
| CPL     | ...  | ...           | ...               |
| ROAS    | ...  | ...           | ...               |
| CTR     | ...  | ...           | ...               |

## Benchmarks históricos (últimas leituras via MCP)

| Métrica | Valor | Período | Data de leitura |
|---------|-------|---------|-----------------|
| ...     | ...   | ...     | ...             |

## Monitoramento de performance

Ciclos de monitoramento contínuo e overrides de régua em `clients/[slug]/performance/`
(`thresholds.md`, `monitoring-log.md`) — ver skill `performance-optimizer`.
`thresholds.md` só existe se houver override real do default (`.claude/rules/optimization-thresholds.md`);
`monitoring-log.md` é criado automaticamente no primeiro `/performance-check`.
Esta seção abaixo registra só ações **de fato executadas** via MCP após aprovação — o
dia a dia do monitoramento/achados fica no `monitoring-log.md`.

## Histórico de ações executadas

| Data | Ação | Plataforma | Resultado observado |
|------|------|------------|---------------------|
| ...  | ...  | ...        | ...                 |

## Hipóteses testadas

| Hipótese | Resultado | Data |
|----------|-----------|------|
| ...      | ...       | ...  |

## Notas

[Observações livres sobre o cliente, particularidades, histórico relevante]
