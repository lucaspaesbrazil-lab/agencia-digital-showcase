Execute um ciclo de monitoramento e otimização de performance para o cliente informado,
via skill `performance-optimizer`.

Antes de começar, confirme (só se não resolvível pelo $ARGUMENTS ou pelo `profile.md`
do cliente): cliente/slug, plataforma, janela de análise.

Sequência obrigatória (conforme `.claude/rules/optimization-thresholds.md` e
`.claude/rules/mcp-data-guide.md`):
1. Carregar estado anterior (`performance/thresholds.md` + `performance/monitoring-log.md`)
2. Extrair dados do período via MCP (Meta Ads / Windsor.ai)
3. Aplicar régua de otimização (bandas + gate de amostra mínima)
4. Diffing contra o ciclo anterior (novo / recorrente / resolvido / já executado por automação externa)
5. Relatório de monitoramento + propostas de ação priorizadas (P0/P1/P2)

**Nota:** se este comando foi disparado por rotina agendada (`schedule`, `/loop`) sem
usuário presente na conversa, pare na etapa de propostas — nunca execute nenhuma ação
de escrita MCP sem confirmação explícita nesta mesma conversa.

Entregável: ciclo registrado em `clients/[caminho]/performance/monitoring-log.md` +
resumo do ciclo no chat.

Contexto: $ARGUMENTS
