# 📊 Análise de Logs de Consultas DATAPREV

Projeto de análise de dados para identificar padrões de aprovação e rejeição em consultas da DATAPREV.

## 📝 Descrição

Este projeto analisa logs de retorno JSON da DATAPREV para cada CPF consultado, identificando:
- **Motivos de recusa** (CBOs bloqueados, faturamento insuficiente, etc.)
- **Padrões de múltiplas consultas** (mesmo CPF com aprovações e rejeições)
- **Histórico completo** de cada CPF consultado

### Problema de Negócio

Um mesmo CPF pode ter múltiplas consultas com resultados diferentes:
- **Exemplo**: 4 logs do mesmo CPF → 2 reprovações, 1 aprovação, 1 pendência
- **Objetivo**: Entender o histórico completo e motivos de cada resultado

## 🎯 Funcionalidades

### Análise de Logs JSON
- ✅ Extração de dados de retornos `DATAPREV_BAD_REQUEST` (rejeições)
- ✅ Extração de dados de retornos `DATASET` (aprovações)
- ✅ Identificação de motivos de recusa (CBOs bloqueados, faturamento, etc.)
- ✅ Contagem de ocorrências por CPF

### Análise de Múltiplas Consultas
- ✅ CPFs com múltiplas tentativas (aprovadas e rejeitadas)
- ✅ Histórico completo de cada CPF
- ✅ Padrões de rejeição e aprovação
- ✅ Análise temporal de consultas

### Features para Machine Learning
- ✅ Quantidade de consultas por CPF
- ✅ Taxa de aprovação/rejeição
- ✅ Motivos mais frequentes de recusa
- ✅ Flags booleanas para análise preditiva

## 📦 Requisitos

```bash
pandas
numpy
openpyxl
matplotlib
```

## 🚀 Como Usar

1. Instale as dependências:
```bash
pip install pandas numpy openpyxl matplotlib
```

2. Prepare seu arquivo JSON:
   - Arquivo com logs de retorno da DATAPREV
   - Cada registro deve conter informações de consulta por CPF

3. Execute o notebook principal:
   - `analise_json_ml.ipynb` - Análise completa de logs JSON

## 📊 Estrutura do Projeto

```
Cruzamento de Dados/
│
├── analise_json_ml.ipynb      # Análise de logs JSON da DATAPREV
├── tratamento_excel.ipynb     # Análise de cruzamento CBOs/CNAEs
├── .gitignore                 # Arquivos ignorados (dados sensíveis)
└── README.md                  # Este arquivo
```

## ⚠️ Importante

Os arquivos de dados (`.xlsx`, `.csv`, `.json`) não estão incluídos neste repositório por conterem informações sensíveis (CPFs, CNPJs, dados pessoais).

## 📈 Resultados

### analise_json_ml.ipynb
O notebook gera análises detalhadas:
- **Resumo por CPF**: Quantidade de consultas, aprovações e rejeições
- **Motivos de recusa**: CBOs bloqueados, faturamento insuficiente, etc.
- **Padrões identificados**: CPFs com múltiplas tentativas
- **Exportação**: 4 arquivos Excel com dados estruturados

### Exemplo de Análise
```
CPF: 123.456.789-00
├── Total de consultas: 4
├── Aprovações: 1
├── Rejeições: 2
│   ├── Motivo 1: CBO Bloqueado (999999)
│   └── Motivo 2: Faturamento insuficiente
└── Pendentes: 1
```

## 👨‍💻 Autor

**Tech Brito**

## 📅 Data

Novembro de 2025
