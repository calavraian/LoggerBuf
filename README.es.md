# LoggerBuf 🚀

<div align="center">

[![PyPI version](https://img.shields.io/pypi/v/loggerbuf.svg)](https://pypi.org/project/loggerbuf/)
[![PyPI Downloads](https://static.pepy.tech/personalized-badge/loggerbuf?period=total&units=INTERNATIONAL_SYSTEM&left_color=GREY&right_color=GREEN&left_text=downloads)](https://pepy.tech/projects/loggerbuf)
[![Python Versions](https://img.shields.io/pypi/pyversions/loggerbuf.svg)](https://pypi.org/project/loggerbuf/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Build Status](https://github.com/calavraian/LoggerBuf/actions/workflows/ci.yml/badge.svg)](https://github.com/calavraian/LoggerBuf/actions)

**[Visita el sitio oficial: loggerbuf.dev](https://loggerbuf.dev)**

</div>

🇺🇸 [English](README.md) | 🇪🇸 Español

### *Structured Telemetry & High-Performance Async Logger for Python*

`LoggerBuf` es una biblioteca de logging híbrida y de alto rendimiento diseñada para resolver un problema clásico: **la separación limpia entre logs operativos de diagnóstico (debug) y eventos de telemetría de negocio estructurados**.

A diferencia de las herramientas de logging tradicionales de texto plano que colapsan y corrompen datos bajo presión, la implementación nativa de **Protocol Buffers** en `LoggerBuf` garantiza esquemas de datos ultra rápidos, estables y compactos. Tu información se guarda en archivos binarios optimizados con rotación automática y compresión Gzip, asegurando cero interferencia con el rendimiento de tu aplicación principal.

---

## 🚀 Primeros Pasos (Instalación y Configuración)

**1. Instalación:**
Instala LoggerBuf en tu entorno mediante pip:
```bash
pip install loggerbuf
```

**2. Inicializar el Proyecto:**
Para preparar tu proyecto LoggerBuf, simplemente ejecuta el comando maestro:
```bash
loggerbuf init
```

Esto inicializará una estructura de esquemas completamente limpia sin eventos de demostración. 

### Banderas de Inicialización
Puedes personalizar el proceso de inicialización con las siguientes banderas:

- `--demo`: Incluye el esquema de demostración y eventos para aprender cómo funciona.
- `--agents`: Descarga y configura las reglas de IA (Agent Skills) para LoggerBuf. Esto es muy recomendable si planeas usar asistentes de IA para interactuar con tu código.
- `--agents-dir <path>`: Especifica el directorio donde se descargarán las reglas del agente. Si se omite, el valor por defecto es `.agents/skills` (es decir, creará `.agents/skills/loggerbuf/SKILL.md`). Si provees una ruta como `.cursor/rules`, creará la carpeta `loggerbuf` dentro de ella (ej. `.cursor/rules/loggerbuf/SKILL.md`).

Ejemplo combinando banderas:
```bash
loggerbuf init --demo --agents
```

Este comando ejecuta automáticamente una inicialización paso a paso:
1. `loggerbuf config init`: Genera `loggerbuf.json` para personalizar ajustes.
2. `loggerbuf protos init`: Crea la carpeta local `loggerbuf_schemas/` con los esquemas base.
3. `loggerbuf build`: Compila las clases de Python automáticamente.

> **[Nota de Control Total]** Si lo prefieres, en lugar de usar `loggerbuf init`, puedes ejecutar cada uno de esos 3 pasos anteriores manualmente uno por uno. Esto te da un mayor control sobre cada fase de la inicialización antes de la compilación final.

¡Ahora estás listo para registrar eventos! También puedes ejecutar estos subcomandos individualmente si prefieres una configuración iterativa.

---

## 🤖 Integración con Agentes IA (Agent Skill)

¡LoggerBuf es increíblemente fácil de usar para asistentes de programación por IA (como Gemini, Claude o Cursor)!
Proveemos un **Agent Skill** dedicado (`SKILL.md`) ubicado en `.agents/skills/loggerbuf/SKILL.md` dentro de este repositorio.

Si estás usando un sistema de IA que soporte skills personalizados, simplemente apúntalo hacia nuestro archivo `SKILL.md`. Tu agente entenderá al instante el flujo de trabajo del CLI, las reglas de manejo de esquemas, directrices de diseño de eventos y los patrones de implementación *DRY* en Python requeridos para integrar LoggerBuf fluidamente en tu proyecto.

---

## 🤔 ¿Por qué LoggerBuf? (El Problema y la Solución)

**El Problema:** 
Configurar el módulo nativo `logging` de Python para producción es notoriamente complejo. Si quieres escritura asíncrona, rotación automática de archivos y compresión, terminas escribiendo cientos de líneas de código repetitivo. Peor aún, los desarrolladores suelen mezclar errores operativos ("Fallo al conectar a la BD") con analíticas de negocio ("Usuario completó la compra") en los mismos archivos de texto gigantes, haciendo que la extracción de datos sea una pesadilla.

**La Solución:**
`LoggerBuf` resuelve esto ofreciendo una arquitectura de doble canal lista para usar (*out of the box*), otorgándote información extra "gratis" para un rastreo y depuración superior:
1.  **Debugger**: Para logs operativos (texto legible). Inyecta automáticamente el archivo, clase y número de línea exactos en cada log sin la lentitud mágica del módulo `inspect`.
2.  **Telemetry**: Para analíticas de negocio. Utiliza Protocol Buffers binarios para garantizar que tus datos estén siempre estructurados, fuertemente tipados y listos para ingestas masivas en bases de datos.

**El "Súper Poder" (Cero Configuración):**
Con solo dos líneas de código, obtienes un logger de grado industrial, no bloqueante y auto-rotativo:

```python
import loggerbuf

# ¡Boom! Ya tienes un logger rápido, asíncrono y auto-rotativo con contexto gratis.
log = loggerbuf.create_debugger(name="MAIN_APP")
log.info("Aplicación iniciada de forma segura.")
```

---

## ⚙️ Características Internas (El Motor Técnico)

*   **⚡ Hilo de Fondo Asíncrono**: Encolar un log toma un promedio de **0.004 ms**. Un *worker* de fondo dedicado hace el trabajo pesado de escribir en disco, asegurando que tu aplicación principal nunca se bloquee.
*   **📦 Rotación Automática y Compresión**: Los archivos rotan automáticamente cuando alcanzan un límite de tamaño (ej. 10MB) y los archivos históricos se comprimen usando Gzip en segundo plano para ahorrar espacio en disco.
*   **🛡️ Perfiles de Desborde Configurables**:
    *   `LOSSLESS` (Telemetría): Bloquea brevemente si la cola está llena, garantizando que no se pierda ni un solo evento analítico.
    *   `LOSSY` (Debugger): Descarta silenciosamente los logs más antiguos si el disco está saturado, protegiendo el rendimiento de tu app durante ráfagas extremas.

---

## 🏢 Características Empresariales de Depuración

LoggerBuf provee herramientas avanzadas que te permiten ajustar la salida del depurador en tiempo real, sin reiniciar tu aplicación.

### 1. Filtrado Dinámico de Consola
Puedes configurar qué ver en consola dinámicamente mediante `loggerbuf.json`:
- `LOGGING_CONSOLE_ENABLED`: Activa o desactiva la salida de consola (`true`/`false`).
- `LOGGING_CONSOLE_ALLOWED_CLASSES`: Lista de clases a mostrar (ej. `["PaymentService"]`).
- `LOGGING_CONSOLE_ALLOWED_LEVELS`: Lista de niveles a mostrar (ej. `["ERROR"]`).

### 2. Metadatos Configurables
Controla exactamente qué campos de rastreo (timestamp, logger, nivel, archivo, clase, función, línea) se incluyen tanto en los logs de archivo JSON como en la salida de consola usando dos claves distintas en tu configuración:
- `LOGGING_METADATA`: Controla lo que se guarda en disco (JSON/Gzip).
- `LOGGING_CONSOLE_METADATA`: Controla lo que se imprime en la pantalla.

```json
"LOGGING_METADATA": ["TIMESTAMP", "LOGGER", "LEVEL", "MESSAGE"],
"LOGGING_CONSOLE_METADATA": ["LEVEL", "MESSAGE"]
```
Esto reduce los costos de almacenamiento y el ruido visual si no necesitas un seguimiento completo, y te brinda controles separados para lo que guardas y lo que ves.

### 3. Destino y Persistencia (History On/Off)
Tienes control absoluto sobre dónde van tus logs. La persistencia en disco no es forzosa. Configura `LOGGING_DESTINATION` con 5 modos:
- `CONSOLE`: Historial APAGADO. Imprime solo a la terminal. Ideal para desarrollo local.
- `JSON`: Historial ENCENDIDO. Escribe JSON estructurado en disco.
- `GZIP`: Historial ENCENDIDO. Escribe directo a Gzip comprimido. Ideal para producción.
- `JSON_AND_CONSOLE`: Historial ENCENDIDO. Disco y terminal simultáneamente.
- `GZIP_AND_CONSOLE`: Historial ENCENDIDO. Gzip y terminal simultáneamente.
*(Si hay un error en tu configuración JSON, LoggerBuf degradará de forma segura a `CONSOLE` para evitar pérdida de trazas).*

### 4. Serialización de Objetos Complejos
Pasa diccionarios, listas u objetos personalizados. LoggerBuf los interceptará y los convertirá a JSON seguro, manteniendo tu código limpio.

---

## 💻 Guía Operativa (En las trincheras)

### 1. Logs Operativos de Diagnóstico (Debugger)
Usa el debugger para el monitoreo diario de tu aplicación (`debug`, `info`, `warning`, `error`, `critical`).

```python
class PaymentService:
    def process(self):
        log.info("Procesando pago de usuario...")
        try:
            # ... lógica de negocio ...
        except Exception as e:
            log.error(f"Fallo en transacción: {e}")
```
*Observa la "Información de Rastreo Gratis" enriquecida automáticamente en la salida:*
`[2026-05-29 10:15:30,123] >>MAIN_APP<< (payment.py::PaymentService::process->5) - *INFO* - message::>Procesando pago de usuario...`

**Entendiendo la Estructura de Salida:**
Nuestro formateador revela al instante el *dónde* y el *qué* de cualquier registro sin que pases contexto extra:
- `[Timestamp]`: Preciso al milisegundo.
- `>>NombreLogger<<`: Identifica qué módulo emitió el log (ej. `MAIN_APP`).
- `(archivo.py::Clase::metodo->linea)`: La ubicación exacta en el código. Nunca más adivines de dónde viene un error.
- `- *NIVEL* -`: La severidad (`INFO`, `ERROR`, etc.).
- `message::> [Payload]`: El mensaje real o el objeto JSON serializado.

### 2. Eventos Analíticos (Telemetría)
La Telemetría usa Protobuf para registrar eventos estructurados. Cada evento se categoriza mediante `EventType` y `EventStatus`. LoggerBuf inyecta automáticamente marcas de tiempo, nombres de archivo, líneas y metadatos del sistema.

**Forma 1: Método Estándar (`log_event`)**
La forma más sencilla de registrar un evento. Puedes pasar cualquier campo definido en tu `main_data.proto` como un argumento por palabra clave (kwargs).

```python
from loggerbuf.telemetry import TelemetryLog

telemetry = TelemetryLog("MAIN")

# Dispara un evento de forma asíncrona
telemetry.log_event(
    event_type="EVENT_DATA_BASE_PROCESSING",
    general_note="Usuario registrado exitosamente",
    status="STATUS_COMPLETED",
    duration_ms=150
)
```

**Forma 2: Context Manager (`event_context`)**
Ideal para rastrear la ejecución de un bloque de código. Calcula automáticamente la duración (`duration_ms`) y establecerá el estado a `STATUS_ERROR` si ocurre una excepción no manejada dentro del bloque.

```python
from loggerbuf.telemetry import TelemetryLog

telemetry = TelemetryLog("MAIN")

with telemetry.event_context(general_note="Procesando migración de base de datos"):
    # ... tu código aquí ...
    # duration_ms se rastrea automáticamente y el evento se dispara al salir del bloque
    pass
```

**Forma 3: Construcción Manual (`send`)**
Si necesitas control absoluto, puedes construir el objeto Protobuf manualmente:

```python
from loggerbuf.telemetry import TelemetryLog
from loggerbuf import schema_loader

main_data_pb2 = schema_loader.get_main_data_pb2()
registry_pb2 = schema_loader.get_registry_pb2()

telemetry = TelemetryLog("MAIN")

event = main_data_pb2.Event()
event.event_type = registry_pb2.EventType.EVENT_DATA_BASE_PROCESSING
event.general_note = "Usuario registrado exitosamente"
event.status = registry_pb2.EventStatus.STATUS_PENDING

# Envíalo a la cola binaria asíncrona
telemetry.send(event)
```

### 2.1 Métricas Simples (Contadores)
A veces un evento complejo es demasiado para lo que necesitas. Si solo deseas contar eventos (por ejemplo: "intentos de login", "errores de base de datos"), puedes usar el pipeline paralelo de Contadores. Este pipeline está **apagado por defecto** para ahorrar recursos y evitar levantar un segundo hilo asíncrono. Debes habilitarlo explícitamente en el `loggerbuf.json` poniendo `"METRICS_ENABLED": true`.

Los contadores mantienen un pipeline segregado (usando un archivo propio bajo `logs_base_dir/counters`) por lo que no mezclan métricas con tus eventos principales:

```python
from telemetry import TelemetryLog
from data_logs import CounterType

telemetry = TelemetryLog("MAIN")

# Incrementar un contador (asíncrono, súper ligero)
# Si METRICS_ENABLED es falso, esta llamada se descarta silenciosamente sin consumir recursos.
telemetry.increment(CounterType.COUNTER_LOGIN_ATTEMPTS)

# Puedes incrementar en batch
telemetry.increment(CounterType.COUNTER_API_CALLS, value=10)
```
Para ver tus contadores, usa la herramienta de CLI: `loggerbuf decode-logs <File> --counters`

---

## 🎛️ Control Total (Configuración Avanzada)

## 🎛️ Configuración Avanzada y Hot Reload

LoggerBuf se puede configurar globalmente mediante el archivo `loggerbuf.json` en tu directorio raíz. La forma más fácil de administrarlo es con el CLI:

```bash
loggerbuf config set LOGGING_FILE_SIZE 5000000
```

> [!TIP]
> **Hot Reload (Sin Reinicios)**
> Al cambiar el nivel de los logs (`loggerbuf config set LOG_LEVEL DEBUG`), el hilo de vigilancia en memoria detectará el cambio y elevará dinámicamente tu verbosidad **sin necesidad de reiniciar tu aplicación**. Otros cambios estructurales (como el tamaño de rotación) sí requerirán un reinicio.

### Telemetría Consolidada
Para la máxima eficiencia I/O, LoggerBuf genera un único archivo JSON para su salida de debug (`debug_logs_MAIN.log`). El nivel de información en este archivo dependerá de tu `LOG_LEVEL`. Puedes explorarlo fácilmente:
```bash
loggerbuf decode-debug logs/history/debug_logs_MAIN.log --grep "Error" --tail 50
```

**2. Sobrescritura por Instancia**
Puedes ignorar completamente los ajustes globales al momento de crear un logger:
```python
# Crea un logger especializado que rota cada 50MB y usa una cola segura (lossless)
custom_log = loggerbuf.create_debugger(
    name="CRITICAL_WORKER",
    max_bytes=52428800,
    queue_strategy="lossless"
)
```

---

## 🔧 El CLI (Tus Herramientas de Administración)

El CLI de LoggerBuf (`loggerbuf`) es el **ciudadano de primera clase** para gestionar tus esquemas de telemetría y decodificar tus archivos binarios.

| Comando | Descripción |
|---|---|
| `loggerbuf --version` | Muestra la versión actual de LoggerBuf instalada en el sistema. |
| `loggerbuf init` | Comando maestro que inicializa configuración y esquemas a la vez. |
| `loggerbuf config init` | Genera el archivo de configuración `loggerbuf.json` por defecto. |
| `loggerbuf protos init` | Inicializa el directorio `loggerbuf_schemas/` con los esquemas base (no compila). |
| `loggerbuf build` (o `protos build`) | Ejecuta el Schema Linter y compila los `.proto` a Python generando una fachada `__init__.py`. |
| `loggerbuf factory-reset` | Reinicia de forma segura la configuración y los esquemas a su estado original (requiere verificación de seguridad, preserva tus logs históricos). |
| `loggerbuf create-event <Name>` | Crea una plantilla `.proto` para un nuevo evento. |
| `loggerbuf register-event <Name>`| Vincula tu evento en el pipeline `main_data.proto`. |
| `loggerbuf add-subfield ...` | Inyecta de forma segura un nuevo campo en un evento existente. |
| `loggerbuf build` | Ejecuta el Schema Linter y compila los `.proto` a Python. |
| `loggerbuf config set <key> <value>` | Actualiza la configuración global. Ejemplo: `loggerbuf config set LOG_LEVEL DEBUG` |
| `loggerbuf config get <key>` | Consulta un valor de configuración global, o imprime grupos enteros formateados pasando `all`, `logging`, `telemetry` o `metrics`. |
| `loggerbuf config reset <key>` | Restaura una clave de configuración a su valor predeterminado global. |
| `loggerbuf filter status` | Muestra el estado activo de los filtros de clases, niveles y metadatos. |
| `loggerbuf filter add` | Agrega restricciones a las clases o niveles, u oculta metadatos con `--hide-metadata` o `--hide-console-metadata`. |
| `loggerbuf filter remove` | Elimina restricciones de clases/niveles o restaura metadatos ocultos con `--show-metadata` o `--show-console-metadata`. |
| `loggerbuf filter reset` | Restaura filtros específicos (ej. `--classes`, `--metadata`) o todos (`--all`) a sus valores por defecto. |
| `loggerbuf decode <File>` | Decodifica logs binarios de telemetría a Terminal o JSONL. Soporta `--verify`. |
| `loggerbuf event add-type <Name>` | Añade una nueva sub-clasificación `EventType` a tu proyecto. |
| `loggerbuf event add-status <Type> <Status>`| Añade un nuevo `EventStatus` bajo un `EventType` existente. |
| `loggerbuf add-counter-type <Type>` | Agrega un nuevo tipo de contador a tu `registry.proto`. Soporta rangos: `--start` y `--end`. |
| `loggerbuf decode-debug <File>`| Explora logs de debug históricos visualmente (soporta `--grep`, `--head`, `--tail`, `--format [visual|jsonl|pretty]`, `--output <file>`). |
| `loggerbuf agents sync` | Descarga o actualiza el archivo SKILL.md oficial para agentes de IA sin recompilar esquemas. |

### Ejemplos Potentes del CLI

**1. Decodificar Telemetría Binaria:**
Extrae miles de eventos binarios a un JSON legible en milisegundos.
```bash
# Imprime en formato JSON legible en la terminal
loggerbuf decode logs/telemetry_queue.bin

# Decodifica directo a un archivo JSONL para bases de datos
loggerbuf decode logs/telemetry_queue.bin --out output.jsonl

# Decodificar validando la integridad HMAC (Modo Seguro Interactivo)
# Esto pedirá de forma segura: "HMAC Secret Key:"
loggerbuf decode logs/telemetry_queue.bin --verify

# Decodificar validando la integridad HMAC (Modo Explícito para CI/Agentes)
loggerbuf decode logs/telemetry_queue.bin --verify "TU_LLAVE_SECRETA"
```

**2. Explorar el Historial de Depuración:**
Busca entre gigabytes de logs operativos (JSON o Gzip) sin esfuerzo usando el explorador integrado.
```bash
# Busca la palabra 'CRITICAL' en un archivo comprimido y muestra los últimos 20
loggerbuf decode-debug logs/history/debug_logs.gz --grep "CRITICAL" --tail 20

# Ve los primeros 50 logs de un archivo JSON estándar
loggerbuf decode-debug logs/history/debug_logs.json --head 50
```

### Sub-clasificación de Eventos (EventType y EventStatus)
Para lograr analíticas granulares, LoggerBuf te permite definir una jerarquía de sub-clasificaciones (**EventType**) y sus respectivos estados (**EventStatus**). 
**Nota:** Usar tipos y estados personalizados es completamente opcional. Siempre puedes usar los estados globales por defecto (ej. `STATUS_PENDING`, `STATUS_COMPLETED`) para cualquier evento si prefieres mantenerlo simple.

```bash
# Añade un nuevo EventType para red, junto con dos estados.
loggerbuf event add-type NETWORK --statuses STARTED,FAILED

# Más adelante, añade un nuevo estado al tipo NETWORK
loggerbuf event add-status NETWORK TIMEOUT

# Lista tus tipos y estados registrados
loggerbuf event list
```
*¡No olvides ejecutar `loggerbuf build` para compilar los cambios hechos por estos comandos!*

### 🏗️ Pruebas de Estrés y Monitoreo de Recursos
LoggerBuf incluye una suite de pruebas de estrés concurrente incorporada, diseñada para evaluar el rendimiento del sistema bajo cargas extremas. Este comando evalúa tanto el rendimiento del disco como la estabilidad de la cola simulando escenarios del mundo real.

```bash
loggerbuf stress-test --threads 10 --writes 50000 --duration 60 --queue-size 10000 --strategy lossy
```

**Parámetros Clave:**
* `--threads`: Número de hilos concurrentes generando logs.
* `--writes`: Número **Total** de logs a generar entre todos los hilos.
* `--duration`: Esparce la generación de logs en un tiempo objetivo en segundos. Por ejemplo, 50,000 writes en 10 hilos durante 60 segundos calculará los retrasos exactos en milisegundos (`time.sleep`) por hilo para simular un tráfico sostenido y realista en lugar de una ráfaga inmediata. Usa `0` para una prueba de ráfaga a máxima velocidad.
* `--queue-size` / `--strategy`: Sobrescribe temporalmente las colas de eventos internos para la duración de la prueba.
* `--keep-logs`: Por defecto, el sistema ejecuta la prueba en un directorio temporal aislado `logs/stress_test/` y lo elimina al finalizar para ahorrar espacio en disco. Pasa `--keep-logs` si deseas inspeccionar los archivos generados. *Nota: Iniciar una nueva prueba siempre borrará el directorio de la prueba anterior para asegurar resultados limpios.*

Al final de la prueba, LoggerBuf imprime un detallado **Tablero de Métricas de Telemetría** junto con un resumen de **Recursos del Sistema** que incluye el pico de CPU, pico de RAM (monitoreado vía `psutil`) y el espacio total en Disco consumido por los logs de prueba.

### 🛡️ Evolución de Esquemas (Las Reglas de Oro)
Debido a que la telemetría se almacena en binario, **nunca debes eliminar un campo ni cambiar su tipo de dato**.
`loggerbuf build` incluye un **Schema Linter** que compara tus archivos con una instantánea histórica y bloquea cualquier cambio destructivo.

Si necesitas cambiar un campo, usa el CLI para deprecar el antiguo y agregar uno nuevo de forma segura:
```bash
loggerbuf deprecate-subfield DemoUserEvent "new_metric"
loggerbuf add-subfield DemoUserEvent "new_metric_str" "string"
loggerbuf build
```

---

## 🧠 Bajo el Capó: El Mito del "Proto Gigante"

Notarás que `main_data.proto` actúa como un envoltorio gigante que contiene *absolutamente todos los eventos* que tu sistema puede emitir.

**¿Significa esto que cada log pesa una tonelada? ¡No!**
Protobuf es extremadamente eficiente. Los campos no poblados ocupan **cero bytes** en el disco. Incluso si tu esquema tiene 500 eventos diferentes registrados, una entrada de log serializada solo consumirá los bytes exactos del único evento que realmente llenaste.

## Enmascaramiento de PII

LoggerBuf proporciona una funcionalidad de alto rendimiento y segura para enmascarar automáticamente Información de Identificación Personal (PII) antes de ser serializada o guardada en archivos.

Puedes habilitar o configurar esto globalmente usando el CLI:
```bash
loggerbuf config set PII_MASK_ENABLED true
loggerbuf config set PII_MASK_METHOD HASH  # o REDACTED (por defecto)
loggerbuf config set PII_PROTECTED_FIELDS "password,secret,token,api_key"
```

- **REDACTED**: Reemplaza el valor con `[REDACTED]`.
- **HASH**: Aplica un hash seguro SHA-256 HMAC truncado `[HASH:1234567890]`. Utiliza una sal generada por sesión para garantizar que el mismo dato genere el mismo hash en la misma ejecución. Puedes definir una sal global con `PII_HASH_SALT` si requieres rastreo cruzado persistente.

Para interpolación manual de cadenas o datos no estructurados, utiliza el ayudante público:
```python
from loggerbuf import pii_mask

# Aplica máscara si PII_MASK_ENABLED está activo
logger.info(f"El correo del usuario es {pii_mask(user.email)}")

# Fuerza el enmascaramiento ignorando si PII_MASK_ENABLED está apagado
logger.info(f"Token secreto: {pii_mask(token, force=True)}")
```
