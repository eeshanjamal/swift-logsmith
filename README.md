# SwiftLogSmith

A lightweight, flexible, and thread-safe logging library for Swift, designed to make logging effortless yet powerful. Built with support for **Swift 6 Concurrency**.

[![CI](https://github.com/eeshanjamal/swift-logsmith/actions/workflows/build-and-test.yml/badge.svg)](https://github.com/eeshanjamal/swift-logsmith/actions/workflows/build-and-test.yml)
[![](https://img.shields.io/endpoint?url=https%3A%2F%2Fswiftpackageindex.com%2Fapi%2Fpackages%2Feeshanjamal%2Fswift-logsmith%2Fbadge%3Ftype%3Dswift-versions)](https://swiftpackageindex.com/eeshanjamal/swift-logsmith)
[![](https://img.shields.io/endpoint?url=https%3A%2F%2Fswiftpackageindex.com%2Fapi%2Fpackages%2Feeshanjamal%2Fswift-logsmith%2Fbadge%3Ftype%3Dplatforms)](https://swiftpackageindex.com/eeshanjamal/swift-logsmith)
[![Coverage Status](https://coveralls.io/repos/github/eeshanjamal/swift-logsmith/badge.svg?branch=main)](https://coveralls.io/github/eeshanjamal/swift-logsmith?branch=main)
[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

## Overview

**SwiftLogSmith** is built to get you logging immediately with zero configuration while offering deep customization for advanced needs. Whether you need simple console output or complex file logging with rotation and archiving, SwiftLogSmith handles it with a clean, modern API that is safe for modern concurrent Swift environments.

## Key Features

- **🚀 Zero Config:** Start logging instantly with `LogSmith.log()`. No setup required.
- **🖥️ System Logging:** Seamless integration with Apple's unified logging system (`os.Logger`) via `OSLogger`.
- **📂 File Logging:** Robust file logging with `FileLogger`, featuring automatic rolling, archiving, and purging based on variety of `RollingFrequency` implementations.
- **🔀 SwiftLog Backend:** Available as a logging backend for [swift-log](https://github.com/apple/swift-log).
- **🏷️ Contextual Tags:** Add global or per-logger tags (e.g., `[User: 123]`, `[Env: Dev]`) to track context across your logs.
- **🎨 Custom Formatting:** Design your own log format using the powerful `LogFormatter` builder pattern.
- **🔒 Thread Safe:** All operations are thread-safe, following modern Swift 6 concurrency principles.
- **🔌 Obj-C Support:** Designed to be easily used in Swift and Objective-C interoperable projects.

## Installation

### Xcode Project

1. Open your project in Xcode.
2. Go to **File** > **Add Package Dependencies...**.
3. Enter the repository URL: `https://github.com/eeshanjamal/swift-logsmith.git`
4. Select the version or branch you want to use.
5. Click **Add Package**.

### Swift Package

Add `SwiftLogSmith` to your `Package.swift` file:

```swift
dependencies: [
    .package(url: "https://github.com/eeshanjamal/swift-logsmith.git", from: "2.0.0")
]
```

Then add the product to your target:

```swift
.target(
    name: "MyApp",
    dependencies: [
        .product(name: "SwiftLogSmith", package: "swift-logsmith")
    ])
```

The package also vends an optional `SwiftLogSmithBackend` product, which makes SwiftLogSmith a backend for
[apple/swift-log](https://github.com/apple/swift-log). Add it alongside `SwiftLogSmith` only if you need it —
the core library has no `swift-log` dependency.

```swift
.product(name: "SwiftLogSmithBackend", package: "swift-logsmith")
```

> **Note:** `SwiftLogSmithBackend` requires **Swift 6.2+**, because `swift-log` 1.11.0 and later declare
> `swift-tools-version:6.2`. The core `SwiftLogSmith` library continues to support Swift 6.0.

## Quick Start

Import the library and start logging. By default, logs are directed to the system console.

```swift
import SwiftLogSmith

// 1. Simple Log
LogSmith.log("Application launched 🚀")

// 2. Error Log with Metadata
LogSmith.logE("Network request failed", metadata: ["error_code": "404"])

// 3. Debug Log
LogSmith.logD("User tapped button")
```

## Advanced Usage

### 1. Adding Context with Tags

Tags allow you to attach persistent context to your logs, making filtering and debugging easier.

```swift
// Add the time of each log call
LogSmith.addTag(InternalTag(internalTagType: .timestamp))

// Add a static tag
LogSmith.addTag(ExternalTag(identifier: "Env", value: "Staging"))

// Add a dynamic tag (evaluated each time a log is processed)
LogSmith.addTag(ExternalTag(identifier: "User", valueProvider: { Session.current.userId }))

// Output: 2026-11-15 15:37:38.994 +0530 [I] [Staging, 123] User logged in
LogSmith.logI("User logged in")
```

The library can also capture context about each log call for you, through an `InternalTag`:

| `InternalTagType` | Value |
|---|---|
| `.timestamp` | When the log was called. Shown by the default formatter in local time with its UTC offset; the tag's own value is ISO 8601 in UTC (`2026-11-15T10:07:38.994Z`). |
| `.file`, `.function`, `.line` | Where the log was called. |
| `.callerThreadName` | The calling thread's name, `main`, or its thread ID in hex. |
| `.callerQueueLabel` | The label of the dispatch queue the caller is running. |
| `.callerName` | The calling thread's name if it has one, otherwise the queue label. |
| `.managerQueueLabel` | The `LogManager` instance that processed the log, to differentiate between multiple manager instances (if used). |

#### Manager tags and logger tags

Tags can live at two levels:

- **Manager tags**, added with `LogSmith.addTag` (or `LogManager.addTag`), go to every logger. Use them for context every destination should show, such as the timestamp or the environment.
- **Logger tags** live on a logger's own `LogTagger` and go to that logger only. Use them for context one destination needs, such as a launch session ID in a file log.

```swift
// A file log outlives the launch that wrote it, so tag each line with that launch's session.
// The value is fixed when the tag is created, so every line from this launch shares it.
let fileTagger = LogTagger()
fileTagger.addTag(ExternalTag(identifier: "Session", value: UUID().uuidString))
LogSmith.addLogger(newLogger: FileLogger(logTagger: fileTagger))
```

> [!NOTE]
> A logger receives the manager's tags followed by its own, and the library doesn't merge or remove duplicates between the two. Adding the same tag at both levels gives that logger both copies.

### 2. File Logging

Configure `FileLogger` to write logs to disk with automatic file management.

```swift
do {
    // Configure file management: Roll logs every 1 hour, keep max 10 archives
    let manager = try FileLoggerManager(
        rollingFrequency: TimeRollingFrequency(rollingInterval: 3600),
        maximumArchiveFiles: 10
    )
    
    // Create the logger
    let fileLogger = FileLogger(fileLoggerManager: manager)
    
    // Add to LogSmith
    LogSmith.addLogger(newLogger: fileLogger)
} catch {
    print("Failed to initialize FileLogger: \(error)")
}
```

### 3. Custom Formatting

Take full control over how your log messages look by replacing the default logger with a customized one.

```swift
// 1. Build a custom formatter
let customFormatter = LogFormatter.Builder()
    .addTagsPart(prefix: "[", suffix: "] ", filter: { $0.identifier == "Env" }) // Show environment tag value with custom prefix & postfix
    .addMessagePart(prefix: "📢 ") // Add an emoji before every message
    .build()

// 2. Replace the default OSLogger with one using your custom formatter
let myLogger = OSLogger(logFormatter: customFormatter)
LogSmith.replaceDefaultLogger(with: myLogger)

// 3. Log a message
LogSmith.addTag(ExternalTag(identifier: "Env", value: "Production"))
LogSmith.log("Network status is stable")

// Expected Output:
// [Production] 📢 Network status is stable
```

A tag part's `format` closure also receives the `LogMessage`, so a tag can be rendered from the rest of the message. For example, to show the timestamp as seconds since the epoch:

```swift
// 1. Build a custom formatter that shows the timestamp tag as seconds since the epoch
let epochFormatter = LogFormatter.Builder()
    .addTagsPart(format: { _, message in String(format: "%.3f", message.timestamp.timeIntervalSince1970) },
                 suffix: " ",
                 filter: { $0.tagType == .internal && $0.identifier == LogTagIdentifiers.timestamp })
    .addMessagePart()
    .build()

// 2. Replace the default OSLogger with one using your custom formatter
LogSmith.replaceDefaultLogger(with: OSLogger(logFormatter: epochFormatter))

// 3. Add the timestamp tag and log a message
LogSmith.addTag(InternalTag(internalTagType: .timestamp))
LogSmith.log("Network status is stable")

// Expected Output:
// 1794737258.994 Network status is stable
```

### 4. Using as a swift-log Backend

Add the `SwiftLogSmithBackend` product and bootstrap once at launch. Every `Logger(label:)` in the process —
**including loggers inside the packages you depend on** — is then delivered to your registered loggers,
honouring the same filters, tags and formatters as first-party `LogSmith` calls.

```swift
import Logging
import SwiftLogSmith
import SwiftLogSmithBackend

// 1. Bootstrap once, as early as possible
LoggingSystem.bootstrapWithLogSmith()

// 2. Configure SwiftLogSmith as usual
LogSmith.addLogger(newLogger: FileLogger())

// 3. Any swift-log logger now flows into SwiftLogSmith
let logger = Logger(label: "com.demo.net")
logger.error("Request failed", metadata: ["user": ["id": "7"], "code": "404"])

// Expected Output (via OSLogger and FileLogger):
// [E] Request failed ["code": "404", "label": "com.demo.net", "source": "MyApp", "user": "[id=7]"]
```

`swift-log` metadata is a tree, while `LogMessage.metadata` is a flat `[String: String]`. Both are populated:
a readable rendering lands in `metadata` so the default formatter shows it immediately (each top-level key stays its
own entry, and a nested value becomes one string), and the untouched original travels in a `SwiftLogPayload`:

```swift
final class MyLogger: ILogger {
    func log(message: LogMessage, completion: (@Sendable (Bool) -> Void)?) {
        if let payload = message.payload as? SwiftLogPayload {
            print(payload.label)                       // "com.demo.net"
            print(payload.resolvedMetadata)            // nested structure preserved
        }
        completion?(true)
    }
    // ...
}
```

To keep `swift-log` traffic on a separate pipeline, bootstrap against your own `LogManager` instead:

```swift
let manager = LogManager(identifier: "swift-log", defaultLogger: OSLogger())
LoggingSystem.bootstrapWithLogSmith(manager: manager)
```

> **Filtering:** `swift-log` performs its own level check before calling the backend, and SwiftLogSmith's
> minimums apply after it, so a message is delivered only if it passes both. They order severity the same way
> (`trace` lowest, `critical` highest), so the effective threshold is simply the stricter of the two. Filtering
> with `logger.logLevel` or `bootstrapWithLogSmith(defaultLogLevel:)` is cheaper, because the payload and
> metadata are never built for a message that would be dropped later.

## Architecture

SwiftLogSmith follows a modular design to separate data gathering, formatting, and output.

```mermaid
graph TD
    User([User Call]) --> LogSmith[LogSmith]
    SwiftLog([swift-log Logger]) -.optional.-> Handler[LogSmithLogHandler]
    Handler --> LogSmith
    LogSmith --> LogManager[LogManager]

    LogManager --> Construct{Construct LogMessages}
    
    Construct -->|Message + Meta + Tags| Message1[LogMessage 1]
    Construct -->|Message + Meta + Tags| Message2[LogMessage 2]

    Message1 --> Dest1[OSLogger]
    Message2 --> Dest2[FileLogger]

    subgraph "Logger 2"
        Dest2 --> Formatter2[LogFormatter]
        Formatter2 --> Output2[Disk]
    end

    subgraph "Logger 1"
        Dest1 --> Formatter1[LogFormatter]
        Formatter1 --> Output1[System Console]
    end
    
```

## Documentation

Full API documentation is available here:  
[**Read the Documentation**](https://eeshanjamal.github.io/swift-logsmith/documentation/)

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.
