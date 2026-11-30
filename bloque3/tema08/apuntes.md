# Tema 8 — Repetir con `for`

> Hasta ahora: secuencia (Temas 1–4) y selección (Temas 5–7). Falta la tercera pieza: **repetición**.
> Este tema solo usa lo que ya sabes: variables, `Scanner`, operadores, `if`, `else if` y `switch`.
> `while` y `do-while` se verán después; los arrays, más adelante.

## Índice
1. [El problema: repetir](#1-el-problema-repetir)
2. [Anatomía del `for`](#2-anatomía-del-for)
3. [Incremento y asignación compuesta](#3-incremento-y-asignación-compuesta)
4. [Contar hacia arriba, hacia abajo y de n en n](#4-contar-hacia-arriba-hacia-abajo-y-de-n-en-n)
5. [Qué se puede hacer con un `for`](#5-qué-se-puede-hacer-con-un-for)
6. [Combinar `for` con `if`](#6-combinar-for-con-if)
7. [`for` dentro de `for`](#7-for-dentro-de-for)
8. [Errores típicos](#8-errores-típicos)
9. [¿Cuándo `for`?](#9-cuándo-for)

---

## 1. El problema: repetir

Mostrar "Hola" cinco veces sin bucle:

```java
System.out.println("Hola");
System.out.println("Hola");
System.out.println("Hola");
System.out.println("Hola");
System.out.println("Hola");
```

¿Y si fueran 1000? ¿Y si el número lo decide el usuario? Para eso está `for`:

```java
public class Hola5 {
    public static void main(String[] args) {
        for (int i = 1; i <= 5; i++) {
            System.out.println("Hola");
        }
    }
}
```

Cambiar de 5 a 1000 veces es cambiar **un número**.

---

## 2. Anatomía del `for`

```java
for (inicio; condición; paso) {
    // cuerpo: se repite mientras la condición sea true
}
```

| Parte | Qué hace | En `int i = 1; i <= 5; i++` |
|---|---|---|
| **inicio** | se ejecuta **una sola vez**, al empezar | `int i = 1` |
| **condición** | se mira **antes de cada vuelta**; si es `false`, el bucle termina | `i <= 5` |
| **paso** | se ejecuta **al final de cada vuelta** | `i++` |

```java
public class Contar1a5 {
    public static void main(String[] args) {
        for (int i = 1; i <= 5; i++) {
            System.out.println(i);
        }
    }
}
```

Salida: `1`, `2`, `3`, `4`, `5` (una por línea).

**Traza** (así hay que "ejecutar" un bucle a mano):

| Vuelta | `i` al empezar | ¿`i <= 5`? | Muestra | Al final `i++` |
|---|---|---|---|---|
| 1 | 1 | sí | 1 | 2 |
| 2 | 2 | sí | 2 | 3 |
| 3 | 3 | sí | 3 | 4 |
| 4 | 4 | sí | 4 | 5 |
| 5 | 5 | sí | 5 | 6 |
| — | 6 | **no** → sale | | |

```mermaid
flowchart TD
    A([Inicio]) --> B[int i = 1]
    B --> C{i <= 5?}
    C -- Sí --> D[/Mostrar i/]
    D --> E[i++]
    E --> C
    C -- No --> F([Fin])
```

Fíjate en que el rombo es el mismo de un `if`, pero **la flecha vuelve hacia atrás**.

---

## 3. Incremento y asignación compuesta

```java
int x = 10;
x++;        // x = x + 1  -> 11
x--;        // x = x - 1  -> 10
x += 5;     // x = x + 5  -> 15
x -= 3;     // x = x - 3  -> 12
x *= 2;     // x = x * 2  -> 24
```

---

## 4. Contar hacia arriba, hacia abajo y de n en n

| Quiero recorrer… | `for` |
|---|---|
| 1, 2, … 10 | `for (int i = 1; i <= 10; i++)` |
| 0, 1, … 9 (10 veces) | `for (int i = 0; i < 10; i++)` |
| 10, 9, … 1 | `for (int i = 10; i >= 1; i--)` |
| 2, 4, … 20 | `for (int i = 2; i <= 20; i += 2)` |
| N veces (N lo da el usuario) | `for (int i = 1; i <= n; i++)` |

Cuenta atrás (el mensaje final va **fuera** del bucle, así que sale una vez):

```java
public class CuentaAtras {
    public static void main(String[] args) {
        for (int i = 5; i >= 1; i--) {
            System.out.println(i);
        }
        System.out.println("¡Despegue!");   // fuera del bucle: se ejecuta una vez
    }
}
```

De 5 en 5:

```java
public class DeCincoEnCinco {
    public static void main(String[] args) {
        for (int i = 0; i <= 20; i += 5) {
            System.out.println(i);
        }
    }
}
```

---

## 5. Qué se puede hacer con un `for`

Casi todo lo que hace un `for` es una de estas cinco cosas.

### a) Repetir una acción
Es el `Hola` del apartado 1.

### b) Acumular (sumar, multiplicar)
El acumulador se declara **antes** del bucle y se actualiza **dentro**.

```java
public class Suma1a10 {
    public static void main(String[] args) {
        int suma = 0;                       // el acumulador se declara FUERA del for
        for (int i = 1; i <= 10; i++) {
            suma += i;                      // suma = suma + i
        }
        System.out.println("La suma es " + suma);
    }
}
```

| Quiero calcular… | Valor inicial | Dentro del bucle |
|---|---|---|
| una suma | `0` | `suma += i;` |
| un producto (factorial, potencia) | `1` | `resultado *= i;` |
| un contador | `0` | `contador++;` |
| un máximo / mínimo | el **primer** dato leído | `if (dato > maximo) { maximo = dato; }` |

> 💡 Si un producto empieza en `0`, el resultado será siempre `0`.

### c) Contar (con un `if` dentro)

```java
public class ContarPares {
    public static void main(String[] args) {
        int pares = 0;                      // contador, empieza en 0
        for (int i = 1; i <= 20; i++) {
            if (i % 2 == 0) {
                pares++;
            }
        }
        System.out.println("Pares: " + pares);
    }
}
```

### d) Pedir N datos al usuario
El número de vueltas lo decide el usuario:

```java
import java.util.Scanner;

public class SumaDatos {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        System.out.print("¿Cuántos números? ");
        int n = sc.nextInt();

        int suma = 0;
        for (int i = 1; i <= n; i++) {
            System.out.print("Número " + i + ": ");
            int numero = sc.nextInt();
            suma += numero;
        }
        System.out.println("Suma: " + suma);
    }
}
```

Con `3`, `4`, `5`, `6` → `Suma: 15`.

### e) Tablas

```java
public class Tabla5 {
    public static void main(String[] args) {
        for (int i = 1; i <= 10; i++) {
            System.out.println("5 x " + i + " = " + 5 * i);
        }
    }
}
```

---

## 6. Combinar `for` con `if`

Dentro del cuerpo de un `for` vale **todo lo de los Temas 5, 6 y 7**: `if`, `else if`, `switch`…
La regla de siempre sigue igual: **la condición más restrictiva, primero** (ver el caso práctico `FizzBuzz`).

```java
for (int i = 1; i <= 10; i++) {
    if (i % 2 == 0) {
        System.out.println(i + " es par");
    } else {
        System.out.println(i + " es impar");
    }
}
```

---

## 7. `for` dentro de `for`

Igual que un `if` dentro de un `if`. Por cada vuelta del bucle de fuera, el de dentro da **todas** las suyas:

```java
public class Rectangulo {
    public static void main(String[] args) {
        for (int fila = 1; fila <= 3; fila++) {
            for (int col = 1; col <= 5; col++) {
                System.out.print("*");
            }
            System.out.println();           // salto de línea al acabar cada fila
        }
    }
}
```

Salida:

```
*****
*****
*****
```

- `print` escribe **sin** salto de línea; `println` lo añade.
- El `println()` vacío está **fuera** del bucle interior pero **dentro** del exterior: cierra cada fila.

---

## 8. Errores típicos

**1. Punto y coma después del `for`** — el bucle repite "nada" y el bloque se ejecuta una vez:

```java
for (int i = 1; i <= 3; i++);        // ❌ el ; termina el for
{
    System.out.println("Hola");      // sale UNA vez, no tres
}
```

**2. `<` en vez de `<=` (o al revés)** — se pasa o se queda corto en uno:

```java
for (int i = 1; i < 10; i++)         // ❌ llega hasta 9; para llegar a 10: i <= 10
```

**3. Contar en sentido contrario al paso** — el bucle no termina nunca:

```java
for (int i = 1; i <= 5; i--)         // ❌ i vale 1, 0, -1, -2…  y siempre es <= 5
```

Se para con el botón de parar del IDE (o `Ctrl + C` en la terminal).

**4. Declarar el acumulador dentro del bucle** — se crea de nuevo en cada vuelta y, además, **fuera no existe**:

```java
for (int i = 1; i <= 5; i++) {
    int suma = 0;                    // ❌ declarada dentro
    suma += i;
}
System.out.println("Suma: " + suma); // error: cannot find symbol
```

**5. Usar `i` fuera del `for`** — la variable del `for` solo existe dentro de él (es el ámbito del Tema 5):

```java
for (int i = 1; i <= 3; i++) {
    System.out.println(i);
}
System.out.println(i);               // error: cannot find symbol
```

**6. División entera en la media**:

```java
int suma = 7; int n = 2;
double media = suma / n;             // ❌ 3.0 (se divide como enteros)
double media2 = (double) suma / n;   // ✅ 3.5
```

---

## 9. ¿Cuándo `for`?

Usa `for` cuando **sabes cuántas vueltas** vas a dar (10 veces, N veces, del 1 al 100…).
Cuando **no** lo sabes ("hasta que el usuario escriba 0"), se usará `while` o `do-while`, que vienen después.
