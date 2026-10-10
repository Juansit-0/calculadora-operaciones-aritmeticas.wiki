# Diagrama UML de casos de uso

![Diagrama de casos de uso](casos-de-uso.svg)

## Actores

| Actor | Tipo | Descripcion |
|---|---|---|
| **Usuario** | Principal | Persona que ejecuta la aplicacion en la consola, escribe los dos enteros y lee los resultados. |

El cliente que pidio el software no es un actor del sistema: no interactua con la aplicacion. Participa en el proceso de requisitos y de cambios (ver [[Gestion del cambio|Gestion-del-cambio]]).

## Casos de uso

| ID | Caso de uso | Metodo | Descripcion |
|---|---|---|---|
| CU-01 | Ingresar dos enteros | `leerEntero` | El usuario escribe a y b. Incluye *Validar numero entero*: si el texto no es un entero se muestra `Error: "x" no es un numero entero valido.` y se vuelve a pedir. |
| CU-02 | Calcular suma | `sumar` | a + b |
| CU-03 | Calcular resta | `restar` | a - b |
| CU-04 | Calcular multiplicacion | `multiplicar` | a * b |
| CU-05 | Calcular division | `dividir` | Division entera a / b. Extendido por *Error: division por cero* cuando b = 0. |
| CU-06 | Calcular potencia (v1.1) | `potencia` | a elevado a la b con un ciclo `for`. Extendido por *Error: exponente negativo* (b < 0) y *Error: desbordamiento*. |
| CU-07 | Ver resultados en consola | `main` | Se imprime una linea por operacion. |

## Relaciones

- **&laquo;include&raquo;**: *Ingresar dos enteros* siempre incluye *Validar numero entero*.
- **&laquo;extend&raquo;**: los mensajes de error solo ocurren bajo una condicion (divisor cero, exponente negativo o resultado fuera del rango del tipo de dato), por eso extienden al caso base.
