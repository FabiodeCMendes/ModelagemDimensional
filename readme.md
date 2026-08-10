
<!-- Âncora do Ínicio do arquivo -->
## <a id="inicio"></a>
<p align="center">
<img src="imgs/01.webp" width="30%" height="30%" alt="Modelagem Dimensional">
</p>
       
# Modelagem Dimensional

<p align="center">
<img src="imgs/03.png" width="50%" height="50%" alt="Modelagem Dimensional">
<br><sub>imagem gerada via gemini</sub>
</p>

# Introdução à Modelagem Dimensional

A **Modelagem Dimensional** é uma técnica de design de banco de dados utilizada para estruturar data warehouses e data marts. 
**Principal Objetivo** é **otimizar a velocidade de consulta** e facilitar a leitura dos dados por usuários de negócios e ferramentas de Business Intelligence (BI).

# Conceitos Fundamentais

* **Tabela Fato**: Guarda os números e as medidas do negócio. Exemplos: valor da venda, quantidade de itens, tempo de atendimento.
* **Tabela Dimensão**: Guarda o contexto descritivo dos dados. Exemplos: nome do produto, categoria, data da venda, local da loja.
* **Visão Multidimensional**: É o conceito lógico de enxergar os dados como um "cubo", onde cada eixo representa uma dimensão de análise (ex: tempo, produto e região) cruzada com as medidas da fato.

---

## 🏗️ Estrutura Básica

A arquitetura baseia-se na divisão dos dados em dois tipos de tabelas:

### 1. Tabela Fato
Centraliza as métricas quantitativas de um evento de negócio.
* **O que contém:** Medidas numéricas (fatos) e chaves estrangeiras ($FKs$).
* **Características:** Cresce rapidamente em volume de linhas; responde à pergunta *"Quanto?"*.
* **Exemplos:** Valor da venda, quantidade de itens vendidos, margem de lucro.

### 2. Tabelas Dimensão
Cercam a tabela fato para fornecer o contexto descritivo do evento.
* **O que contém:** Atributos textuais e uma chave primária ($PK$).
* **Características:** Menor volume de linhas; responde às perguntas *"Quem, O quê, Onde, Quando, Por quê"*.
* **Exemplos:** Nome do cliente, categoria do produto, data da compra, localização da loja.

---

## 🔀 Modelos de Arquitetura (Schemas)

* **Star Schema (Esquema Estrela):** As dimensões conectam-se diretamente à tabela fato. Não há normalização nas dimensões. É o modelo mais rápido e simples.
* **Snowflake Schema (Floco de Neve):** As dimensões são normalizadas e divididas em sub-tabelas. Reduz a redundância, mas aumenta a complexidade das consultas ($JOINs$).

---

## 🚀 Principais Vantagens

* **Desempenho elevado:** Consultas rápidas devido ao menor número de junções de tabelas.
* **Intuição de negócio:** Estrutura fácil de entender por perfis não técnicos.
* **Flexibilidade de análise:** Permite filtrar, agrupar e explorar dados por múltiplos ângulos facilmente.

---
# 🛡️ Governança e Qualidade na Modelagem Dimensional
Os pilares de **Governança de Dados**.   
Eles garantem que o modelo dimensional (Fato e Dimensões) seja confiável, auditável e fácil de compreender pelos usuários de negócios.

---

## 📘 1. Dicionário de Dados
É o **catálogo técnico** ou a documentação central do repositório analítico. Ele atua como o manual de instruções do Data Warehouse.

*   **Objetivo:** Eliminar ambiguidades sobre o significado das colunas e tabelas.
*   **O que documenta:**
    *   O nome físico e lógico de cada tabela e coluna.
    *   O tipo de dado (ex: `INT`, `VARCHAR`, `DECIMAL`).
    *   A identificação das Chaves Surrogadas ($SK$) e Chaves Estrangeiras ($FK$).
    *   A descrição clara do conceito de negócio (ex: *"A coluna `Valor_Liquido` já deduz os impostos e o valor do frete"*).


DER - Dicionário de dados
<p align="center">
<img src="imgs/der.jpg" width="30%" height="30%" alt="Modelagem Dimensional">
<br><sub>DER - Dicionário de dados</sub>
</p>
      


---

## ✅ 2. Qualidade de Dados nas Dimensões
É o conjunto de **regras de validação e limpeza** aplicadas durante a transformação dos dados ($T$). Dimensões com dados corrompidos geram relatórios e decisões de negócios erradas.

*   **Objetivo:** Garantir a consistência, integridade e padronização dos atributos descritivos.
*   **Ações Comuns no Pipeline:**
    *   **Tratamento de Nulos:** Substituir valores vazios por padrões (ex: `000.000.000-00` para CPF ausente ou `'NÃO INFORMADO'` para cidades).
    *   **Deduplicação:** Unificar registros duplicados gerados por erros operacionais nos sistemas de origem.
    *   **Padronização:** Converter textos para caixa alta, remover espaços extras e padronizar formatos de data e telefone.

---

## 🔀 3. Linhagem de Dados até a Fato (Data Lineage)
É o **mapa do ciclo de vida do dado**, demonstrando visualmente a jornada completa da informação desde a sua origem até o momento em que é consolidada na tabela Fato.

*   **Objetivo:** Fornecer rastreabilidade total para auditorias e manutenções do pipeline.
*   **O que ele responde:**
    *   *"De qual tabela do ERP/CRM veio este dado?"*
    *   *"Quais cálculos e transformações matemáticas foram aplicados a essa métrica na área de Stage?"*
    *   *"Se alterarmos o formato de um arquivo de origem hoje, quais relatórios de BI serão impactados?"*

<p align="center">
<img src="imgs/04.png" width="50%" height="50%" alt="Modelagem Dimensional">
<br><sub>imagem gerada via gemini</sub>
</p>



#### Referências:

https://learn.microsoft.com/pt-br/fabric/data-warehouse/dimensional-modeling-overview  
https://medium.com/@habbema/modelagem-dimensional-na-pr%C3%A1tica-f7d1eaa7eb38  

https://pt.wikipedia.org/wiki/Ralph_Kimball
https://pt.wikipedia.org/wiki/Modelagem_dimensional
https://pt.wikipedia.org/wiki/Modelagem_multidimensional


Granularidade de Dados - O que você precisa saber
https://www.youtube.com/watch?v=nzHIAmypsAM