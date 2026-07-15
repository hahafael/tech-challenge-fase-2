<img width="1269" height="939" alt="image" src="https://github.com/user-attachments/assets/063b926b-bacd-4095-88be-fe3378dd5c6b" /># Tech Challenge – Fase 2
## Plataforma de Engenharia de Dados para Indicadores de Alfabetização

## 1. Objetivo

Este projeto apresenta o desenvolvimento de uma plataforma de Engenharia de Dados para integração, tratamento e disponibilização de indicadores públicos relacionados à alfabetização no Brasil.

A solução foi desenvolvida utilizando Apache Spark e Databricks, seguindo a arquitetura Medalhão (Bronze, Silver e Gold), com o objetivo de construir uma pipeline escalável capaz de transformar dados brutos em produtos analíticos prontos para consumo por gestores públicos, analistas de dados e futuras aplicações de Inteligência Artificial.

Além da implementação da arquitetura de dados, o projeto contempla uma simulação de ingestão em streaming, demonstrando como novas informações poderiam ser incorporadas continuamente à plataforma sem a necessidade de reprocessar toda a base histórica.

---

## 2. Contexto do Problema

O Ministério da Educação e demais órgãos responsáveis pelo acompanhamento das políticas públicas de alfabetização dependem de diferentes bases de dados para monitorar o desempenho dos municípios brasileiros e acompanhar o cumprimento das metas estabelecidas pelo programa **Compromisso Nacional Criança Alfabetizada**.

Embora essas informações estejam disponíveis publicamente, elas encontram-se distribuídas em diferentes conjuntos de dados, cada um representando uma visão específica do problema, como resultados por aluno, município, unidade federativa e metas de alfabetização.

Essa fragmentação dificulta o consumo das informações por gestores e equipes analíticas, que frequentemente precisam realizar integrações, tratamentos e consolidações antes de produzir qualquer análise.

Diante desse cenário, este projeto propõe a construção de uma plataforma capaz de organizar essas informações em diferentes camadas de processamento, garantindo qualidade, rastreabilidade e disponibilização de produtos de dados prontos para consumo.

---

## 3. Arquitetura da Solução

A solução foi estruturada utilizando a arquitetura Medalhão, separando claramente os dados em três níveis de maturidade: Bronze, Silver e Gold.
Cada camada possui responsabilidades bem definidas, permitindo desacoplar o processo de ingestão, tratamento e disponibilização dos dados.
Essa abordagem facilita a manutenção da plataforma, reduz retrabalho entre diferentes consumidores e permite que novos casos de uso sejam desenvolvidos sem alterar os dados originais.A figura abaixo exempliofica a arquitetura proposta da solução:


![image.png](27491c83-2e1a-47f8-a08a-c2f15a4e8ab3.png)
Ao longo do projeto foram implementadas quatro etapas principais:

- Ingestão Batch dos datasets públicos disponibilizados pela Base dos Dados;
- Tratamento, padronização e validação da qualidade das informações;
- Construção de produtos analíticos voltados ao acompanhamento dos indicadores de alfabetização;
- Simulação de ingestão contínua utilizando Spark Structured Streaming.

Essa arquitetura foi concebida para suportar tanto consultas analíticas quanto futuras evoluções para aplicações de Inteligência Artificial, mantendo uma separação clara entre dados operacionais e produtos analíticos.

# 4. Tecnologias Utilizafas

A solução foi desenvolvida utilizando tecnologias amplamente adotadas em projetos modernos de Engenharia de Dados, permitindo a construção de uma plataforma escalável, preparada para processamento distribuído, ingestão híbrida de dados e evolução futura para aplicações analíticas e de Inteligência Artificial.

| Tecnologia | Finalidade |
|------------|------------|
| **Databricks** | Plataforma utilizada para desenvolvimento da solução, processamento distribuído e gerenciamento do ambiente analítico. |
| **Apache Spark (PySpark)** | Motor responsável pela ingestão, transformação e processamento dos dados. |
| **Delta Lake** | Formato de armazenamento utilizado nas camadas Bronze, Silver e Gold, proporcionando maior desempenho, confiabilidade e integração nativa com o Databricks. |
| **Spark Structured Streaming** | Implementação da simulação de ingestão incremental de novos dados. |
| **GitHub** | Versionamento do projeto e documentação técnica. |
| **CSV** | Formato dos datasets públicos disponibilizados pela Base dos Dados. |

---

# 5. Principais Decisões Arquiteturais

Durante o desenvolvimento da solução foram tomadas decisões arquiteturais com foco em escalabilidade, organização da plataforma, reutilização dos dados e eficiência operacional.

## 5.1 - Arquitetura Medalhão

Foi adotada a arquitetura Medalhão por separar claramente os dados conforme seu nível de maturidade.

- **Bronze:** preservação dos dados exatamente como recebidos das fontes de origem;
- **Silver:** tratamento mínimo, padronização e validação da qualidade dos dados;
- **Gold:** construção de produtos de dados analíticos voltados ao consumo pelo negócio.

Essa separação reduz o acoplamento entre as etapas da pipeline, facilita a manutenção da solução e permite que novos casos de uso sejam desenvolvidos sem alterar os dados originais.

---

## 5.2 - Utilização do Delta Lake

Todas as tabelas produzidas durante a pipeline foram armazenadas em formato Delta Lake.

Essa decisão proporciona benefícios importantes para a solução, como:

- maior desempenho de leitura e escrita;
- maior confiabilidade durante operações de atualização;
- integração nativa com o ecossistema Databricjs;
- padronização do armazenamento em todas as camadas da arquitetura.

---

## 5.3 - Transformações mínimas na camada Silver

Seguindo as recomendações da própria Databricks para arquiteturas Medalhão, optou-se por aplicar apenas as transformações necessárias ("just enough transformations") para garantir qualidade, consistência e padronização dos dados na camada Silver.

Essa abordagem preserva a camada Silver como uma base reutilizável para diferentes consumidores e concentra as regras de negócio e a construção dos produtos analíticos na camada Gold, mantendo uma clara separação de responsabilidades entre as camadas da arquitetura.

**Referência:**

Databricks. *What is the Medallion Lakehouse Architecture?*

https://www.databricks.com/glossary/medallion-architecture

---

## 5.4 - Produtos de dados especializados

Ao invés de concentrar todas as análises em uma única tabela, optou-se por desenvolver diferentes produtos de dados na camada Gold, cada um voltado para um objetivo específico.

Foram disponibilizados datasets para:

- consolidação dos indicadores municipais de alfabetização;
- comparação entre metas e resultados observados;
- acompanhamento da evolução temporal dos indicadores.

Essa abordagem reduz a complexidade para os consumidores finais, melhora o desempenho de dashboards e facilita o reaproveitamento dos produtos analíticos por diferentes áreas da organização. Por exemplo, um time de ciencia de dados não perderia tempo e armazenamento com bases replicadas para realizar limpeza e/ou tratamerto destes dados visto que eles já estão disponibilizados.

---

## 5.5 - Preparação para processamento contínuo

Embora os datasets utilizados neste projeto sejam disponibilizados em lote, a arquitetura foi preparada para suportar ingestão incremental utilizando Spark Structured Streaming.

Essa decisão permite que novos conjuntos de dados sejam incorporados automaticamente à plataforma sem necessidade de reprocessar toda a base histórica, reduzindo o tempo de atualização das informações e preparando a solução para futuras integrações em tempo quase real.

---

## 5.6 - Considerações de FinOps

Algumas decisões arquiteturais também foram tomadas considerando eficiência operacional e otimização de custos computacionais.

Entre elas destacam-se:

- utilização da arquitetura Medalhão para evitar reprocessamentos desnecessários;
- construção de produtos agregados na camada Gold, reduzindo o processamento executado por ferramentas de BI;
- reutilização de produtos de dados já consolidados, como a utilização da Gold 1 na construção da Gold 3;
- utilização de processamento incremental na simulação de Streaming, evitando a reexecução completa da pipeline para cada atualização.

Essas decisões tornam a solução mais eficiente, escalável e preparada para crescimento futuro.

---

# 6. Pipeline de DadoS


A implementação foi organizada em notebooks independentes no Databricks, cada um responsável por uma etapa específica da pipeline de Engenharia de Dados.

Essa organização facilita a manutenção da solução, melhora a rastreabilidade do processamento e permite evolução independente de cada etapa da arquitetura.

## Estrutura da Pipeline

| Notebook | Objetivo | Entrada | Saída |
|----------|----------|----------|-------|
| **00_setup** | Preparação do ambiente Databricks | Workspace | Criação dos schemas Bronze, Silver, Gold e Quality |
| **01_bronze_batch** | Ingestão Batch dos datasets públicos | Arquivos CSV | Tabelas Delta na camada Bronze |
| **02_silver** | Tratamento, padronização e validação dos dados | Camada Bronze | Tabelas tratadas na camada Silver |
| **03_gold** | Construção dos produtos de dados analíticos | Camada Silver | Datasets analíticos na camada Gold |
| **04_streaming_simulado** | Simulação de ingestão contínua | Novos arquivos CSV | Atualizações incrementais na Bronze |
| **05_quality_checks** | Validação da qualidade da pipeline | Bronze, Silver e Gold | Relatório das verificações realizadas |

---

A implementação principal da solução é composta pelas etapas de preparação do ambiente, ingestão dos dados, tratamento das informações e construção dos produtos analíticos.

Além desse fluxo principal, foram desenvolvidas duas funcionalidades complementares:

- **Streaming Simulado**, demonstrando como novos dados podem ser incorporados continuamente à plataforma por meio do Spark Structured Streaming;
- **Quality Checks**, responsável por validar a qualidade e consistência dos dados produzidos ao longo da pipeline.
  
# 7. Implementação da Solução

A implementação da solução foi organizada conforme a arquitetura Medalhão proposta, separando claramente as etapas de ingestão, tratamento e disponibilização dos dados.

Cada etapa da pipeline foi desenvolvida em notebooks independentes no Databricks, facilitando manutenção, rastreabilidade e evolução da solução.

---

## Camada Bronze

Responsável pela ingestão Batch dos datasets públicos disponibilizados pela Base dos Dados, preservando os dados exatamente como recebidos das fontes oficiais em formato Delta.

**Principais operações implementadas:**

- `spark.read()` para ingestão dos arquivos CSV;
- `saveAsTable()` para criação das tabelas Delta;
- `mode("overwrite")` para atualização controlada das tabelas Bronze.


---

## Camada Silver

Responsável pelo tratamento mínimo ("just enough transformations"), incluindo padronização, validações de qualidade e consistência entre as entidades.

**Principais operações implementadas:**

- Data Profiling para identificação de valores nulos, duplicidades e tipos de dados;
- `dropDuplicates()` para remoção preventiva de registros duplicados;
- `trim()` para padronização de campos textuais;
- Validação de integridade referencial utilizando `left_anti join`;
- Inclusão de metadados de processamento para rastreabilidade.

Durante essa etapa também foram identificadas inconsistências presentes na própria base pública, preservadas por representarem características dos dados de origem e não da pipeline implementada.



---

## Camada Gold

Responsável pela construção dos produtos de dados analíticos utilizados pelos consumidores da plataforma.

Foram desenvolvidos três datasets:

- Indicador consolidado por município;
- Comparação entre metas e resultados;
- Evolução temporal dos indicadores.

**Principais operações implementadas:**

- `groupBy()` e funções de agregação (`avg`, `min`, `max`, `count`) para consolidação dos indicadores;
- `join()` para integração entre resultados e metas;
- Window Functions (`lag()`) para cálculo da evolução temporal dos indicadores;
- Cálculo de métricas derivadas, como gaps em relação às metas e classificação automática do status dos municípios.

Esses produtos foram estruturados para consumo por dashboards, análises estatísticas e futuras aplicações de Inteligência Artificial.

# 8. Simulação de Streaming

Além da ingestão Batch dos datasets históricos, a solução também foi preparada para suportar atualizações incrementais de dados utilizando o Spark Structured Streaming.

Para fins de demonstração, foi implementada uma simulação onde novos arquivos CSV são disponibilizados em uma pasta monitorada pelo Spark. Cada novo arquivo é automaticamente processado como um micro-batch e incorporado à camada Bronze em formato Delta.

Essa abordagem demonstra como a arquitetura pode evoluir para cenários em que novos indicadores educacionais sejam disponibilizados continuamente, reduzindo o tempo entre a publicação dos dados e sua disponibilidade para análise.

> **Inserir Figura — Simulação de Streaming**

---

# 9. Potencial para Aplicações de Inteligência Artificial

Embora o escopo deste projeto esteja concentrado na Engenharia de Dados, toda a arquitetura foi construída para disponibilizar uma camada Gold preparada para consumo por equipes de Analytics e Ciência de Dados.

Os produtos analíticos desenvolvidos permitem futuras aplicações como:

- previsão da evolução dos indicadores de alfabetização dos municípios;
- identificação de municípios com maior risco de não atingir as metas nacionais;
- análise de desigualdades educacionais entre municípios e estados;
- apoio à priorização de investimentos e políticas públicas baseadas em dados.

Em especial, o dataset de evolução temporal disponibiliza variáveis históricas que podem ser utilizadas como entrada para modelos preditivos, permitindo estimar o comportamento futuro dos indicadores municipais.

---

# 10. Estrutura do Repositório

O projeto foi organizado de forma a separar claramente código, documentação e arquivos auxiliares.

```
tech-challenge-fase2/

├── README.md
├── requirements.txt
│
├── notebooks/
│   ├── 00_setup.py
│   ├── 01_bronze_batch.py
│   ├── 02_silver.py
│   ├── 03_gold.py
│   ├── 04_streaming_simulado.py
│   └── 05_quality_checks.py
│
├── docs/
│   ├── Apresentacao.pdf
│   └── evidencias de implementacao/
│     ├── jobs_databricks.png
│     ├── raw_files_databricks.png
│
├── data/
│   └── exemplo_streaming.csv
│
└── video/
    └── apresentacao_stakeholders.mp4
```

Essa organização facilita a navegação pelo projeto e evidencia a separação entre implementação, documentação e materiais de apoio.

---

# 11. Como Executar

A reprodução da solução pode ser realizada seguindo a ordem de execução dos notebooks:

1. 00_setup
2. 01_bronze_batch
3. 02_silver
4. 03_gold
5. 04_streaming_simulado
6. 05_quality_checks

Todos os notebooks foram desenvolvidos no Databricks utilizando Apache Spark.

---

# 12. Orquestração da Pipeline

Além da implementação em notebooks independentes, a solução foi estruturada para execução automatizada utilizando Jobs do Databricks.

Essa abordagem permite orquestrar toda a pipeline, desde a ingestão dos dados até a geração dos produtos analíticos e execução dos monitoramentos de qualidade, facilitando futuras implantações em ambiente produtivo.

![jobs_databricks.png](c773643c-791c-44f1-ad88-1cb325c77d96.png)
# 13. Limitações e Evoluções Futuras

A implementação desenvolvida atende aos requisitos propostos pelo Tech Challenge. Entretanto, algumas evoluções podem ampliar ainda mais o potencial da solução.

Como possíveis melhorias futuras destacam-se:

- integração com serviços de mensageria, como Apache Kafka ou Azure Event Hubs;
- enriquecimento dos dados com bases do IBGE e outros indicadores socioeconômicos;
- desenvolvimento de dashboards interativos para acompanhamento dos indicadores;
- implementação de modelos preditivos de Machine Learning utilizando os datasets da camada Gold.

---

# 14. Conclusão

Este projeto apresentou o desenvolvimento de uma plataforma de Engenharia de Dados para integração, tratamento e disponibilização de indicadores públicos de alfabetização utilizando Apache Spark, Databricks e a arquitetura Medalhão.

Ao longo da implementação foram aplicadas boas práticas de organização dos dados, validação de qualidade, construção de produtos analíticos e simulação de ingestão contínua, resultando em uma solução escalável, preparada para apoiar análises estatísticas, dashboards e futuras aplicações de Inteligência Artificial.

Além de atender aos requisitos técnicos propostos pelo Tech Challenge, a solução foi concebida com foco em escalabilidade, reutilização dos dados e apoio à tomada de decisão baseada em evidências, alinhando conceitos modernos de Engenharia de Dados às necessidades de uma organização pública de análise educacional.
