---
title: "Algoritmo de Euclides: cálculo eficiente del máximo común divisor"
description: "Una guía completa sobre el algoritmo de Euclides para calcular el máximo común divisor (MCD), que abarca su mecánica, implementación, complejidad, el teorema de Lamé, el algoritmo de Euclides extendido y sus aplicaciones en la criptografía RSA."
slug: "euclidean-algorithm"
date: 2026-09-20T15:00:00+09:00
lastmod: 2026-12-13T00:00:00+09:00
image: "eyecatch.jpg"
categories: ["mathematics"]
tags: ["algorithm", "math", "python", "cpp", "gcd", "cryptography"]
---

# ¿Qué es el algoritmo de Euclides?

El algoritmo de Euclides es un método iterativo para hallar el máximo común divisor (MCD) de dos enteros no negativos, excluido el par (0, 0). Las proposiciones 1–2 del libro VII de los *Elementos* describen procedimientos repetidos para encontrar una medida común. La forma moderna con cociente y resto expresa la misma idea básica, pero el origen exacto del método y que Euclides lo inventara no están establecidos. Véase la [proposición 2 del libro VII](https://www.claymath.org/library/historical/euclid/files/elem.7.2.html).

El método repite divisiones con resto y no necesita factorizar ninguno de los números. Calcula MCD de forma eficiente incluso para enteros grandes. Su número de pasos crece logarítmicamente con los valores de entrada; esto cuenta divisiones, no el coste de cada división con enteros de precisión arbitraria.

## Teorema básico y mecánica

Sea $\gcd(a, b)$ el máximo común divisor de dos números naturales $a$ y $b$ (donde $a \ge b$).
El algoritmo de Euclides se basa en el siguiente teorema simple:

$$
a = bq + r \implies \gcd(a, b) = \gcd(b, r)
$$

En otras palabras, utiliza la propiedad: "Cuando $a$ se divide por $b$ , con el cociente $q$ y el resto $r$ , el MCD de $a$ y $b$ es igual al MCD de $b$ y $r$ ."

En esta fórmula, suponga $a\ge b>0$, donde $q$ es el cociente y el resto $r$ cumple $0\le r<b$. Si $b=0$, el algoritmo termina y devuelve $a$.

### Demostración del teorema

¿Por qué se cumple $\gcd(a, b) = \gcd(b, r)$ ? Vamos a demostrarlo brevemente.

1. Sea $d$ un divisor común cualquiera de $a$ y $b$ . Entonces, podemos expresar $a = md$ y $b = nd$ (donde $m, n$ son enteros).
2. De $a = bq + r$ , obtenemos $r = a - bq$ .
3. Sustituyendo las expresiones en esto nos da $r = md - (nd)q = d(m - nq)$ .
4. Dado que $m - nq$ es un entero, $d$ también es un divisor de $r$ . Por lo tanto, cualquier divisor común $d$ de $a$ y $b$ es también un divisor común de $b$ y $r$ .
5. A la inversa, sea $e$ un divisor común de $b$ y $r$ , que se puede escribir como $b = k e$ y $r = l e$ .
6. $a = bq + r = (k e)q + l e = e(kq + l)$ , lo que hace que $e$ sea un divisor de $a$ . Así, cualquier divisor común $e$ de $b$ y $r$ es también un divisor común de $a$ y $b$ .
7. Por lo tanto, el conjunto de divisores comunes de $\{a, b\}$ coincide perfectamente con el conjunto de divisores comunes de $\{b, r\}$ , y sus valores máximos (los máximos comunes divisores) también son iguales. $\blacksquare$

## Diagrama de flujo del algoritmo

Aprovechando esta propiedad, el algoritmo de Euclides realiza divisiones repetidamente hasta que el resto llega a $0$ .

```mermaid
flowchart TD
    Start["Inicio: Introducir a, b"] --> Check{"b == 0 ?"}
    Check -- "Yes" --> End["El MCD es a"]
    Check -- "No" --> Calc["r = a % b"]
    Calc --> Update["a = b, b = r"]
    Update --> Check
```

## Ejemplo de cálculo paso a paso

Como ejemplo, encontremos el máximo común divisor de $a = 1071$ y $b = 1029$ .

1. $1071 \div 1029 = 1 \cdots 42$ (actualizar a $a=1029, b=42$)
2. $1029 \div 42 = 24 \cdots 21$ (actualizar a $a=42, b=21$)
3. $42 \div 21 = 2 \cdots 0$ (terminar ya que el resto es $0$)

El último divisor restante, $21$ , es el máximo común divisor de $1071$ y $1029$ .

## Implementación programática

### Implementación en Python

En Python, existen métodos que utilizan funciones recursivas y métodos que utilizan bucles `while` . El método de bucle es más rápido porque carece de la sobrecarga de las llamadas a funciones.

La versión recursiva es útil para aprender, pero Python limita la profundidad de recursión; para entradas muy grandes, use la versión con bucle.

```python
def gcd_loop(a: int, b: int) -> int:
    """
    Implementación del algoritmo de Euclides usando un bucle
    """
    while b != 0:
        a, b = b, a % b
    return a

def gcd_recursive(a: int, b: int) -> int:
    """
    Implementación del algoritmo de Euclides usando recursión
    """
    if b == 0:
        return a
    return gcd_recursive(b, a % b)

print(gcd_loop(1071, 1029))  # Salida: 21
```

### Implementación en C++

En C++17 y posteriores, `std::gcd` está estandarizado en el encabezado `<numeric>` , pero si tuviera que implementarlo usted mismo, se vería así: [cppreference](https://en.cppreference.com/w/cpp/numeric/gcd).

```cpp
#include <iostream>

// Función para calcular el máximo común divisor (versión recursiva)
int gcd(int a, int b) {
    if (b == 0) {
        return a;
    }
    return gcd(b, a % b);
}

int main() {
    std::cout << "GCD: " << gcd(1071, 1029) << std::endl; // Salida: 21
    return 0;
}
```

## Complejidad temporal y teorema de [Lamé](https://kenji.blog/es/p/lame/)

¿Qué tan rápido es el algoritmo de Euclides? En cuanto a su complejidad computacional, el **teorema de Lamé** (Lamé's theorem), demostrado por el matemático francés [Gabriel Lamé](https://kenji.blog/es/p/lame/) en 1844, es muy conocido.

> **Teorema de [Lamé](https://kenji.blog/es/p/lame/)**
> El número de pasos de división requeridos para aplicar el algoritmo de Euclides a dos números naturales $a, b$ ($a > b$) es como máximo $5$ veces el número de dígitos en la representación decimal de $b$ . [MathWorld](https://mathworld.wolfram.com/LamesTheorem.html).

Como resultado, la complejidad temporal del algoritmo es [$O(\log(\min(a, b)))$](https://kenji.blog/es/p/time-space-complexity-big-o-notation-examples/) .

Esta cota logarítmica supone que ambas entradas son positivas. Si una de ellas es cero, el bucle termina en una iteración como máximo.

Este es un límite para el número de divisiones; con enteros de precisión arbitraria, el coste de cada división también crece con la longitud de la entrada.

El peor de los casos (donde se maximiza el número de divisiones) ocurre cuando se proporcionan dos números consecutivos de la sucesión de [Fibonacci](https://kenji.blog/es/p/fibonacci/). Por ejemplo, en el proceso de encontrar el MCD de $F_{n+2}$ y $F_{n+1}$ , el cociente es siempre $1$ , transitando continuamente a números de [Fibonacci](https://kenji.blog/es/p/fibonacci/) más pequeños.

## Algoritmo de Euclides extendido

Una extensión del algoritmo para encontrar enteros $x, y$ que satisfagan la siguiente identidad de Bézout (Bézout's identity), además de encontrar el máximo común divisor, se llama **algoritmo de Euclides extendido** (Extended Euclidean algorithm).

$$
ax + by = \gcd(a, b)
$$

### Implementación del algoritmo de Euclides extendido

En el proceso de retorno de las llamadas recursivas, retrocedemos para calcular los coeficientes $x$ e $y$ .

```python
def ext_gcd(a: int, b: int) -> tuple[int, int, int]:
    """
    Función que devuelve (gcd, x, y) satisfaciendo ax + by = gcd(a, b)
    """
    if b == 0:
        return a, 1, 0
    
    g, x1, y1 = ext_gcd(b, a % b)
    x = y1
    y = x1 - (a // b) * y1
    
    return g, x, y

g, x, y = ext_gcd(111, 30)
print(f"gcd: {g}, x: {x}, y: {y}")
# Salida: gcd: 3, x: 3, y: -11
# Comprobación: 111 * 3 + 30 * (-11) = 333 - 330 = 3
```

## Aplicaciones en la sociedad moderna (Criptografía [RSA](https://kenji.blog/es/p/modern-cryptography-public-key-hash-signature/), etc.)

El algoritmo de Euclides extendido no es solo un rompecabezas matemático, sino una tecnología esencial que respalda la sociedad moderna de Internet.
Un excelente ejemplo es la **criptografía [RSA](https://kenji.blog/es/p/modern-cryptography-public-key-hash-signature/)** . En el proceso de generación de claves del cifrado RSA, es necesario encontrar una clave privada $d$ (inverso modular) que satisfaga $e d \equiv 1 \pmod{\phi(N)}$ para un número dado $e$ y la [función indicatriz de Euler](https://kenji.blog/es/p/euler/) $\phi(N)$ .

En la generación de claves RSA, se elige $e$ de modo que $\gcd(e, \phi(N))=1$; esta condición garantiza que exista el inverso modular $d$.
Debido a que esto se puede reorganizar en la forma $ed + k\phi(N) = 1$ , podemos usar el algoritmo de Euclides extendido para calcular $d$ a velocidades extremadamente altas.

## Conclusión

El libro VII de los *Elementos* conserva un procedimiento antiguo para hallar una medida común, relacionado con este método. Hoy el algoritmo sigue siendo una forma práctica de calcular MCD; su versión extendida también permite hallar inversos modulares usados en RSA.
