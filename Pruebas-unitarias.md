# Pruebas unitarias

Las pruebas se escribieron y registraron en la plantilla de Excel suministrada: [`PruebasUnitarias.xlsx`](https://github.com/Juansit-0/calculadora-operaciones-aritmeticas/blob/main/PruebasUnitarias.xlsx).

**Responsable:** Juan Camilo Lopez  
**Tipo:** Unitario (un test por metodo y caso)  
**Fecha de ejecucion:** 2026-10-09

## Como se ejecutaron

Cada test se ejecuto a mano en la consola: se compila y corre `java OperacionesAritmeticas`, se escriben los datos de entrada del test y se compara la linea del metodo probado con el resultado esperado. Despues de agregar la potencia (v1.1) se repitieron los 21 tests originales como prueba de regresion y ninguno cambio.

## Resultados

| ID | Metodo | Descripcion | Entrada | Esperado | Obtenido | Pasa |
|---|---|---|---|---|---|---|
| QA001 | `sumar` | Sumar dos enteros positivos | 5 y 3 | 8 | 5 + 3 = 8 | SI |
| QA002 | `sumar` | Sumar dos enteros negativos | -7 y -3 | -10 | -7 + -3 = -10 | SI |
| QA003 | `sumar` | Sumar con cero (elemento neutro) | 0 y 9 | 9 | 0 + 9 = 9 | SI |
| QA004 | `sumar` | Sumar en el limite del tipo int (desbordamiento) | 2147483647 y 1 | Suma: operacion no valida, el resultado supera el rango de un entero. | Suma: operacion no valida, el resultado supera el rango de un entero. | SI |
| QA005 | `restar` | Restar dos enteros positivos | 5 y 3 | 2 | 5 - 3 = 2 | SI |
| QA006 | `restar` | Restar con resultado negativo | 3 y 5 | -2 | 3 - 5 = -2 | SI |
| QA007 | `restar` | Restar un numero negativo | 8 y -4 | 12 | 8 - -4 = 12 | SI |
| QA008 | `restar` | Restar en el limite del tipo int (desbordamiento) | -2147483648 y 1 | Resta: operacion no valida, el resultado supera el rango de un entero. | Resta: operacion no valida, el resultado supera el rango de un entero. | SI |
| QA009 | `multiplicar` | Multiplicar dos enteros positivos | 5 y 20 | 100 | 5 * 20 = 100 | SI |
| QA010 | `multiplicar` | Multiplicar por cero | 7 y 0 | 0 | 7 * 0 = 0 | SI |
| QA011 | `multiplicar` | Multiplicar enteros de signo distinto | -4 y 6 | -24 | -4 * 6 = -24 | SI |
| QA012 | `multiplicar` | Multiplicar en el limite del tipo int (desbordamiento) | 100000 y 100000 | Multiplicacion: operacion no valida, el resultado supera el rango de un entero. | Multiplicacion: operacion no valida, el resultado supera el rango de un entero. | SI |
| QA013 | `dividir` | Division exacta | 6 y 3 | 2 | 6 / 3 = 2 | SI |
| QA014 | `dividir` | Division no exacta (resultado entero truncado) | 7 y 2 | 3 | 7 / 2 = 3 | SI |
| QA015 | `dividir` | Dividir negativo entre positivo | -9 y 3 | -3 | -9 / 3 = -3 | SI |
| QA016 | `dividir` | Dividir cero entre un numero | 0 y 5 | 0 | 0 / 5 = 0 | SI |
| QA017 | `dividir` | Division por cero | 6 y 0 | Division: operacion no valida, el divisor no puede ser cero. | Division: operacion no valida, el divisor no puede ser cero. El programa no se detiene | SI |
| QA018 | `dividir` | Division en el limite del tipo int (desbordamiento) | -2147483648 y -1 | Division: operacion no valida, el resultado supera el rango de un entero. | Division: operacion no valida, el resultado supera el rango de un entero. | SI |
| QA019 | `leerEntero` | Rechazar entrada de texto y volver a pedir el numero | "abc" y luego 5 | Error: "abc" no es un numero entero valido. Luego acepta 5 | Muestra el error, vuelve a pedir el valor y acepta 5 | SI |
| QA020 | `leerEntero` | Rechazar entrada decimal y volver a pedir el numero | "3.5" y luego 4 | Error: "3.5" no es un numero entero valido. Luego acepta 4 | Muestra el error, vuelve a pedir el valor y acepta 4 | SI |
| QA021 | `leerEntero` | Aceptar un entero negativo | "-3" | -3 | Acepta -3 (-3 + 1 = -2) | SI |
| QA022 | `potencia` | Potencia con exponente positivo (ciclo for) | 2 y 10 | 1024 | 2 ^ 10 = 1024 | SI |
| QA023 | `potencia` | Potencia con exponente cero | 5 y 0 | 1 | 5 ^ 0 = 1 | SI |
| QA024 | `potencia` | Potencia con base negativa y exponente impar | -2 y 3 | -8 | -2 ^ 3 = -8 | SI |
| QA025 | `potencia` | Potencia con base cero | 0 y 4 | 0 | 0 ^ 4 = 0 | SI |
| QA026 | `potencia` | Potencia con exponente negativo | 2 y -1 | Potencia: operacion no valida, el exponente no puede ser negativo. | Potencia: operacion no valida, el exponente no puede ser negativo. | SI |
| QA027 | `potencia` | Potencia que supera el rango de long (desbordamiento) | 10 y 19 | Potencia: operacion no valida, el resultado supera el rango de un entero. | Potencia: operacion no valida, el resultado supera el rango de un entero. | SI |

## Resumen

| Total | Pasan (SI) | No pasan (NO) | Aprobacion |
|---|---|---|---|
| 27 | 27 | 0 | 100 % |

QA022 a QA027 son los tests de la operacion potencia, agregada por la solicitud de cambio CR-001 (ver [[Gestion del cambio|Gestion-del-cambio]]).
