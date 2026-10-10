# Gestion del cambio: solicitud CR-001 (potencia)

## Situacion
El cliente aprobo el documento de requisitos v1.0 (suma, resta, multiplicacion y division). Con el codigo escrito y los tests ejecutados, el cliente pide:

> "Necesito que su aplicacion incluya una quinta operacion: la potencia del numero a elevada a la potencia del numero b. Esta operacion usted debe realizarla con un ciclo for."

Este requisito **no estaba en la linea base aprobada**. No es un defecto del producto sino un **cambio de alcance**, asi que no se implementa directamente: pasa por el proceso de control de cambios.

## Proceso seguido

| Paso | Accion | Resultado |
|---|---|---|
| 1. Registrar | Se documenta la solicitud como **CR-001** con fecha, solicitante y descripcion. | CR-001 registrada |
| 2. Analizar impacto | Se revisa que se afecta: requisitos, codigo, tests, diagramas, cronograma y costo. | Ver tabla de impacto |
| 3. Aclarar con el cliente | Se presentan preguntas que el requisito no responde (ver abajo). | Cliente acepta las propuestas |
| 4. Estimar | Esfuerzo, nueva fecha de entrega y costo adicional. | 4 h, +1 dia habil |
| 5. Aprobar | El cliente firma la solicitud con el impacto, la estimacion y el costo. | Aprobada |
| 6. Actualizar linea base | Documento de requisitos pasa a v1.1 (nuevo RF-09: potencia con ciclo `for`). | Requisitos v1.1 |
| 7. Implementar | Metodo `potencia(int a, int b)` con `for`, sin modificar los otros metodos. | Commit `v1.1` |
| 8. Probar | 6 tests nuevos (QA022-QA027) + regresion de los 21 anteriores. | 27/27 pasan |
| 9. Entregar | Version `v1.1`, Excel, diagrama y wiki actualizados. | Entregado |

## Analisis de impacto

| Elemento | Impacto |
|---|---|
| Requisitos | Nuevo RF-09. Nuevas reglas: exponente negativo no valido y control de desbordamiento. |
| Codigo | Un metodo nuevo (`potencia`, retorna `long`) y una linea nueva en `main`. Los metodos existentes no cambian. |
| Pruebas | 6 tests unitarios nuevos y re-ejecucion de los 21 existentes. |
| Diagrama de casos de uso | Nuevo caso de uso *Calcular potencia* con sus extensiones de error. |
| Cronograma y costo | +4 horas de trabajo, entrega 1 dia habil despues. Se factura como trabajo adicional. |

## Preguntas aclaradas con el cliente

| Pregunta | Decision acordada |
|---|---|
| Exponente negativo (2^-1 = 0.5 no es entero) | Mostrar `Potencia: operacion no valida, el exponente no puede ser negativo.` |
| Resultados enormes (10^19 no cabe en `long`) | Mostrar mensaje de desbordamiento, nunca un numero incorrecto. |
| 0^0 | Devolver 1 (convencion de `Math.pow`). |

## Estimacion

| Actividad | Horas |
|---|---|
| Actualizar requisitos y diagrama | 1 |
| Implementacion | 1 |
| Tests unitarios y regresion | 1.5 |
| Documentacion | 0.5 |
| **Total** | **4** |

## Implementacion

```java
public static long potencia(int a, int b) {
    if (b < 0) {
        throw new ArithmeticException(MSG_EXPONENTE_NEGATIVO);
    }
    long resultado = 1;
    for (int i = 0; i < b; i++) {
        try {
            resultado = Math.multiplyExact(resultado, (long) a);
        } catch (ArithmeticException e) {
            throw new ArithmeticException("Potencia: " + MSG_DESBORDAMIENTO);
        }
    }
    return resultado;
}
```

Cambio en el repositorio: `git diff v1.0-final v1.1`.

## Lecciones
- Todo cambio despues de aprobar los requisitos se registra, se analiza y se aprueba antes de programarlo; asi el cliente conoce el costo y la nueva fecha.
- Tener un metodo por operacion hizo que el cambio fuera local y que la regresion fuera sencilla.
