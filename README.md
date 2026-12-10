# Household Education Distribution

## Project overview

Distribution of educational attainment across households.

## Research or development question

How does educational attainment vary by household characteristics?

## Objectives and proposed methodology

Use survey weights and compare attainment distributions across groups.

## Data and evidence

Source versions, access conditions, variable definitions and provenance must be recorded before analytical claims are made.

## Repository structure

The local laboratory baseline reserves `data/`, `src/`, `notebooks/`, `scripts/`, `tests/`, `docs/` and `reports/`. Existing project-specific directories may coexist. Empty directories may not appear in Git.

## Reproducibility and limitations

Execution instructions, dependencies, data availability and validation results require confirmation against the selected code revision. No new results or verified execution are claimed by this documentation update.

## Project status

Documented project scope — implementation and reproducibility not independently verified in this editorial pass.

## Licensing

Consult the applicable repository license and third-party data terms; this README grants no additional rights.

---

## Historical project documentation

The following material reproduces the previously published README in its original language. It records historical project descriptions, methods, reported results and execution instructions, not a new validation. Where it conflicts with the current overview, the discrepancy remains open for project-level review. Historical claims, links, commands and dependencies have not been independently verified.


# 📚 Household Education Distribution

[![Licença MIT](https://img.shields.io/badge/Licença-MIT-green)](https://pt.wikipedia.org/wiki/Licen%C3%A7a_MIT) 
[![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-blue)](https://www.python.org/downloads/)
[![Pandas 2.0+](https://img.shields.io/badge/Pandas-2.0%2B-red)](https://pandas.pydata.org/)

## 📌 Sumário
1. [Visão Geral](#-visão-geral)
2. [Indicadores Educacionais](#-indicadores-educacionais)
3. [Fontes de Dados](#-fontes-de-dados)  
4. [Metodologia](#-metodologia)
5. [Instalação](#-instalação)
6. [Como Usar](#-como-usar)
7. [Exemplos](#-exemplos)
8. [Estrutura do Projeto](#-estrutura-do-projeto)
9. [Contribuição](#-contribuição)
10. [Contato](#-contato)

---

## 🌐 Visão Geral

Análise multidimensional da escolaridade dos chefes de família que permite:

- 🎓 **Mapear desigualdades educacionais** por região
- 📈 **Identificar correlatos econômicos** da escolaridade
- 🏙️ **Comparar perfis urbanos vs rurais**
- 🕰️ **Analisar evolução temporal** (2010-2022)

**Aplicações:**
- Formulação de políticas educacionais
- Estudos de mobilidade social
- Planejamento de programas de qualificação
- Previsão de demanda por educação técnica/superior

---

## 📊 Indicadores Educacionais

### Níveis de Escolaridade
| Categoria | Anos de Estudo | Código IBGE |
|-----------|----------------|-------------|
| Sem instrução | 0 | 1 |
| Fundamental incompleto | 1-7 | 2 |
| Fundamental completo | 8 | 3 |
| Médio incompleto | 9-10 | 4 |
| Médio completo | 11 | 5 |
| Superior incompleto | 12-14 | 6 |
| Superior completo | 15+ | 7 |

### Métricas Calculadas
```python
from education_analysis import (
    calculate_education_gini,
    compute_years_of_schooling,
    education_lorenz_curve
)
```

---

## 📂 Fontes de Dados

| Fonte | Dados | Período | Acesso |
|-------|-------|---------|--------|
| Censo Demográfico (IBGE) | Escolaridade chefe família | 2010/2022 | FTP |
| PNAD Contínua | Educação e renda | Trimestral | API |
| RAIS | Escolaridade e emprego | Anual | MTE |
| Censo Escolar (INEP) | Oferta educacional | Anual | Download |

**Estrutura Básica:**
```python
import pandas as pd

df = pd.read_parquet('censo2022_escolaridade.parquet')
print(df['V0624'].value_counts(normalize=True))  # Código IBGE educação
```

---

## 🔍 Metodologia

1. **Padronização Classificatória**:
   - Conversão para anos equivalentes de estudo
   - Harmonização entre fontes (Censo/PNAD)

2. **Análise Espacial**:
   ```python
   gdf = gpd.GeoDataFrame(
       df, 
       geometry=gpd.points_from_xy(df['longitude'], df['latitude'])
   )
   ```

3. **Modelos Avançados**:
   - Regressão espacial da escolaridade
   - Clusterização de perfis educacionais

---

## ⚙️ Instalação

### Via pip
```bash
pip install household-education
```

### Ambiente Conda
```bash
conda create -n edu-analysis python=3.10
conda activate edu-analysis
pip install -r requirements.txt
```

### Dados de Exemplo
```bash
python -m education_analysis download_sample_data
```

---

## 🚀 Como Usar

### 1. Análise Descritiva Básica
```python
from education_analysis import EducationStats

stats = EducationStats('municipal')
report = stats.generate_report(
    state='SP',
    variables=['edu_mean', 'edu_gini']
)
```

### 2. Painel Interativo
```bash
streamlit run app/education_dashboard.py --server.port 8501
```

### 3. Linha de Comando
```bash
edu-analysis --nivel "municipal" --tema "distribuição" --formato html
```

---

## 🎓 Exemplos Práticos

### Caso 1: Correlação Escolaridade-Renda
```python
from education_analysis import plot_education_income

plot_education_income(
    macroregion='Nordeste',
    year=2022,
    save_path='correlacao_nes.png'
)
```

### Caso 2: Evolução Temporal
```python
trends = analyze_education_trends(
    locations=['SP', 'MG', 'RJ'],
    period=('2010', '2022')
)
```

---

## 🗂 Estrutura do Projeto

```
household-education/
├── data/
│   ├── raw/              # Microdados do Censo
│   ├── processed/        # Dados tratados
├── notebooks/
│   ├── 01-eda.ipynb      # Análise exploratória
├── education_analysis/
│   ├── preprocessing/    # Limpeza de dados
│   ├── analysis/         # Métricas educacionais
│   ├── visualization/    # Gráficos temáticos
├── docs/
│   ├── methodology.md    # Documentação técnica
└── Makefile
```

---

## 🤝 Contribuição

1. **Sugestões de Métricas**:
   ```python
   def calculate_education_deficit(df, min_years=11):
       """Calcula % abaixo da escolaridade mínima desejada"""
       return (df['years_of_schooling'] < min_years).mean()
   ```

2. **Padrões de Commit**:
   ```bash
   git commit -m "feat: add spatial autocorrelation analysis"
   ```

3. **Testes**:
   ```python
   pytest tests/test_education_metrics.py -v
   ```

---

## 📧 Contato

**Equipe de Pesquisa Educacional**  
[pesquisa.educacional@inep.gov.br](mailto:pesquisa.educacional@inep.gov.br)

**Suporte Técnico**  
[suporte.analise@ibge.gov.br](mailto:suporte.analise@ibge.gov.br)

**Acesso aos Dados**  
[![Portal IBGE](https://img.shields.io/badge/Dados_Censo-Acesse_Aqui-blue)](https://censo.ibge.gov.br)

---

💡 **Para Pesquisadores:**  
Baixe nosso paper metodológico:  
[📘 Educational Inequality in Brazil (2023)](docs/educational_inequality.pdf)

> **Nota Técnica:** Todos os dados seguem a classificação CINE-2011 (UNESCO).
```

### Destaques Específicos:

1. **Classificação Padronizada**: Adequação à CINE-2011 (UNESCO) e códigos IBGE
2. **Integração com Mercado de Trabalho**: Conexão com dados da RAIS/MTE
3. **Métricas Avançadas**: 
   - Índice de Gini educacional
   - Anos médios de estudo ponderados
4. **Foco em Políticas Públicas**:
   - Identificação de "desertos educacionais"
   - Análise de mobilidade intergeracional

### Para Implementação:

1. Baixar microdados do Censo Demográfico (IBGE)
2. Extrair variáveis específicas de educação (V0624, V0632, V0633)
3. Cruzar com dados socioeconômicos (renda, ocupação)
4. Implementar visualizações comparativas (mapas coropléticos)
