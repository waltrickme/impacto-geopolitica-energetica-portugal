# 🌍 Impacto da Geopolítica Energética em Portugal

## Análise do Custo Total do Sistema e da Verdadeira Independência Energética (2024-2026)

![Status](https://img.shields.io/badge/Status-Em%20Desenvolvimento-yellow)
![License](https://img.shields.io/badge/License-MIT-blue)
![Data Sources](https://img.shields.io/badge/Data-Oficial%20Gov%2FUE-green)
![Methodology](https://img.shields.io/badge/Methodology-CRISP--DM-purple)
![Python](https://img.shields.io/badge/Python-3.9+-blue)
![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-yellow)

---

## 📋 Índice

- [Sobre o Projeto](#sobre-o-projeto)
- [Perguntas Originais](#perguntas-originais)
- [Metodologia](#metodologia)
- [Fontes de Dados](#fontes-de-dados)
- [Tecnologias](#tecnologias)
- [Estrutura do Projeto](#estrutura-do-projeto)
- [Cronograma](#cronograma)
- [Autor](#autor)
- [Licença](#licenca)

---

## Sobre o Projeto

### Contexto e Motivação

Em março de 2026, Portugal enfrenta um paradoxo energético crítico: é o **3º país da UE com maior quota de eletricidade renovável (82,9%)** , mas mantém uma **dependência energética de 66,7%** , com um saldo importador de **-5.747 milhões de euros**.

Este paradoxo revela que o debate focado apenas na eletricidade ignora os setores dos transportes, indústria e aquecimento. Enquanto a Europa repensa o papel da energia nuclear (Ursula von der Leyen declarou que "a Europa cometeu um erro estratégico" ao abandoná-la), o governo português anunciou em outubro de 2025 um **"Total System Cost Study"** para avaliar os custos reais do sistema energético - estudo que **ainda não foi publicado**.

### Objetivo Geral

Produzir uma análise descritiva e exploratória baseada exclusivamente em dados oficiais que responda a 5 perguntas originais sobre:
- O custo real do sistema energético português
- A verdadeira independência energética (não apenas a média anual)
- O posicionamento de Portugal no contexto europeu e no ITER

### Objetivos Específicos

| Objetivo | KPI | Fonte |
|----------|-----|-------|
| Calcular o Custo Total do Sistema | €/kWh + €/ano | ERSE, DGEG |
| Mapear Perfil Horário de Dependência | Horas/ano de dependência | REN, DGEG |
| Estimar Potencial de Redução da Dependência | Pontos percentuais | INE, DGEG |
| Calcular Custo do "Seguro Energético" | Milhões €/ano | ERSE |
| Mapear Participação Portuguesa no ITER | Milhões € em contratos | ITER Portugal |

---

## Perguntas Originais

Este projeto foi desenhado para responder a **5 perguntas que NINGUÉM ainda respondeu** com dados oficiais consolidados.

### 1. Qual o custo real do sistema elétrico português?

**O que já se sabe:**
- Portugal tem 82,9% de renováveis na eletricidade
- O custo nivelado (LCOE) da solar e eólica é baixo

**O que NINGUÉM respondeu:**
Qual é o custo REAL por kWh quando se inclui:
- Reforço de redes elétricas
- Sistemas de armazenamento (baterias, bombagem)
- Centrais de reserva (gás natural) que ficam paradas 80% do tempo
- Custos de manutenção de uma frota de backup que opera poucas horas por ano?

**Por que é relevante:**
Este é o cerne do debate nuclear vs. renováveis. O governo prometeu este estudo para 2026, mas ainda não há dados públicos.

---

### 2. Quantas horas por ano dependemos de fósseis importados?

**O que já se sabe:**
- Renováveis suprem 82,9% da eletricidade (média anual)
- Existe variabilidade sazonal e horária

**O que NINGUÉM respondeu:**
Quantas horas por ano o sistema elétrico português depende de combustíveis fósseis importados? Qual o perfil horário dessa dependência?

**Por que é relevante:**
A dependência real não é capturada pela média anual. Há dias/semanas sem vento e sol em que o sistema opera quase exclusivamente com gás importado.

---

### 3. Qual o potencial real de redução da dependência energética?

**O que já se sabe:**
- Dependência energética total: 66,7%
- Renováveis na eletricidade: 82,9%
- Transportes: cerca de 95% dependentes de petróleo

**O que NINGUÉM respondeu:**
Como é possível ter 82,9% de eletricidade renovável e ainda depender 66,7% de energia importada? Qual o impacto real da eletrificação dos transportes?

**Por que é relevante:**
Este paradoxo revela que o debate focado apenas em eletricidade ignora transportes, indústria e aquecimento.

---

### 4. Qual o custo anual do "seguro energético" português?

**O que já se sabe:**
- Portugal mantém centrais de ciclo combinado a gás natural para backup
- Estas centrais operam poucas horas por ano

**O que NINGUÉM respondeu:**
Qual é o custo anual do "seguro energético" português? Quanto pagamos para ter centrais de gás paradas, prontas para quando o vento não sopra?

**Por que é relevante:**
O "levelised cost of electricity" não capta estes custos de sistema. Este é um argumento central para considerar nuclear como alternativa de base firme.

---

### 5. Como Portugal se posiciona no ITER (fusão nuclear)?

**O que já se sabe:**
- Portugal participa do ITER desde 2010
- Empresas portuguesas têm contratos de €100M
- Portugal é o 5º maior fornecedor europeu

**O que NINGUÉM respondeu:**
Qual o impacto económico real da participação portuguesa no ITER? Quantas empresas estão envolvidas? Qual o retorno em inovação e formação?

**Por que é relevante:**
Enquanto o debate público ignora o nuclear, Portugal está entre os principais fornecedores do maior projeto de fusão nuclear do mundo.

---

## Metodologia

### Tipo de Análise

Análise **descritiva e exploratória** baseada exclusivamente em dados oficiais, com foco em:
- Séries temporais (2020-2026)
- Granularidade horária, diária, mensal e anual
- Cruzamento entre fontes para gerar insights originais

### Abordagem CRISP-DM

O projeto segue a metodologia CRISP-DM (Cross-Industry Standard Process for Data Mining):

| Fase | Descrição |
|------|-----------|
| Business Understanding | Definição das 5 perguntas originais e KPIs |
| Data Understanding | Coleta e exploração de fontes oficiais |
| Data Preparation | Limpeza, consolidação e validação |
| Modeling | Construção do dashboard e cálculos |
| Evaluation | Validação cruzada e análise de resultados |
| Deployment | Publicação do dashboard e artigo final |

---

## Fontes de Dados

### Fontes Oficiais Utilizadas

| Fonte | Tipo | Indicadores Principais | Periodicidade |
|-------|------|------------------------|---------------|
| DGEG | Oficial Gov | Balanço energético, preços combustíveis, produção renovável, emissões | Mensal/Anual |
| ERSE | Regulador | Tarifas, custos de rede, pagamentos de capacidade, tarifa social | Anual/Trimestral |
| INE | Oficial Gov | IPC energético, custos de contexto, consumo por setor | Mensal/Trimestral |
| Eurostat | Oficial UE | Comparação preços UE, dependência energética, renováveis | Mensal/Anual |
| Banco de Portugal | Oficial Gov | Saldo importador, balança energética | Anual |
| REN | Operador Rede | Dados horários produção/consumo | Horária |
| ITER Portugal | Consórcio | Contratos portugueses, participação tecnológica | Variada |

### Links de Acesso

| Fonte | URL |
|-------|-----|
| DGEG | https://www.dgeg.gov.pt/pt/estatistica/energia/ |
| ERSE | https://www.erse.pt |
| INE | https://www.ine.pt |
| Eurostat | https://ec.europa.eu/eurostat/web/energy |
| Banco de Portugal | https://www.bportugal.pt |
| REN | https://www.ren.pt |
| ITER Portugal | https://www.f4e.europa.eu |

### Fontes Não Utilizadas

- Jornais, blogs, redes sociais
- Wikipedia ou outras fontes não oficiais
- Qualquer fonte não governamental ou não validada

### Requisitos de Qualidade

- 100% dos dados de fontes governamentais ou oficiais da UE
- Todos os dados citados com fonte e data da consulta
- Metodologia replicável e documentada
- Dashboard público e acessível

---

## Tecnologias

| Etapa | Ferramenta | Finalidade |
|-------|------------|------------|
| Coleta | Python (requests, pandas, BeautifulSoup) | Extração automatizada de dados oficiais |
| Tratamento | Python (pandas, numpy) + Jupyter Notebook | Limpeza, consolidação, validação |
| Armazenamento | GitHub + CSV/XLSX estruturados | Versionamento e documentação |
| Análise | Python (pandas, matplotlib, seaborn) | Exploração e validação |
| Dashboard | Power BI Desktop (gratuito) | Visualizações interativas e publicáveis |
| Documentação | Markdown + GitHub | Repositório estruturado e replicável |

### Dependências Python

- pandas>=2.0.0
- numpy>=1.24.0
- matplotlib>=3.7.0
- seaborn>=0.12.0
- openpyxl>=3.1.0
- requests>=2.31.0
- beautifulsoup4>=4.12.0
- jupyter>=1.0.0
- ipykernel>=6.29.0
- plotly>=5.18.0

---

## Estrutura do Projeto

```
impacto-geopolitica-energetica-portugal/
│
├── README.md
├── LICENSE
│
├── 1. Business Understanding/
│   ├── readme.md
│   ├── objetivos-do-projeto.md
│   ├── perguntas-originais.md
│   ├── recortes-analiticos.md
│   ├── kpis-definidos.md
│   └── cronograma-detalhado.md
│
├── 2. Data Understanding/
│   ├── readme.md
│   ├── fontes-mapeadas.md
│   ├── dicionario-dados.md
│   ├── data/
│   │   ├── README.md
│   │   ├── raw/
│   │   │   ├── dgeg/
│   │   │   ├── erse/
│   │   │   ├── ine/
│   │   │   ├── eurostat/
│   │   │   ├── bportugal/
│   │   │   └── iter_portugal/
│   │   └── processed/
│   └── docs/
│       └── metodologia_coleta.md
│
├── 3. Data Preparation/
│   ├── readme.md
│   ├── scripts/
│   │   ├── 01_coleta_dgeg.py
│   │   ├── 02_coleta_erse.py
│   │   ├── 03_coleta_ine.py
│   │   ├── 04_coleta_eurostat.py
│   │   ├── 05_coleta_bportugal.py
│   │   ├── 06_tratamento_precos.ipynb
│   │   ├── 07_tratamento_impacto_familias.ipynb
│   │   ├── 08_tratamento_empresas.ipynb
│   │   ├── 09_tratamento_dependencia_transicao.ipynb
│   │   ├── 10_custo_total_sistema.ipynb
│   │   ├── 11_analise_horaria_dependencia.ipynb
│   │   └── 12_validacao_cruzada.ipynb
│   ├── logs/
│   └── requirements.txt
│
├── 4. Modeling & Dashboard/
│   ├── readme.md
│   ├── dashboard_energia.pbix
│   ├── exports/
│   │   ├── figura_1_dependencia_historica.png
│   │   ├── figura_2_precos_combustiveis_2024_2026.png
│   │   ├── figura_3_custo_total_sistema.png
│   │   ├── figura_4_perfil_horario_dependencia.png
│   │   ├── figura_5_tarifa_social_evolucao.png
│   │   ├── figura_6_custos_contexto_setores.png
│   │   ├── figura_7_ranking_renovaveis_ue.png
│   │   ├── figura_8_contribuicao_renovaveis.png
│   │   └── figura_9_energia_total_vs_eletricidade.png
│   └── medidas_dax.md
│
├── 5. Evaluation & Analysis/
│   ├── readme.md
│   ├── analise-descritiva.md
│   ├── principais-insights.md
│   ├── respostas-perguntas-originais.md
│   ├── validacao-cruzada.md
│   └── limitacoes-metodologicas.md
│
├── 6. Deployment/
│   ├── readme.md
│   ├── link_dashboard.md
│   ├── apresentacao-resumo.md
│   └── apresentacao-completa.pptx
│
├── 7. Artigo Final/
│   ├── artigo-impacto-geopolitica-energetica.md
│   ├── artigo-impacto-geopolitica-energetica.pdf
│   ├── referencias-bibliograficas.md
│   └── figuras/
│
└── 8. Documentacao/
    ├── readme.md
    ├── fontes-oficiais-completas.md
    ├── metodologia-completa.md
    └── checklist-entrega.md
```

---

## Cronograma

| Fase | Período | Dias | Objetivo Principal | Entregas |
|------|---------|------|-------------------|----------|
| Fase 1 | 23-29 Mar | 7 dias | Business Understanding | Documentação de objetivos, perguntas, recortes e KPIs |
| Fase 2 | 30 Mar-12 Abr | 14 dias | Data Understanding | Coleta de dados de 10+ fontes oficiais |
| Fase 3 | 13-19 Abr | 7 dias | Data Preparation | 6 bases consolidadas e validadas |
| Fase 4 | 20 Abr-3 Mai | 14 dias | Modeling & Dashboard | Dashboard interativo com 7 páginas |
| Fase 5 | 4-10 Mai | 7 dias | Evaluation & Analysis | Análise descritiva e respostas às 5 perguntas |
| Fase 6 | 11-17 Mai | 7 dias | Deployment & Artigo | Repositório finalizado, artigo e dashboard publicado |

---

## Como Usar Este Projeto

### Pré-requisitos

- Python 3.9 ou superior
- Git
- VS Code (recomendado) ou outro editor
- Power BI Desktop (para visualizar o dashboard)

### Configuração do Ambiente

```bash
# Clonar o repositório
git clone https://github.com/waltrickme/impacto-geopolitica-energetica-portugal.git
cd impacto-geopolitica-energetica-portugal

# Criar ambiente virtual (opcional)
python -m venv venv
source venv/bin/activate  # Linux/Mac
venv\Scripts\activate     # Windows

# Instalar dependências
pip install -r "3. Data Preparation/requirements.txt"
```

### Executar os Scripts

Os scripts estão organizados por ordem numérica em `3. Data Preparation/scripts/`:

1. Execute os scripts de coleta (01-05)
2. Execute os notebooks de tratamento (06-12)

---

## Resultados Esperados

### Dashboard Interativo

- 7 páginas de visualizações
- Dados atualizados até março de 2026
- Filtros por período e setor
- Comparações com a média da UE

### Artigo Científico

- 8 ou mais seções com análise descritiva
- 9 figuras de alta resolução
- Referências completas a fontes oficiais
- Respostas documentadas às 5 perguntas originais

### Repositório GitHub

- Estrutura organizada e documentada
- Scripts replicáveis
- Bases de dados consolidadas
- Metodologia completa

---

## Autor

**Gustavo Waltrick**
- GitHub: [@waltrickme](https://github.com/waltrickme)
- Email: waltrickme@gmail.com

---

## Licença

Este projeto está sob a licença MIT. Veja o arquivo LICENSE para mais detalhes.

---

## Agradecimentos

- DGEG - Direção-Geral de Energia e Geologia
- ERSE - Entidade Reguladora dos Serviços Energéticos
- INE - Instituto Nacional de Estatística
- Eurostat - Serviço de Estatística da União Europeia
- Banco de Portugal
- REN - Redes Energéticas Nacionais
- ITER Portugal / Fusion for Energy

---

*Última atualização: Março 2026*
*Status: Fase 1 - Business Understanding em andamento*

---

## Badges de Status

| Fase | Status |
|------|--------|
| Business Understanding | Em andamento |
| Data Understanding | Não iniciado |
| Data Preparation | Não iniciado |
| Modeling & Dashboard | Não iniciado |
| Evaluation & Analysis | Não iniciado |
| Deployment & Artigo | Não iniciado |