# Avaliação Final: Engenharia de Big Data

Repositório dedicado à entrega da Avaliação Final da disciplina de Big Data do curso de [Inserir seu curso] na faculdade **IDP - Asa Norte**.

Este projeto explora o ciclo de vida de dados em grande escala, cobrindo desde a análise comparativa de performance de formatos de arquivo até a implementação de pipelines automatizados.

## 🛠 Tecnologias Utilizadas

* **Apache Spark:** Processamento distribuído e transformação de dados.
* **Apache Airflow:** Orquestração de workflows e automação de pipelines.
* **MinIO:** Armazenamento de objetos (Data Lake local).
* **Formatos de Dados:** Comparação técnica entre CSV, JSON, Parquet, Avro e ORC.

## 📂 Estrutura do Projeto

* `avaliacao_questoes_1_2_3.ipynb`: Notebook Jupyter contendo a análise exploratória, tratamento de dados e comparação de performance de I/O.
* `pipeline_bns/`: Scripts de produção e as DAGs (Directed Acyclic Graphs) utilizadas para a orquestração do pipeline de qualidade do ar.
* `RELATORIOBIGDATA.pdf`: Relatório técnico detalhado com as evidências de execução, arquitetura do pipeline e conclusões sobre o projeto.

## 🚀 Destaques Técnicos

1. **Análise de Performance:** Comparativo entre formatos de armazenamento visando eficiência de escrita, leitura e ocupação de espaço em disco.
2. **Orquestração de Pipeline:** Automação de tarefas (Produtor -> Processamento Spark -> Armazenamento no MinIO) utilizando Airflow para garantir a integridade e rastreabilidade dos dados.

---

**Autora:** Alicya Mikaelle Ferreira Zeferino
**Instituição:** IDP - Asa Norte
**Data:** Junho/2026
