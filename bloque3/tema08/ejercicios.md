# Ejercicios — Tema 8

> Empieza por los de **Contar**. Los de **Acumular** y **for + if** llevan una pista.
> En cada ejercicio, antes de escribir el código, piensa: ¿desde dónde empieza `i`? ¿hasta dónde llega? ¿cuánto suma cada vuelta?

---

## A. Contar

### Ejercicio 1 — Del 1 al 10
Muestra los números del 1 al 10, uno por línea.


### Ejercicio 2 — Despegue
Muestra la cuenta atrás de 10 a 1 y, al final, `¡Despegue!`.


### Ejercicio 3 — Pares
Muestra los números pares del 2 al 20 **usando** usar `for`.


### Ejercicio 4 — Tabla de multiplicar
Pide un número y muestra su tabla del 1 al 10.

```
Número: 7
7 x 1 = 7
7 x 2 = 14
...
7 x 10 = 70
```

---

## B. Acumular y contar

### Ejercicio 5 — Suma de 1 a N
Pide N y muestra la suma de 1 a N.

```
N: 10
La suma de 1 a 10 es 55
```
---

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
---

### Ejercicio 7 — Factorial
Pide un número `n` y muestra `n!` (el producto de 1 a n). `5! = 1·2·3·4·5 = 120`. Por convención, `0! = 1`.

```
Número: 5
5! = 120
```

---

## C. `for` + `if`

### Ejercicio 8 — Pares e impares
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
---

### Ejercicio 9 — Múltiplos de 7
Muestra los múltiplos de 7 entre 1 y 50 y, al final, cuántos hay.

```
7
14
...
49
Hay 7 múltiplos
```

### Ejercicio 10 — Cuenta atrás con mensajes

De 10 a 0. Si llega a 0: `¡Despegue!`. Si quedan 3 o menos: `¡Atención! n`. Si no, el número.

---

## D. `for` dentro de `for` 

### Ejercicio 10 — Rectángulo
Pide filas y columnas y dibuja un rectángulo de `*`.

```
Filas: 2
Columnas: 6
******
******
```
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
---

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

---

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
---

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
---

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

---

## F. Encuentra el error

### Error 1 — Debería salir "Hola" tres veces, pero solo sale una
```java
for (int i = 1; i <= 3; i++);
{
    System.out.println("Hola");
}
```
---

### Error 2 — Debería mostrar del 1 al 10, pero termina en el 9
```java
for (int i = 1; i < 10; i++) {
    System.out.println(i);
}
```
---

### Error 3 — No compila
```java
for (int i = 1; i <= 5; i++) {
    int suma = 0;
    suma += i;
}
System.out.println("Suma: " + suma);
```
---
