# Calculadora de operaciones aritmeticas

Aplicacion de consola en Java que recibe dos numeros enteros **a** y **b** y calcula suma, resta, multiplicacion, division y (desde la v1.1) potencia.

**Desarrollador:** Juan Camilo Lopez

## Contenido del repositorio

| Archivo | Descripcion |
|---|---|
| [`OperacionesAritmeticas.java`](https://github.com/Juansit-0/calculadora-operaciones-aritmeticas/blob/main/OperacionesAritmeticas.java) | Toda la aplicacion: un metodo por operacion (`sumar`, `restar`, `multiplicar`, `dividir`, `potencia`), `leerEntero` y `main` |
| [`PruebasUnitarias.xlsx`](https://github.com/Juansit-0/calculadora-operaciones-aritmeticas/blob/main/PruebasUnitarias.xlsx) | Plantilla de pruebas diligenciada con los 27 tests unitarios y sus resultados |

## Ejecutar

```bash
javac OperacionesAritmeticas.java
java OperacionesAritmeticas
```

Ejemplo:

```text
=== Calculadora de numeros enteros ===
Ingrese el primer numero entero (a): hola
Error: "hola" no es un numero entero valido.
Ingrese el primer numero entero (a): 6
Ingrese el segundo numero entero (b): 0
6 + 0 = 6
6 - 0 = 6
6 * 0 = 0
Division: operacion no valida, el divisor no puede ser cero.
6 ^ 0 = 1
```

## Paginas

1. [[Diagrama de casos de uso|Diagrama-de-casos-de-uso]] (punto 5)
2. [[Pruebas unitarias|Pruebas-unitarias]] (puntos 6 y 7)
3. [[Calidad ISO 25010|Calidad-ISO-25010]] (puntos 8 y 9)
4. [[Gestion del cambio|Gestion-del-cambio]] (punto 10)

## Versiones

| Version | Contenido |
|---|---|
| `v1.0-final` | 4 operaciones segun el documento de requisitos aprobado |
| `v1.1` | Se agrega la potencia con ciclo `for` (solicitud de cambio CR-001) |
