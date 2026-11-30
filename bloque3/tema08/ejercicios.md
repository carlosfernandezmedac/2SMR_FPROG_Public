# Ejercicios — Tema 8

> Empieza por los de **Contar**. Los de **Acumular** y **for + if** llevan una pista.
> En cada ejercicio, antes de escribir el código, piensa: ¿desde dónde empieza `i`? ¿hasta dónde llega? ¿cuánto suma cada vuelta?

---

## A. Contar

### Ejercicio 1 — Del 1 al 10
Muestra los números del 1 al 10, uno por línea.

<details><summary>✅ Solución</summary>

```java
public class Del1al10 {
    public static void main(String[] args) {
        for (int i = 1; i <= 10; i++) {
            System.out.println(i);
        }
    }
}
```
</details>

### Ejercicio 2 — Despegue
Muestra la cuenta atrás de 10 a 1 y, al final, `¡Despegue!`.

> Pista: el mensaje final va **fuera** del bucle.

<details><summary>✅ Solución</summary>

```java
public class Despegue {
    public static void main(String[] args) {
        for (int i = 10; i >= 1; i--) {
            System.out.println(i);
        }
        System.out.println("¡Despegue!");
    }
}
```
</details>

### Ejercicio 3 — Pares
Muestra los números pares del 2 al 20 **sin** usar `if` (cambia el paso).

<details><summary>✅ Solución</summary>

```java
public class Pares2a20 {
    public static void main(String[] args) {
        for (int i = 2; i <= 20; i += 2) {
            System.out.println(i);
        }
    }
}
```
</details>

### Ejercicio 4 — Tabla de multiplicar
Pide un número y muestra su tabla del 1 al 10.

```
Número: 7
7 x 1 = 7
7 x 2 = 14
...
7 x 10 = 70
```

<details><summary>✅ Solución</summary>

```java
import java.util.Scanner;

public class TablaMultiplicar {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        System.out.print("Número: ");
        int n = sc.nextInt();

        for (int i = 1; i <= 10; i++) {
            System.out.println(n + " x " + i + " = " + n * i);
        }
    }
}
```
</details>

---

## B. Acumular y contar

### Ejercicio 5 — Suma de 1 a N
Pide N y muestra la suma de 1 a N.

```
N: 10
La suma de 1 a 10 es 55
```

> Pista: `int suma = 0;` **antes** del bucle.

<details><summary>✅ Solución</summary>

```java
import java.util.Scanner;

public class SumaN {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        System.out.print("N: ");
        int n = sc.nextInt();

        int suma = 0;
        for (int i = 1; i <= n; i++) {
            suma += i;
        }
        System.out.println("La suma de 1 a " + n + " es " + suma);
    }
}
```
</details>

### Ejercicio 6 — Media de notas
Pide cuántas notas hay (N), luego las N notas (enteros) y muestra la media (con decimales).

```
¿Cuántas notas? 4
Nota 1: 7
Nota 2: 5
Nota 3: 9
Nota 4: 3
Media: 6.0
```

> Pista: con `suma / n` (enteros) la media sale mal. Acuérdate del *casting* del Tema 4.

<details><summary>✅ Solución</summary>

```java
import java.util.Scanner;

public class MediaNotas {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        System.out.print("¿Cuántas notas? ");
        int n = sc.nextInt();

        int suma = 0;
        for (int i = 1; i <= n; i++) {
            System.out.print("Nota " + i + ": ");
            suma += sc.nextInt();
        }

        double media = (double) suma / n;   // sin el (double), la división sería entera
        System.out.println("Media: " + media);
    }
}
```
</details>

### Ejercicio 7 — Pares e impares
Pide cuántos números vas a introducir y luego los números. Muestra cuántos son pares y cuántos impares.

```
¿Cuántos números? 5
Número 1: 3
Número 2: 8
Número 3: 10
Número 4: 7
Número 5: 1
Pares: 2
Impares: 3
```

> Pista: un `if`-`else` dentro del `for`, con dos contadores.

<details><summary>✅ Solución</summary>

```java
import java.util.Scanner;

public class ParesImpares {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        System.out.print("¿Cuántos números? ");
        int n = sc.nextInt();

        int pares = 0;
        int impares = 0;
        for (int i = 1; i <= n; i++) {
            System.out.print("Número " + i + ": ");
            int numero = sc.nextInt();
            if (numero % 2 == 0) {
                pares++;
            } else {
                impares++;
            }
        }
        System.out.println("Pares: " + pares);
        System.out.println("Impares: " + impares);
    }
}
```
</details>

### Ejercicio 8 — Factorial
Pide un número `n` y muestra `n!` (el producto de 1 a n). `5! = 1·2·3·4·5 = 120`. Por convención, `0! = 1`.

```
Número: 5
5! = 120
```

> Pista: el acumulador de un producto empieza en **1**. Usa `long`: el factorial crece muy rápido.

<details><summary>✅ Solución</summary>

```java
import java.util.Scanner;

public class Factorial {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        System.out.print("Número: ");
        int n = sc.nextInt();

        long resultado = 1;                 // al multiplicar se empieza en 1, no en 0
        for (int i = 2; i <= n; i++) {
            resultado *= i;
        }
        System.out.println(n + "! = " + resultado);
    }
}
```
</details>

### Ejercicio 9 — Potencia
Pide base y exponente (enteros ≥ 0) y calcula `base^exponente` **sin** usar `Math.pow`, multiplicando en un bucle.

```
Base: 2
Exponente: 10
2^10 = 1024
```

<details><summary>✅ Solución</summary>

```java
import java.util.Scanner;

public class Potencia {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        System.out.print("Base: ");
        int base = sc.nextInt();
        System.out.print("Exponente: ");
        int exponente = sc.nextInt();

        long resultado = 1;
        for (int i = 1; i <= exponente; i++) {
            resultado *= base;
        }
        System.out.println(base + "^" + exponente + " = " + resultado);
    }
}
```
</details>

### Ejercicio 10 — Máximo y mínimo
Pide cuántos números vas a introducir y luego los números. Muestra el mayor y el menor.

```
¿Cuántos números? 5
Número 1: 4
Número 2: 9
Número 3: 2
Número 4: 7
Número 5: 5
Máximo: 9
Mínimo: 2
```

> Pista: no inicialices el máximo en `0` (¿y si todos son negativos?). Lee el primer número **antes** del bucle y empieza el `for` en 2.

<details><summary>✅ Solución</summary>

```java
import java.util.Scanner;

public class MaxMin {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        System.out.print("¿Cuántos números? ");
        int n = sc.nextInt();

        System.out.print("Número 1: ");
        int maximo = sc.nextInt();          // el primero es, de momento, el máximo y el mínimo
        int minimo = maximo;

        for (int i = 2; i <= n; i++) {      // empieza en 2: el 1 ya se ha leído
            System.out.print("Número " + i + ": ");
            int numero = sc.nextInt();
            if (numero > maximo) {
                maximo = numero;
            }
            if (numero < minimo) {
                minimo = numero;
            }
        }
        System.out.println("Máximo: " + maximo);
        System.out.println("Mínimo: " + minimo);
    }
}
```
</details>

---

## C. `for` + `if`

### Ejercicio 11 — Múltiplos de 7
Muestra los múltiplos de 7 entre 1 y 50 y, al final, cuántos hay.

```
7
14
...
49
Hay 7 múltiplos
```

<details><summary>✅ Solución</summary>

```java
public class Multiplos7 {
    public static void main(String[] args) {
        int cuantos = 0;
        for (int i = 1; i <= 50; i++) {
            if (i % 7 == 0) {
                System.out.println(i);
                cuantos++;
            }
        }
        System.out.println("Hay " + cuantos + " múltiplos");
    }
}
```
</details>

### Ejercicio 12 — ¿Es primo? (reto)
Pide un número y di si es primo. Un número es primo si es ≥ 2 y solo es divisible entre 1 y entre sí mismo.

```
Número: 7      → 7 es primo
Número: 8      → 8 no es primo
Número: 1      → 1 no es primo
```

> Pista: parte de `boolean primo = true`; recorre de 2 a `n - 1` y, si `n % i == 0`, pon `primo = false`. Decide después de acabar el bucle.

<details><summary>✅ Solución</summary>

```java
import java.util.Scanner;

public class EsPrimo {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        System.out.print("Número: ");
        int n = sc.nextInt();

        boolean primo = n >= 2;             // 0, 1 y los negativos no son primos
        for (int i = 2; i < n; i++) {
            if (n % i == 0) {
                primo = false;              // ha aparecido un divisor
            }
        }

        if (primo) {
            System.out.println(n + " es primo");
        } else {
            System.out.println(n + " no es primo");
        }
    }
}
```
</details>

---

## D. `for` dentro de `for` (reto)

### Ejercicio 13 — Rectángulo
Pide filas y columnas y dibuja un rectángulo de `*`.

```
Filas: 2
Columnas: 6
******
******
```

<details><summary>✅ Solución</summary>

```java
import java.util.Scanner;

public class RectanguloN {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        System.out.print("Filas: ");
        int filas = sc.nextInt();
        System.out.print("Columnas: ");
        int columnas = sc.nextInt();

        for (int f = 1; f <= filas; f++) {
            for (int c = 1; c <= columnas; c++) {
                System.out.print("*");
            }
            System.out.println();
        }
    }
}
```
</details>

### Ejercicio 14 — Triángulo
Pide la altura y dibuja un triángulo de `*`.

```
Altura: 4
*
**
***
****
```

> Pista: en la fila `f` hay `f` asteriscos; el límite del bucle interior es `fila`.

<details><summary>✅ Solución</summary>

```java
import java.util.Scanner;

public class Triangulo {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        System.out.print("Altura: ");
        int altura = sc.nextInt();

        for (int fila = 1; fila <= altura; fila++) {
            for (int c = 1; c <= fila; c++) {   // en la fila 1 hay 1 *, en la 2 hay 2...
                System.out.print("*");
            }
            System.out.println();
        }
    }
}
```
</details>

---

## E. Predice la salida

Traza cada código a mano (tabla de `i`) **antes** de ejecutarlo.

### Predice 1
```java
public class Predice1 {
    public static void main(String[] args) {
        for (int i = 0; i < 5; i += 2) {
            System.out.print(i + " ");
        }
    }
}
```
<details><summary>✅ Solución</summary>

`0 2 4 ` (en una línea). `i` vale 0, 2, 4; con `i = 6` ya no se cumple `i < 5`.
</details>

### Predice 2
```java
public class Predice2 {
    public static void main(String[] args) {
        int x = 0;
        for (int i = 1; i <= 4; i++) {
            x += i * 2;
        }
        System.out.println(x);
    }
}
```
<details><summary>✅ Solución</summary>

`20`. `x` suma 2 + 4 + 6 + 8.
</details>

### Predice 3
```java
public class Predice3 {
    public static void main(String[] args) {
        int c = 0;
        for (int i = 1; i <= 10; i++) {
            if (i % 2 == 0) {
                c++;
            }
        }
        System.out.println(c);
    }
}
```
<details><summary>✅ Solución</summary>

`5`. Cuenta los pares entre 1 y 10: 2, 4, 6, 8, 10.
</details>

### Predice 4
```java
public class Predice4 {
    public static void main(String[] args) {
        for (int i = 1; i <= 2; i++) {
            for (int j = 1; j <= 3; j++) {
                System.out.print(i * j + " ");
            }
            System.out.println();
        }
    }
}
```
<details><summary>✅ Solución</summary>

```
1 2 3 
2 4 6 
```
Fila `i = 1`: 1·1, 1·2, 1·3. Fila `i = 2`: 2·1, 2·2, 2·3.
</details>

### Predice 5
```java
public class Predice5 {
    public static void main(String[] args) {
        for (int i = 3; i >= 1; i--) {
            System.out.print(i);
        }
        System.out.println("!");
    }
}
```
<details><summary>✅ Solución</summary>

`321!`. Los números salen pegados (`print`) y el `!` se escribe una vez, fuera del bucle.
</details>

---

## F. Encuentra el error

### Error 1 — Debería salir "Hola" tres veces, pero solo sale una
```java
for (int i = 1; i <= 3; i++);
{
    System.out.println("Hola");
}
```
<details><summary>✅ Solución</summary>

El `;` tras el `for` hace que el cuerpo sea vacío. Hay que quitarlo:

```java
public class Err1ok {
    public static void main(String[] args) {
        for (int i = 1; i <= 3; i++) {
            System.out.println("Hola");
        }
    }
}
```
</details>

### Error 2 — Debería mostrar del 1 al 10, pero termina en el 9
```java
for (int i = 1; i < 10; i++) {
    System.out.println(i);
}
```
<details><summary>✅ Solución</summary>

`i < 10` deja fuera el 10. Debe ser `i <= 10`:

```java
public class Err2ok {
    public static void main(String[] args) {
        for (int i = 1; i <= 10; i++) {
            System.out.println(i);
        }
    }
}
```
</details>

### Error 3 — No compila
```java
for (int i = 1; i <= 5; i++) {
    int suma = 0;
    suma += i;
}
System.out.println("Suma: " + suma);
```
<details><summary>✅ Solución</summary>

`suma` está declarada **dentro** del `for`, así que fuera no existe (y se reiniciaría en cada vuelta). Se declara antes del bucle:

```java
public class Err3ok {
    public static void main(String[] args) {
        int suma = 0;
        for (int i = 1; i <= 5; i++) {
            suma += i;
        }
        System.out.println("Suma: " + suma);
    }
}
```
Muestra `Suma: 15`.
</details>

### Error 4 — La media de 7 y 2 sale 3.0 y debería ser 3.5
```java
int suma = 7;
int n = 2;
double media = suma / n;
System.out.println("Media: " + media);
```
<details><summary>✅ Solución</summary>

`suma / n` divide **enteros** (da 3) y después se guarda como `3.0`. Se convierte antes de dividir:

```java
public class Err4ok {
    public static void main(String[] args) {
        int suma = 7;
        int n = 2;
        double media = (double) suma / n;
        System.out.println("Media: " + media);
    }
}
```
</details>
