# SAPRE-SLG

**Sistema de Atualização de Preços Referenciais**

- Versão: 1.0.1
- Arquivo: `SAPRE-SLG_v1.0.1.html`
- Manual: `Manual_SAPRE-SLG_v1.0.1.pdf`
- Desenvolvimento: Arq. e Urb. Wagner Ferreira Cossentino

Aplicativo em um único arquivo HTML que atualiza preços de contratações públicas para CBS e IBS de 2027, sem uso de créditos tributários. Serve para formar o preço estimado de licitações.

## Objetivo

Obter valores de referência compatíveis com as condições de mercado e com o regime tributário aplicável ao período de execução contratual, considerando os efeitos da Reforma Tributária, a fim de evitar distorções na formação dos preços, assegurar a vantajosidade da contratação e reduzir a necessidade de futuras revisões contratuais.

## O que faz

- Busca itens e preços homologados no PNCP pelo link da contratação.
- Pesquisa preços no arquivo de dados abertos do Licitacon, do TCE-RS.
- Consulta o CNPJ e trata o preço conforme o regime tributário da empresa. O Simples sem declaração é tratado como regime não identificado.
- Corrige o preço pelo IPCA ou pelo INPC, por dia.
- Monta o mapa de preços com média, mediana e menor preço.
- Gera planilha do Excel e PDF, com o link da fonte e a data da consulta de cada preço.

## Como usar

1. Baixe o arquivo `SAPRE-SLG_v1.0.1.html` e abra no navegador. Não é preciso instalar nada.
2. Mantenha a internet ligada para as consultas.
3. Siga as quatro etapas da tela. O passo a passo está em [Manual_SAPRE-SLG_v1.0.1.pdf](Manual_SAPRE-SLG_v1.0.1.pdf).

O arquivo `index.html` é uma cópia do app, usada só para abri-lo pela internet.

## Onde ficam os dados

Os itens ficam salvos só no navegador de quem usa. O app não tem servidor próprio. Ele consulta o PNCP, a BrasilAPI, com o CNPJ da empresa pesquisada, e o IBGE. O arquivo do Licitacon é lido no próprio computador.

## Regras usadas

- Lei Complementar nº 214/2025 e Lei Complementar nº 123/2006.
- Resolução do Senado Federal nº 61/2026, para as alíquotas e o redutor.
- Decreto Municipal nº 6.871/2022, de São Luiz Gonzaga/RS, para a pesquisa de preços.

Outros municípios devem conferir a própria norma de pesquisa de preços, porque os avisos do app citam esse decreto.

## Limites

- As alíquotas e as hipóteses precisam ser validadas pela Fazenda do órgão que usa o app.
- O uso do redutor para empresa do Simples que recolhe CBS e IBS por fora do DAS ainda é discutido.
- Obras e serviços de engenharia devem usar primeiro o SINAPI ou o SICRO. O app só cobre contratações similares.
- Quem faz a pesquisa responde pela conferência dos preços, dos regimes e das alíquotas.
