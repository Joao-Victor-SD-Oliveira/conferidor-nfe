# Conferidor de NF-e

API para comparar os XML de um lote de notas fiscais com a planilha de lançamentos e explicar cada divergência.

## O problema

Conferir nota por nota contra uma planilha é lento e deixa passar erro. O objetivo é apontar o que está diferente e por quê, e deixar a decisão com uma pessoa.

## Funcionalidades

- Ler um lote de XML de NF-e e uma planilha de lançamentos.
- Apontar nota ausente, a mais, duplicada, com valor diferente ou arquivo inválido.
- Registrar cada lote e permitir a consulta do resultado depois.
- Aceitar o reenvio do mesmo lote sem duplicar dados.

```mermaid
flowchart LR
    A[XML das notas] --> C[Regras de conferência]
    B[Planilha] --> C
    C --> D[(PostgreSQL)]
    D --> E[Resultado com o motivo de cada divergência]
```

## Tecnologias

Python, FastAPI, Pydantic, pandas, PostgreSQL, pytest, Docker e GitHub Actions.

## Critérios de teste

- 35 cenários com o resultado esperado definido.
- Tempo para conferir um lote de 1.000 notas.

## Dados

Somente arquivos fictícios, criados para o projeto. Nenhum dado de cliente ou de empresa real.

## Autoria

Projeto de João Victor Oliveira.
