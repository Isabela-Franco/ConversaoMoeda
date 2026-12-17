# Conversão de Moedas em Python

Programas de terminal em Python que consultam cotações reais de moedas em uma API pública (ExchangeRate-API) e convertem valores para Real (BRL) ou entre outras moedas. Também gera gráficos comparando Dólar, Euro e Libra.

## Funcionalidades

- Converter Dólar (USD), Euro (EUR) e Libra (GBP) para Real (BRL)
- Converter entre outras moedas informando os códigos de origem e destino (ex.: `USD` e `BRL`)
- Gráficos de barras, pizza e dispersão comparando USD, EUR e GBP em relação ao BRL

## Tecnologias

- Python 3.10 ou superior (usa `match/case`)
- `requests` para consultar a API de cotações
- `matplotlib` para os gráficos

## Estrutura

```text
conversao.py  # Menu de conversão de moedas (ponto de entrada)
index.py      # Menu de gráficos das cotações
moedas.py     # Consulta à API e cálculo da conversão
graficos.py   # Gráficos de barras, pizza e dispersão
```

## Como rodar

Instale as dependências:

```bash
pip install requests matplotlib
```

Conversor de moedas (é preciso ter internet para consultar a cotação):

```bash
python conversao.py
```

## Exemplo de uso

```text
1 - Converter Dólar em Real
2 - Converter Euro em Real
3 - Converter Libras em Real
4 - Outra cotação
0 - Sair

Escolha uma opção: 1
Digite o valor: 100
***********************************************
USD para BRL: <valor convertido na cotação do dia>
***********************************************
```

O valor exibido muda conforme a cotação do momento da consulta.
