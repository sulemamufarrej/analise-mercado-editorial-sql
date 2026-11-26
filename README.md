# Análise de Mercado Editorial e Comportamento de Leitores com SQL

## Objetivo do Projeto
Extrair e analisar dados de uma base relacional do mercado editorial para compreender o catálogo de obras, o desempenho de autores e editoras e os padrões de avaliação e envolvimento dos leitores, apoiando a proposta de valor de uma aplicação voltada para leitura.

## Ferramentas e Bibliotecas
* **Linguagem e Consultas:** SQL (bases relacionais / PostgreSQL) e Python
* **Manipulação e Análise de Dados:** Pandas, NumPy, SQLAlchemy
* **Visualização de Dados:** Matplotlib, Seaborn

## Estrutura dos Dados
O estudo baseia-se nas tabelas da base relacional do projeto da TripleTen (dados originais omitidos do repositório por direitos de utilização, com todas as consultas, tabelas e gráficos preservados no notebook):

* **Catálogo e publicações:** registos de livros, títulos, editoras e autores associados.
* **Avaliações e interações:** classificações numéricas, revisões de leitores e métricas de participação/engajamento ao longo do tempo.

## Metodologia
1. **Extração via SQL:** Escrita de consultas estruturadas com junções (`JOIN`), agregações (`GROUP BY`), filtros e ordenações para consolidar métricas por obra, autor, editora e perfil de avaliação.
2. **Análise Exploratória e Validação em Python:** Importação dos resultados para análise exploratória, verificação de anomalias, distribuição de classificações e análise comparativa de volumes e médias.
3. **Interpretação para o Negócio:** Avaliação dos padrões encontrados para orientar funcionalidades, recomendações e posicionamento da aplicação editorial.

## Principais Conclusões e Recomendações
* Identificação das diferenças entre volume de publicações e qualidade/engajamento nas avaliações dos leitores.
* Recomendações práticas para destacar obras e autores com maior potencial de retenção e interesse do público.
