# Casos prácticos — Tema 8

## Caso 1 — Iteración inadecuada (el del libro)

Una tarea debe ejecutarse **12 veces al día** (cada dos horas). En la primera ejecución se
comprueban los 50 primeros productos vendidos; en la segunda, 100; en la tercera, 150… y se
suman sus precios.

El programador escribió **12 bloques iguales**, cambiando solo el número:

```java
// ejecución 1
int suma = 0;
for (int p = 1; p <= 50; p++) { suma += p; }
System.out.println("Ejecución 1: " + suma);

// ejecución 2
suma = 0;
for (int p = 1; p <= 100; p++) { suma += p; }
System.out.println("Ejecución 2: " + suma);

// ... y así diez bloques más
```

Lo único que cambia es el número de productos (`50 * ejecución`). Se repite una acción
**N veces con un valor que cambia**: es un `for` dentro de otro `for`.

```java
public class IteracionAdecuada {
    public static void main(String[] args) {
        for (int ejecucion = 1; ejecucion <= 12; ejecucion++) {
            int productos = ejecucion * 50;     // 50, 100, 150... 600
            int suma = 0;
            for (int p = 1; p <= productos; p++) {
                suma += p;                      // para probar: el producto p cuesta p €
            }
            System.out.println("Ejecución " + ejecucion + ": " + productos
                    + " productos -> " + suma + " €");
        }
    }
}
```

(Para probarlo, el producto número `p` cuesta `p` €.) Salida:

```
Ejecución 1: 50 productos -> 1275 €
Ejecución 2: 100 productos -> 5050 €
Ejecución 3: 150 productos -> 11325 €
...
Ejecución 12: 600 productos -> 180300 €
```

- El `for` **exterior** cuenta las 12 ejecuciones.
- El `for` **interior** suma los precios de los `productos` primeros.
- `int suma = 0;` está **dentro** del exterior y **antes** del interior: así se reinicia en cada ejecución.

> Si mañana la tarea se ejecuta 24 veces, solo se cambia un número (`12` → `24`).

---

## Caso 2 — Notas de la clase

Pide cuántos alumnos hay y la nota (0–10) de cada uno. Muestra la **media**, cuántos **aprobados**
(nota ≥ 5) y la **nota máxima**.

```java
import java.util.Scanner;

public class NotasClase {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        System.out.print("¿Cuántos alumnos? ");
        int n = sc.nextInt();

        int suma = 0;
        int aprobados = 0;
        int maxima = 0;                         // las notas van de 0 a 10

        for (int i = 1; i <= n; i++) {
            System.out.print("Nota del alumno " + i + ": ");
            int nota = sc.nextInt();

            suma += nota;
            if (nota >= 5) {
                aprobados++;
            }
            if (nota > maxima) {
                maxima = nota;
            }
        }

        double media = (double) suma / n;
        System.out.println("Media: " + media);
        System.out.println("Aprobados: " + aprobados);
        System.out.println("Nota máxima: " + maxima);
    }
}
```

Con 4 alumnos y notas `7`, `5`, `9`, `3`:

```
Media: 6.0
Aprobados: 3
Nota máxima: 9
```

Aquí hay **tres patrones a la vez**: acumular (`suma`), contar (`aprobados`) y máximo (`maxima`).
Los dos `if` son **independientes** (los dos se pueden cumplir en la misma vuelta), por eso no son `else if`.

---

## Caso 3 — FizzBuzz

Del 1 al 15:
- si es múltiplo de 3 **y** de 5 → `FizzBuzz`
- si es múltiplo de 3 → `Fizz`
- si es múltiplo de 5 → `Buzz`
- si no → el número

```java
public class FizzBuzz {
    public static void main(String[] args) {
        for (int i = 1; i <= 15; i++) {
            if (i % 15 == 0) {                  // la condición más restrictiva, primero
                System.out.println("FizzBuzz");
            } else if (i % 3 == 0) {
                System.out.println("Fizz");
            } else if (i % 5 == 0) {
                System.out.println("Buzz");
            } else {
                System.out.println(i);
            }
        }
    }
}
```

> 💡 El 15 cumple las tres primeras condiciones. Por eso `i % 15 == 0` va **primero**: es la
> más restrictiva (Tema 6). Si fuera la última, el 15 mostraría `Fizz`.

---

## Caso 4 — Cuenta atrás con mensajes

De 10 a 0. Si llega a 0: `¡Despegue!`. Si quedan 3 o menos: `¡Atención! n`. Si no, el número.

```java
public class CuentaAtrasMensajes {
    public static void main(String[] args) {
        for (int i = 10; i >= 0; i--) {
            if (i == 0) {
                System.out.println("¡Despegue!");
            } else if (i <= 3) {
                System.out.println("¡Atención! " + i);
            } else {
                System.out.println(i);
            }
        }
    }
}
```
