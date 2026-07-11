# Concurrent HTTP File Downloader

A multithreaded C++ file downloader that uses POSIX sockets to download multiple files simultaneously. This project circumvents high-level networking libraries by sending custom HTTP GET requests directly over TCP sockets and manages data synchronization manually.

## Features

* **Concurrent Downloading:** Spawns multiple threads to handle independent file downloads concurrently based on the hardware concurrency of the system.
* **Custom HTTP Requests:** Generates and sends raw HTTP 1.1 GET requests directly to the host servers.
* **Thread-Safe Processing:** Implements a producer-consumer model to manage the data flow between network sockets and local file writing.
* **Safe Memory Management:** Utilizes a custom `SyncFileBuffer` class equipped with mutexes and condition variables to prevent race conditions.
* **Chunked Processing:** Safely reads and writes data in 64KB (`65536` bytes) chunks to maintain stable memory usage during large downloads.

## Prerequisites

* **C++ Compiler:** Requires a compiler with C++11 support or higher (for `<thread>`, `<mutex>`, and `<condition_variable>`).
* **Operating System:** Linux, macOS, or any POSIX-compliant OS (requires `sys/socket.h`, `netdb.h`, and `arpa/inet.h`).

## Build Instructions

This project includes a `Makefile` for easy compilation. Open your terminal in the root directory of the project and run:

```bash
make
```
## Usage

The application requires pairs of arguments to run: the target file URL and the local output path where you want the file saved.

**Syntax:**

```bash
./build/downloader <URL_1> <OUTPUT_PATH_1> <URL_2> <OUTPUT_PATH_2> ...
```
**Example:**


```bash
./build/downloader http://example.com/video.mp4 ./downloads/video.mp4

```
