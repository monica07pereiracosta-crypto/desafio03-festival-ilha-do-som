# Desafio 03 — O Mistério do Festival Ilha do Som

## 👥 Squad

**Ciência de Dados:**
- Arthur Sousa Furtado
- Carlos Antonio dos Santos Mello Junior
- Emanoel Privado Mendes Leal
- Suene Michelle Miranda dos Santos
- Emilly Rebeka Barroso Alves

**Automação:**
- Suzana dos Reis de Oliveira

## 🛠️ Ferramenta usada
Google Sheets

## 🔗 Link da planilha do squad
https://docs.google.com/spreadsheets/d/1yEO9MFInzDdsck8EHKyoncebzQLqIEMebG8pCAh-Wjk/edit?usp=sharing

## 📝 Como fizemos

### 1. Tratamento das vendas
Padronizamos os nomes dos setores, unificamos as faixas horárias, convertemos o campo `valor_vendido` de texto para número e removemos as linhas repetidas da base original da produtora.

### 2. Preparação dos relatos
A partir da coluna `data_hora`, criamos a `faixa_horaria` para cada relato. Separamos apenas os relatos de **problema (Fila, Estoque e Pagamento)** dos 4 pontos de venda (Bar Central, Bar Lagoa, Bar Palco Principal e Praça de Alimentação), descartando elogios e áreas sem vendas (Entrada, Saída, Palcos, Área Kids).

### 3. Cruzamento
Agrupamos as vendas e os relatos por **local e faixa horária**, depois juntamos as duas bases para comparar o volume de reclamações com o comportamento das vendas em cada horário.

### 4. Mapas de calor
Construímos dois mapas de calor:
- **Mapa de vendas:** mostra o volume de vendas por local e faixa horária
- **Mapa de relatos:** mostra a concentração de reclamações por local e faixa horária

### 5. Cálculo da variação
Comparamos cada faixa horária com a faixa anterior do mesmo local para identificar onde as vendas caíram justamente quando houve muitos relatos de problema — esse é o **ponto crítico**.

## 🔥 Mapas de calor

![Mapa de vendas](imagens/mapa_vendas.png)
![Mapa de relatos](imagens/mapa_relatos.png)

## ❓ Resposta às 3 perguntas

### 1. Em qual horário e setor houve mais reclamação?
A **Praça de Alimentação, entre 20h e 22h**, concentrou o maior volume de relatos de problema, com **10 relatos** registrados nesse local e horário.

### 2. Qual foi o principal motivo das reclamações em cada local?
- **Bar Central:** Fila
- **Bar Lagoa:** Pagamento
- **Bar Palco Principal:** Pagamento
- **Praça de Alimentação:** Estoque

### 3. Onde e quando as reclamações coincidem com a queda nas vendas?
Na **Praça de Alimentação, entre 20h e 22h**, após o pico de vendas registrado às 19h30 (R$ 6.164,03), as vendas caíram para apenas R$ 788,56, uma queda de aproximadamente **-87%**. Esse é o ponto crítico que mais gerou prejuízo, pois coincidiu com o maior número de relatos de estoque esgotado, filas gigantes e falhas no sistema de pagamento.

## 📋 Resumo (Contrato de Saída)

| Campo | Valor |
|-------|-------|
| **ponto_critico** | Praça de Alimentação, 20h - 22h |
| **principal_motivo** | Estoque |
| **qtd_relatos_ponto_critico** | 10 |
| **variacao_vendas** | -87% |
| **recomendacoes** | 1) Reforçar o estoque da Praça de Alimentação pelo menos 1 hora antes do pico (antes das 19h), especialmente dos produtos mais procurados como arroz de cuxá, camarão, peixe frito e caranguejo. 2) Implementar um sistema de monitoramento em tempo real para acompanhar o nível de estoque durante o evento, com equipes dedicadas à reposição rápida. 3) Realizar testes completos do sistema de pagamento (maquininhas, Pix, pulseira cashless e fichas) no dia anterior ao festival para evitar quedas no horário de maior movimento. |

## 💡 3 Recomendações para a diretoria

1) **Reforçar o estoque da Praça de Alimentação pelo menos 1 hora antes do pico (antes das 19h)**, especialmente dos produtos mais procurados como arroz de cuxá, camarão, peixe frito e caranguejo, pois vários relatos mostram que esses itens acabaram justamente no momento em que o público mais queria comprar.

2) **Implementar um sistema de monitoramento em tempo real para acompanhar o nível de estoque durante o evento**, com equipes dedicadas exclusivamente à reposição rápida, para que nenhuma barraca fique sem os produtos principais durante o festival.

3) **Realizar testes completos do sistema de pagamento (maquininhas, Pix, pulseira cashless e fichas) no dia anterior ao festival**, pois vários relatos apontam quedas, duplicidade de cobrança e problemas de leitura que fizeram muita gente desistir da compra.


