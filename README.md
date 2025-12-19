# Clusterização de Consumo de Energia

Este projeto utiliza técnicas de Machine Learning para agrupar clientes de acordo com o consumo de energia elétrica, utilizando dados públicos do UCI Machine Learning Repository.

## Descrição
O objetivo é identificar padrões de consumo e segmentar clientes com base em características similares, utilizando algoritmos de clusterização (K-Means) e redução de dimensionalidade (PCA).

## Estrutura do Projeto
- `Clusterizacao.ipynb`: Notebook principal com todo o fluxo de análise, pré-processamento, clusterização e visualização dos resultados.
- `consumo_energia.txt`: Arquivo de dados de consumo de energia.
- `requirements.txt`: Lista de dependências Python necessárias para executar o notebook.


## Como Executar
1. Instale as dependências:
   ```bash
   pip install -r requirements.txt
   ```
2. Descompacte o arquivo `consumo_energia.zip` para obter `consumo_energia.txt` na mesma pasta do notebook.
3. Abra o notebook `Clusterizacao.ipynb` em um ambiente Jupyter.
4. Execute as células sequencialmente.

## Fonte dos Dados
- [UCI Machine Learning Repository - Individual household electric power consumption](https://archive.ics.uci.edu/ml/datasets/Individual+household+electric+power+consumption)

## Principais Bibliotecas Utilizadas
- pandas
- numpy
- matplotlib
- scikit-learn
- scipy

## Autor
- Projeto acadêmico para fins de estudo e demonstração de técnicas de clusterização.
