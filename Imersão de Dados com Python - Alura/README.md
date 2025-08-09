# 📊 Dashboard de Análise de Salários na Área de Dados

Um dashboard interativo desenvolvido em Python com Streamlit para análise e visualização de dados salariais na área de dados e tecnologia.

## 🎯 Sobre o Projeto

Este projeto foi desenvolvido durante a **Imersão de Dados com Python - Alura** e tem como objetivo fornecer insights sobre o mercado de trabalho na área de dados, permitindo análises detalhadas de salários, cargos, tipos de contrato e distribuição geográfica.

## ✨ Funcionalidades

- **📈 Métricas Principais**: Visualização de KPIs como salário médio, salário máximo, total de registros e cargo mais frequente
- **🔍 Filtros Interativos**: Filtragem por ano, senioridade, tipo de contrato e tamanho da empresa
- **📊 Visualizações Dinâmicas**:
  - Top 10 cargos por salário médio
  - Distribuição de salários anuais
  - Proporção dos tipos de trabalho (remoto/presencial/híbrido)
  - Mapa mundial com salários médios de Cientistas de Dados por país
- **📋 Tabela Detalhada**: Visualização completa dos dados filtrados

## 🛠️ Tecnologias Utilizadas

- **Python 3.x**
- **Pandas** - Manipulação e análise de dados
- **Plotly** - Visualizações interativas

## 📋 Pré-requisitos

- Python 3.7 ou superior
- pip (gerenciador de pacotes do Python)

## 🚀 Como Executar

1. **Clone o repositório**
   ```bash
   git clone https://github.com/seu-usuario/dashboard-salarios-dados.git
   cd dashboard-salarios-dados
   ```

2. **Instale as dependências**
   ```bash
   pip install -r requirements.txt
   ```

3. **Execute a aplicação**
   ```bash
   streamlit run app.py
   ```

## 📊 Fonte dos Dados

Os dados utilizados são provenientes de uma base de dados sobre salários na área de tecnologia e dados, disponibilizada durante a Imersão de Dados da Alura. O dataset contém informações sobre:

- Salários anuais em USD
- Cargos na área de dados
- Níveis de senioridade
- Tipos de contrato
- Tamanho das empresas
- Localização geográfica
- Modalidade de trabalho (remoto/presencial/híbrido)

## 🔧 Estrutura do Projeto

```
📁 Imersão de Dados com Python - Alura/
├── 📄 app.py                    # Aplicação principal do Streamlit
├── 📄 requirements.txt          # Dependências do projeto
├── 📄 df-imersãoAlura.csv      # Dataset local (backup)
└── 📄 README.md                # Documentação do projeto
```

## 📱 Interface do Dashboard

O dashboard possui uma interface intuitiva organizada em:

### Barra Lateral
- **Filtros interativos** para refinar a análise
- Filtros por ano, senioridade, tipo de contrato e tamanho da empresa

### Área Principal
- **Métricas resumidas** em cards informativos
- **Gráficos interativos** com diferentes visualizações
- **Tabela detalhada** com os dados filtrados

## 👤 Autor

**Marcos** - Desenvolvido durante a Imersão de Dados com Python - Alura

---

## 🙏 Agradecimentos

- **Alura** pela excelente Imersão de Dados com Python
- Comunidade Python e Streamlit pela documentação e recursos
- Contribuidores do dataset utilizado

---