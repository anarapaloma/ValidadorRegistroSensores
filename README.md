# 🩷 Validador de Registros y Modelado de Entidades (`ValidadorRegistroSensores`)

![Java](https://img.shields.io/badge/Java-Validador%20Sensores-ff69b4?style=flat-square)

## 🌸 Descripción de la Tarea

Aplicación en consola desarrollada en Java para gestionar y validar lecturas de sensores ambientales mediante un arreglo de objetos (`RegistroSensor[]`), contrastando el uso de **tipos primitivos** (`int`, `char`, `double`, `boolean`) frente a **clases/objetos** (`RegistroSensor`, `ResultadoValidacion`, `String`) y estructuras de datos basadas en arreglos.

El sistema evalúa cada registro aplicando reglas explícitas sobre **rangos**, **datos faltantes** y **formato**:

* 💗 **Rango válido:** `idSensor > 0`, `temperaturaC` dentro de `[-50.0, 65.0]` °C y `humedadRelativa` dentro de `[0.0, 100.0]` %.
* 💗 **Datos faltantes:** `ubicacion` y `marcaTiempo` no pueden ser `null` ni estar vacíos o compuestos únicamente por espacios en blanco.
* 💗 **Formato:** `codigoSector` debe ser una letra mayúscula (`A-Z`) y `marcaTiempo` debe cumplir el patrón `YYYY-MM-DD HH:mm` con valores básicos válidos de mes (`01-12`), día (`01-31`), hora (`00-23`) y minuto (`00-59`).

### 🌷 Propiedades Algorítmicas Garantizadas

* 🎀 **Precisión y definición:** cada regla de validación y lectura segura por consola está definida de forma clara, determinista y sin ambigüedades.
* 🎀 **Finitud:** los ciclos (`for` sobre el arreglo y sobre los 16 caracteres de la marca de tiempo, así como los bucles de validación de entrada) tienen condición de terminación garantizada.
* 🎀 **Entrada y salida bien especificadas:** cada método recibe parámetros tipados explícitamente y devuelve un valor o un objeto `ResultadoValidacion` con estado (`valido`) y `motivo` detallado.

## 🌸 Tabla Comparativa: Tipos Primitivos vs. Objetos y Arreglos

| Tipo / Estructura | Categoría | Tamaño / Memoria | Rango / Capacidad | Uso y contraste en el sistema |
| :--- | :--- | :--- | :--- | :--- |
| `int` | Primitivo | 4 bytes (32 bits) | $-2,147,483,648$ a $2,147,483,647$ | ID del sensor, contadores e índices sin sobrecarga de objeto (`Integer`). |
| `char` | Primitivo | 2 bytes (16 bits, UTF-16) | `'\u0000'` a `'\uffff'` | Código de sector (`'A'`–`'Z'`) de un solo carácter, más ligero que `String`. |
| `double` | Primitivo | 8 bytes (64 bits, IEEE 754) | $\approx \pm 1.79 \times 10^{308}$ | Precisión decimal para temperatura y humedad; se valida contra `NaN`, `Infinito` y rangos. |
| `boolean` | Primitivo | 1 bit lógico (JVM) | `true` o `false` | Estado de alerta y resultado booleano de validación sin riesgo de `NullPointerException`. |
| `String` | Objeto | Referencia + *heap* | Limitado por memoria | Marca de tiempo, ubicación y mensajes de motivo; requiere validar `null`, vacíos y formato. |
| `RegistroSensor` | Clase / Objeto | Referencia + atributos | Agrupa 7 campos de lectura | Encapsula una lectura completa en una entidad coherente en lugar de arreglos paralelos. |
| `RegistroSensor[]` | Arreglo | Arreglo + `N` referencias | Tamaño fijo `N` | Almacena registros y permite recorrerlos de forma finita e indexada. |

## 🌸 Flujo del Programa

```mermaid
flowchart TD
    classDef rosaClaro fill:#ffe4ec,stroke:#d63384,stroke-width:2px,color:#590d22
    classDef rosaFuerte fill:#ff85a1,stroke:#a4133c,stroke-width:2px,color:#2b0510
    classDef rosaSuave fill:#fff0f5,stroke:#f72585,stroke-width:1.5px,color:#4a0e2e

    A([Inicio]):::rosaFuerte --> B[Crear lote de prueba RegistroSensor]:::rosaClaro
    B --> C[Validar cada registro con ValidadorRegistros]:::rosaClaro
    C --> D[Imprimir resumen de validos e invalidos]:::rosaSuave
    D --> E[Pedir cantidad para captura 0 a 50]:::rosaClaro
    E --> F{cantidad mayor a 0}:::rosaFuerte
    F -->|No| G([Fin del programa]):::rosaFuerte
    F -->|Si| H[Capturar datos y llenar arreglo]:::rosaClaro
    H --> I[Imprimir reporte final]:::rosaSuave
    I --> G
```

## 🌸 Descripción de los Pasos que Sigue el Programa

1. 💗 **Inicialización:** Configura `Locale.US`, instancia `ValidadorRegistros` y construye un arreglo inicial (`lotePrueba`) con registros válidos e inválidos.
2. 💗 **Evaluación del lote inicial:** Recorre el arreglo desde el índice `0` hasta `length - 1`, llama a `validar(...)` en cada `RegistroSensor` y acumula los conteos de válidos e inválidos.
3. 💗 **Captura interactiva:** Solicita cuántos registros desea ingresar el usuario (`0` para salir o un entero dentro del límite permitido). Si es mayor que `0`, crea un arreglo del tamaño indicado y lee cada campo validando el tipo de dato (`int`, `char`, `double`, `boolean`, `String`).
4. 💗 **Reporte final:** Evalúa los registros capturados con las mismas reglas y muestra el detalle de cada uno junto con el total de válidos e inválidos antes de finalizar.

## 🌸 Cómo se Debe Ejecutar

### 🌷 Desde IntelliJ IDEA

1. Abre el proyecto `ValidadorRegistroSensores`.
2. Comprueba que `RegistroSensor.java`, `ValidadorRegistros.java` y `Main.java` estén dentro de la carpeta `src/`.
3. Ejecuta el método `main` de `Main.java`.

### 🌷 Desde la consola / terminal

Ubícate en la carpeta raíz del proyecto y ejecuta:

```bash
javac -d out src/*.java
java -cp out Main
```

## 🌸 Qué Resultados Esperar al Ejecutar el Programa

* 💗 **Reporte del lote inicial:** Se muestran 6 líneas numeradas (`[1]` a `[6]`) con los datos resumidos de cada lectura. Las lecturas válidas aparecen marcadas como `VALIDO` y las que incumplen alguna regla muestran `INVALIDO:` seguido del motivo específico (rango de temperatura o humedad, ID menor o igual a `0`, sector fuera de `A-Z`, ubicación/fecha vacía o formato de fecha incorrecto), cerrando con el resumen de total evaluados, válidos e inválidos.
* 💗 **Captura interactiva:** Si ingresas `0`, el programa termina sin errores. Si ingresas un número mayor que `0`, pide los datos de cada registro, rechaza entradas con tipo incorrecto y al concluir muestra el reporte completo del arreglo capturado.
