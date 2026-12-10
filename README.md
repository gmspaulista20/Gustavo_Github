# Gustavo Santos Pereira | Análise de Dados e Business Intelligence

Analista de dados com mais de 10 anos em Supply Chain, varejo, logística e Trade Marketing, no Brasil e na Austrália. Trabalho com Power BI, SQL, Excel, Node.js e GitHub.

LinkedIn: https://www.linkedin.com/in/gsp10

## Projeto: Case Sephora Brasil (Power BI)

Estudo de caso em Power BI sobre estoque, vendas, recebimento e disponibilidade de produtos. Os dados do case são fictícios, fornecidos para o exercício, e não representam números reais da empresa.

### O que há neste repositório

- Sephora_Brasil_Case_v2.pptx: apresentação com as conclusões do case.
- - Escopo.png: escopo do case.
 
  - ### Modelo e medidas
 
  - - Quatro bases: vendas, estoque, recebimento e disponibilidade, ligadas às dimensões de produto e de loja.
    - - Medidas em DAX para vendas brutas, quantidade vendida, devoluções (valor e quantidade), desconto/rebate, vendas líquidas, custo das vendas, margem, preço médio por peça, participação nas vendas e ranking de marcas.
      - - Regras de negócio adotadas: quantidade negativa é tratada como estorno; quantidade zero com valor financeiro é tratada como desconto/rebate; linhas de estoque duplicadas são somadas; a curva A/B/C vem da base de disponibilidade.
        - - Limitações declaradas: não há taxa de VAT, mapeamento de loja para região nem data de pedido, então o case não calcula lead time.
         
          - ### Ferramentas
         
          - Power BI (modelagem, DAX e dashboard), Power Query, Excel e PowerPoint.
          - 
