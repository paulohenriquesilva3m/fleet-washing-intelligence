# 🚗 Inteligência de Lavagem de Frota

Solução de inteligência operacional para planejamento e monitoramento da lavagem de veículos baseada em dados.

---

## 📌 Visão Geral

Este projeto foi desenvolvido com o objetivo de otimizar o planejamento diário da lavagem de veículos através da integração entre Power BI, Power Automate e tratamento de dados.

A solução centraliza informações operacionais em uma única visão analítica, permitindo identificar veículos elegíveis para lavagem, priorizar atendimentos e apoiar a tomada de decisão operacional.

---

## 🎯 Objetivos

- Automatizar o processo de identificação de veículos elegíveis para lavagem;
- Reduzir análises manuais;
- Melhorar a visibilidade operacional;
- Apoiar o planejamento diário das equipes;
- Garantir maior controle sobre os veículos pendentes.

---

## 🛠️ Tecnologias Utilizadas

![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)

![Power Automate](https://img.shields.io/badge/Power_Automate-0066FF?style=for-the-badge&logo=powerautomate&logoColor=white)

![SQL](https://img.shields.io/badge/SQL-336791?style=for-the-badge&logo=postgresql&logoColor=white)

![Power Query](https://img.shields.io/badge/Power_Query-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white)

![Excel](https://img.shields.io/badge/Excel-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white)

---

## 📊 Dashboard Operacional

### Visão Geral

O dashboard permite monitorar diariamente o volume de veículos elegíveis para lavagem, identificar prioridades e distribuir as demandas entre os pátios.

![Dashboard](images/dashboard-geral.png)

### Indicadores Disponíveis

- Total de Placas
- Total de Pátios
- Quantidade de Lavagens por Regional
- Quantidade de Lavagens por Pátio
- Tempo desde a Última Lavagem
- Fila de Priorização
- Lista Completa dos Veículos

### Benefícios

✅ Maior controle operacional

✅ Priorização baseada em dados

✅ Visibilidade nacional da operação

✅ Redução de atividades manuais

✅ Melhoria na tomada de decisão

---

## 🤖 Automação com Power Automate

O processo de atualização das informações foi automatizado através de fluxos no Power Automate.

![Automacao](images/automacao-power-automate.png)

### Fluxo Automatizado

```text
Recorrência
      ↓
Consulta Power BI
      ↓
Geração dos Arquivos CSV
      ↓
Armazenamento Automático
      ↓
Atualização dos Relatórios
```

### Funcionalidades

- Execução automática programada
- Atualização das bases analíticas
- Geração automática de arquivos CSV
- Consolidação de indicadores
- Armazenamento automático dos dados

---

## 🔄 Fluxo da Solução

```text
Dados Operacionais
        ↓
SQL
        ↓
Power Query
        ↓
Modelagem dos Dados
        ↓
Power BI
        ↓
Power Automate
        ↓
Relatórios Atualizados
```

---

## 📈 Resultados Obtidos

- Padronização das regras operacionais;
- Redução de atividades manuais;
- Maior velocidade na identificação de veículos prioritários;
- Melhor planejamento da operação;
- Consolidação das informações em um único ambiente analítico.

---

## 📁 Estrutura do Projeto

```text
fleet-washing-intelligence/
│
├── README.md
├── LICENSE
│
├── images/
│   ├── dashboard-geral.png
│   └── automacao-power-automate.png
│
├── documentation/
│   └── business-rules.md
│
├── sql/
│   └── consultas.sql
│
└── powerquery/
    └── transformacoes.m
```

---

## 🚀 Próximas Evoluções

- Alertas automáticos para veículos fora do prazo;
- Monitoramento em tempo real;
- Integração com aplicativos operacionais;
- Modelos preditivos para volume de lavagem.

---

## 👨‍💻 Autor

**Paulo Henrique da Silva**

Analista de Dados | Business Intelligence | Automação | Inteligência Operacional

🔗 LinkedIn: https://www.linkedin.com/in/p-henrique-silva/

⭐ Se este projeto foi útil, deixe uma estrela no repositório.
