# Validador de Registros y Modelado de Entidades (`ValidadorRegistroSensores`)

Programa en consola desarrollado en Java para gestionar y validar lecturas de sensores ambientales mediante un arreglo de objetos (`RegistroSensor[]`), contrastando tipos primitivos (`int`, `char`, `double`, `boolean`) frente a clases/objetos (`RegistroSensor`, `ResultadoValidacion`, `String`) y estructuras de arreglo.

## Descripción de la Tarea

El sistema modela lecturas de sensores ambientales y aplica reglas deterministas de validación sobre **rangos**, **datos faltantes** y **formato**:

* **Rango válido:** `idSensor > 0`, `temperaturaC` dentro de `[-50.0, 65.0]` °C y `humedadRelativa` dentro de `[0.0, 100.0]` %.
* **Datos faltantes:** `ubicacion` y `marcaTiempo` no pueden ser `null` ni estar vacíos o compuestos solo por espacios.
* **Formato:** `codigoSector` debe ser una letra mayúscula (`A-Z`) y `marcaTiempo` debe cumplir el formato `YYYY-MM-DD HH:mm` con valores calendarios/horarios básicos válidos.
* **Propiedades algorítmicas:**
  * *Precisión y definición:* cada condición de validación y lectura segura está definida sin ambigüedad.
  * *Finitud:* todos los ciclos (`for` sobre el arreglo o cadena de 16 caracteres, y `while` de validación de entrada) tienen condición de salida garantizada.
  * *Entrada y salida:* cada método recibe parámetros tipados explícitamente y devuelve un valor o `ResultadoValidacion` claro.

## Tabla Comparativa: Primitivos vs. Objetos y Arreglos

| Tipo / Estructura | Categoría | Memoria | Rango / Capacidad | Justificación |
| :--- | :--- | :--- | :--- | :--- |
| `int` | Primitivo | 4 bytes | $-2,147,483,648$ a $2,147,483,647$ | IDs numéricos, índices y contadores eficientes. |
| `char` | Primitivo | 2 bytes | `'\u0000'` a `'\uffff'` | Código de sector (`'A'`–`'Z'`) de un carácter. |
| `double` | Primitivo | 8 bytes | $\approx \pm 1.79 \times 10^{308}$ | Precisión decimal para temperatura y humedad. |
| `boolean` | Primitivo | 1 bit lógico | `true` / `false` | Estado de alerta y resultado booleano de validación. |
| `String` | Objeto | Referencia + *heap* | Limitado por memoria | Texto de ubicación, fecha/hora y mensajes de motivo. |
| `RegistroSensor` | Clase / Objeto | Referencia + campos | 7 atributos del sensor | Agrupa los datos de una lectura en una entidad única. |
| `RegistroSensor[]` | Arreglo | Arreglo + `N` referencias | Tamaño fijo `N` | Almacena y recorre registros de forma finita. |

## Flujo del Programa

```mermaid
flowchart TD
    A([Inicio]) --> B[Crear lote de prueba RegistroSensor[]]
    B --> C[Recorrer lote y validar cada registro]
    C --> D[Imprimir resumen de válidos e inválidos]
    D --> E[Solicitar cantidad para captura interactiva 0..50]
    E --> F{¿cantidad > 0?}
    F -- No --> G([Fin del programa])
    F -- Sí --> H[Leer y validar entradas para cada posición del arreglo]
    H --> I[Imprimir reporte del arreglo capturado]
    I --> G
```

## Descripción de los Pasos que Sigue el Programa

1. **Inicialización:** Configura `Locale.US` y crea una instancia de `ValidadorRegistros` junto con un arreglo `lotePrueba` que incluye casos válidos e inválidos.
2. **Evaluación del lote inicial:** Recorre `lotePrueba` de índice `0` a `length - 1`, invoca `validador.validar(...)` para cada `RegistroSensor` y contabiliza válidos e inválidos.
3. **Captura interactiva controlada:** Solicita cuántos registros desea ingresar el usuario (`0` para salir o un entero en rango permitido), valida cada campo por tipo (`int`, `char`, `double`, `boolean`, `String`) y los guarda en un nuevo arreglo `RegistroSensor[]`.
4. **Reporte final:** Evalúa los registros capturados con las mismas reglas y muestra el detalle y conteo final antes de terminar.

## Cómo se Debe Ejecutar

### Desde IntelliJ IDEA
1. Abre el proyecto `ValidadorRegistroSensores`.
2. Verifica que `RegistroSensor.java`, `ValidadorRegistros.java` y `Main.java` estén dentro de `src/`.
3. Ejecuta el método `main` de `Main.java` (botón **Run**).

### Desde la terminal / consola
Desde la carpeta raíz del proyecto:

```bash
javac -d out src/*.java
java -cp out Main
```

## Qué Resultados Esperar al Ejecutar el Programa

1. **Reporte inicial (`lotePrueba`):** Se imprimen 6 líneas numeradas (`[1]` a `[6]`) con el resumen de cada lectura, indicando `VALIDO` cuando cumple todas las reglas o `INVALIDO: <motivo>` cuando falla alguna (por ejemplo, temperatura fuera de rango, sector en minúscula/ubicación vacía, formato de fecha incorrecto o ID menor o igual a `0`), seguido de la línea `Resumen -> Total evaluados: 6 | Válidos: ... | Inválidos: ...`.
2. **Captura interactiva:** Al ingresar `0`, el programa finaliza limpiamente. Al ingresar un número mayor que `0`, solicita los datos de cada registro, rechaza entradas de tipo incorrecto (como letras donde se pide un número) y al terminar muestra el reporte con el total, válidos e inválidos del arreglo capturado.
