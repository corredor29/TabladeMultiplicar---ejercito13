# Tabla de Multiplicar Personalizada en C#

## Descripción

Este programa de consola en C# solicita al usuario un número entero y muestra su tabla de multiplicar del 1 al 10.

---

## Objetivo

Practicar conceptos básicos de programación:

* Entrada de datos por consola
* Validación de datos
* Uso de ciclos (`for`)
* Concatenación de texto

---

## Tecnologías usadas

* C#
* .NET (Aplicación de consola)

---

## Funcionamiento

1. El programa solicita al usuario un número entero.
2. Se valida que la entrada sea correcta usando `int.TryParse`.
3. Se recorre del 1 al 10 con un ciclo `for`.
4. En cada iteración se calcula y muestra la multiplicación correspondiente.

---

## Ejemplo de ejecución

```
Ingrese un número: 5

Tabla del 5:

5 x 1 = 5
5 x 2 = 10
5 x 3 = 15
...
5 x 10 = 50
```

---

## Conceptos clave

### Entrada de datos

Se utiliza `Console.ReadLine()` para capturar información del usuario.

### Validación

Se usa `int.TryParse()` para evitar errores si el usuario ingresa texto no numérico.

### Ciclo `for`

Permite repetir la operación 10 veces (del 1 al 10).

### Concatenación

Se combinan textos y variables para mostrar resultados:

```
numero + " x " + i + " = " + (numero * i)
```

---

## Código base

```csharp
for (int i = 1; i <= 10; i++)
{
    Console.WriteLine(numero + " x " + i + " = " + (numero * i));
}
```

---

## Posibles mejoras

* Permitir al usuario elegir el rango (por ejemplo, hasta 20)
* Mostrar varias tablas
* Formatear salida con interpolación (`$""`)

---

## Autor 

Felipe Corredor silva

---

## Conclusión

Este ejercicio refuerza el uso de ciclos, validación de entrada y manipulación básica de datos en C#.
