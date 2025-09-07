# Medical Data Visualizer 🩺

Este projeto utiliza Python para analisar e visualizar dados de exames médicos, explorando a relação entre doenças cardiovasculares, medidas corporais, marcadores sanguíneos e estilo de vida. O código processa os dados, adiciona novas métricas e gera dois tipos de visualizações: um gráfico de barras categórico e um mapa de calor de correlação.

Este é um dos projetos do currículo de *Data Analysis with Python* do **freeCodeCamp**.

---
## 📜 Funcionalidades

O script realiza as seguintes tarefas principais:

1.  **Carregamento e Pré-processamento de Dados:**
    * Lê os dados do arquivo `medical_examination.csv`.
    * Adiciona uma coluna **`overweight`** (sobrepeso) calculada a partir do IMC (Índice de Massa Corporal). Um valor `1` indica IMC > 25.
    * Normaliza as colunas **`cholesterol`** e **`gluc`** (glicose), onde `0` representa um valor normal e `1` representa um valor acima do normal.

2.  **Gráfico Categórico (`catplot.png`):**
    * Cria um gráfico de barras que mostra a contagem de variáveis categóricas (`cholesterol`, `gluc`, `smoke`, `alco`, `active`, `overweight`).
    * Os dados são divididos em dois painéis: um para pacientes **sem** doença cardiovascular (`cardio=0`) e outro para pacientes **com** a doença (`cardio=1`).

3.  **Mapa de Calor de Correlação (`heatmap.png`):**
    * Limpa os dados removendo entradas inválidas ou outliers (ex: pressão diastólica maior que a sistólica, altura e peso fora de percentis razoáveis).
    * Calcula a matriz de correlação entre todas as variáveis.
    * Gera um mapa de calor para visualizar facilmente quais variáveis estão mais correlacionadas entre si.

---
## 🔧 Pré-requisitos

Para executar este script, você precisa ter o Python instalado, juntamente com as seguintes bibliotecas:

* pandas
* matplotlib
* seaborn
* numpy

Você pode instalar todas as dependências com um único comando:
```bash
pip install pandas matplotlib seaborn numpy
```

---
## 🚀 Como Executar

1.  Certifique-se de que os seguintes arquivos estão na mesma pasta:
    * `medical_data_visualizer.py` (este código)
    * `medical_examination.csv` (o conjunto de dados)
    * `main.py` (o script executor do freeCodeCamp)
    * `test_module.py` (os testes do projeto)

2.  Abra o terminal na pasta do projeto e execute o script principal:
    ```bash
    python main.py
    ```