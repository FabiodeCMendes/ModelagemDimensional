<!-- Âncora do Ínicio do arquivo -->
## <a id="inicio"></a>

# Detalhamento de Modelagem de Dados Dimensional (Star Schema)

A camada de **Transformação (T)** e carga no **Data Warehouse (DW)** estrutura os dados brutos no formato **Star Schema (Esquema Estrela)**. Esta abordagem separa as métricas de negócio dos seus contextos descritivos para garantir a máxima performance analítica.

---

## 🏛️ Anatomia do Modelo Estrela

O modelo é composto por uma tabela central cercada por tabelas de contexto, interligadas por chaves de relacionamento:

### 1. Centro: Tabela Fato (`FATO_VENDAS`)
Armazena as métricas quantitativas geradas pelo evento de negócio (as transações) e as chaves estrangeiras.
* **Chaves de Conexão ($FKs$):** `SK_Tempo`, `SK_Cliente`, `SK_Produto`, `SK_Localizacao`.
* **Métricas / Medidas:** Valores numéricos agregáveis que respondem a *"Quanto?"*.
  * `Quantidade_Itens`: Volume físico vendido.
  * `Valor_Total`: Faturamento bruto da transação.
  * `Valor_Desconto`: Abatimento aplicado.

### 2. Periferia: Tabelas Dimensão
Fornecem os atributos textuais necessários para filtrar, agrupar e rotular as métricas da fato.

* **📅 Dimensão Tempo (`DIM_TEMPO`)**
  * *Contexto:* Define a granularidade temporal do evento.
  * *Atributos:* `Data_Real`, `Dia_Semana`, `Nome_Mes`, `Trimestre`, `Ano`.

* **👤 Dimensão Cliente (`DIM_CLIENTE`)**
  * *Contexto:* Identifica o perfil do consumidor envolvido na compra.
  * *Atributos:* `Nome_Cliente`, `CPF`, `Faixa_Etaria`, `Segmento_Mercado`.

* **📦 Dimensão Produto (`DIM_PRODUTO`)**
  * *Contexto:* Caracteriza o item ou serviço comercializado.
  * *Atributos:* `Nome_Produto`, `Categoria`, `Subcategoria`, `Marca`, `Preco_Custo`.

* **📍 Dimensão Localização (`DIM_LOCALIZACAO`)**
  * *Contexto:* Mapeia o canal ou ponto de venda geográfico.
  * *Atributos:* `Nome_Loja`, `Bairro`, `Cidade`, `Estado`, `Regiao`.

---

## ⚙️ Boas Práticas Implementadas

* **Chaves Surrogadas ($SK$):** Uso de chaves primárias sequenciais e numéricas internas do DW (`SK_`) em vez de chaves naturais (`IDs` operacionais do ERP/CRM). Isso isola o DW de mudanças nos sistemas de origem.
* **Desnormalização:** As dimensões são intencionalmente achatadas (sem divisões em sub-tabelas) para eliminar a necessidade de múltiplos $JOINs$, priorizando a velocidade da consulta em detrimento do espaço em disco.




---
🧠 Regras Essenciais Aplicadas neste Detalhamento:Chaves Surrogadas (SK_): Chaves primárias inteiras e sequenciais criadas no Data Warehouse para as Dimensões, evitando o uso das chaves naturais (IDs mutáveis) dos sistemas de origem.Tabela Fato Centralizada: Focada estritamente nas métricas numéricas agregáveis do evento (O que aconteceu?) e nas chaves de amarração de contexto.Dimensões Desnormalizadas: Dados limpos e propositalmente redundantes (Quem, Onde, Quando) agrupados em uma única tabela por assunto para eliminar junções complexas (\(JOINs\)) e acelerar suas consultas de BI.Para complementar a sua apresentação, você gostaria de receber:O script em código SQL (DDL) para gerar esse banco de dados estrela?Um exemplo de relatório analisando os dados cruzados dessa estrutura?Uma explicação sobre como as tabelas se dividiriam no modelo Floco de Neve (Snowflake)?

graph TD
    %% Estilos do Diagrama Clean (Fundo Branco)
    classDef fato fill:#FFFFFF,stroke:#E63946,stroke-width:3px,color:#000000;
    classDef dim fill:#FFFFFF,stroke:#457B9D,stroke-width:2px,color:#000000;
    classDef title fill:#F1FAEE,stroke:#1D3557,stroke-width:2px,color:#000000;

    %% Elemento Central (Fato)
    Fato["📊 FATO_VENDAS<br>--------------------<br>🔑 SK_Data (FK)<br>🔑 SK_Cliente (FK)<br>🔑 SK_Produto (FK)<br>🔑 SK_Loja (FK)<br>🔢 Qtd_Itens<br>💵 Val_Total<br>📉 Val_Desconto"]
    class Fato fato;

    %% Elementos Periféricos (Dimensões - Star Schema)
    DimTempo["📅 DIM_TEMPO<br>--------------------<br>🔑 SK_Data (PK)<br>📆 Data_Real<br>✏️ Dia_Semana<br>✏️ Mes_Nome<br>✏️ Ano"]
    DimCliente["👤 DIM_CLIENTE<br>--------------------<br>🔑 SK_Cliente (PK)<br>✏️ Nome_Cliente<br>✏️ CPF<br>✏️ Faixa_Etaria<br>✏️ Cidade_Cliente"]
    DimProduto["📦 DIM_PRODUTO<br>--------------------<br>🔑 SK_Produto (PK)<br>✏️ Nome_Produto<br>✏️ Categoria<br>✏️ Marca<br>✏️ Preco_Custo"]
    DimLoja["🏪 DIM_LOJA<br>--------------------<br>🔑 SK_Loja (PK)<br>✏️ Nome_Loja<br>✏️ Regional<br>✏️ Cidade<br>✏️ Estado"]
    
    class DimTempo,DimCliente,DimProduto,DimLoja dim;

    %% Relacionamentos (1 para Muitos)
    DimTempo -->|"1 : N"| Fato
    DimCliente -->|"1 : N"| Fato
    DimProduto -->|"1 : N"| Fato
    DimLoja -->|"1 : N"| Fato

    %% Título Superior do Contexto
    Title[("ARQUITETURA DE MODELAGEM DIMENSIONAL (STAR SCHEMA)")]
    class Title title;


Explicar como tratar históricos dessas tabelas usando Slowly Changing Dimensions (SCD Type 2)?

