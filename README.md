# Projeto de Análise de Transações para Compliance

Este projeto simula um cenário real de um time de **Compliance** usando dados para identificar transações suspeitas com base em regras de negócio e critérios de risco.

---

## Objetivo

Desenvolver uma análise que detecte potenciais irregularidades em transações financeiras, com base em critérios como:

- Valor elevado
- Risco do cliente
- Horário de operação
- País de origem
- Tipo de operação (Crédito ou Débito)

---

## Dados

Os dados foram **gerados artificialmente** com a biblioteca [`Faker`](https://faker.readthedocs.io/) para fins de teste e validação.

**Exemplo de colunas:**
- `cliente_id`
- `valor`
- `tipo_transacao` (`PIX`, `TED`, `Boleto`)
- `operacao` (`C` ou `D`)
- `pais_origem`
- `canal`
- `data_hora`
- `score_risco`
- `hora` (hora extraída da data)

---

## Regras de Alerta Implementadas

| Critério | Descrição |
|----------|-----------|
| Débito de valor elevado | valor > 50.000 e operação = `D` |
| Crédito de valor elevado | valor > 70.000 e operação = `C` |
| Risco x valor | risco = `baixo` e valor > 20.000 |
| Fora do horário | hora < 6 ou > 22 |
| País de risco | origem em `Panamá`, `Suíça` |

As transações que atendem a qualquer uma dessas condições são marcadas com **alertas descritivos**.

---

## Análises e Visualizações

O notebook inclui:
- Filtros de transações com alertas
- Contagem de alertas por tipo
- Total movimentado por tipo de operação

---
## Proximos Passos

Adicionar no notebook:
- Teste automatizado
- Adição de SQL
- Simulação de integração com AWS

---


## Como usar

1. Clone o repositório:
```bash
git clone https://github.com/santostaiz/compliance_monitoring.git
cd compliance_monitoring
