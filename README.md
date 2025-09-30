# ☕ Análise de Padrões de Consumo de Café – EDA & Storytelling

Este repositório contém uma análise exploratória de dados (EDA) e storytelling sobre os padrões de consumo de café, utilizando Python para identificar tendências horárias, diárias e mensais que podem orientar estratégias operacionais em cafeterias.

---

## 📋 Descrição do Projeto

O projeto tem como objetivo principal investigar **como os padrões de consumo de café variam ao longo do dia, da semana e dos meses**, identificando horários de pico previsíveis para otimização de estoque, gestão de equipe e estratégias de marketing.

### 🎯 Pergunta Geral
> Como os padrões de consumo de café variam ao longo do dia, da semana e dos meses? Existem horários de pico previsíveis que podem orientar estratégias operacionais?

### 💡 Hipótese
> O consumo de café não é homogêneo: espera-se concentração em horários específicos (manhã e tarde), maior movimento em dias úteis, queda nos finais de semana e sazonalidade mensal.

---

## 📁 Estrutura do Repositório

- `EDA_Storytelling_Python.ipynb` → Notebook principal com toda a análise
- `Coffe_sales.csv` → Dataset original (sem tratamento)
- `Coffe_sales_tratado3.csv` → Dataset tratado e preparado para análise

---

## 🔧 Processo de Exploração e Tratamento de Dados

### 1. **Carregamento e Inspeção Inicial**
- Carregamento do dataset `Coffe_sales_tratado3.csv`
- Uso de `head()`, `info()` e `describe()` para compreensão inicial dos dados

### 2. **Padronização e Limpeza**
- Padronização de nomes de colunas (minúsculas, sem espaços)
- Conversão de colunas de data/hora para o formato `datetime`
- Tratamento de valores nulos na coluna `time` utilizando `hour_of_day`
- Conversão de colunas objeto para string e remoção de espaços extras

### 3. **Criação de Features**
- Extração de ano, mês e dia da coluna de data
- Criação de colunas sazonais (`season`, `season_astro`)
- Reorganização de colunas para melhor visualização

### 4. **Verificação de Qualidade**
- Confirmação de ausência de valores nulos após tratamento
- Validação de tipos de dados adequados para análise

---

## 📊 Storytelling e Análise

### 🎭 Estrutura Narrativa

#### **Introdução**
> O consumo de café segue padrões previsíveis que podem guiar decisões estratégicas.

#### **Desenvolvimento**
- **Por Hora do Dia**: Picos claros às 10h (328 vendas) e 16h (278 vendas)
- **Por Dia da Semana**: Terça (572 vendas) e sexta (532 vendas) são os dias mais fortes
- **Por Mês**: Sazonalidade positiva em setembro/outubro e fevereiro

#### **Clímax**
> Domingo (419 vendas) e horários fora do padrão representam oportunidades de otimização.

#### **Conclusão**
> Estratégias de estoque, marketing e gestão de equipe devem considerar os picos horários e a queda nos finais de semana.

---

## 📈 Principais Insights

### ⏰ **Padrões Horários**
- **Pico Absoluto**: 10h (328 vendas)
- **Segundo Pico**: 16h (278 vendas)
- **Período Mais Fraco**: 6h (apenas 5 vendas)

### 📅 **Padrões Semanais**
- **Dias Fortes**: Terça (572) e Sexta (532)
- **Finais de Semana**: Queda significativa, especialmente domingo (419)

### 📆 **Sazonalidade Mensal**
- **Picos**: Setembro/Outubro 2024 e Fevereiro 2025
- **Crescimento**: Tendência positiva ao longo de 2024

---

## 🛠️ Tecnologias Utilizadas

- **Python 3.x**
- **Pandas** - Manipulação de dados
- **Matplotlib/Seaborn** - Visualizações
- **NumPy** - Cálculos numéricos

---

## 👥 Público-Alvo

- Donos de cafeterias
- Gestores de restaurantes
- Equipes de operação e logística
- Profissionais de marketing no setor de alimentação

---

## 🚀 Como Executar

1. Clone o repositório:
```bash
git clone https://github.com/seu-usuario/coffee-consumption-analysis.git
```

2. Instale as dependências:
```bash
pip install pandas matplotlib seaborn numpy
```

3. Execute o notebook Jupyter:
```bash
jupyter notebook EDA_Storytelling_Python.ipynb
```

---

## 📄 Licença

Este projeto é destinado para fins educacionais e analíticos.
