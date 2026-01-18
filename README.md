# Projeto Drone Agro — Monitoramento Operacional e Produtividade (SQL + Power BI)

Este projeto simula o monitoramento de operações de pulverização com drone no contexto agrícola, com foco em produtividade operacional, indicadores de desempenho e análise de impacto de condições climáticas.

📌 **Tecnologias utilizadas:** SQL (SQLite), Power BI  
🚀 **Próximo passo:** migração completa para **SQL Server**

---

## Dashboard (Power BI)
> Prints do dashboard estão na pasta `/imagens`

![Dashboard](imagens/dashboard_geral.png)

---

## Objetivo
Transformar registros operacionais em insights de desempenho, permitindo acompanhar eficiência, produtividade e possíveis gargalos durante as operações.

---

## Estrutura do repositório
- **/sql** → scripts SQL (modelagem, inserts, regras de negócio e views)
- **/powerbi** → arquivo Power BI (.pbix)
- **/imagens** → prints do dashboard e consultas SQL

---

## Principais análises e KPIs
✅ Total de voos  
✅ Área total pulverizada (ha)  
✅ Produtividade média (ha/h)  
✅ Influência do vento no desempenho  
✅ Classificação operacional (Alta / Moderada / Ruim)

---

## Próximos passos
- Migrar o modelo e consultas para **SQL Server**
- Criar procedures e regras de alerta automatizadas
- Evoluir o dashboard com novas métricas operacionais
