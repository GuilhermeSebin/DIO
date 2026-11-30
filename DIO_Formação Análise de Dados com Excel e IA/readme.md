# 🏎️ Porsche Sales Intelligence — Dashboard Executiva Interativa

Dashboard interativa em arquivo único (`index.html`) desenvolvida para analisar o desempenho comercial, geográfico e operacional de 100 vendas da Porsche no mercado norte-americano, a partir de uma base de dados previamente sanitizada.

🔗 **Acesse a Dashboard Online:** [Inserir link do seu GitHub Pages aqui]

---

## 🎯 Perguntas de Negócio Escolhidas

Para transformar os dados brutos em suporte à decisão, a dashboard foi estruturada em torno de três perguntas estratégicas:

1. **Mix de Produtos & Receita:** *Qual linha de veículos (911, Cayenne, Macan, Taycan, Panamera ou 718) lidera o faturamento total e como o ticket médio varia entre as famílias?*
   - **Por que escolhi:** Permite distinguir quais linhas sustentam o volume operacional e quais impulsionam o faturamento por meio de ticket médio elevado.
2. **Concentração Geográfica:** *Quais estados concentram a maior parcela da receita e onde existem oportunidades de expansão?*
   - **Por que escolhi:** Evidencia a forte concentração em polos como Califórnia (CA) e Texas (TX) em comparação aos demais mercados estaduais, evitando a dispersão visual de dezenas de cidades isoladas.
3. **Eficiência Financeira & Funil Logístico:** *Qual é o perfil de pagamento dominante nas transações e qual percentual da receita já foi efetivamente entregue versus retido em pendências ou cancelamentos?*
   - **Por que escolhi:** Cruza a preferência financeira dos compradores (como *Wire Transfer*, *Credit Card* e *Financing*) com a saúde real do funil de entregas (*Delivered* vs. *In Transit*, *Pending* e *Cancelled*).

---

## 🧹 Tratamento e Preparação da Base

Antes de incorporar os dados na aplicação, a planilha original (`Sanitized`) passou pelas seguintes etapas:

- **Seleção de Colunas Sanitizadas:** Mantidas apenas as versões tratadas (`SaleDateSanitized`, `PorscheModelSanitized`, `ModelYearSanitized`, `SalesPriceSanitized`, `VehicleMileageSanitized`, `PayMethodSanitized`, `CitySanitized`, `StateSanitized`, `DeliveryStatusSanitized`) junto ao identificador `sale_id`.
- **Remoção de Dados Sensíveis (Privacidade):** As colunas `customer_name` e `salesperson` foram removidas antes da incorporação no código-fonte para não expor informações pessoais publicamente.
- **Tipagem e Agrupamento:** Conversão explícita de preços, anos e milhagens para formato numérico, além da criação do atributo `ModelFamily` para agrupar as 40 variantes de modelos em 6 famílias principais.
- **Tratamento de Datas Inválidas:** Os 24 registros marcados como `INVALID` em `SaleDateSanitized` foram preservados na base para não distorcer a receita total ($12.827.800,50) nem o volume de vendas.

---

## 🤖 Fluxo de Criação com IA e Refinamentos

- **Ferramenta utilizada:** Geração assistida por IA em estrutura de arquivo único HTML5 + Tailwind CSS + Chart.js.
- **Prompt Base:** Foi solicitado um layout inspirado na identidade visual *Porsche Design* (dark mode em grafite `#0B0D10`, cartões `#15181E` e acentos em vermelho `#D5001C` e dourado `#C5A059`), com KPIs dinâmicos no topo, filtros cruzados e atualização em tempo real dos gráficos e da tabela de transações.
- **Refinamentos Aplicados:**
  - Inclusão de destruição explícita das instâncias dos gráficos (`.destroy()`) antes de cada nova renderização ao alterar filtros, evitando sobreposição visual.
  - Destaque visual em âmbar para registros com `SaleDateSanitized = INVALID` na tabela detalhada.

---

## 📸 Evidências de Funcionamento

- **Visão Geral da Dashboard:** `assets/dashboard-geral.png`
- **Exemplo de Filtro Aplicado (Ex.: Estado = CA / Linha = 911):** `assets/dashboard-filtrada.png`

---

## 📁 Estrutura do Repositório

```text
├── index.html               # Aplicação web completa (HTML + CSS + JS + Dados JSON embutidos)
├── porsche_sales_clean.csv  # Base sanitizada exportada sem dados pessoais
├── assets/                  # Capturas de tela da dashboard em execução
└── README.md                # Documentação do projeto
