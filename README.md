# Agência Digital — sistema de gestão de tráfego pago e orgânico

Sistema operacional de uma operação de mídia real, rodando dentro do [Claude Code](https://claude.com/claude-code).
Auditoria de conta, plano de mídia, monitoramento contínuo e publicação de campanha, cada um
com metodologia escrita, régua de decisão e trava de segurança antes de qualquer escrita na
conta do cliente.

Este repositório contém o sistema. Os dados de cliente ficam num repositório privado separado,
pelo motivo óbvio.

---

## O problema

Um gestor de tráfego com 8 contas gasta a maior parte da semana em trabalho que se repete:
puxar dados de duas plataformas diferentes, comparar com o período anterior, escrever o mesmo
diagnóstico com números diferentes, montar o relatório, checar se alguma campanha furou o CPL.
Sobra pouco tempo para estratégia, que é onde o dinheiro do cliente é de fato decidido.

A saída comum é pedir análise para um LLM e receber de volta um texto plausível, com número
inventado, benchmark de outro setor e recomendação genérica de "testar novos criativos".

Este sistema ataca as duas pontas. A metodologia fica escrita em arquivo versionado em vez de
morar no prompt, e o agente lê dado ao vivo da plataforma em vez de estimar.

---

## O que ele faz

| Capacidade | Comando | O que entrega |
|---|---|---|
| **Auditoria de conta paga** | `/account-audit` | Diagnóstico em 6 camadas (mensuração → estrutura → públicos → criativos → verba → tendência), com achados priorizados em P0/P1/P2 |
| **Auditoria de orgânico** | `/organic-audit` | Mesmo rigor aplicado a Instagram, YouTube, TikTok, LinkedIn, GMB e Search Console |
| **Plano de mídia** | `/media-plan` | 10 seções obrigatórias, construídas uma por vez com aprovação a cada etapa |
| **Benchmark competitivo** | `/benchmark` | Tabela com fonte declarada e hierarquia de confiabilidade explícita |
| **Pesquisa de mercado** | `/market-research` | Inteligência competitiva com metodologia e limitações documentadas |
| **Monitoramento contínuo** | `/performance-check` | Ciclo recorrente que lembra o que foi sinalizado e decidido nos ciclos anteriores |
| **Publicação de campanha** | `/subir-campanha` | Campanha → ad set → criativo → anúncio na conta real, com validação a cada passo |
| **Dashboard de cliente** | skill `dashboard-creator` | HTML autocontido, mapeado sobre a planilha real do cliente |

---

## Arquitetura

Quatro camadas, do mais estável para o mais específico:

```mermaid
graph TD
    A["CLAUDE.md<br/><i>identidade, princípios inegociáveis, semáforo de KPI</i><br/>sempre em contexto"]
    B[".claude/rules/<br/><i>metodologia — 6 arquivos</i><br/>referenciados por @import"]
    C[".claude/skills/<br/><i>workflows longos — 9 skills</i><br/>carregadas sob demanda"]
    D[".claude/commands/<br/><i>atalhos de disparo</i>"]
    E["clients/[slug]/<br/><i>estado por cliente — isolado</i>"]

    A --> B
    B --> C
    D --> C
    C <--> E
```

O ganho prático da separação: as **regras** mudam devagar e valem para todo cliente, as
**skills** carregam só quando o workflow é acionado (o que mantém a janela de contexto livre),
e o **estado do cliente** fica isolado em pasta própria.

### As regras

| Arquivo | Conteúdo |
|---|---|
| [`analysis-frameworks.md`](.claude/rules/analysis-frameworks.md) | Sequência de diagnóstico, critérios de anomalia, priorização P0/P1/P2, HSO Score para criativo, Value Equation para oferta |
| [`benchmarks-protocol.md`](.claude/rules/benchmarks-protocol.md) | Hierarquia de fontes em 3 tiers e o que fazer quando não existe benchmark de setor |
| [`media-planning.md`](.claude/rules/media-planning.md) | As 10 seções obrigatórias de um plano de mídia |
| [`optimization-thresholds.md`](.claude/rules/optimization-thresholds.md) | Régua de otimização em bandas relativas, piso de amostra, teto de segurança |
| [`output-standards.md`](.claude/rules/output-standards.md) | Formato de relatório, sinalização de estimativa, adaptação por audiência |
| [`mcp-data-guide.md`](.claude/rules/mcp-data-guide.md) | Campos por objetivo em cada conector e o protocolo de escrita |

---

## As três decisões de design que sustentam o resto

### 1. Benchmark é sempre relativo ao cliente

Um CPL de R$50 é excelente para incorporadora e catastrófico para infoproduto de ticket baixo.
A régua de otimização trabalha em razão sobre o benchmark daquele cliente, nunca em valor
absoluto:

| Faixa (razão sobre o benchmark "bom" do cliente) | Sinal | Ação sugerida |
|---|---|---|
| ≤ 0,47× | 🟢🟢 Excelente | propor +40% de budget |
| 0,67 – 0,87× | 🟢 Bom | propor +10% |
| 0,87 – 1,0× | 🟡 Sem folga | manter |
| 1,0× bom – 1,0× crítico | 🟡 Acima da meta | propor −15% |
| > 1,5× crítico | 🔴🔴 Grave | propor −50%; propor pausa se houver zero conversão |

Cada cliente pode sobrescrever qualquer constante em `clients/[slug]/performance/thresholds.md`.

### 2. Nenhuma escrita na conta acontece sem confirmação nominal

As tools de MCP do Meta Ads mexem em dinheiro real. O protocolo é fixo e vale para toda skill
que escreve:

1. Apresentar valor exato antes → depois ("budget diário de R$50 para R$70, +40%")
2. Aguardar confirmação explícita do usuário, item a item
3. Executar
4. **Ler o estado de volta** para confirmar que a API aplicou o que foi pedido
5. Registrar no histórico do cliente

O passo 4 existe por motivo concreto. Alterar budget via API do Meta força o status da entidade
para `PAUSED` como efeito colateral, mesmo quando só o budget mudou. Sem a leitura de volta, o
agente reportaria sucesso enquanto a campanha estaria parada. Esse e outros comportamentos da
API estão documentados em [`mcp-data-guide.md`](.claude/rules/mcp-data-guide.md).

Disparo agendado nunca executa escrita. Ele para antes e espera o próximo turno com humano
presente.

### 3. Todo número declara sua procedência

O sistema distingue três status em qualquer relatório:

- ✅ **Dado verificado** — extraído da plataforma via MCP
- 📊 **Estimativa** — benchmark de mercado ou extrapolação, com a lógica exposta
- ⚠️ **Ponto cego** — indisponível via MCP, exige verificação manual

Um relatório que não sabe distinguir os três é um relatório que o cliente não pode usar para
decidir.

---

## Monitoramento com memória entre execuções

A skill `performance-optimizer` é a peça que mais separa este sistema de uma análise avulsa.
Ela mantém estado em `clients/[slug]/performance/monitoring-log.md` e, a cada ciclo, classifica
cada achado:

- `NOVO` — apareceu agora
- `PERSISTE` — está aberto há N ciclos, e o número de ciclos entra no peso da recomendação
- `RESOLVIDO` — voltou para a banda saudável
- `DECIDIDO` — o usuário já avaliou e recusou, então não volta a ser proposto

Isso elimina o comportamento mais irritante de agente de análise: repropor toda semana a mesma
ação que já foi recusada.

---

## Stack

- **[Claude Code](https://claude.com/claude-code)** — runtime do agente
- **Meta Ads MCP** — leitura e escrita em Facebook, Instagram e Audience Network
- **[Windsor.ai](https://windsor.ai) MCP** — leitura de 300+ conectores (Google Ads, TikTok, LinkedIn, GA4, Search Console)
- **Markdown versionado** — toda a metodologia, sem banco de dados

---

## Como usar

```bash
git clone https://github.com/lucaspaesbrazil-lab/agencia-digital-showcase.git
cd agencia-digital-showcase
claude
```

Para começar um cliente:

```bash
cp -r clients/_template clients/meu-cliente
# preencher profile.md com nicho, moeda, contas e KPIs acordados
```

Depois, dentro do Claude Code: `/account-audit`.

As skills que leem dado ao vivo dependem dos MCPs do Meta Ads e do Windsor.ai configurados na
sua conta. Sem eles, o sistema ainda roda sobre CSV exportado do Ads Manager.

---

## O que não está neste repositório

Dados de cliente, relatórios entregues, precificação comercial e material de prospecção vivem
num repositório privado. As três skills de terceiros usadas na operação (`frontend-slides`,
`humanizer`, `cinematic-3d-site-builder`) também ficaram de fora, por terem licença própria.

---

## Autor

**Lucas Brazil** — performance marketing (Meta Ads, Google Ads).

[LinkedIn](https://www.linkedin.com/in/lucasbrazilmkt/) · lucaspaesbrazil@gmail.com

## Licença

MIT — ver [LICENSE](LICENSE).
