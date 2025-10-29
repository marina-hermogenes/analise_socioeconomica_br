# 📊 Projeto Zetta Lab – Desafio I: Ciência e Governança de Dados

## Contextualização
O Brasil, por suas dimensões continentais e diversidade social, econômica e ambiental, apresenta diferentes impactos socioeconômicos em suas regiões. Fatores como educação, saúde, segurança pública, economia e meio ambiente influenciam diretamente o bem-estar da população e a produtividade regional.

Este projeto tem como objetivo explorar e analisar dados socioeconômicos brasileiros, visando identificar padrões, desigualdades regionais e potenciais insights para políticas públicas mais eficazes.

## 🎯 Objetivo
Avaliar e visualizar os fatores que mais impactam a sociedade brasileira, por meio da análise de dados socioeconômicos, com foco em pobreza e indicadores econômicos.

## 🗂 Conjunto de Dados
As bases de dados foram obtidas do [Kaggle](https://www.kaggle.com/) e incluem informações sobre:

- **Economia (economy_brazil.xlsx):** PIB, IDHM, população e outras métricas econômicas por município.  
- **Pobreza (poverty_brazil.xlsx):** Características da população como gênero, idade, educação, trabalho, área urbana e situação de pobreza.  

As bases foram tratadas para remoção de inconsistências, padronização de nomes de colunas e conversão de tipos numéricos.

## Estrutura do Projeto

O projeto está organizado em três notebooks Jupyter:

1. 🧹 **01_coleta_limpeza.ipynb**  
   - Importação de bibliotecas.  
   - Leitura das bases de dados.  
   - Limpeza e padronização das colunas.  
   - Conversão de tipos numéricos e criação de novas colunas (ex.: PIB per capita).  
   - Salva as bases tratadas para uso posterior.

2. 🔎 **02_exploracao_visualizacao.ipynb**  
   - Análise exploratória da base de pobreza (distribuição por gênero, educação, idade, etc.).  
   - Análise exploratória da base econômica (distribuição de PIB, IDHM, PIB per capita e correlações).  
   - Visualizações gerais que ajudam a compreender padrões de desigualdade e desenvolvimento.

3. 📍 **03_insights_regionais.ipynb**  
   - Análises comparativas por região do Brasil.  
   - Visualizações que evidenciam desigualdades regionais em termos de pobreza, PIB, PIB per capita e IDHM.  
   - Insights sobre regiões prioritárias para políticas públicas.

## Principais Insights

- A pobreza é mais frequente entre mulheres e pessoas não brancas, concentrando-se em áreas urbanas com menor nível de escolaridade.  
- As regiões Sul e Sudeste apresentam maior PIB e IDHM, enquanto Norte e Nordeste apresentam valores mais baixos, indicando desigualdade regional.  
- Algumas regiões com menor população, como Centro-Oeste, apresentam PIB per capita relativamente alto, mesmo que o PIB total seja menor.  
- Há forte correlação positiva entre PIB e IDHM, sugerindo que desenvolvimento econômico e humano estão relacionados.

## Como Reproduzir

1. Clonar este repositório.  
2. Instalar as dependências do Python: `pandas`, `numpy`, `matplotlib`, `seaborn`, `openpyxl`.  
3. Executar os notebooks na ordem:  
   1. `01_coleta_limpeza.ipynb`  
   2. `02_exploracao_visualizacao.ipynb`  
   3. `03_insights_regionais.ipynb`  

## 📂 Estrutura de Pastas

project/
│
├─ data/
│ ├─ raw/ # Bases originais baixadas do Kaggle
│ └─ processed/ # Bases limpas e tratadas
│
├─ notebooks/
│ ├─ 01_coleta_limpeza.ipynb
│ ├─ 02_exploracao_visualizacao.ipynb
│ └─ 03_insights_regionais.ipynb
│
└─ README.md


## Observações

- Todo o código está comentado para facilitar a compreensão.  
- As análises podem ser reproduzidas utilizando as bases limpas na pasta `data/processed`.  
- As visualizações permitem identificar padrões e desigualdades regionais relevantes para a formulação de políticas públicas.

- Desenvolvido por Marina H. Siqueira.


