
<!-- Âncora do Ínicio do arquivo -->
## <a id="inicio"></a>
---

<p align="center">
<img src="imgs/02.png" width="50%" height="50%" alt="Modelagem Dimensional">
<br><sub>imagem gerada via gemini</sub>
</p>



## 🔌 1. Fontes de Dados (Sources)
O pipeline inicia com a ingestão de múltiplos sistemas operacionais heterogêneos:

* **ERP:** Dados transacionais do core do negócio (faturamento, estoque, financeiro).
* **CRM:** Dados de relacionamento com clientes (leads, oportunidades, interações).
* **APIs:** Integrações em nuvem e consumo de microsserviços em tempo real.
* **Arquivos:** Cargas descentralizadas e relatórios estruturados/semiestruturados (`.txt`, `.xml`, `.xlsx`, etc.).

---

## 🗄️ 2. Camada de Stage (Staging Area)
* **Função (E - Extract):** Os dados brutos das fontes são extraídos e copiados fielmente para a área de Stage.
* **Características:** 
  * Camada temporária ou de passagem.
  * Mantém o formato original da fonte para evitar sobrecarga nos sistemas transacionais.
  * Não possui regras de negócio aplicadas ainda.

---

## ⚙️ 3. Data Pipelines (T - Transform)
Os dados da Stage entram nos fluxos de processamento (orquestrados por ferramentas de pipeline) onde ocorre a **Transformação**:

* **Limpeza:** Tratamento de valores nulos, duplicados e inconsistentes.
* **Padronização:** Formatação de datas, strings e conversão de tipos de dados.
* **Enriquecimento:** Cruzamento de tabelas e aplicação de regras de negócio.

---

## 💾 4. Armazenamento e Destinos (L - Load)
Após a transformação, os dados são carregados em estruturas específicas para diferentes propósitos:

### A. Data Warehouse (DW)
* **Objetivo:** Analytics de alta performance com dados estruturados.
* **Estrutura:** Modelagem dimensional (Tabelas Fato e Dimensão) otimizada para consultas SQL.

### B. Data Lake / NRT / Sandbox
* **Objetivo:** Repositório flexível para grandes volumes de dados brutos ou semiestruturados.
* **NRT (Near Real-Time):** Dados atualizados quase em tempo real para tomada de decisão ágil.
* **Sandbox:** Ambientes isolados e seguros para cientistas de dados realizarem experimentações.

---

## 📊 5. Camada de Consumo (Consumption)
O destino final da informação estruturada atende a duas vertentes do negócio:

* **Visualização Analítica:** Dashboards automatizados (Power BI, Tableau) e relatórios operacionais (planilhas) para gestores e tomadores de decisão.
* **Análise Avançada e Desenvolvimento:** Cientistas, engenheiros e desenvolvedores de dados consumindo dados diretamente via código para Machine Learning ou novos produtos digitais.