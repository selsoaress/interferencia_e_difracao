# Interferência e Difração de Ondas: Uma Análise Computacional com Python

Este notebook explora os fascinantes fenômenos físicos de interferência e difração de ondas, utilizando métodos computacionais e a linguagem de programação Python para deduções e experimentos.

## Sumário do Conteúdo

### 🌊 Interferência

A interferência é um fenômeno que ocorre da superposição de duas ondas, podendo ser construtiva ou destrutiva. O notebook inicia com uma análise teórica detalhada, apresentando a superposição de duas ondas harmônicas com fases distintas e a dedução da amplitude da onda resultante:

$A = \sqrt{A_1^2 + A_2^2 + 2A_1A_2cos(\varphi)}$

Onde $\varphi$ representa a diferença de fase entre as ondas. O termo $2A_1A_2cos(\varphi)$ é destacado como o **termo de interferência**, crucial para determinar a natureza da superposição.

### 💡 Experimento da Fenda Dupla de Young

Um dos pilares deste estudo é o Experimento da Fenda Dupla, concebido por Thomas Young em 1801. Este experimento clássico é fundamental para compreender as propriedades ondulatórias da luz. O notebook descreve o procedimento:

1. Uma luz monocromática é emitida e atravessa uma fenda $S_0$.
2. A onda resultante atinge duas novas fendas, $S_1$ e $S_2$.
3. As ondas $O_1$ e $O_2$, provenientes de $S_1$ e $S_2$ respectivamente, sofrem interações, resultando em uma onda de superposição $O_3 = O_1 + O_2$.

### 💻 Simulação e Análise Computacional

O notebook utiliza Python e bibliotecas como `numpy` e `matplotlib` para:

- **Visualizar ondas:** Gerar gráficos das ondas resultantes de interferências construtivas e destrutivas.
- **Modelar fenômenos:** Aplicar os princípios teóricos de interferência para simular e entender o comportamento das ondas em diferentes cenários.

## Como Utilizar

Para explorar este notebook, você precisará de um ambiente Python com as seguintes bibliotecas instaladas:

- `numpy`
- `matplotlib`

Basta executar as células de código sequencialmente para seguir as deduções teóricas e visualizar os resultados dos experimentos computacionais.

---
