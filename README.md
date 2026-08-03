# Análise de Clientes Netflix usando LLM

## Data Analyst LLM

📥 **Baixe a apresentação estilo Power BI em HTML:**
[Clique aqui para acessar o arquivo](https://drive.google.com/file/d/1AZYWj5WxqsYRW0CgbbkitcK_8YuXNOnv/view?usp=sharing)

📥 **Baixe a apresentação executiva em HTML:**
[Clique aqui para acessar o arquivo](https://drive.google.com/file/d/1p-oWr-DET0pekGzY2iB-NQ7fBTLIEDzl/view?usp=sharing)


## Problema de Negócio

### Contexto da empresa

Com base nas suas respostas, aqui está o contexto de negócio consolidado:

**Quem consome:** CEO do banco.

**Dor / pergunta principal:** Entender o nível de inadimplência da carteira de crédito (clientes com empréstimo) e identificar quais fatores de perfil (idade, renda, score, saldo, uso de cartão, número de empréstimos) mais se associam a maior risco de atraso de pagamento.

**Decisão a embasar:** Definir ações de mitigação de risco — por exemplo, ajustar critérios de concessão de crédito, priorizar segmentos de menor risco, ou criar políticas específicas (score mínimo, limite por faixa de renda, etc.) para reduzir a taxa de inadimplência da carteira.

## Premissas da análise

---

## Estratégia da solução

O método **Fato-Dimensão** foi usado para desenvolver a análise de dados.

### Passo 1: Resumir o contexto em uma pergunta aberta

As perguntas abertas são um tipo de demanda muito comum em análise de dados nas quais a demanda possui **N possíveis soluções** e cabe ao analista de dados avaliar as possibilidades e escolher a alternativa com o maior retorno e o menor esforço possível.

Para essa análise, foi definida a seguinte pergunta aberta:

> **Como está a inadimplência de crédito da empresa? Quais são os maiores fatores que contribuem para isso? Quais soluções?**

### Passo 2: Transformar pergunta aberta em fechada

As perguntas fechadas são um tipo de demanda muito comum na área de análise de dados. Essa demanda contém todos os detalhes da análise de dados e direciona o analista exatamente para o que precisa ser feito. Geralmente, a pergunta fechada é a escolha de uma solução entre todas as alternativas possíveis, feita por um profissional mais sênior da área.

Para essa análise, foi definida a seguinte pergunta fechada:

> **Pergunta Fechada:** Quero uma análise exploratória dos fatores que mais contribuem percentualmente para a inadimplência de crédito.

### Passo 3: Definição da Coluna Fato

O **Fato** é a coluna de interesse que representa o ponto focal da análise.

`Atraso_Pagamento` — indica se o cliente está inadimplente (Sim/Não). É a variável-alvo (target) da análise, pois responde diretamente à pergunta do CEO sobre o nível de inadimplência.

### Passo 4: Identificação das Dimensões

#### Entendimento da Base de Dados

**Overview estrutural:** 500 clientes, 12 colunas, sem nulos, sem duplicados. É uma base de nível "cliente" (uma linha = um cliente), com variáveis numéricas de perfil, duas categóricas simples (cartão e atraso) e quatro colunas de faixa (versões agrupadas das numéricas).

#### O que cada coluna representa (e seu significado de negócio)

| Coluna | O que é | Significado de negócio |
| :--- | :--- | :--- |
| `ID_Cliente` | Identificador único (1–500) | Apenas para rastrear o registro, não entra em análise estatística |
| `Idade` | Idade do cliente em anos (18–69) | Perfil demográfico — bancos costumam ver relação entre idade e maturidade financeira/estabilidade de renda |
| `Renda_Mensal` | Renda mensal declarada (R$ 1.509–19.944) | Capacidade de pagamento — quanto menor a renda relativa à dívida, maior o risco teórico |
| `Saldo_Conta` | Saldo em conta corrente (-1.940 a 49.920) | Proxy de "colchão financeiro"/liquidez. Saldo negativo pode indicar uso de cheque especial, um sinal de aperto financeiro |
| `Score_Crédito` | Score de crédito (300–999) | Métrica de risco já calculada (própria do banco ou de bureau tipo Serasa) — é a variável que, em teoria, já deveria "prever" a inadimplência |
| `Número_Empréstimos` | Quantidade de empréstimos ativos (0–4) | Nível de alavancagem/endividamento do cliente |
| `Tem_Cartão_Crédito` | Sim/Não | Indica relacionamento adicional com o banco; pode correlacionar com comportamento de crédito |
| `Atraso_Pagamento` | Sim/Não | Variável-alvo (target) — indica se o cliente está inadimplente/atrasou pagamento |
| `Faixa_Idade` | Idade agrupada em faixas de 10 anos | Facilita segmentação e leitura executiva (bom para CEO) |
| `Faixa_Renda` | Renda agrupada (Muito Baixa a Muito Alta) | Idem |
| `Faixa_Saldo` | Saldo agrupado (Muito Baixo a Muito Alto) | Idem |
| `Faixa_Score` | Score agrupado (Muito Baixo a Muito Alto) | Idem |

#### Perguntas de negócio que essa base pode responder

- Qual é a taxa atual de inadimplência da carteira?
- Quais perfis de cliente (renda, idade, score, etc.) apresentam maior risco de atraso?
- O score de crédito atual está conseguindo discriminar bem os clientes inadimplentes?
- Existem combinações de fatores (ex: renda baixa + score baixo) que geram risco desproporcional?
- Vale a pena ajustar as políticas de concessão com base em variáveis adicionais, ou o score já é suficiente?

**O que essa base NÃO responde diretamente** (importante para o CEO): não há dados sobre valor da dívida, prazo do empréstimo, histórico de relacionamento, ou dados macroeconômicos — então a análise foca no **perfil do cliente**, não na **exposição financeira total**.

---

### Passo 5: Hipóteses Analíticas

**H1 — Renda mais baixa está associada a maior inadimplência**

Lógica: clientes com renda menor têm menos folga no orçamento para honrar parcelas, especialmente diante de imprevistos. É a hipótese mais "clássica" de risco de crédito.
Como testar: taxa de inadimplência (% Sim em `Atraso_Pagamento`) por `Faixa_Renda`; comparar `Renda_Mensal` média entre grupo inadimplente vs. adimplente (teste t ou Mann-Whitney, já que a distribuição pode não ser normal).

**H2 — Score de Crédito baixo está associado a maior inadimplência**

Lógica: o score foi desenhado justamente para prever risco, então esperamos correlação negativa (score baixo → mais atraso). Testar isso é quase uma "validação" de que o score do banco funciona.
Como testar: taxa de inadimplência por `Faixa_Score`; comparar `Score_Crédito` médio entre os dois grupos; opcionalmente calcular AUC/curva ROC usando só o score como preditor para medir seu poder discriminatório.

**H3 — Saldo em conta negativo ou baixo é sinal de alerta de inadimplência**

Lógica: saldo negativo sugere uso de cheque especial ou aperto de caixa recorrente, um indício comportamental de dificuldade financeira antes mesmo do atraso do empréstimo.
Como testar: taxa de inadimplência por `Faixa_Saldo`; comparar especificamente o subgrupo com `Saldo_Conta < 0` vs. `≥ 0`; ver se a diferença é estatisticamente significativa (qui-quadrado).

**H4 — Maior número de empréstimos simultâneos aumenta o risco**

Lógica: múltiplos empréstimos ativos indicam maior alavancagem/comprometimento de renda, elevando a chance de não conseguir pagar todos.
Como testar: taxa de inadimplência por `Número_Empréstimos` (0 a 4); teste de tendência (correlação ou qui-quadrado) para ver se a taxa cresce de forma consistente com o número de empréstimos.

**H5 — Idade tem relação com inadimplência (clientes mais jovens ou mais velhos podem ser mais arriscados)**

Lógica: hipótese aberta em duas direções — clientes mais jovens podem ter renda/patrimônio menos consolidado (mais risco), enquanto clientes mais velhos podem ter renda mais estável (menos risco) ou o oposto, dependendo do perfil de aposentadoria/renda fixa.
Como testar: taxa de inadimplência por `Faixa_Idade`; checar se a relação é linear, em "U" ou sem padrão claro.

**H6 — Ter cartão de crédito está associado a menor (ou maior) inadimplência**

Lógica: duas leituras possíveis — (a) ter cartão indica relacionamento bancário mais maduro/aprovado, sinal de menor risco; ou (b) ter cartão facilita mais endividamento, aumentando o risco. A direção não é óbvia, por isso vale testar.
Como testar: taxa de inadimplência comparando `Tem_Cartão_Crédito = Sim` vs. `Não` (teste qui-quadrado de independência).

**H7 — Existe um "perfil combinado" de risco desproporcional (efeito de interação)**

Lógica: o risco pode não vir de uma variável isolada, mas da combinação de fatores — ex: renda baixa + score baixo + saldo negativo pode ter taxa de inadimplência muito acima da soma dos efeitos individuais.
Como testar: cruzar duas ou três faixas ao mesmo tempo (ex: `Faixa_Renda` x `Faixa_Score`) em tabela pivô e comparar a taxa de inadimplência em cada célula vs. a taxa geral (27,4%); segmentos com taxa muito acima da média indicam interação relevante.

**H8 — O Score de Crédito já capta a maior parte do risco, tornando as demais variáveis redundantes**

Lógica: se o score foi construído a partir de renda, saldo, histórico etc., pode ser que, controlando pelo score, as outras variáveis percam poder explicativo — importante para o CEO entender se vale a pena olhar métricas adicionais ou só reforçar o uso do score.
Como testar: dentro de cada `Faixa_Score`, checar se a taxa de inadimplência ainda varia por renda/saldo/nº empréstimos. Se variar pouco, o score já "explica tudo"; se variar bastante, há valor em variáveis adicionais.

---

### Passo 6: Critérios de Priorização

- **Critério 1:** Dados disponíveis.
- **Critério 2:** Insights acionáveis.

### Passo 7: Priorização das Hipóteses Analíticas

### Resumo dos veredictos

| Hipótese | Resultado observado | p-valor | Validada? |
| :--- | :--- | :--- | :--- |
| H2 — Score baixo → mais atraso | Sem padrão consistente (Baixo: 20,2% vs Médio: 33,3% vs Muito Alto: 28,4%) | 0,222 | ❌ Não validada |
| H1 — Renda baixa → mais atraso | Sem padrão consistente (Muito Baixa: 25,8% vs Baixa: 31,0% vs Muito Alta: 22,4%) | 0,568 | ❌ Não validada |
| H4 — Mais empréstimos → mais atraso | Taxas praticamente idênticas entre 0 e 4 empréstimos (25,3% a 29,8%) | 0,970 | ❌ Não validada |
| H3 — Saldo baixo/negativo → mais atraso | Sem padrão (Médio tem a menor taxa: 21,5%) | 0,692 | ❌ Não validada |
| H5 — Idade influencia risco | Sem padrão (18-30: 30,4% vs 61-70: 22,8%, mas 41-50 e 51-60 similares ao mais jovem) | 0,583 | ❌ Não validada |
| H6 — Cartão de crédito influencia risco | Praticamente igual (28,0% sem vs 27,1% com) | 0,917 | ❌ Não validada |
| H7 — Interação Renda x Score gera risco desproporcional | Pior combinação teórica (Renda Muito Baixa + Score Muito Baixo) = 29,4%, muito próxima da média geral (27,4%); melhor combinação teórica ficou em 16,7%, mas com n pequeno (18) e sem padrão consistente nas outras células | — | ❌ Não validada de forma robusta |
| H8 — Score já explica tudo | Não se aplica — o próprio score não mostrou relação com o atraso | — | ❌ Prejudicada |

---

## Insights da análise

## Data Analyst LLM

📥 **Baixe a apresentação estilo Power BI em HTML:**
[Clique aqui para acessar o arquivo](https://drive.google.com/file/d/1AZYWj5WxqsYRW0CgbbkitcK_8YuXNOnv/view?usp=sharing)

📥 **Baixe a apresentação executiva em HTML:**
[Clique aqui para acessar o arquivo](https://drive.google.com/file/d/1p-oWr-DET0pekGzY2iB-NQ7fBTLIEDzl/view?usp=sharing)

---

## Próximos passos

Receber feedback do CEO para saber se o seu desejo foi atendido com base na análise aqui presente, ou se será feito um aprofundamento na análise.
