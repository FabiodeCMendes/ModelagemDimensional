<!-- Âncora do Ínicio do arquivo -->
## <a id="inicio"></a>
<p align="center">
<img src="imgs/01.webp" width="30%" height="30%" alt="Modelagem Dimensional">
</p>
       
# Modelagem Dimensional

# Introdução à Modelagem Dimensional

A **Modelagem Dimensional** é uma técnica de design de banco de dados utilizada para estruturar data warehouses e data marts. 
**Principal Objetivo** é **otimizar a velocidade de consulta** e facilitar a leitura dos dados por usuários de negócios e ferramentas de Business Intelligence (BI).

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

