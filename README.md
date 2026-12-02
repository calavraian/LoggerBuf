# LoggerBuf 🚀

<div align="center">

[![PyPI version](https://img.shields.io/pypi/v/loggerbuf.svg)](https://pypi.org/project/loggerbuf/)
[![PyPI Downloads](https://static.pepy.tech/personalized-badge/loggerbuf?period=total&units=INTERNATIONAL_SYSTEM&left_color=GREY&right_color=GREEN&left_text=downloads)](https://pepy.tech/projects/loggerbuf)
[![Python Versions](https://img.shields.io/pypi/pyversions/loggerbuf.svg)](https://pypi.org/project/loggerbuf/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Build Status](https://github.com/calavraian/LoggerBuf/actions/workflows/ci.yml/badge.svg)](https://github.com/calavraian/LoggerBuf/actions)

**[Visit the official website: loggerbuf.dev](https://loggerbuf.dev)**

</div>

🇺🇸 English | 🇪🇸 [Español](README.es.md)

### *Structured Telemetry & High-Performance Async Logger for Python*

`LoggerBuf` is a high-performance, hybrid logging library designed to solve a classic problem: **the clean separation between operational diagnostic logs (debug) and structured business telemetry events**.

Unlike traditional plain-text logging systems that choke under heavy loads and corrupt data, the native implementation of **Protocol Buffers** in `LoggerBuf` guarantees stable, compact, and ultra-fast data schemas. Your information is safely stored in optimized binary files with background automatic rotation and compression, ensuring zero interference with your main application's performance.

---

## 🚀 Getting Started (Installation & Setup)

**1. Installation:**
Install LoggerBuf in your environment using pip:
```bash
pip install loggerbuf
```

**2. Initialize the Project:**
To prep your LoggerBuf project, simply run the master command:
```bash
loggerbuf init
```

This will initialize a completely clean schema structure without demo events. 

### Init Flags
You can customize the initialization process with the following flags:

- `--demo`: Includes the demonstration schema and events to learn how it works.
- `--agents`: Downloads and configures the AI Agent rules for LoggerBuf. This is highly recommended if you plan to use AI coding assistants to interact with your codebase.
- `--agents-dir <path>`: Specifies the directory where the agent rules should be downloaded. If omitted, the default is `.agents/skills` (meaning it will create `.agents/skills/loggerbuf/SKILL.md`). If you provide a path like `.cursor/rules`, it will create the `loggerbuf` folder inside it (e.g. `.cursor/rules/loggerbuf/SKILL.md`).

Example combining flags:
```bash
loggerbuf init --demo --agents
```

This command automatically performs a step-by-step initialization:
1. `loggerbuf config init`: Generates `loggerbuf.json` to customize settings.
2. `loggerbuf protos init`: Creates the local `loggerbuf_schemas/` directory with the base schemas.
3. `loggerbuf build`: Compiles the Python classes automatically.

> **[Total Control Note]** If you prefer, instead of using `loggerbuf init`, you can run each of those 3 steps manually one by one. This gives you greater control over each phase of the initialization before the final build.

You are now ready to log! You can also run these sub-commands individually if you prefer an iterative setup.

---

## 🤖 AI Agent Integration (Agent Skill)

LoggerBuf is incredibly easy for AI coding assistants (like Gemini, Claude, or Cursor) to use!
We provide a dedicated **Agent Skill** (`SKILL.md`) located in `.agents/skills/loggerbuf/SKILL.md` within this repository. 

If you are using an agentic AI system that supports custom skills, simply point it to our `SKILL.md`. Your agent will instantly understand the CLI workflow, Schema Management rules, Event formatting guidelines, and DRY Python implementation patterns required to integrate LoggerBuf seamlessly into your project.

---

## 🤔 Why LoggerBuf? (The Problem & The Solution)

**The Problem:** 
Configuring Python's native `logging` module for production is notoriously complex. If you want asynchronous writing, automatic file rotation, and compression, you end up writing hundreds of lines of boilerplate. Worse, developers often mix operational errors ("Failed to connect to DB") with business analytics ("User completed purchase") in the same giant text files, making data extraction a nightmare.

**The Solution:**
`LoggerBuf` solves this by offering a dual-channel architecture that works out of the box, granting you "free" automatic context for superior tracking and debugging:
1.  **Debugger**: For operational logs (human-readable text). It automatically injects the exact file, class, and line number into every log without the slow `inspect` magic.
2.  **Telemetry**: For business analytics. It uses binary Protocol Buffers to ensure your data is always structured, strongly typed, and ready for massive database ingestion.

**The "Superpower" (Zero-Setup):**
With just two lines of code, you get an industrial-grade, non-blocking, auto-rotating logger:

```python
import loggerbuf

# Boom! You now have a fast, async, auto-rotating logger with free context injection.
log = loggerbuf.create_debugger(name="MAIN_APP")
log.info("Application started safely.")
```

---


## 🏢 Enterprise Debugging Features

LoggerBuf provides advanced, enterprise-grade features that let you fine-tune the debugger output at runtime, without needing to restart your application or change any code.

### 1. Dynamic Console Filtering
Sometimes you only want to see logs from a specific class or severity level on the console, without stopping the application or affecting the file logs. You can configure this dynamically via `loggerbuf.json`:
- `LOGGING_CONSOLE_ENABLED`: Turn the console output completely on or off (`true`/`false`).
- `LOGGING_CONSOLE_ALLOWED_CLASSES`: List of class names to show on the console (e.g., `["PaymentService", "AuthWorker"]`). Leave empty to allow all.
- `LOGGING_CONSOLE_ALLOWED_LEVELS`: List of log levels to show on the console (e.g., `["ERROR", "CRITICAL"]`). Leave empty to allow all.

### 2. Log Destination & Persistence (History On/Off)
LoggerBuf gives you complete control over where logs are sent. Persistence is intentional, not forced. You can configure `LOGGING_DESTINATION` via `loggerbuf.json` with 5 different modes:
- `CONSOLE`: History OFF. Prints beautifully formatted logs to the terminal only. Perfect for local dev.
- `JSON`: History ON. Writes structured JSON logs to disk. Excellent for log aggregators.
- `GZIP`: History ON. Writes directly to compressed Gzip files. Ideal for production servers with limited storage.
- `JSON_AND_CONSOLE`: History ON. Writes to disk and echoes to the terminal.
- `GZIP_AND_CONSOLE`: History ON. Writes to compressed disk files and echoes to the terminal.
*(If a misconfiguration occurs, LoggerBuf will safely fallback to `CONSOLE` to ensure you never lose a trace).*

### 3. Configurable Metadata
By default, the debugger tracks timestamp, logger name, log level, file name, class, function, and line number. You can customize exactly which metadata fields are included in both the JSON file logs and the console output using two distinct keys in your configuration:
- `LOGGING_METADATA`: Controls what gets saved to disk (JSON/Gzip).
- `LOGGING_CONSOLE_METADATA`: Controls what is printed on the screen.

```json
"LOGGING_METADATA": ["TIMESTAMP", "LOGGER", "LEVEL", "MESSAGE"],
"LOGGING_CONSOLE_METADATA": ["LEVEL", "MESSAGE"]
```
This reduces storage costs and visual noise if you don't need full tracking, and gives you separate controls for what you save versus what you see.

### 4. Complex Object Serialization
You can pass dictionaries, lists, or custom class instances directly to the logger. LoggerBuf will safely intercept and serialize them to formatted JSON (with a silent fail-safe if an object is unserializable), keeping your code perfectly clean:
```python
user_data = {"id": 123, "role": "admin"}
log.info(user_data)
```

## ⚙️ Under the Hood (The Technical Engine)

*   **⚡ Async Background Thread**: Enqueuing a log takes an average of **0.004 ms**. A dedicated background worker handles the heavy lifting of writing to disk, ensuring your main application never blocks.
*   **📦 Auto-Rotation & Compression**: Files automatically rotate when they hit a size limit (e.g., 10MB) and historical files are compressed using Gzip in the background to save disk space.
*   **🛡️ Configurable Overflow Profiles**:
    *   `LOSSLESS` (Telemetry): Briefly blocks if the queue is full, ensuring not a single analytics event is lost.
    *   `LOSSY` (Debugger): Silently discards the oldest logs if the disk is saturated, protecting your app's performance during extreme log bursts.

### 🔒 Cryptographic Log Integrity (Tamper-Evident HMAC)
For highly regulated environments or sensitive telemetry, LoggerBuf supports **Cryptographic Chaining**. 
When enabled via `HMAC_SECRET_KEY` in `loggerbuf.json`, every binary telemetry event is cryptographically signed using `HMAC-SHA256`.
*   **Chained Hashes**: Each event's signature is calculated based on its payload *plus the signature of the previous event*. This forms a cryptographic chain.
*   **File-Level Continuity**: When a file rotates, the last hash is carried over to the new file (`previous_file_hash`). You can verify intermediate files without needing the entire history.
*   **Tamper-Evident**: If an attacker alters a single byte of a past event (or reorders events), the signature of that event and all subsequent events will be invalidated.
*   **Verification**: The `decode-logs` CLI tool automatically verifies signatures if a key is present, instantly halting and emitting a `[!] CRITICAL ALERT` if it detects compromised integrity. (You can bypass this with `--skip-integrity` or provide the key manually via `--verify-key`).

---

## 💻 Operational Guide (In the Trenches)

### 1. Operational Diagnostic Logging (Debugger)
Use the debugger for everyday application monitoring (`debug`, `info`, `warning`, `error`, `critical`). 

```python
class PaymentService:
    def process(self):
        log.info("Processing user payment...")
        try:
            # ... business logic ...
        except Exception as e:
            log.error(f"Transaction failed: {e}")
```
*Notice the "Free Tracking Info" automatically enriched in the output:*
`[2026-05-29 10:15:30,123] >>MAIN_APP<< (payment.py::PaymentService::process->5) - *INFO* - message::>Processing user payment...`

**Understanding the Output Signature:**
The custom formatter instantly reveals the *where* and *what* of any log entry without requiring you to pass extra context. By default, every log line contains:
- `[Timestamp]`: Accurate down to milliseconds.
- `>>LoggerName<<`: Helps isolate which module emitted the log (e.g. `MAIN_APP`, `DB_WORKER`).
- `(filename.py::ClassName::methodName->lineNumber)`: The exact code location. No more guessing where the error originated.
- `- *LEVEL* -`: The severity (`INFO`, `ERROR`, etc.).
- `message::> [Payload]`: The actual log message or serialized JSON object.

### 2. Analytical Event Logging (Telemetry)
Telemetry uses Protobuf to log structured events. Every event is categorized using `EventType` and `EventStatus`. LoggerBuf automatically injects timestamps, file names, lines, and system identifiers.

**Way 1: Standard Method (`log_event`)**
The simplest way to log an event. You can pass any field defined in your `main_data.proto` as a keyword argument (kwargs).

```python
from loggerbuf.telemetry import TelemetryLog

telemetry = TelemetryLog("MAIN")

# Fire an event asynchronously
telemetry.log_event(
    event_type="EVENT_DATA_BASE_PROCESSING",
    general_note="User uploaded a new invoice",
    status="STATUS_COMPLETED",
    duration_ms=150
)
```

**Way 2: Context Manager (`event_context`)**
Ideal for tracking block execution. It automatically calculates `duration_ms` and will set the status to `STATUS_ERROR` if an unhandled exception occurs inside the block.

```python
from loggerbuf.telemetry import TelemetryLog

telemetry = TelemetryLog("MAIN")

with telemetry.event_context(general_note="Processing database migration"):
    # ... your code here ...
    # duration_ms is automatically tracked and the event is fired when exiting the block
    pass
```

**Way 3: Manual Object Building (`send`)**
If you need absolute control, you can build the Protobuf object manually:

```python
from loggerbuf.telemetry import TelemetryLog
from loggerbuf import schema_loader

main_data_pb2 = schema_loader.get_main_data_pb2()
registry_pb2 = schema_loader.get_registry_pb2()

telemetry = TelemetryLog("MAIN")

event = main_data_pb2.Event()
event.event_type = registry_pb2.EventType.EVENT_DATA_BASE_PROCESSING
event.general_note = "User uploaded a new invoice"
event.status = registry_pb2.EventStatus.STATUS_PENDING

# Fire the event asynchronously
telemetry.send(event)
```

### 2.1 Simple Metrics (Counters)
Sometimes a complex event is overkill. If you just want to count occurrences (e.g. "login attempts", "database errors"), you can use the parallel Counters pipeline. This pipeline is **disabled by default** to save resources and avoid starting a second background thread. You must explicitly enable it in `loggerbuf.json` by setting `"METRICS_ENABLED": true`.

Counters maintain a segregated pipeline (using their own file under `logs_base_dir/counters`), so they never mix metrics with your main events:

```python
from telemetry import TelemetryLog
from data_logs import CounterType

telemetry = TelemetryLog("MAIN")

# Increment a counter (async, extremely lightweight)
# If METRICS_ENABLED is false, this call is silently discarded without consuming resources.
telemetry.increment(CounterType.COUNTER_LOGIN_ATTEMPTS)

# You can also increment in batches
telemetry.increment(CounterType.COUNTER_API_CALLS, value=10)
```
To view your counters, use the CLI tool: `loggerbuf decode-logs <File> --counters`

---

## 🎛️ Absolute Control (Advanced Configuration)

While the "Zero-Setup" default is great for getting started, advanced developers need absolute control. `LoggerBuf` doesn't lock you in. You can heavily customize rotation sizes, memory queues, and paths globally or per-instance.

**1. Global Defaults (`settings_globals.py`)**
Adjust the engine's core constraints:
```python
LOGGING_FILE_SIZE = 10485760       # Max size per file (10 MB)
LOGGING_QUEUE_MAX_SIZE = 10000     # Memory queue capacity
LOGGING_QUEUE_STRATEGY = "lossy"   # Overflow behavior
```

## ⚙️ Advanced Settings & Hot Reload

LoggerBuf can be globally configured via a `loggerbuf.json` file in your root directory. The easiest way to manage this is via the CLI.

```bash
loggerbuf config set LOGGING_FILE_SIZE 5000000
```

> [!TIP]
> **Zero-Downtime Hot Reload**
> When you change the `LOG_LEVEL` (e.g. `loggerbuf config set LOG_LEVEL DEBUG`), the underlying active LoggerBuf instances detect the change in the JSON file and will dynamically elevate your log level **without needing to restart the application**. Other structural changes (like file size) will require a manual restart.

### Consolidated Telemetry
For maximum I/O efficiency, LoggerBuf uses a single JSON file for all debug output (`debug_logs_MAIN.log`). You can easily explore it via:
```bash
loggerbuf decode-debug logs/history/debug_logs_MAIN.log --grep "Error" --tail 50
```

**2. Instance-Level Overrides**
You can bypass global settings entirely when creating a logger:
```python
# Create a specialized logger that rotates every 50MB and uses a lossless queue
custom_log = loggerbuf.create_debugger(
    name="CRITICAL_WORKER",
    max_bytes=52428800,
    queue_strategy="lossless"
)
```

---

## 🔧 The CLI (Your Administration Tools)

The LoggerBuf CLI (`loggerbuf`) is the **first-class citizen** for managing your telemetry schemas and decoding your binary files.

| Command | Description |
|---|---|
| `loggerbuf --version` | Displays the currently installed version of LoggerBuf. |
| `loggerbuf init` | Master command that initializes configuration and schemas at once. |
| `loggerbuf config init` | Generates the default `loggerbuf.json` configuration file. |
| `loggerbuf protos init` | Initializes the `loggerbuf_schemas/` directory with base schemas (does not compile). |
| `loggerbuf build` (or `protos build`) | Runs the Schema Linter and compiles `.proto` to Python, generating an `__init__.py` facade. |
| `loggerbuf factory-reset` | Safely resets configuration and schemas to their original state (requires security challenge, preserves your historical logs). |
| `loggerbuf config set <key> <value>` | Safely updates global settings. Example: `loggerbuf config set LOG_LEVEL DEBUG` |
| `loggerbuf config get <key>` | Retrieves the active value for a key, or prints grouped configurations if you pass `all`, `logging`, `telemetry`, or `metrics`. |
| `loggerbuf config reset <key>` | Resets a configuration key to its global default value. |
| `loggerbuf filter status` | Shows the active status for class, level, and metadata filters. |
| `loggerbuf filter add` | Adds filters to `LOGGING_CONSOLE_ALLOWED_CLASSES`/`LEVELS` or hides fields from metadata using `--hide-metadata` or `--hide-console-metadata`. |
| `loggerbuf filter remove` | Removes filters or restores hidden metadata fields using `--show-metadata` or `--show-console-metadata`. |
| `loggerbuf filter reset` | Resets specific filters (e.g. `--classes`, `--metadata`) or all of them (`--all`) to their defaults. |
| `loggerbuf decode <File>` | Decodes binary telemetry logs to Terminal or JSONL. Supports `--verify` (see examples). |
| `loggerbuf event add-type <Name>` | Adds a new sub-classification `EventType` to your project. |
| `loggerbuf add-counter-type <Type>` | Adds a new counter type to your `registry.proto`. Supports ranges via `--start` and `--end`. |
| `loggerbuf decode-debug <File>` | Explores historical JSON debug logs visually (supports `--grep`, `--head`, `--tail`, `--format [visual|jsonl|pretty]`, `--output <file>`). |
| `loggerbuf agents sync` | Downloads or updates the official LoggerBuf agent SKILL.md without recompiling schemas. |

### Powerful CLI Examples

**1. Decoding Binary Telemetry:**
Extract thousands of binary events into readable JSON for analysis.
```bash
# Output binary telemetry data as human-readable JSON
loggerbuf decode logs/telemetry_queue.bin

# Decode directly to a JSONL file for database ingestion
loggerbuf decode logs/telemetry_queue.bin --out output.jsonl

# Decode with HMAC integrity verification (Secure Interactive Mode)
# This will prompt securely: "HMAC Secret Key:"
loggerbuf decode logs/telemetry_queue.bin --verify

# Decode with HMAC integrity verification (Explicit Mode for CI/Agents)
loggerbuf decode logs/telemetry_queue.bin --verify "YOUR_SECRET_KEY"
```

**2. Exploring Debug History:**
Search through gigabytes of Gzip or JSON operational logs effortlessly using our built-in explorer.
```bash
# Search for 'CRITICAL' in a compressed archive and return the last 20 matches
loggerbuf decode-debug logs/history/debug_logs.gz --grep "CRITICAL" --tail 20

# View the first 50 logs of a standard JSON log file
loggerbuf decode-debug logs/history/debug_logs.json --head 50
```

### Sub-classifying Events (EventType & EventStatus)
To achieve granular analytics, LoggerBuf allows you to define a hierarchy of sub-classifications (**EventType**) and their respective states (**EventStatus**). 
**Note:** Using custom types and statuses is completely optional. You can always use the default global statuses (e.g. `STATUS_PENDING`, `STATUS_COMPLETED`) for any event if you prefer simplicity.

```bash
# Add a new EventType for network events, along with two statuses.
loggerbuf event add-type NETWORK --statuses STARTED,FAILED

# Later on, add a new status to the NETWORK type
loggerbuf event add-status NETWORK TIMEOUT

# View your registered types and statuses
loggerbuf event list
```
*Don't forget to run `loggerbuf build` to compile the changes made by these commands!*

### 🏗️ Stress Testing & Resource Monitoring
LoggerBuf includes a built-in concurrent stress testing suite designed to evaluate system performance under extreme logging loads. This command evaluates both disk throughput and queue stability, simulating real-world scenarios.

```bash
loggerbuf stress-test --threads 10 --writes 50000 --duration 60 --queue-size 10000 --strategy lossy
```

**Key Parameters:**
* `--threads`: Number of concurrent threads generating logs.
* `--writes`: **Total** number of logs to generate across all threads.
* `--duration`: Spreads the log generation over a target time in seconds. For example, 50,000 writes across 10 threads in 60 seconds will calculate exact millisecond delays (`time.sleep`) per thread to simulate a sustained, realistic traffic load instead of an immediate burst. Use `0` for maximum speed burst testing.
* `--queue-size` / `--strategy`: Temporarily overrides the internal event queues for the duration of the test.
* `--keep-logs`: By default, the system runs the test in a temporary isolated `logs/stress_test/` directory and deletes it upon completion to save your disk space. Pass `--keep-logs` to inspect the generated test files. *Note: Running a new test will always clear the previous test's directory.*

At the end of the test, LoggerBuf outputs a detailed **Telemetry Queue Metrics Dashboard** along with a **System Resources** summary including Peak CPU, Peak RAM (monitored via `psutil`), and total Disk Space consumed by the test logs.

### 🛡️ Schema Evolution (The Golden Rules)
Because telemetry is stored in binary, **never delete a field or change its data type**. 
`loggerbuf build` includes a **Schema Linter** that compares your files against a historical snapshot and blocks destructive changes. 

If you need to change a field, use the CLI to deprecate the old one and add a new one safely:
```bash
loggerbuf deprecate-subfield DemoUserEvent "new_metric"
loggerbuf add-subfield DemoUserEvent "new_metric_str" "string"
loggerbuf build
```

---

## 🧠 The "Giant Proto" Myth

`main_data.proto` acts as a giant wrapper containing *every single event* your system can emit. 

**Does this mean every log entry is massive? No.**
Protobuf is extremely efficient. Unpopulated fields take up **zero bytes** on disk. Even if your schema has 500 different events, a serialized log entry will only consume the exact bytes of the 1 event you actually populated.

## PII Masking

LoggerBuf provides a highly performant and secure feature to automatically mask Personally Identifiable Information (PII) before it is serialized and written to logs or events.

You can enable or configure this globally using the CLI:
```bash
loggerbuf config set PII_MASK_ENABLED true
loggerbuf config set PII_MASK_METHOD HASH  # or REDACTED (default)
loggerbuf config set PII_PROTECTED_FIELDS "password,secret,token,api_key"
```

- **REDACTED**: Replaces the value with `[REDACTED]`.
- **HASH**: Hashes the value with a secure SHA-256 HMAC hash `[HASH:1234567890]`. It automatically uses a session-bound salt to ensure determinism within the process lifecycle. You can configure `PII_HASH_SALT` manually for cross-session determinism.

For unstructured data or manual string interpolation, use the helper function:
```python
from loggerbuf import pii_mask

# Masks the email if PII_MASK_ENABLED is true
logger.info(f"User email is {pii_mask(user.email)}")

# Force masking even if PII_MASK_ENABLED is globally disabled
logger.info(f"Secret token: {pii_mask(token, force=True)}")
```
