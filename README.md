# People Analytics

## 📌 Descrição do Projeto
Este projeto consiste em uma análise exploratória de dados (EDA) aplicada à área de **People Analytics** (Recursos Humanos). O objetivo principal é investigar fatores relacionados ao atrito e rotatividade de funcionários (*Employee Attrition*), realizando o tratamento, codificação de variáveis categóricas e análise de correlação entre diferentes métricas corporativas, como satisfação no trabalho, renda mensal, tempo de empresa e horas extras.

## 🛠️ Tecnologias Utilizadas
* **Python 3**
* **Pandas**: Manipulação, limpeza e *One-Hot Encoding* dos dados.
* **Seaborn & Matplotlib**: Visualização de dados e geração de mapa de calor (*Heatmap*) para matriz de correlação.
* **Jupyter Notebook / Google Colab**: Ambiente de desenvolvimento e execução.

## 📂 Estrutura do Projeto
* `People_Analytics.ipynb`: Notebook contendo o fluxo de limpeza de dados, verificação de duplicatas/nulos, transformação de variáveis categóricas em binárias e análise de correlação.
* `HR-Employee-Attrition.csv`: Base de dados utilizada na análise (necessária para execução local).
* `requirements.txt`: Lista de dependências do projeto.

## 🚀 Como Executar o Projeto
1. Clone este repositório:
   ```bash
   git clone <url-do-seu-repositorio>
   ```
2. Instale as dependências necessárias:
   ```bash
   pip install -r requirements.txt
   ```
3. Certifique-se de que o arquivo `HR-Employee-Attrition.csv` esteja no diretório correto (ajuste o caminho no código, caso não esteja rodando no Google Colab).
4. Abra o Jupyter Notebook e execute as células:
   ```bash
   jupyter notebook
   ```
````[cite: 45]

---

### 3. Arquivo `requirements.txt`

```text
pandas
seaborn
matplotlib
jupyter
notebook
```[cite: 45]

---

### 4. Arquivo `.gitignore`

```text
# Ambientes Virtuais
venv/
env/
.venv/
ENV/

# Arquivos temporários do Python
__pycache__/
*.py[cod]
*$py.class
*.so

# Checkpoints do Jupyter Notebook
.ipynb_checkpoints/

# Arquivos de Sistema Operacional
.DS_Store
Thumbs.db

# Dados sensíveis ou locais (opcional)
*.csv
.env
```
