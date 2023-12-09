# Curso Práctico de Python: Creación de un CRUD

## C7: ¿Qué es una variable?

Una variable es simplemente el contenedor de un valor, es una forma de decirle al ordenador que nos guarde información que después ocuparemos.
Existen diferentes tipos de variables, las variables *públicas, privadas y súper privadas*. Ya que Python es un lenguaje dinámico, el concepto de privado y público se genera a través de convenciones del lenguaje.

Ejemplo de una variable **pública**

~~~python
mensaje = "Esto es una variable en Python"
~~~

Ejemplo de una variable **privada**

~~~python
_edad = 20
~~~

Ejemplo de una variable **súper privada**

~~~python
__no_tocar = "Esto es algo importante"
~~~

Ejemplo de una **constante**

~~~python
PI = 3.1416
~~~

Existen reglas para nombrar variables.

- Pueden contener números y letras.
- No pueden iniciar con número.
- Si la variable se compone de más de una palabra, usa " `_` " para conectar las palabras.
- No se pueden utilizar palabras reservadas del lenguaje.

### ¿Qué es una expresión?

Una expresión (**expression**) es una combinación de valores, variables y operadores.

- El intérprete evalúa expresiones
- Ejemplo: `2 + 2`

### ¿Qué es un enunciado?

Un enunciado (**statement**) es una unidad de código que tiene un efecto.

- Ejemplo: `edad = 20`

### Orden de resolución de operadores aritméticos

| | P  E M D A S | | |
| --- | --- | --- | --- |
| 1 | Paréntesis | ( ) |
| 2 | Exponente | **|
| 3 | Multiplicación y División | * | / |
| 4 | Adición y Sustracción | + | - |

---

## Funciones

En el contexto de la programación, una función es una secuencia de enunciados (*statements*) con un nombre que realizan un cómputo. Las funciones tienen nombre, pueden tener parámetros y pueden retornan un valor. Python ya incluye varias **built-in** en su librería estándar.

Las funciones pueden recibir argumentos. Los argumentos pueden ser posicionales (*positional arguments*) o con nombre (*named arguments*) lo que significa que tienen valores predefinidos.

Para declarar una función usamos la palabra reservada (*keyword*) **def**. En el siguiente ejemplo se declara una variable `my_function` que recibe como argumentos `first_arg` (positional) y `second_arg` (named).

~~~python
def my_function(first_arg, second_arg = None):
    return "Something important"
~~~
