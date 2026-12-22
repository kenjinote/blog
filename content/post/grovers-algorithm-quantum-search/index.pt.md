---
title: "Algoritmo de Grover: Até que ponto os computadores quânticos acelerarão as buscas"
description: "Uma explicação detalhada do algoritmo de busca quântica, base matemática, implementação usando Qiskit e impactos na criptografia."
date: 2026-09-25T11:18:00+09:00
slug: grovers-algorithm-quantum-search
categories: ["mathematics", "computer-science"]
tags: ["math", "quantum-computing", "algorithm", "science"]
image: eyecatch.jpg
---

## 1. Introdução: busca não estruturada e computação quântica

A busca aparece em muitas tarefas computacionais, como localizar um registro em um banco de dados ou testar chaves criptográficas candidatas. Alguns problemas, como encontrar a melhor rota, têm uma estrutura que pode ser aproveitada e não devem ser tratados automaticamente como buscas não estruturadas.

Aqui consideramos uma busca entre $N$ candidatos em que o único teste disponível verifica se um candidato é solução. Com uma solução, a busca clássica por oráculo exige até $N$ consultas no pior caso, ou cerca de $N/2$ em média se a posição da solução for uniforme. No modelo padrão de complexidade de consultas, o algoritmo quântico de Grover reduz o número para $O(\sqrt{N})$, uma melhoria quadrática para esse problema. Consulte o artigo original de Grover e a prova posterior de optimalidade. ([Grover, 1996](https://arxiv.org/abs/quant-ph/9605043); [Zalka, 1999](https://arxiv.org/abs/quant-ph/9711070))

Os limites $O(N)$ e $O(\sqrt{N})$ contam consultas ao oráculo. Eles não incluem o custo de implementar o oráculo, preparar dados, acessar memória, nem o tempo e a energia totais. Portanto, o resultado não é um limite físico para toda busca nem uma vantagem geral de tempo de execução dos computadores quânticos.

Em uma busca de chaves como AES-128, há $2^{128}$ chaves possíveis, e uma busca ideal de Grover exige cerca de $(\pi/4)2^{64}$ consultas ao oráculo. Esse número, sozinho, não determina se um ataque criptográfico real é viável; os custos práticos são discutidos na Seção 6.

## 2. Fundamentos da mecânica quântica: Sobreposição e amplitude de probabilidade

Para entender o algoritmo de Grover, primeiro é necessário entender a forma básica de representação da informação quântica. Enquanto a menor unidade de informação em um computador clássico é o "bit" (Bit), que assume o estado "0" ou "1", a menor unidade em um computador quântico é chamada de "qubit" (Quantum bit).

A característica mais importante do qubit é a propriedade da "sobreposição" (Superposition), que permite assumir os estados "0" e "1" simultaneamente. Matematicamente, o estado $|\psi\rangle$ de um único qubit é expresso como uma combinação linear dos estados de base $|0\rangle$ e $|1\rangle$, da seguinte forma:

$$ |\psi\rangle = \alpha|0\rangle + \beta|1\rangle $$

Aqui, $\alpha$ e $\beta$ são números complexos e são chamados de "amplitudes de probabilidade" (Probability Amplitude). Quando medimos o qubit, a probabilidade de obter o estado $|0\rangle$ é $|\alpha|^2$ e a de obter o estado $|1\rangle$ é $|\beta|^2$. Como a soma das probabilidades deve ser igual a 1, a seguinte condição de normalização deve ser satisfeita:

$$ |\alpha|^2 + |\beta|^2 = 1 $$

Ao alinhar n qubits, a dimensão do espaço de estados passa a ser $2^n$. Por exemplo, o estado de 3 qubits pode ser expresso como uma sobreposição de $2^3 = 8$ estados de base:

$$ |\psi\rangle = \alpha_0|000\rangle + \alpha_1|001\rangle + \dots + \alpha_7|111\rangle $$

O algoritmo de Grover possui um mecanismo onde todos os $2^n$ estados possíveis (todos os candidatos a serem buscados) são inicializados com amplitudes de probabilidade iguais e, utilizando a interferência quântica (Quantum Interference), apenas a amplitude de probabilidade do estado que representa a resposta correta é amplificada. Dessa forma, é possível obter a resposta correta com alta probabilidade durante a medição. Esse processo é chamado de "amplificação de amplitude" (Amplitude Amplification).

## 3. Formulação do problema: O que é o Oráculo (Oracle)

No algoritmo de Grover, o problema de busca é formulado matematicamente da seguinte maneira.

Seja o índice alvo da busca $x \in \{0, 1\}^n$. O número total de elementos é $N = 2^n$. Considere uma função $f(x)$ que retorna $1$ somente quando a entrada $x$ é o índice correto (alvo) e retorna $0$ em todos os outros casos.

- Caso seja o alvo: $f(x) = 1$
- Outros casos: $f(x) = 0$

Nosso objetivo é avaliar a função $f(x)$ para encontrar um $x$ (vamos chamá-lo de $w$) tal que $f(x) = 1$. Em um algoritmo clássico, não há outra escolha senão avaliar (consultar) $f(x)$ para vários $x$ e repetir a tentativa até que o resultado seja $1$.

Na computação quântica, o operador do tipo caixa-preta que avalia essa função $f(x)$ é chamado de "Oráculo Quântico" (Quantum Oracle). O oráculo $U_f$ aplica a seguinte transformação unitária a um estado quântico:

$$ U_f |x\rangle |y\rangle = |x\rangle |y \oplus f(x)\rangle $$

Aqui, $|y\rangle$ é um qubit auxiliar (ancilla bit), e $\oplus$ representa a adição módulo 2 (XOR).

No algoritmo de Grover, usa-se a técnica de inicializar o qubit auxiliar $|y\rangle$ no estado $|-\rangle = \frac{1}{\sqrt{2}}(|0\rangle - |1\rangle)$ para ser aplicado no oráculo (esta técnica é conhecida como recuo de fase ou Phase Kickback). Isso simplifica a ação do oráculo da seguinte forma:

$$ U_f |x\rangle = (-1)^{f(x)} |x\rangle $$

Em outras palavras, o oráculo $U_f$ apenas inverte a fase (sinal) do estado da resposta correta $|w\rangle$ e mantém as fases dos outros estados inalteradas.

- Para a resposta correta: $U_f |w\rangle = -|w\rangle$
- Para respostas incorretas: $U_f |x\rangle = |x\rangle \quad (x \neq w)$

Expresso em forma de matriz, $U_f$ se torna uma matriz diagonal, onde apenas o componente diagonal correspondente ao índice da resposta correta é $-1$, e todos os outros são $1$.

## 4. O mecanismo da iteração de Grover (Grover Iteration)

O algoritmo de Grover é composto pelos quatro passos principais a seguir:

1. **Inicialização (Initialization)**
2. **Inversão de fase pelo oráculo (Oracle Phase Flip)**
3. **Inversão em torno da média (Inversion About the Mean / Diffusion Operator)**
4. **Medição (Measurement)**

A combinação do Passo 2 e do Passo 3 é chamada de "Iteração de Grover" (Grover Iteration), e repeti-la o número ideal de vezes maximiza a amplitude de probabilidade do estado correto.

```mermaid
flowchart TD
    A["Estado inicial |0...0>"] --> B["Transformada de Hadamard (H)"]
    B --> C["Estado de sobreposição uniforme |s>"]
    
    subgraph GroverIteration ["Iteração de Grover (O(√N) vezes)"]
        C --> D["Oráculo U_f (Inversão de fase)"]
        D --> E["Operador de difusão U_s (Inversão em torno da média)"]
    end
    
    E --> F["Medição (Obtém-se a resposta correta |w> com alta probabilidade)"]
```

### 4.1 Inicialização

Primeiro, inicializamos todos os n qubits no estado $|0\rangle$. Em seguida, aplicamos uma porta de Hadamard (Hadamard Gate, $H$) em cada qubit para criar um estado de sobreposição uniforme $|s\rangle$, onde todos os estados têm amplitudes de probabilidade iguais.

$$ |s\rangle = H^{\otimes n} |0\rangle^{\otimes n} = \frac{1}{\sqrt{N}} \sum_{x=0}^{N-1} |x\rangle $$

Neste estado, a probabilidade de observar qualquer estado é igual a $1/N$. Todas as amplitudes de probabilidade são $\frac{1}{\sqrt{N}}$.

### 4.2 Inversão de fase pelo oráculo

Aplicamos o oráculo $U_f$ no estado de sobreposição uniforme $|s\rangle$. Como mencionado anteriormente, apenas o sinal (fase) da amplitude de probabilidade do estado da resposta correta $|w\rangle$ é invertido.

$$ U_f |s\rangle = \frac{1}{\sqrt{N}} \sum_{x \neq w} |x\rangle - \frac{1}{\sqrt{N}} |w\rangle $$

Através dessa operação, apenas a amplitude da resposta correta se torna negativa, mas a probabilidade (o quadrado do valor absoluto da amplitude) não muda. Portanto, uma medição neste momento ainda teria apenas $1/N$ de probabilidade de encontrar a resposta correta. É por isso que o próximo passo é necessário.

### 4.3 Operador de difusão (Inversão em torno da média)

Em seguida, aplicamos o operador de difusão (Diffusion Operator) $U_s$. Esse operador inverte a amplitude de probabilidade de cada estado tendo como referência o "valor médio" das amplitudes de probabilidade de todos os estados.

Matematicamente, $U_s$ é definido como:

$$ U_s = 2|s\rangle\langle s| - I $$

Aqui, $I$ é a matriz identidade. Vamos tentar entender de forma intuitiva o que acontece ao aplicar esse operador.

1. Após a aplicação do oráculo, a amplitude da resposta correta fica negativa e as amplitudes incorretas permanecem positivas.
2. Como resultado, o "valor médio" de todas as amplitudes torna-se um pouco menor que o valor original de $\frac{1}{\sqrt{N}}$.
3. As amplitudes das respostas incorretas (positivas) são maiores que essa nova média, então ao inverter em torno da média, elas tornam-se **menores** que seu valor original.
4. Por outro lado, a amplitude da resposta correta (negativa) está muito abaixo da média (positiva), então, ao ser invertida em torno da média, ela **ultrapassa** a média na direção positiva e torna-se muito maior.

Como resultado, a amplitude de probabilidade da resposta incorreta diminui e a da resposta correta é amplificada. Esse par formado pelo oráculo e pelo operador de difusão ($U_s U_f$) é definido como uma iteração de Grover (Grover Operator, $G$).

$$ G = U_s U_f $$

### 4.4 Interpretação geométrica e derivação do número de iterações

A iteração de Grover pode ser belamente descrita de forma geométrica como um movimento de rotação em um plano bidimensional.

Podemos imaginar o espaço de estados como um plano bidimensional delineado por dois vetores ortogonais: o estado da resposta correta $|w\rangle$ e o estado $|s'\rangle$, que é uma sobreposição uniforme de todos os estados incorretos.

$$ |s'\rangle = \frac{1}{\sqrt{N-1}} \sum_{x \neq w} |x\rangle $$

O estado inicial $|s\rangle$ pode ser representado neste plano como um vetor inclinado a partir de $|s'\rangle$ por um ângulo $\theta$ na direção de $|w\rangle$.

$$ |s\rangle = \sin\theta |w\rangle + \cos\theta |s'\rangle $$

Aqui, $\sin\theta = \frac{1}{\sqrt{N}}$. Quando $N$ é suficientemente grande, podemos aproximar $\theta \approx \frac{1}{\sqrt{N}}$.

Proporcionar matematicamente a iteração de Grover $G$ uma única vez equivale a girar o vetor de estado neste plano bidimensional em direção a $|w\rangle$ num ângulo de $2\theta$.

Portanto, o estado $|\psi_k\rangle$ após $k$ iterações será:

$$ |\psi_k\rangle = G^k |s\rangle = \sin((2k+1)\theta) |w\rangle + \cos((2k+1)\theta) |s'\rangle $$

Nosso objetivo é aproximar o vetor de estado o máximo possível do estado de resposta correta $|w\rangle$, ou seja, fazer $\sin((2k+1)\theta) \approx 1$. Isso significa que o ângulo chega a $\pi/2$ (90 graus).

$$ (2k+1)\theta \approx \frac{\pi}{2} $$

Substituindo $\theta \approx \frac{1}{\sqrt{N}}$ e resolvendo para $k$, obtemos:

$$ k \approx \frac{\pi}{4}\sqrt{N} $$

Esta é a base matemática que explica por que a complexidade computacional do algoritmo de Grover é $O(\sqrt{N})$. Curiosamente, se o número de iterações for aumentado demais, o vetor passa do $|w\rangle$, e a probabilidade de obter a resposta correta diminui. Assim, as iterações devem parar exatamente no número ideal de vezes.

## 5. Implementação em Python utilizando Qiskit

Para além da teoria, vamos descrever os circuitos quânticos na prática e verificar o funcionamento do algoritmo. Vamos utilizar o "Qiskit", o framework de computação quântica de código aberto fornecido pela IBM.

Para simplificar, vamos considerar o caso de $N=4$ (Qubits $n=2$). A resposta correta será definida como $w = |11\rangle$ (índice 3). O número necessário de iterações é $\frac{\pi}{4}\sqrt{4} \approx 1.57$, então, em uma única iteração, deve-se obter uma probabilidade suficientemente alta.

```python
from qiskit import QuantumCircuit
from qiskit_aer import AerSimulator

# Número de qubits
n = 2

# Inicialização do circuito (2 qubits quânticos + 2 bits clássicos para medição)
qc = QuantumCircuit(n, n)

# 1. Inicialização: Aplicar portas Hadamard
qc.h([0, 1])
qc.barrier()

# 2. Oráculo: Inverter a fase de |11> (Alcançável usando a porta CZ)
# Multiplicar por -1 apenas para o caso de |11>
qc.cz(0, 1)
qc.barrier()

# 3. Operador de difusão
# H -> X -> CZ -> X -> H
qc.h([0, 1])
qc.x([0, 1])
qc.cz(0, 1)
qc.x([0, 1])
qc.h([0, 1])
qc.barrier()

# 4. Medição
qc.measure([0, 1], [0, 1])

# Visualizar circuito (Pode ser verificado via terminal ou Jupyter)
print(qc.draw())

# Executar no simulador
simulator = AerSimulator()
result = simulator.run(qc, shots=1000).result()
counts = result.get_counts()

print("\nResultados da medição:", counts)
# Você obterá a resposta correta com 100% de probabilidade, por exemplo {'11': 1000}
```

Neste exemplo simples, o oráculo e o operador de difusão foram construídos usando uma combinação de portas básicas (H, X, CZ). No caso de $N=4$, a resposta correta $|11\rangle$ é obtida teoricamente com 100% de probabilidade com uma única iteração. Você pode sentir diretamente a partir do código os poderes do "paralelismo" e "interferência" intrínsecos aos circuitos quânticos.

À medida que a escala aumenta, o design do oráculo e a implementação da porta multi-controlada (como a Multi-Controlled Toffoli) do operador de difusão se tornam mais complexos, mas a estrutura básica continua a mesma, não importa o quanto o número de qubits aumente.

## 6. O algoritmo de Grover e a criptografia

### Efeitos sobre a criptografia simétrica

O AES-128 tem $2^{128}$ chaves possíveis. Em uma busca não estruturada ideal por uma única chave correta, Grover requer cerca de $(\pi/4)2^{64}$ consultas a um oráculo quântico. Isso não equivale a testar AES $2^{64}$ vezes em um computador clássico: o oráculo precisa implementar AES em um circuito quântico reversível e verificar as chaves candidatas.

O custo real do ataque inclui número e profundidade de portas quânticas, correção de erros, tempo de execução e paralelização. As iterações de Grover são seriais; paralelizá-las não mantém gratuitamente o mesmo ganho quadrático. O NIST explica que o custo do hardware quântico e essa exigência serial podem deixar a vantagem prática de Grover contra o AES pequena ou inexistente. A orientação atual do NIST permite continuar usando AES-128, AES-192 e AES-256, supondo que nenhuma nova fraqueza criptanalítica seja descoberta. Portanto, não é correto dizer que computadores quânticos tornaram o AES-128 praticamente inseguro ou que o NIST exige universalmente a migração para AES-256. ([FAQ do NIST sobre criptografia pós-quântica](https://csrc.nist.gov/Projects/Post-Quantum-Cryptography/faqs))

Para AES-256, o número ideal de consultas de Grover é cerca de $(\pi/4)2^{128}$. Um espaço de chaves maior oferece margem adicional, mas a complexidade de consultas, por si só, não demonstra que um ataque seja prático.

### Funções hash e criptografia de chave pública

Grover reduz quadraticamente as consultas de uma busca genérica por pré-imagem. A busca por colisões de hash é um problema diferente e não deve receber a complexidade de Grover para pré-imagens. Os critérios pós-quânticos do NIST tratam a busca de chaves AES e a busca de colisões SHA-3 como ataques de referência separados. Isso não sustenta a afirmação de que Grover provocou uma migração geral para SHA-384 ou SHA-512. ([Critérios de avaliação do NIST](https://csrc.nist.gov/Projects/Post-Quantum-Cryptography/Post-Quantum-Cryptography-Standardization/Evaluation-Criteria/Security-%28Evaluation-Criteria%29))

A criptografia de chave pública enfrenta outra ameaça: um computador quântico tolerante a falhas e suficientemente grande poderia ameaçar RSA e a criptografia de curvas elípticas com o algoritmo de Shor. Isso é distinto da busca de chaves simétricas por Grover.

## 7. Aplicações e direções de pesquisa

### Busca em problemas NP-completos

Em um problema SAT com $n$ variáveis, uma busca exaustiva pode examinar até $2^n$ atribuições. No modelo ideal de oráculo, Grover reduz as consultas a $O(2^{n/2})$ quando há uma solução. É uma melhoria quadrática, mas continua exponencial em $n$; não torna os problemas NP-completos geralmente fáceis. Também são estudados métodos híbridos que combinam heurísticas clássicas e busca quântica.

### Aprendizado de máquina quântico e caminhadas quânticas

Amplificação e estimativa de amplitude são estudadas como componentes de alguns algoritmos quânticos de aprendizado de máquina e otimização. Qualquer benefício depende da construção do oráculo, carregamento dos dados, correção de erros e modelo de custos; isso não demonstra uma aceleração geral do aprendizado.

Caminhadas quânticas são outro quadro para buscas em espaços estruturados, como grafos. Algumas construções se relacionam à amplificação de amplitude de Grover, mas não é preciso descrever todas as caminhadas quânticas como uma generalização simples do algoritmo. O desempenho depende do grafo e do modelo de custos. ([Algoritmos de busca](/pt/p/search-algorithms-linear-binary-hash-table-principles/))

## 8. Conclusão: complexidade de consultas e custo de execução ([Grover, 1996](https://arxiv.org/abs/quant-ph/9605043); [Zalka, 1999](https://arxiv.org/abs/quant-ph/9711070))

O resultado de Grover é uma redução quadrática do número de consultas para busca não estruturada em um modelo ideal de oráculo. Com $N$ candidatos e uma solução, a busca clássica exige $O(N)$ consultas, enquanto a busca quântica exige $O(\sqrt{N})$. Isso, por si só, não prova que o tempo real, o consumo de energia ou o custo total serão menores que na computação clássica.

Uma comparação prática deve incluir a implementação e verificação do oráculo, a preparação dos dados, a correção de erros quânticos e a execução serial. A possibilidade de obter vantagem depende da estrutura do problema, do acesso aos dados e do desempenho do hardware quântico e dos métodos clássicos. A busca de Grover é um resultado fundamental dos algoritmos quânticos, mas sua complexidade de consultas não equivale a uma vantagem geral de tempo de execução.
