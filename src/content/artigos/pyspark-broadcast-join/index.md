---
title: "PySpark: otimização de join utilizando broadcast"
description: "Como o broadcast resolve o problema de shuffle em joins entre um dataframe grande e um pequeno, com benchmark e análise do explain do Spark."
date: 2025-03-31
tags: ["tecnologia", "pyspark", "spark", "data-engineering"]
draft: false
---

## Introdução

Em termos gerais, o broadcast visa a resolução do problema de shuffle (embaralhamento) dos dados durante uma operação de join entre um dataframe maior e um dataframe menor.

O broadcast envia uma cópia do dataframe menor para cada executor, e todas as partições processadas ali usam essa mesma cópia, com isso evitando o shuffle desnecessário.

Benchmark utilizando broadcast:

```python
from pyspark.sql.functions import col, broadcast, rand
import statistics
import time
import pandas as pd
from pyspark.sql import SparkSession

# Inicialização do sparksession
spark = SparkSession.builder \
	.appName("PySpark Optimization Benchmark") \
	.getOrCreate()
# desativação do autoBroadcastJoinThreshold: por padrão o spark utiliza o autoBroadcastJoinThreshold
# para decidir se deve ou não realizar o broadcast de um dataframe
# -1: desativa a otimização
spark.conf.set("spark.sql.autoBroadcastJoinThreshold", -1)

# definição numero de linhas
num_rows = 10**7

# criacao dos dataframes large e small
df = spark.range(num_rows).withColumn("value", (rand() * 100).cast("int"))
# cria uma coluna nova join_key contendo numeros aleatorios entre 0-1000
df_large = df.withColumn("join_key", (rand() * 1000).cast("int"))

df_small = spark.range(1000).withColumn("join_key", col("id"))

# função de benchmark
# a primeira execução serve de aquecimento e não entra na medição,
# depois o join roda 5 vezes e o resultado é a mediana dos tempos
def benchmark(func, desc, repeticoes=5):
	func()
	tempos = []
	for _ in range(repeticoes):
		start_time = time.perf_counter()
		func()
		tempos.append(time.perf_counter() - start_time)
	return {"Descrição": desc, "Tempo (s)": statistics.median(tempos)}


# armazenamento dos resultados
results = []
# realização dois joins e utiliza a função count() para forçar o spark a realizar a operação
results.append(benchmark(lambda: df_large.join(df_small, "join_key").count(), "Join Normal"))
results.append(benchmark(lambda: df_large.join(broadcast(df_small), "join_key").count(), "Broadcast Join"))

df_results = pd.DataFrame(results)
```

## Resultados

| Descrição | Tempo (s) |
| --- | --- |
| Join Normal | 3,10 |
| Broadcast Join | 0,24 |

*Spark 4.3.0, rodando localmente com 2 núcleos.*

É possível ver o ganho de desempenho utilizando broadcast, ao longo desse artigo iremos discutir o que levou a esse ganho.

Antes de adentrar nas especificidades do broadcast, vamos ver os detalhes relacionados ao shuffle de dados, que quando mal utilizado pode gerar problemas de performance.

## Shuffle

Shuffle é o processo de redistribuição dos dados entre as partições e ocorre em operações onde os dados precisam ser agregados ou processados de forma conjunta e necessitam que dados de diferentes partições sejam enviados para os mesmos nodes, é necessário quando realizado algumas operações como `groupBy()`, `join()`, `repartition()`, `distinct()`, pois envolve a troca de dados entre diferentes partições ou nodes.

Exemplo visual de uma operação group by:

<figure class="diagrama-fig"><svg class="diagrama" viewBox="0 0 760 264" width="100%" role="img" aria-labelledby="sh-t" xmlns="http://www.w3.org/2000/svg" style="font-family:var(--font-ui);max-width:760px;height:auto;display:block;margin:0 auto"><title id="sh-t">Shuffle em um groupBy: antes, os animais estão misturados nas partições dos dois executors; depois do shuffle, cada partição tem um único tipo de animal</title><defs><marker id="sh-seta" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" style="fill:var(--ink)"/></marker></defs><text x="160" y="18" text-anchor="middle" dominant-baseline="middle" style="fill:var(--ink);font-size:14px;font-weight:700;">Stage 1: antes do shuffle</text><rect x="0" y="34" width="160" height="222" rx="8" style="fill:var(--paper-2);stroke:var(--rule);stroke-width:1.5"/><text x="80" y="52" text-anchor="middle" dominant-baseline="middle" style="fill:var(--ink);font-size:13px;font-weight:700;">Executor A</text><text x="43.0" y="74" text-anchor="middle" dominant-baseline="middle" style="fill:var(--muted);font-size:10px;font-weight:400;">Partição 1</text><rect x="5" y="86" width="76" height="22" rx="4" style="fill:var(--navy);stroke:none;stroke-width:1.5"/><text x="43.0" y="98.0" text-anchor="middle" dominant-baseline="middle" style="fill:var(--paper);font-size:11px;font-weight:600;">Gato</text><rect x="5" y="112" width="76" height="22" rx="4" style="fill:light-dark(#2f6b3a, #7fc28c);stroke:none;stroke-width:1.5"/><text x="43.0" y="124.0" text-anchor="middle" dominant-baseline="middle" style="fill:var(--paper);font-size:11px;font-weight:600;">Peixe</text><rect x="5" y="138" width="76" height="22" rx="4" style="fill:var(--red);stroke:none;stroke-width:1.5"/><text x="43.0" y="150.0" text-anchor="middle" dominant-baseline="middle" style="fill:var(--paper);font-size:11px;font-weight:600;">Cachorro</text><rect x="5" y="164" width="76" height="22" rx="4" style="fill:var(--gold);stroke:none;stroke-width:1.5"/><text x="43.0" y="176.0" text-anchor="middle" dominant-baseline="middle" style="fill:var(--on-gold);font-size:11px;font-weight:600;">Pássaro</text><rect x="5" y="190" width="76" height="22" rx="4" style="fill:var(--navy);stroke:none;stroke-width:1.5"/><text x="43.0" y="202.0" text-anchor="middle" dominant-baseline="middle" style="fill:var(--paper);font-size:11px;font-weight:600;">Gato</text><text x="121.0" y="74" text-anchor="middle" dominant-baseline="middle" style="fill:var(--muted);font-size:10px;font-weight:400;">Partição 2</text><rect x="83" y="86" width="76" height="22" rx="4" style="fill:var(--red);stroke:none;stroke-width:1.5"/><text x="121.0" y="98.0" text-anchor="middle" dominant-baseline="middle" style="fill:var(--paper);font-size:11px;font-weight:600;">Cachorro</text><rect x="83" y="112" width="76" height="22" rx="4" style="fill:var(--navy);stroke:none;stroke-width:1.5"/><text x="121.0" y="124.0" text-anchor="middle" dominant-baseline="middle" style="fill:var(--paper);font-size:11px;font-weight:600;">Gato</text><rect x="83" y="138" width="76" height="22" rx="4" style="fill:light-dark(#2f6b3a, #7fc28c);stroke:none;stroke-width:1.5"/><text x="121.0" y="150.0" text-anchor="middle" dominant-baseline="middle" style="fill:var(--paper);font-size:11px;font-weight:600;">Peixe</text><rect x="83" y="164" width="76" height="22" rx="4" style="fill:light-dark(#2f6b3a, #7fc28c);stroke:none;stroke-width:1.5"/><text x="121.0" y="176.0" text-anchor="middle" dominant-baseline="middle" style="fill:var(--paper);font-size:11px;font-weight:600;">Peixe</text><rect x="83" y="190" width="76" height="22" rx="4" style="fill:var(--red);stroke:none;stroke-width:1.5"/><text x="121.0" y="202.0" text-anchor="middle" dominant-baseline="middle" style="fill:var(--paper);font-size:11px;font-weight:600;">Cachorro</text><rect x="170" y="34" width="160" height="222" rx="8" style="fill:var(--paper-2);stroke:var(--rule);stroke-width:1.5"/><text x="250" y="52" text-anchor="middle" dominant-baseline="middle" style="fill:var(--ink);font-size:13px;font-weight:700;">Executor B</text><text x="213.0" y="74" text-anchor="middle" dominant-baseline="middle" style="fill:var(--muted);font-size:10px;font-weight:400;">Partição 3</text><rect x="175" y="86" width="76" height="22" rx="4" style="fill:var(--gold);stroke:none;stroke-width:1.5"/><text x="213.0" y="98.0" text-anchor="middle" dominant-baseline="middle" style="fill:var(--on-gold);font-size:11px;font-weight:600;">Pássaro</text><rect x="175" y="112" width="76" height="22" rx="4" style="fill:var(--navy);stroke:none;stroke-width:1.5"/><text x="213.0" y="124.0" text-anchor="middle" dominant-baseline="middle" style="fill:var(--paper);font-size:11px;font-weight:600;">Gato</text><rect x="175" y="138" width="76" height="22" rx="4" style="fill:var(--red);stroke:none;stroke-width:1.5"/><text x="213.0" y="150.0" text-anchor="middle" dominant-baseline="middle" style="fill:var(--paper);font-size:11px;font-weight:600;">Cachorro</text><rect x="175" y="164" width="76" height="22" rx="4" style="fill:light-dark(#2f6b3a, #7fc28c);stroke:none;stroke-width:1.5"/><text x="213.0" y="176.0" text-anchor="middle" dominant-baseline="middle" style="fill:var(--paper);font-size:11px;font-weight:600;">Peixe</text><rect x="175" y="190" width="76" height="22" rx="4" style="fill:var(--navy);stroke:none;stroke-width:1.5"/><text x="213.0" y="202.0" text-anchor="middle" dominant-baseline="middle" style="fill:var(--paper);font-size:11px;font-weight:600;">Gato</text><text x="291.0" y="74" text-anchor="middle" dominant-baseline="middle" style="fill:var(--muted);font-size:10px;font-weight:400;">Partição 4</text><rect x="253" y="86" width="76" height="22" rx="4" style="fill:light-dark(#2f6b3a, #7fc28c);stroke:none;stroke-width:1.5"/><text x="291.0" y="98.0" text-anchor="middle" dominant-baseline="middle" style="fill:var(--paper);font-size:11px;font-weight:600;">Peixe</text><rect x="253" y="112" width="76" height="22" rx="4" style="fill:var(--gold);stroke:none;stroke-width:1.5"/><text x="291.0" y="124.0" text-anchor="middle" dominant-baseline="middle" style="fill:var(--on-gold);font-size:11px;font-weight:600;">Pássaro</text><rect x="253" y="138" width="76" height="22" rx="4" style="fill:var(--navy);stroke:none;stroke-width:1.5"/><text x="291.0" y="150.0" text-anchor="middle" dominant-baseline="middle" style="fill:var(--paper);font-size:11px;font-weight:600;">Gato</text><rect x="253" y="164" width="76" height="22" rx="4" style="fill:var(--red);stroke:none;stroke-width:1.5"/><text x="291.0" y="176.0" text-anchor="middle" dominant-baseline="middle" style="fill:var(--paper);font-size:11px;font-weight:600;">Cachorro</text><rect x="253" y="190" width="76" height="22" rx="4" style="fill:var(--gold);stroke:none;stroke-width:1.5"/><text x="291.0" y="202.0" text-anchor="middle" dominant-baseline="middle" style="fill:var(--on-gold);font-size:11px;font-weight:600;">Pássaro</text><text x="580" y="18" text-anchor="middle" dominant-baseline="middle" style="fill:var(--ink);font-size:14px;font-weight:700;">Stage 2: depois do shuffle</text><rect x="420" y="34" width="160" height="222" rx="8" style="fill:var(--paper-2);stroke:var(--rule);stroke-width:1.5"/><text x="500" y="52" text-anchor="middle" dominant-baseline="middle" style="fill:var(--ink);font-size:13px;font-weight:700;">Executor A</text><text x="463.0" y="74" text-anchor="middle" dominant-baseline="middle" style="fill:var(--muted);font-size:10px;font-weight:400;">Partição 1</text><rect x="425" y="86" width="76" height="22" rx="4" style="fill:var(--navy);stroke:none;stroke-width:1.5"/><text x="463.0" y="98.0" text-anchor="middle" dominant-baseline="middle" style="fill:var(--paper);font-size:11px;font-weight:600;">Gato</text><rect x="425" y="112" width="76" height="22" rx="4" style="fill:var(--navy);stroke:none;stroke-width:1.5"/><text x="463.0" y="124.0" text-anchor="middle" dominant-baseline="middle" style="fill:var(--paper);font-size:11px;font-weight:600;">Gato</text><rect x="425" y="138" width="76" height="22" rx="4" style="fill:var(--navy);stroke:none;stroke-width:1.5"/><text x="463.0" y="150.0" text-anchor="middle" dominant-baseline="middle" style="fill:var(--paper);font-size:11px;font-weight:600;">Gato</text><rect x="425" y="164" width="76" height="22" rx="4" style="fill:var(--navy);stroke:none;stroke-width:1.5"/><text x="463.0" y="176.0" text-anchor="middle" dominant-baseline="middle" style="fill:var(--paper);font-size:11px;font-weight:600;">Gato</text><rect x="425" y="190" width="76" height="22" rx="4" style="fill:var(--navy);stroke:none;stroke-width:1.5"/><text x="463.0" y="202.0" text-anchor="middle" dominant-baseline="middle" style="fill:var(--paper);font-size:11px;font-weight:600;">Gato</text><rect x="425" y="216" width="76" height="22" rx="4" style="fill:var(--navy);stroke:none;stroke-width:1.5"/><text x="463.0" y="228.0" text-anchor="middle" dominant-baseline="middle" style="fill:var(--paper);font-size:11px;font-weight:600;">Gato</text><text x="541.0" y="74" text-anchor="middle" dominant-baseline="middle" style="fill:var(--muted);font-size:10px;font-weight:400;">Partição 2</text><rect x="503" y="86" width="76" height="22" rx="4" style="fill:var(--red);stroke:none;stroke-width:1.5"/><text x="541.0" y="98.0" text-anchor="middle" dominant-baseline="middle" style="fill:var(--paper);font-size:11px;font-weight:600;">Cachorro</text><rect x="503" y="112" width="76" height="22" rx="4" style="fill:var(--red);stroke:none;stroke-width:1.5"/><text x="541.0" y="124.0" text-anchor="middle" dominant-baseline="middle" style="fill:var(--paper);font-size:11px;font-weight:600;">Cachorro</text><rect x="503" y="138" width="76" height="22" rx="4" style="fill:var(--red);stroke:none;stroke-width:1.5"/><text x="541.0" y="150.0" text-anchor="middle" dominant-baseline="middle" style="fill:var(--paper);font-size:11px;font-weight:600;">Cachorro</text><rect x="503" y="164" width="76" height="22" rx="4" style="fill:var(--red);stroke:none;stroke-width:1.5"/><text x="541.0" y="176.0" text-anchor="middle" dominant-baseline="middle" style="fill:var(--paper);font-size:11px;font-weight:600;">Cachorro</text><rect x="503" y="190" width="76" height="22" rx="4" style="fill:var(--red);stroke:none;stroke-width:1.5"/><text x="541.0" y="202.0" text-anchor="middle" dominant-baseline="middle" style="fill:var(--paper);font-size:11px;font-weight:600;">Cachorro</text><rect x="590" y="34" width="160" height="222" rx="8" style="fill:var(--paper-2);stroke:var(--rule);stroke-width:1.5"/><text x="670" y="52" text-anchor="middle" dominant-baseline="middle" style="fill:var(--ink);font-size:13px;font-weight:700;">Executor B</text><text x="633.0" y="74" text-anchor="middle" dominant-baseline="middle" style="fill:var(--muted);font-size:10px;font-weight:400;">Partição 3</text><rect x="595" y="86" width="76" height="22" rx="4" style="fill:var(--gold);stroke:none;stroke-width:1.5"/><text x="633.0" y="98.0" text-anchor="middle" dominant-baseline="middle" style="fill:var(--on-gold);font-size:11px;font-weight:600;">Pássaro</text><rect x="595" y="112" width="76" height="22" rx="4" style="fill:var(--gold);stroke:none;stroke-width:1.5"/><text x="633.0" y="124.0" text-anchor="middle" dominant-baseline="middle" style="fill:var(--on-gold);font-size:11px;font-weight:600;">Pássaro</text><rect x="595" y="138" width="76" height="22" rx="4" style="fill:var(--gold);stroke:none;stroke-width:1.5"/><text x="633.0" y="150.0" text-anchor="middle" dominant-baseline="middle" style="fill:var(--on-gold);font-size:11px;font-weight:600;">Pássaro</text><rect x="595" y="164" width="76" height="22" rx="4" style="fill:var(--gold);stroke:none;stroke-width:1.5"/><text x="633.0" y="176.0" text-anchor="middle" dominant-baseline="middle" style="fill:var(--on-gold);font-size:11px;font-weight:600;">Pássaro</text><text x="711.0" y="74" text-anchor="middle" dominant-baseline="middle" style="fill:var(--muted);font-size:10px;font-weight:400;">Partição 4</text><rect x="673" y="86" width="76" height="22" rx="4" style="fill:light-dark(#2f6b3a, #7fc28c);stroke:none;stroke-width:1.5"/><text x="711.0" y="98.0" text-anchor="middle" dominant-baseline="middle" style="fill:var(--paper);font-size:11px;font-weight:600;">Peixe</text><rect x="673" y="112" width="76" height="22" rx="4" style="fill:light-dark(#2f6b3a, #7fc28c);stroke:none;stroke-width:1.5"/><text x="711.0" y="124.0" text-anchor="middle" dominant-baseline="middle" style="fill:var(--paper);font-size:11px;font-weight:600;">Peixe</text><rect x="673" y="138" width="76" height="22" rx="4" style="fill:light-dark(#2f6b3a, #7fc28c);stroke:none;stroke-width:1.5"/><text x="711.0" y="150.0" text-anchor="middle" dominant-baseline="middle" style="fill:var(--paper);font-size:11px;font-weight:600;">Peixe</text><rect x="673" y="164" width="76" height="22" rx="4" style="fill:light-dark(#2f6b3a, #7fc28c);stroke:none;stroke-width:1.5"/><text x="711.0" y="176.0" text-anchor="middle" dominant-baseline="middle" style="fill:var(--paper);font-size:11px;font-weight:600;">Peixe</text><rect x="673" y="190" width="76" height="22" rx="4" style="fill:light-dark(#2f6b3a, #7fc28c);stroke:none;stroke-width:1.5"/><text x="711.0" y="202.0" text-anchor="middle" dominant-baseline="middle" style="fill:var(--paper);font-size:11px;font-weight:600;">Peixe</text><line x1="338" y1="150" x2="414" y2="150" style="stroke:var(--ink);stroke-width:1.5" marker-end="url(#sh-seta)"/><text x="376" y="130" text-anchor="middle" dominant-baseline="middle" style="fill:var(--ink);font-size:12px;font-weight:700;">shuffle</text><text x="376" y="172" text-anchor="middle" dominant-baseline="middle" style="fill:var(--muted);font-size:11px;font-weight:400;">pela rede</text></svg><figcaption><em>Baseado em: <a href="https://www.youtube.com/watch?v=ffHboqNoW_A">Spark Basics | Shuffling</a>, canal Palantir Developers.</em></figcaption></figure>

O shuffling é um processo necessário para muitas operações do spark, porém caso feito de forma extensiva pode se tornar um problema de performance. Dentro dos problemas comuns que podemos enfrentar o shuffling excessivo em joins é um deles. Quando realizamos um join entre um dataframe grande e um dataframe pequeno, o join tradicional causa um volume desnecessário de shuffling, porém caso um dos dataframes seja pequeno o bastante para caber na memória do driver e de cada executor, podemos utilizar a função `broadcast()` onde o dataframe é enviado para todos os nodes e a operação de join ocorre localmente no node sem a necessidade do shuffling.

## Analisando Broadcast join com explain

Adicionando o `explain` ao programa demonstrado anteriormente conseguimos analisar o plano de execução do spark e ver quais operações são realizadas:

```python
join_normal = df_large.join(df_small, "join_key")
join_normal.explain(mode="formatted")
results.append(benchmark(lambda: join_normal.count(), "Join Normal"))

join_broadcast = df_large.join(broadcast(df_small), "join_key")
join_broadcast.explain(mode="formatted") # Exibe o plano de execução detalhado
results.append(benchmark(lambda: join_broadcast.count(), "Broadcast Join"))
```

Abaixo uma análise de cada parte do explain.

### Parte 01: Criação dos dataframes (comum entre ambas as operações)

A numeração dos passos abaixo é a do plano do join normal. No plano do broadcast, os passos do `df_small` aparecem como (5) e (6).

Parte referenciada do código:

```python
num_rows = 10**7
df = spark.range(num_rows).withColumn("value", (rand() * 100).cast("int"))
df_large = df.withColumn("join_key", (rand() * 1000).cast("int"))
df_small = spark.range(1000).withColumn("join_key", col("id"))
```

**(1) Range:** Cria um DataFrame com IDs sequenciais de 0 a 9,999,999.

```
(1) Range
Output [1]: [id#0L]
Arguments: Range (0, 10000000, step=1, splits=Some(16))
```

**(2) Project:** Adiciona uma nova coluna chamada `value` gerada aleatoriamente.

```
(2) Project
Output [2]: [id#0L, cast((rand(8485531447729112207) * 100.0) as int) AS value#2]
Input [1]: [id#0L]
```

**(3) Project:** Adiciona outra coluna chamada `join_key` gerada aleatoriamente.

```
(3) Project
Output [3]: [id#0L, value#2, cast((rand(6849244654830943686) * 1000.0) as int) AS join_key#5]
Input [2]: [id#0L, value#2]
```

**(4) Filter:** Filtra registros onde o valor de `join_key` é diferente de null. Isso é automático em operações que requerem chaves válidas para join.

```
(4) Filter
Input [3]: [id#0L, value#2, join_key#5]
Condition : isnotnull(join_key#5)
```

**(7) Range:** Cria um DataFrame pequeno com IDs sequenciais de 0 a 999.

```
(7) Range
Output [1]: [id#9L]
Arguments: Range (0, 1000, step=1, splits=Some(16))
```

**(8) Project:** Cria a coluna `join_key`, que é simplesmente um espelho da coluna `id`.

```
(8) Project
Output [2]: [id#9L, id#9L AS join_key#11L]
Input [1]: [id#9L]
```

### Parte 02: Execução dos JOINs

Essa é a parte onde conseguimos realmente analisar como funciona os joins por debaixo dos panos.

Parte referenciada do código:

```python
join_normal = df_large.join(df_small, "join_key")
```

**(5) Exchange:** Realiza o shuffling dos dados, onde ocorre o hashpartitioning ao longo das partições presentes no spark, no nosso caso 200 partições.

```
(5) Exchange
Input [3]: [id#0L, value#2, join_key#5]
Arguments: hashpartitioning(cast(join_key#5 as bigint), 200), ENSURE_REQUIREMENTS, [plan_id=33]
```

**(6) Sort:** Ordena os dados com base na chave de junção (`join_key`) antes de executar o JOIN.

```
(6) Sort
Input [3]: [id#0L, value#2, join_key#5]
Arguments: [cast(join_key#5 as bigint) ASC NULLS FIRST], false, 0
```

**(9) Exchange:** Shuffling do dataframe small.

```
(9) Exchange
Input [2]: [id#9L, join_key#11L]
Arguments: hashpartitioning(join_key#11L, 200), ENSURE_REQUIREMENTS, [plan_id=34]
```

**(10) Sort:** Ordena os dados do dataframe small.

```
(10) Sort
Input [2]: [id#9L, join_key#11L]
Arguments: [join_key#11L ASC NULLS FIRST], false, 0
```

**(11) SortMergeJoin:** Realiza o SortMergeJoin dos dados.

```
(11) SortMergeJoin
Left keys [1]: [cast(join_key#5 as bigint)]
Right keys [1]: [join_key#11L]
Join type: Inner
Join condition: None
```

Visualização das etapas do SortMergeJoin:

<figure class="diagrama-fig"><svg class="diagrama" viewBox="0 0 760 440" width="100%" role="img" aria-labelledby="smj-t" xmlns="http://www.w3.org/2000/svg" style="font-family:var(--font-ui);max-width:760px;height:auto;display:block;margin:0 auto"><title id="smj-t">Etapas do SortMergeJoin: leitura, shuffle das duas tabelas pela chave, ordenação e merge dentro de cada partição, join das chaves iguais e agregação</title><defs><marker id="smj-seta" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" style="fill:var(--ink)"/></marker></defs><text x="83.0" y="16" text-anchor="middle" dominant-baseline="middle" style="fill:var(--ink);font-size:14px;font-weight:700;">1. Leitura</text><rect x="0" y="34" width="166" height="170" rx="8" style="fill:var(--paper-2);stroke:var(--rule);stroke-width:1.5"/><text x="83.0" y="50" text-anchor="middle" dominant-baseline="middle" style="fill:var(--ink);font-size:12px;font-weight:700;">Executor 1</text><text x="45" y="72" text-anchor="middle" dominant-baseline="middle" style="fill:var(--muted);font-size:10px;font-weight:400;">df_large</text><rect x="12" y="86" width="66" height="24" rx="4" style="fill:var(--gold);stroke:none;stroke-width:1.5"/><text x="45.0" y="99.0" text-anchor="middle" dominant-baseline="middle" style="fill:var(--on-gold);font-size:12px;font-weight:600;">C</text><rect x="12" y="116" width="66" height="24" rx="4" style="fill:var(--navy);stroke:none;stroke-width:1.5"/><text x="45.0" y="129.0" text-anchor="middle" dominant-baseline="middle" style="fill:var(--paper);font-size:12px;font-weight:600;">A</text><rect x="12" y="146" width="66" height="24" rx="4" style="fill:light-dark(#2f6b3a, #7fc28c);stroke:none;stroke-width:1.5"/><text x="45.0" y="159.0" text-anchor="middle" dominant-baseline="middle" style="fill:var(--paper);font-size:12px;font-weight:600;">D</text><text x="123" y="72" text-anchor="middle" dominant-baseline="middle" style="fill:var(--muted);font-size:10px;font-weight:400;">df_small</text><rect x="90" y="86" width="66" height="24" rx="4" style="fill:var(--red);stroke:none;stroke-width:1.5"/><text x="123.0" y="99.0" text-anchor="middle" dominant-baseline="middle" style="fill:var(--paper);font-size:12px;font-weight:600;">B</text><rect x="90" y="116" width="66" height="24" rx="4" style="fill:var(--navy);stroke:none;stroke-width:1.5"/><text x="123.0" y="129.0" text-anchor="middle" dominant-baseline="middle" style="fill:var(--paper);font-size:12px;font-weight:600;">A</text><rect x="0" y="216" width="166" height="170" rx="8" style="fill:var(--paper-2);stroke:var(--rule);stroke-width:1.5"/><text x="83.0" y="232" text-anchor="middle" dominant-baseline="middle" style="fill:var(--ink);font-size:12px;font-weight:700;">Executor 2</text><text x="45" y="254" text-anchor="middle" dominant-baseline="middle" style="fill:var(--muted);font-size:10px;font-weight:400;">df_large</text><rect x="12" y="268" width="66" height="24" rx="4" style="fill:var(--red);stroke:none;stroke-width:1.5"/><text x="45.0" y="281.0" text-anchor="middle" dominant-baseline="middle" style="fill:var(--paper);font-size:12px;font-weight:600;">B</text><rect x="12" y="298" width="66" height="24" rx="4" style="fill:light-dark(#2f6b3a, #7fc28c);stroke:none;stroke-width:1.5"/><text x="45.0" y="311.0" text-anchor="middle" dominant-baseline="middle" style="fill:var(--paper);font-size:12px;font-weight:600;">D</text><rect x="12" y="328" width="66" height="24" rx="4" style="fill:var(--navy);stroke:none;stroke-width:1.5"/><text x="45.0" y="341.0" text-anchor="middle" dominant-baseline="middle" style="fill:var(--paper);font-size:12px;font-weight:600;">A</text><text x="123" y="254" text-anchor="middle" dominant-baseline="middle" style="fill:var(--muted);font-size:10px;font-weight:400;">df_small</text><rect x="90" y="268" width="66" height="24" rx="4" style="fill:light-dark(#2f6b3a, #7fc28c);stroke:none;stroke-width:1.5"/><text x="123.0" y="281.0" text-anchor="middle" dominant-baseline="middle" style="fill:var(--paper);font-size:12px;font-weight:600;">D</text><rect x="90" y="298" width="66" height="24" rx="4" style="fill:var(--gold);stroke:none;stroke-width:1.5"/><text x="123.0" y="311.0" text-anchor="middle" dominant-baseline="middle" style="fill:var(--on-gold);font-size:12px;font-weight:600;">C</text><line x1="169" y1="210" x2="189" y2="210" style="stroke:var(--ink);stroke-width:1.5" marker-end="url(#smj-seta)"/><text x="275.0" y="16" text-anchor="middle" dominant-baseline="middle" style="fill:var(--ink);font-size:14px;font-weight:700;">2. Shuffle</text><rect x="192" y="34" width="166" height="170" rx="8" style="fill:var(--paper-2);stroke:var(--rule);stroke-width:1.5"/><text x="275.0" y="50" text-anchor="middle" dominant-baseline="middle" style="fill:var(--ink);font-size:12px;font-weight:700;">Executor 1</text><text x="237" y="72" text-anchor="middle" dominant-baseline="middle" style="fill:var(--muted);font-size:10px;font-weight:400;">df_large</text><rect x="204" y="86" width="66" height="24" rx="4" style="fill:var(--navy);stroke:none;stroke-width:1.5"/><text x="237.0" y="99.0" text-anchor="middle" dominant-baseline="middle" style="fill:var(--paper);font-size:12px;font-weight:600;">A</text><rect x="204" y="116" width="66" height="24" rx="4" style="fill:var(--red);stroke:none;stroke-width:1.5"/><text x="237.0" y="129.0" text-anchor="middle" dominant-baseline="middle" style="fill:var(--paper);font-size:12px;font-weight:600;">B</text><rect x="204" y="146" width="66" height="24" rx="4" style="fill:var(--navy);stroke:none;stroke-width:1.5"/><text x="237.0" y="159.0" text-anchor="middle" dominant-baseline="middle" style="fill:var(--paper);font-size:12px;font-weight:600;">A</text><text x="315" y="72" text-anchor="middle" dominant-baseline="middle" style="fill:var(--muted);font-size:10px;font-weight:400;">df_small</text><rect x="282" y="86" width="66" height="24" rx="4" style="fill:var(--red);stroke:none;stroke-width:1.5"/><text x="315.0" y="99.0" text-anchor="middle" dominant-baseline="middle" style="fill:var(--paper);font-size:12px;font-weight:600;">B</text><rect x="282" y="116" width="66" height="24" rx="4" style="fill:var(--navy);stroke:none;stroke-width:1.5"/><text x="315.0" y="129.0" text-anchor="middle" dominant-baseline="middle" style="fill:var(--paper);font-size:12px;font-weight:600;">A</text><rect x="192" y="216" width="166" height="170" rx="8" style="fill:var(--paper-2);stroke:var(--rule);stroke-width:1.5"/><text x="275.0" y="232" text-anchor="middle" dominant-baseline="middle" style="fill:var(--ink);font-size:12px;font-weight:700;">Executor 2</text><text x="237" y="254" text-anchor="middle" dominant-baseline="middle" style="fill:var(--muted);font-size:10px;font-weight:400;">df_large</text><rect x="204" y="268" width="66" height="24" rx="4" style="fill:light-dark(#2f6b3a, #7fc28c);stroke:none;stroke-width:1.5"/><text x="237.0" y="281.0" text-anchor="middle" dominant-baseline="middle" style="fill:var(--paper);font-size:12px;font-weight:600;">D</text><rect x="204" y="298" width="66" height="24" rx="4" style="fill:var(--gold);stroke:none;stroke-width:1.5"/><text x="237.0" y="311.0" text-anchor="middle" dominant-baseline="middle" style="fill:var(--on-gold);font-size:12px;font-weight:600;">C</text><rect x="204" y="328" width="66" height="24" rx="4" style="fill:light-dark(#2f6b3a, #7fc28c);stroke:none;stroke-width:1.5"/><text x="237.0" y="341.0" text-anchor="middle" dominant-baseline="middle" style="fill:var(--paper);font-size:12px;font-weight:600;">D</text><text x="315" y="254" text-anchor="middle" dominant-baseline="middle" style="fill:var(--muted);font-size:10px;font-weight:400;">df_small</text><rect x="282" y="268" width="66" height="24" rx="4" style="fill:light-dark(#2f6b3a, #7fc28c);stroke:none;stroke-width:1.5"/><text x="315.0" y="281.0" text-anchor="middle" dominant-baseline="middle" style="fill:var(--paper);font-size:12px;font-weight:600;">D</text><rect x="282" y="298" width="66" height="24" rx="4" style="fill:var(--gold);stroke:none;stroke-width:1.5"/><text x="315.0" y="311.0" text-anchor="middle" dominant-baseline="middle" style="fill:var(--on-gold);font-size:12px;font-weight:600;">C</text><line x1="361" y1="210" x2="381" y2="210" style="stroke:var(--ink);stroke-width:1.5" marker-end="url(#smj-seta)"/><text x="467.0" y="16" text-anchor="middle" dominant-baseline="middle" style="fill:var(--ink);font-size:14px;font-weight:700;">3. Sort e merge</text><rect x="384" y="34" width="166" height="170" rx="8" style="fill:var(--paper-2);stroke:var(--rule);stroke-width:1.5"/><text x="467.0" y="50" text-anchor="middle" dominant-baseline="middle" style="fill:var(--ink);font-size:12px;font-weight:700;">Executor 1</text><text x="429" y="72" text-anchor="middle" dominant-baseline="middle" style="fill:var(--muted);font-size:10px;font-weight:400;">df_large</text><rect x="396" y="86" width="66" height="24" rx="4" style="fill:var(--navy);stroke:none;stroke-width:1.5"/><text x="429.0" y="99.0" text-anchor="middle" dominant-baseline="middle" style="fill:var(--paper);font-size:12px;font-weight:600;">A</text><rect x="396" y="116" width="66" height="24" rx="4" style="fill:var(--navy);stroke:none;stroke-width:1.5"/><text x="429.0" y="129.0" text-anchor="middle" dominant-baseline="middle" style="fill:var(--paper);font-size:12px;font-weight:600;">A</text><rect x="396" y="146" width="66" height="24" rx="4" style="fill:var(--red);stroke:none;stroke-width:1.5"/><text x="429.0" y="159.0" text-anchor="middle" dominant-baseline="middle" style="fill:var(--paper);font-size:12px;font-weight:600;">B</text><text x="507" y="72" text-anchor="middle" dominant-baseline="middle" style="fill:var(--muted);font-size:10px;font-weight:400;">df_small</text><rect x="474" y="86" width="66" height="24" rx="4" style="fill:var(--navy);stroke:none;stroke-width:1.5"/><text x="507.0" y="99.0" text-anchor="middle" dominant-baseline="middle" style="fill:var(--paper);font-size:12px;font-weight:600;">A</text><rect x="474" y="116" width="66" height="24" rx="4" style="fill:var(--red);stroke:none;stroke-width:1.5"/><text x="507.0" y="129.0" text-anchor="middle" dominant-baseline="middle" style="fill:var(--paper);font-size:12px;font-weight:600;">B</text><rect x="384" y="216" width="166" height="170" rx="8" style="fill:var(--paper-2);stroke:var(--rule);stroke-width:1.5"/><text x="467.0" y="232" text-anchor="middle" dominant-baseline="middle" style="fill:var(--ink);font-size:12px;font-weight:700;">Executor 2</text><text x="429" y="254" text-anchor="middle" dominant-baseline="middle" style="fill:var(--muted);font-size:10px;font-weight:400;">df_large</text><rect x="396" y="268" width="66" height="24" rx="4" style="fill:var(--gold);stroke:none;stroke-width:1.5"/><text x="429.0" y="281.0" text-anchor="middle" dominant-baseline="middle" style="fill:var(--on-gold);font-size:12px;font-weight:600;">C</text><rect x="396" y="298" width="66" height="24" rx="4" style="fill:light-dark(#2f6b3a, #7fc28c);stroke:none;stroke-width:1.5"/><text x="429.0" y="311.0" text-anchor="middle" dominant-baseline="middle" style="fill:var(--paper);font-size:12px;font-weight:600;">D</text><rect x="396" y="328" width="66" height="24" rx="4" style="fill:light-dark(#2f6b3a, #7fc28c);stroke:none;stroke-width:1.5"/><text x="429.0" y="341.0" text-anchor="middle" dominant-baseline="middle" style="fill:var(--paper);font-size:12px;font-weight:600;">D</text><text x="507" y="254" text-anchor="middle" dominant-baseline="middle" style="fill:var(--muted);font-size:10px;font-weight:400;">df_small</text><rect x="474" y="268" width="66" height="24" rx="4" style="fill:var(--gold);stroke:none;stroke-width:1.5"/><text x="507.0" y="281.0" text-anchor="middle" dominant-baseline="middle" style="fill:var(--on-gold);font-size:12px;font-weight:600;">C</text><rect x="474" y="298" width="66" height="24" rx="4" style="fill:light-dark(#2f6b3a, #7fc28c);stroke:none;stroke-width:1.5"/><text x="507.0" y="311.0" text-anchor="middle" dominant-baseline="middle" style="fill:var(--paper);font-size:12px;font-weight:600;">D</text><line x1="553" y1="210" x2="573" y2="210" style="stroke:var(--ink);stroke-width:1.5" marker-end="url(#smj-seta)"/><text x="659.0" y="16" text-anchor="middle" dominant-baseline="middle" style="fill:var(--ink);font-size:14px;font-weight:700;">4. Join</text><rect x="576" y="34" width="166" height="170" rx="8" style="fill:var(--paper-2);stroke:var(--rule);stroke-width:1.5"/><text x="659.0" y="50" text-anchor="middle" dominant-baseline="middle" style="fill:var(--ink);font-size:12px;font-weight:700;">Executor 1</text><text x="659.0" y="72" text-anchor="middle" dominant-baseline="middle" style="fill:var(--muted);font-size:10px;font-weight:400;">linhas do resultado</text><rect x="594" y="86" width="56" height="24" rx="4" style="fill:var(--navy);stroke:none;stroke-width:1.5"/><text x="622.0" y="99.0" text-anchor="middle" dominant-baseline="middle" style="fill:var(--paper);font-size:12px;font-weight:600;">A</text><text x="659.0" y="99.0" text-anchor="middle" dominant-baseline="middle" style="fill:var(--ink);font-size:14px;font-weight:700;">=</text><rect x="668" y="86" width="56" height="24" rx="4" style="fill:var(--navy);stroke:none;stroke-width:1.5"/><text x="696.0" y="99.0" text-anchor="middle" dominant-baseline="middle" style="fill:var(--paper);font-size:12px;font-weight:600;">A</text><rect x="594" y="116" width="56" height="24" rx="4" style="fill:var(--navy);stroke:none;stroke-width:1.5"/><text x="622.0" y="129.0" text-anchor="middle" dominant-baseline="middle" style="fill:var(--paper);font-size:12px;font-weight:600;">A</text><text x="659.0" y="129.0" text-anchor="middle" dominant-baseline="middle" style="fill:var(--ink);font-size:14px;font-weight:700;">=</text><rect x="668" y="116" width="56" height="24" rx="4" style="fill:var(--navy);stroke:none;stroke-width:1.5"/><text x="696.0" y="129.0" text-anchor="middle" dominant-baseline="middle" style="fill:var(--paper);font-size:12px;font-weight:600;">A</text><rect x="594" y="146" width="56" height="24" rx="4" style="fill:var(--red);stroke:none;stroke-width:1.5"/><text x="622.0" y="159.0" text-anchor="middle" dominant-baseline="middle" style="fill:var(--paper);font-size:12px;font-weight:600;">B</text><text x="659.0" y="159.0" text-anchor="middle" dominant-baseline="middle" style="fill:var(--ink);font-size:14px;font-weight:700;">=</text><rect x="668" y="146" width="56" height="24" rx="4" style="fill:var(--red);stroke:none;stroke-width:1.5"/><text x="696.0" y="159.0" text-anchor="middle" dominant-baseline="middle" style="fill:var(--paper);font-size:12px;font-weight:600;">B</text><rect x="576" y="216" width="166" height="170" rx="8" style="fill:var(--paper-2);stroke:var(--rule);stroke-width:1.5"/><text x="659.0" y="232" text-anchor="middle" dominant-baseline="middle" style="fill:var(--ink);font-size:12px;font-weight:700;">Executor 2</text><text x="659.0" y="254" text-anchor="middle" dominant-baseline="middle" style="fill:var(--muted);font-size:10px;font-weight:400;">linhas do resultado</text><rect x="594" y="268" width="56" height="24" rx="4" style="fill:var(--gold);stroke:none;stroke-width:1.5"/><text x="622.0" y="281.0" text-anchor="middle" dominant-baseline="middle" style="fill:var(--on-gold);font-size:12px;font-weight:600;">C</text><text x="659.0" y="281.0" text-anchor="middle" dominant-baseline="middle" style="fill:var(--ink);font-size:14px;font-weight:700;">=</text><rect x="668" y="268" width="56" height="24" rx="4" style="fill:var(--gold);stroke:none;stroke-width:1.5"/><text x="696.0" y="281.0" text-anchor="middle" dominant-baseline="middle" style="fill:var(--on-gold);font-size:12px;font-weight:600;">C</text><rect x="594" y="298" width="56" height="24" rx="4" style="fill:light-dark(#2f6b3a, #7fc28c);stroke:none;stroke-width:1.5"/><text x="622.0" y="311.0" text-anchor="middle" dominant-baseline="middle" style="fill:var(--paper);font-size:12px;font-weight:600;">D</text><text x="659.0" y="311.0" text-anchor="middle" dominant-baseline="middle" style="fill:var(--ink);font-size:14px;font-weight:700;">=</text><rect x="668" y="298" width="56" height="24" rx="4" style="fill:light-dark(#2f6b3a, #7fc28c);stroke:none;stroke-width:1.5"/><text x="696.0" y="311.0" text-anchor="middle" dominant-baseline="middle" style="fill:var(--paper);font-size:12px;font-weight:600;">D</text><rect x="594" y="328" width="56" height="24" rx="4" style="fill:light-dark(#2f6b3a, #7fc28c);stroke:none;stroke-width:1.5"/><text x="622.0" y="341.0" text-anchor="middle" dominant-baseline="middle" style="fill:var(--paper);font-size:12px;font-weight:600;">D</text><text x="659.0" y="341.0" text-anchor="middle" dominant-baseline="middle" style="fill:var(--ink);font-size:14px;font-weight:700;">=</text><rect x="668" y="328" width="56" height="24" rx="4" style="fill:light-dark(#2f6b3a, #7fc28c);stroke:none;stroke-width:1.5"/><text x="696.0" y="341.0" text-anchor="middle" dominant-baseline="middle" style="fill:var(--paper);font-size:12px;font-weight:600;">D</text><line x1="659.0" y1="392" x2="659.0" y2="418" style="stroke:var(--ink);stroke-width:1.5" marker-end="url(#smj-seta)"/><text x="659.0" y="432" text-anchor="middle" dominant-baseline="middle" style="fill:var(--ink);font-size:14px;font-weight:700;">5. Agregação</text></svg><figcaption><em>Baseado em: <a href="https://medium.com/@shaantanutripathi/sort-merge-join-visual-flow-inside-executors-5d512cc8e515">Sort Merge Join: Visual Flow inside Executors</a>.</em></figcaption></figure>

Na imagem acima é possível visualizar mais claramente como ocorre um join tradicional, por padrão os dados são (1) lidos, (2) embaralhados entre os nodes e partições, (3) ordenados e mergeados, (4) o join é realizado e (5) agregados. A imagem tem como referência um ótimo artigo explicando mais no detalhe sobre essas operações.

Código de referência:

```python
join_broadcast = df_large.join(broadcast(df_small), "join_key")
```

Para realização do broadcast join não é necessário os dados estarem ordenados, como no SortMergeJoin, por isso aqui não temos as etapas de sort que apareceram na etapa anterior, e nem o Exchange (shuffle) do `df_large`.

**(7) BroadcastExchange:** O `df_small` é enviado uma vez para cada executor.

```
(7) BroadcastExchange
Input [2]: [id#9L, join_key#11L]
Arguments: HashedRelationBroadcastMode(List(input[1, bigint, false]),false), [plan_id=260]
```

**(8) BroadcastHashJoin:** Realização do BroadcastHashJoin, onde cada executor possui uma cópia do `df_small` e realiza um hash join com as partições do `df_large` que estão nele.

```
(8) BroadcastHashJoin
Left keys [1]: [cast(join_key#5 as bigint)]
Right keys [1]: [join_key#11L]
Join type: Inner
Join condition: None
```

Visualização do BroadcastHashJoin:

<figure class="diagrama-fig"><svg class="diagrama" viewBox="0 0 760 320" width="100%" role="img" aria-labelledby="bhj-t" xmlns="http://www.w3.org/2000/svg" style="font-family:var(--font-ui);max-width:760px;height:auto;display:block;margin:0 auto"><title id="bhj-t">BroadcastHashJoin: o driver envia uma cópia do df_small para cada executor, e cada executor faz o hash join local com as suas partições do df_large, sem shuffle</title><defs><marker id="bhj-seta" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" style="fill:var(--ink)"/></marker></defs><rect x="290" y="8" width="180" height="56" rx="8" style="fill:var(--paper-2);stroke:var(--ink);stroke-width:1.5"/><text x="380" y="28" text-anchor="middle" dominant-baseline="middle" style="fill:var(--ink);font-size:15px;font-weight:700;">Driver</text><text x="380" y="48" text-anchor="middle" dominant-baseline="middle" style="fill:var(--muted);font-size:11px;font-weight:400;">coleta o df_small</text><text x="20" y="22" text-anchor="start" dominant-baseline="middle" style="fill:var(--ink);font-size:12px;font-weight:600;">1 cópia do df_small por executor</text><text x="20" y="42" text-anchor="start" dominant-baseline="middle" style="fill:var(--ink);font-size:12px;font-weight:600;">o df_large não passa por shuffle</text><rect x="20" y="120" width="220" height="192" rx="8" style="fill:var(--paper-2);stroke:var(--rule);stroke-width:1.5"/><text x="130" y="138" text-anchor="middle" dominant-baseline="middle" style="fill:var(--ink);font-size:13px;font-weight:700;">Executor 1</text><rect x="50" y="154" width="160" height="40" rx="6" style="fill:var(--gold);stroke:none;stroke-width:1.5"/><text x="130" y="175" text-anchor="middle" dominant-baseline="middle" style="fill:var(--on-gold);font-size:12px;font-weight:600;">df_small (cópia)</text><line x1="130" y1="198" x2="130" y2="244" style="stroke:var(--ink);stroke-width:1.5" marker-start="url(#bhj-seta)" marker-end="url(#bhj-seta)"/><text x="136" y="221" text-anchor="start" dominant-baseline="middle" style="fill:var(--muted);font-size:11px;font-weight:400;">hash join local</text><rect x="50" y="248" width="160" height="48" rx="6" style="fill:var(--navy);stroke:none;stroke-width:1.5"/><text x="130" y="266" text-anchor="middle" dominant-baseline="middle" style="fill:var(--paper);font-size:12px;font-weight:600;">partições do</text><text x="130" y="283" text-anchor="middle" dominant-baseline="middle" style="fill:var(--paper);font-size:12px;font-weight:600;">df_large</text><line x1="340" y1="66" x2="130" y2="118" style="stroke:var(--ink);stroke-width:1.5" marker-end="url(#bhj-seta)"/><rect x="270" y="120" width="220" height="192" rx="8" style="fill:var(--paper-2);stroke:var(--rule);stroke-width:1.5"/><text x="380" y="138" text-anchor="middle" dominant-baseline="middle" style="fill:var(--ink);font-size:13px;font-weight:700;">Executor 2</text><rect x="300" y="154" width="160" height="40" rx="6" style="fill:var(--gold);stroke:none;stroke-width:1.5"/><text x="380" y="175" text-anchor="middle" dominant-baseline="middle" style="fill:var(--on-gold);font-size:12px;font-weight:600;">df_small (cópia)</text><line x1="380" y1="198" x2="380" y2="244" style="stroke:var(--ink);stroke-width:1.5" marker-start="url(#bhj-seta)" marker-end="url(#bhj-seta)"/><text x="386" y="221" text-anchor="start" dominant-baseline="middle" style="fill:var(--muted);font-size:11px;font-weight:400;">hash join local</text><rect x="300" y="248" width="160" height="48" rx="6" style="fill:var(--navy);stroke:none;stroke-width:1.5"/><text x="380" y="266" text-anchor="middle" dominant-baseline="middle" style="fill:var(--paper);font-size:12px;font-weight:600;">partições do</text><text x="380" y="283" text-anchor="middle" dominant-baseline="middle" style="fill:var(--paper);font-size:12px;font-weight:600;">df_large</text><line x1="380" y1="66" x2="380" y2="118" style="stroke:var(--ink);stroke-width:1.5" marker-end="url(#bhj-seta)"/><rect x="520" y="120" width="220" height="192" rx="8" style="fill:var(--paper-2);stroke:var(--rule);stroke-width:1.5"/><text x="630" y="138" text-anchor="middle" dominant-baseline="middle" style="fill:var(--ink);font-size:13px;font-weight:700;">Executor 3</text><rect x="550" y="154" width="160" height="40" rx="6" style="fill:var(--gold);stroke:none;stroke-width:1.5"/><text x="630" y="175" text-anchor="middle" dominant-baseline="middle" style="fill:var(--on-gold);font-size:12px;font-weight:600;">df_small (cópia)</text><line x1="630" y1="198" x2="630" y2="244" style="stroke:var(--ink);stroke-width:1.5" marker-start="url(#bhj-seta)" marker-end="url(#bhj-seta)"/><text x="636" y="221" text-anchor="start" dominant-baseline="middle" style="fill:var(--muted);font-size:11px;font-weight:400;">hash join local</text><rect x="550" y="248" width="160" height="48" rx="6" style="fill:var(--navy);stroke:none;stroke-width:1.5"/><text x="630" y="266" text-anchor="middle" dominant-baseline="middle" style="fill:var(--paper);font-size:12px;font-weight:600;">partições do</text><text x="630" y="283" text-anchor="middle" dominant-baseline="middle" style="fill:var(--paper);font-size:12px;font-weight:600;">df_large</text><line x1="420" y1="66" x2="630" y2="118" style="stroke:var(--ink);stroke-width:1.5" marker-end="url(#bhj-seta)"/></svg><figcaption><em>Baseado em: <a href="https://towardsdev.com/apache-spark-join-strategies-deep-dive-26bf7e85db28">Join Strategies in Apache Spark — Deep Dive</a>.</em></figcaption></figure>

Na imagem acima é fácil compreender como funciona o broadcast com o BroadcastHashJoin, onde os dados do `df_small` são copiados para dentro de cada worker node e, após isso, é realizado o hash join local em cada node. O artigo de referência aborda diferentes estratégias de join no spark.

### Parte 03: exibição das colunas e otimização do plan

Seleciona as colunas para o resultado:

- (9) para o BroadcastJoin
- (12) para o SortMergeJoin

```
(9)(12) Project
Output [4]: [join_key#5, id#0L, value#2, id#9L]
Input [5]: [id#0L, value#2, join_key#5, id#9L, join_key#11L]
```

O Spark utiliza um plano de execução adaptativo para otimizar o processo:

- (10) para o BroadcastJoin
- (13) para o SortMergeJoin

```
(10)(13) AdaptiveSparkPlan
Output [4]: [join_key#5, id#0L, value#2, id#9L]
Arguments: isFinalPlan=false
```

Para finalizar, o `Project` seleciona as colunas do resultado do join e o `AdaptiveSparkPlan` indica que o Spark pode ajustar o plano durante a execução. O `isFinalPlan=false` mostra que esse ainda é o plano inicial, antes da execução.

Esse é um pequeno artigo relacionado aos meus estudos do último final de semana, espero que gostem, as referências de tudo (ou praticamente tudo) do que olhei nesse tempo vão estar abaixo. Caso encontrem alguma inconsistência podem me avisar, críticas são bem-vindas :)

## Referências

- [Taming the Spark Shuffle: Optimizing Shuffle Operations in PySpark](https://ofili.medium.com/taming-the-spark-shuffle-optimizing-shuffle-operations-in-pyspark-6d0bbd410a36)
- [Join Strategies in Apache Spark — Deep Dive](https://towardsdev.com/apache-spark-join-strategies-deep-dive-26bf7e85db28)
- [Sort Merge Join: Visual Flow inside Executors](https://medium.com/@shaantanutripathi/sort-merge-join-visual-flow-inside-executors-5d512cc8e515)
- [PySpark Broadcast Join with Example](https://sparkbyexamples.com/?p=51046)
- [21 Broadcast Variable and Accumulators in Spark | How to use Spark Broadcast Variables](https://www.youtube.com/watch?v=JB98Loobc7k)
- [Spark Basics | Shuffling](https://www.youtube.com/watch?v=ffHboqNoW_A)

## Notas do autor

- Publicado originalmente no LinkedIn, em 31 de março de 2025.
- Na versão do blog, corrigi a explicação de para onde o broadcast envia o dataframe (uma cópia por executor, e não por partição) e alguns erros de digitação.
- A revisão foi feita com o uso de AI como ferramenta de auxílio na correção técnica, na ortografia e para rodar o benchmark novamente.
