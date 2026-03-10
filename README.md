# projeto_vendas_sql
Este repositório contém um projeto que simula o fluxo real de trabalho de um Analista de Dados, integrando governança, metodologias ágeis e execução técnica 


# 📊 Projeto Vendas SQL - Ciclo de Vida do Analista de Dados

Este repositório contém a entrega da atividade prática da formação em **Ciência de Dados (Senac 2026)**. O projeto simula o fluxo real de trabalho de um Analista de Dados, integrando governança, metodologias ágeis e execução técnica.

## 🛠️ Tecnologias e Ferramentas
* **Banco de Dados:** MySQL (via MySQL Workbench)
* **Controle de Versão:** Git & GitHub
* **Gestão de Projetos:** Metodologia Ágil (Kanban no Trello)

## 📁 Estrutura do Repositório
* `criacao_clientes.sql`: Script de criação da tabela de clientes com histórico de versionamento (Commits 1 e 2).
* `tabela_produtos_e_inserts.sql`: Modelagem da tabela de produtos e povoamento de dados para o ano de 2026.
* `vw_vendas_agregadas_completa_2026.sql`: View analítica consolidando Vendas, Regiões e Produtos para suporte às decisões de Marketing.

## 📐 Guia de Estilo (Governança)
Para garantir a manutenção e escalabilidade, foram adotados os seguintes padrões:
* **Nomenclatura:** Padrão `snake_case` com prefixos identificadores (`tb_` para tabelas, `vw_` para views).
* **Datas:** Formato internacional ISO 8601 (`YYYY-MM-DD`).
* **Precisão Financeira:** Uso de `DECIMAL(10,2)` para evitar erros de arredondamento em campos de valores.

## 📈 Regras de Negócio Implementadas
1. **Marketing:** View agregada para visualização de faturamento e ticket médio por região e categoria de produto.
2. **Estoque:** Query para identificação de produtos sem movimentação nos últimos 30 dias (Foco em eficiência de giro).

---
*Projeto desenvolvido como parte do portfólio técnico de Ciência de Dados.* 🌹
