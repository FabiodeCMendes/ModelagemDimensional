# 🧬 Histórico com Slowly Changing Dimensions (SCD Type 2)

O **SCD Tipo 2 (SCD Type 2)** é uma técnica de modelagem dimensional usada para **preservar o histórico completo** das alterações nos atributos de uma dimensão. Em vez de sobrescrever o dado antigo, uma nova linha é inserida no banco de dados, permitindo rastrear o estado de uma entidade em qualquer momento do tempo.

---

## 🏗️ Colunas de Controle Histórico

Para implementar o SCD Tipo 2, toda tabela dimensão precisa de quatro colunas técnicas estruturais:

*   **Chave Surrogada ($SK$):** Garante a unicidade de cada versão do registro (ex: `SK_Cliente`).
*   **Data de Início (`Data_Inicio`):** Momento exato em que aquela versão se tornou válida.
*   **Data de Fim (`Data_Fim`):** Momento em que a versão expirou. Para registros ativos, usa-se uma data futura padrão (ex: `9999-12-31`).
*   **Indicador Atual (`Flag_Atual`):** Sinalizador booleano ou textual (`'Sim'/'Não'` ou `1/0`) para identificar o registro vigente.

---

## 📝 Exemplo Prático: Evolução Cadastral de Cliente

Imagine o cliente **Carlos Silva** (`ID_Cliente = A05` no CRM operacional). Ele residia em **São Paulo** e mudou-se para o **Rio de Janeiro** no dia 15/05/2026.

### Cenário 1: Estado Inicial (Carlos mora em SP)
Qualquer transação realizada na tabela fato até maio de 2026 será amarrada à chave `SK_Cliente = 101`.

| SK_Cliente | ID_Cliente | Nome | Cidade | Data_Inicio | Data_Fim | Flag_Atual |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **101** | A05 | Carlos Silva | São Paulo | 2024-01-01 | **9999-12-31** | **Sim** |

### Cenário 2: Após a Mudança de Cidade (15/05/2026)
O pipeline de dados encerra a vigência do registro antigo e abre uma nova linha com os dados atualizados.

| SK_Cliente | ID_Cliente | Nome | Cidade | Data_Inicio | Data_Fim | Flag_Atual |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **101** | A05 | Carlos Silva | São Paulo | 2024-01-01 | **2026-05-15** | **Não** |
| **142** | A05 | Carlos Silva | Rio de Janeiro | **2026-05-15** | **9999-12-31** | **Sim** |

---

## 🎯 Impacto no Business Intelligence (BI)

*   **Auditoria Retroativa Perfeita:** Consultas sobre o ano de 2025 manterão o faturamento atrelado a **São Paulo** (`SK 101`), refletindo a realidade da época.
*   **Análise de Tendência Atual:** Consultas do período vigente computarão as novas receitas para o **Rio de Janeiro** (`SK 142`).
*   **Importância da $SK$:** O exemplo valida por que a tabela fato nunca deve usar o ID natural (`A05`). Sem a chave surrogada, seria impossível o banco de dados discernir o contexto geográfico exato de cada venda.

---
# 📊 Tabela Comparativa: SCD Tipo 1 vs. Tipo 2 vs. Tipo 3

Cada tipo de **SCD (Slowly Changing Dimension)** atende a uma necessidade de negócio diferente, equilibrando a preservação do histórico de dados com a complexidade de armazenamento e consulta no Data Warehouse.

---

## 🔍 Tabela Comparativa Geral

| Característica | 🛠️ SCD Tipo 1 (Sobrescrever) | 🧬 SCD Tipo 2 (Nova Linha) | 📑 SCD Tipo 3 (Nova Coluna) |
| :--- | :--- | :--- | :--- |
| **Abordagem** | Sobrescreve o valor antigo diretamente na linha existente. | Insere uma nova linha com chaves e datas de controle técnico. | Adiciona uma coluna dedicada para guardar o valor imediatamente anterior. |
| **Preserva Histórico?**| **Não**. O passado é apagado. | **Sim**. Histórico completo e ilimitado de todas as alterações. | **Parcial**. Preserva apenas o estado atual e o anterior imediato. |
| **Impacto no Armazenamento**| Baixo. O número total de linhas da tabela não muda. | Alto. A tabela cresce a cada modificação nos atributos rastreados. | Baixo/Médio. Adiciona colunas fixas à estrutura da tabela. |
| **Complexidade SQL** | Muito simples (`UPDATE`). | Média/Alta (`MERGE`, gerenciamento de datas e chaves $SK$). | Simples (`UPDATE` deslocando o valor atual para a coluna anterior). |
| **Performance de BI** | Rápida (sem duplicidade ou JOINs complexos). | Requer filtros de data ou `Flag_Atual` nas consultas. | Rápida (permite comparar duas realidades na mesma linha). |

---

## 📝 Exemplo Prático Aplicado: Mudança de Cidade do Cliente

Considere o cenário onde o cliente **Carlos Silva** mudou-se de **São Paulo** para o **Rio de Janeiro**. Veja como cada tipo armazena essa informação:

### 1. Aplicando SCD Tipo 1
O registro antigo deixa de existir. Se você rodar um relatório de vendas do ano passado, parecerá que o Carlos comprou morando no Rio de Janeiro.
```sql
-- Resultado na Tabela Dimensão:

| ID_Cliente | Nome         | Cidade         |
| :---       | :---         | :---           |
| A05        | Carlos Silva | Rio de Janeiro |
```

### 2. Aplicando SCD Tipo 2
O histórico é preservado perfeitamente no tempo através de chaves substitutas (`SK`) e vigências (`Data_Inicio`/`Data_Fim`).
```sql
-- Resultado na Tabela Dimensão:

| SK_Cliente | ID_Cliente | Nome         | Cidade         | Flag_Atual |
| :---       | :---       | :---         | :---           | :---       |
| 101        | A05        | Carlos Silva | São Paulo      | Não        |
| 142        | A05        | Carlos Silva | Rio de Janeiro | Sim        |
```

### 3. Aplicando SCD Tipo 3
É possível analisar o comportamento do cliente sob duas perspectivas simultâneas (o estado atual e o imediatamente anterior).
```sql
-- Resultado na Tabela Dimensão:

| ID_Cliente | Nome         | Cidade_Atual   | Cidade_Anterior |
| :---       | :---         | :---           | :---            |
| A05        | Carlos Silva | Rio de Janeiro | São Paulo       |
```

---

## 🎯 Quando escolher cada um?

*   **Escolha SCD Tipo 1 se:** A alteração for a correção de um erro de digitação (ex: corrigir um sobrenome errado) ou se o negócio não tiver nenhuma necessidade de rastrear o passado daquele atributo.
*   **Escolha SCD Tipo 2 se:** Você precisa de relatórios retroativos e auditorias financeiras impecáveis (ex: faturamento por região geográfica, evolução de categorias de produto). **É o padrão mais utilizado em BI.**
*   **Escolha SCD Tipo 3 se:** Você precisa fazer análises comparativas do tipo "Antes vs. Depois" na mesma linha ou se precisa reclassificar fatos antigos sob a ótica de uma estrutura organizacional anterior (ex: metas de vendas de territórios antigos vs. novos).
