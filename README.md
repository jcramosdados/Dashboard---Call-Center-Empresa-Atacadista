# Dashboard Executivo de Call Center – Power BI

Este repositório apresenta um **Dashboard Executivo de Call Center** desenvolvido em **Power BI** para uma grande rede do setor de atacado, com foco em oferecer uma visão **estratégica e operacional** de todos os indicadores críticos de atendimento ao cliente.

---

## 🎯 Objetivo do Projeto

Disponibilizar um painel moderno, intuitivo e robusto que apoie:

- A **gestão estratégica** do call center (diretoria, gerência, coordenação)
- O **acompanhamento operacional** diário dos times
- A **tomada de decisão baseada em dados**, com foco em qualidade de atendimento, eficiência operacional e experiência do cliente

---

## 🧱 Arquitetura e Modelagem de Dados

O projeto foi construído com uma **modelagem em estrela totalmente otimizada**, garantindo:

- **Atualização contínua** da base de dados
- **Escalabilidade** para crescimento de volume e inclusão de novos indicadores
- **Desempenho** em análises e navegação entre páginas

Principais componentes da modelagem:

- **Dimensão Calendário completa**
  - Suporte a análises de **inteligência de tempo** (Time Intelligence), como:
    - Comparações **MoM (Month over Month)**  
    - Comparações **YoY (Year over Year)**
  - Leitura estruturada de desempenho por:
    - **Mês vigente**
    - **Históricos de 2024 e 2025**

- **Tabelas Fato** integradas à Dimensão Calendário
  - Permitem análises coerentes e comparáveis ao longo do tempo
  - Suporte a múltiplos cenários e tipos de atendimento

---

## 📊 Indicadores e Métricas (KPIs)

O dashboard consolida os principais indicadores de performance do call center, incluindo:

- **Volume Total de Atendimentos**
- **% de Reclamações**
- **Taxa de Atendimento**
- **SLA Médio**
- **Nível de Abandono**
- **Reputação Online**

Para cada KPI, foram desenvolvidos:

- **Medidas DAX personalizadas**
- **Variações mensais e anuais** (MoM e YoY)
- **Comparativos com metas**
- Visualizações executivas, como:
  - Linhas de tendência
  - Gráficos por categoria
  - Análises por **canais de atendimento**
  - Análises de **SLA**
  - **Motivos de reclamação**
  - **Reputação online** por loja e canal

---

## 🧭 Navegação e Storytelling

O painel foi organizado em formato de **storytelling**, guiando o usuário do nível macro ao detalhado:

1. **Visão Executiva (Home)**  
   Visão geral dos principais KPIs com foco em diretoria e alta gestão.

2. **Atendimento Telefônico**  
   Detalhamento dos indicadores relacionados ao canal telefônico.

3. **Canais de Atendimento**  
   Análise comparativa entre diferentes canais (telefone, e-mail, chat, etc.).

4. **Reclamações e Ouvidoria**  
   Monitoramento de reclamações, motivos, severidade e atuação da ouvidoria.

5. **Reputação Online e Lojas**  
   Indicadores de reputação digital e desempenho por loja/unidade.

6. **Registro de Casos**  
   Acompanhamento de casos abertos, em andamento e encerrados.

7. **Tipos de Negócios**  
   Quebra e análise de indicadores por tipo de negócio/segmento dentro da rede.

---

## 🚀 Resultados e Benefícios

O resultado final é um dashboard:

- **Moderno e intuitivo**, com foco na experiência do usuário
- **Poderoso e flexível**, suportando múltiplos recortes analíticos
- Capaz de:
  - Apoiar **decisões estratégicas e operacionais**
  - **Melhorar a gestão do call center**
  - Fornecer uma **visão completa da jornada do cliente**
  - Aumentar a **visibilidade da qualidade de atendimento** e da **reputação da marca**

---

## 🛠️ Tecnologias Utilizadas

- **Power BI Desktop / Power BI Service**
- Linguagem **DAX** para criação de medidas e KPIs
- Modelagem de dados em **estrela (Star Schema)**

---

## 📁 Estrutura do Repositório

- `/pbix` – Arquivo(s) do relatório Power BI
- - `/dados` – Arquivo(s) tabelas em excel 
- `/docs` – Documentação complementar, dicionário de dados, prints de telas  
- `/img` – Imagens e screenshots do dashboard  

---

## 📩 Contato

Se quiser trocar ideias sobre o projeto, modelagem em estrela ou construção de dashboards executivos em Power BI, fique à vontade para entrar em contato.
