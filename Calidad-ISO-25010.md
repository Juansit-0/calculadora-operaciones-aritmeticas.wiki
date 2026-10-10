# Calidad segun ISO/IEC 25010

Se usa el modelo de calidad de producto de **ISO/IEC 25010:2011** (8 caracteristicas). Al final se comentan los cambios de la revision 2023.

## 8. Que dimensiones vale la pena evaluar

| Caracteristica | Evaluar? | Justificacion |
|---|---|---|
| **Adecuacion funcional** | Si | Es el objetivo de la aplicacion: los 5 calculos deben ser completos, correctos y pertinentes. |
| **Fiabilidad** (tolerancia a fallos, madurez) | Si | La aplicacion recibe datos del usuario: texto, decimales, divisor cero, exponente negativo y valores extremos no deben detener el programa ni dar resultados falsos. |
| **Usabilidad** (proteccion contra errores, operabilidad) | Si | Interaccion por consola: los mensajes deben ser claros y la aplicacion debe volver a pedir el dato invalido. |
| **Mantenibilidad** (modularidad, capacidad de prueba, modificabilidad) | Si | Cada operacion es un metodo independiente; la solicitud de cambio CR-001 demostro que se pudo agregar la potencia sin tocar los otros metodos. |
| Eficiencia de desempeno | No vale la pena (solo una medicion) | Las 4 operaciones son instantaneas. La potencia hace b vueltas del `for`; con base distinta de 0, 1 y -1 se desborda antes de 64 vueltas. El peor caso real es `1 ^ 2147483647`, que tarda ~1,2 s: basta con medirlo una vez y documentarlo, no amerita un plan de pruebas de desempeno. |
| Compatibilidad | No vale la pena | Aplicacion aislada: no comparte recursos ni intercambia datos con otros sistemas. |
| Seguridad | No vale la pena | No hay usuarios, datos personales, red ni almacenamiento. La validacion de entradas ya se cubre en fiabilidad. |
| Portabilidad | Minima | Java corre igual en cualquier sistema con JDK 17+. Basta con compilar y ejecutar una vez en Windows y Linux; no amerita un plan de pruebas propio. |

## 9. Tests que efectuaria para cada dimension evaluada

### Adecuacion funcional
- **Correccion:** los tests unitarios QA001-QA027 con valores positivos, negativos, cero y limites del tipo `int`, comparando con resultados calculados a mano.
- **Completitud:** matriz de trazabilidad requisito -> test: cada requisito (sumar, restar, multiplicar, dividir, potencia, validar entrada, division por cero) tiene por lo menos un test.
- **Pertinencia:** la division muestra el resultado entero truncado (7 / 2 = 3); se confirma con el cliente que es lo que espera.

### Fiabilidad
- **Tolerancia a fallos:** entradas invalidas (`abc`, `3.5`, vacio, `2147483648`): el programa no termina con excepcion y vuelve a pedir el dato.
- **Valores limite:** `Integer.MAX_VALUE + 1`, `Integer.MIN_VALUE - 1`, `100000 * 100000`, `Integer.MIN_VALUE / -1`, `10 ^ 19`: se muestra el mensaje de desbordamiento en lugar de un numero incorrecto.
- **Madurez:** repetir los 27 tests despues de cada cambio (regresion) y ejecutar la aplicacion con 50 pares de numeros aleatorios comparando contra un calculo de referencia.

### Usabilidad
- **Proteccion contra errores de usuario:** verificar que cada mensaje de error dice que paso y que hacer (por ejemplo `"abc" no es un numero entero valido`).
- **Operabilidad / facilidad de aprendizaje:** prueba con 3 usuarios que no conocen la aplicacion: deben obtener los resultados sin instrucciones adicionales; se mide tiempo y numero de errores.
- **Legibilidad de la salida:** cada resultado aparece en una linea con el formato `a op b = resultado`.

### Mantenibilidad
- **Capacidad de prueba:** cada metodo se puede probar de forma aislada con dos entradas y un resultado esperado.
- **Modificabilidad:** medir el esfuerzo real del cambio CR-001 contra lo estimado y verificar que no cambio ninguna linea de los metodos existentes (`git diff v1.0-final v1.1`).
- **Revision de codigo:** metodos cortos, nombres descriptivos y comentarios en cada metodo.

## Nota sobre ISO/IEC 25010:2023
La revision 2023 tiene 9 caracteristicas: agrega **Proteccion (Safety)**, renombra *Usabilidad* como *Capacidad de interaccion* y *Portabilidad* como *Flexibilidad*. Proteccion tampoco aplica (una calculadora de consola no puede causar dano a personas o bienes); el resto del analisis se mantiene.
