# 🚀 PDC Inventory Engine

**Parallel Data Computing Engine** — A high-performance C-based HTTP server demonstrating scalable parallel computing paradigms with a modern React dashboard.

[![C Standard](https://img.shields.io/badge/C-C99-green.svg)](https://en.wikipedia.org/wiki/C99)
[![Platform Support](https://img.shields.io/badge/Platform-Linux%20%7C%20macOS%20%7C%20BSD-important.svg)](#-requirements)

---

## 📋 Overview

The **PDC Inventory Engine** is a sophisticated benchmarking platform that compares three parallel computing paradigms in real-time:

- **Sequential (Single-threaded)** — Baseline performance metric
- **POSIX Threads (Pthreads)** — Multi-threaded parallelism with 4 worker threads
- **OpenMP** — Compiler-directive-based auto-parallelization

The project includes a **REST API backend** (C with HTTP server) and an **interactive React dashboard** that visualizes performance metrics across different data workload sizes.

### 🎯 Key Features

✨ **Three Parallel Computing Approaches**
- Linear sequential processing for baseline comparison
- POSIX Threads implementation with dynamic thread pool
- OpenMP pragmatic parallel directives

🔄 **Dynamic Memory Management**
- Automatic reallocation based on workload size
- Configurable data set ranging from 10M to 250M items
- Efficient memory cleanup after computation

📊 **Real-time Performance Dashboard**
- Beautiful dark/light mode interface
- Live execution logging with colored output
- Performance metrics visualization with Recharts
- Speedup calculation (relative to sequential baseline)

🌐 **RESTful HTTP API**
- Clean endpoint-based architecture
- JSON response format with execution timing
- CORS support for cross-origin requests
- Configurable item count via query parameters

---

## 📸 Demo

![PDC Dashboard Demo](assets/demo.png)

*Interactive dashboard showing real-time performance metrics across parallel computing paradigms*

---

## 🏗️ Architecture

### Project Structure

```
pdc_project/
├── server.c              # HTTP server & routing layer
├── compute.h             # Public interface definitions
├── compute.c             # Computation implementations (linear, pthreads, openmp)
├── index.html            # React dashboard (single-file app)
├── pdc_server            # Compiled executable
├── requirements.txt      # System dependencies
└── README.md             # This file
```

### Component Breakdown

**`server.c`** (HTTP Server)
- Manages socket communication on port 8080
- Parses HTTP requests and routes to computation endpoints
- Measures execution time with nanosecond precision
- Sends JSON responses with performance metrics

**`compute.c/compute.h`** (Computation Layer)
- `process_linear()` — Sequential loop processing
- `process_pthreads()` — POSIX Threads with work chunking
- `process_openmp()` — Compiler-parallel with `#pragma omp`
- Global `inventory` array (dynamically allocated)

**`index.html`** (Dashboard)
- React 18 + Tailwind CSS frontend
- Real-time performance charts with Recharts
- Configuration panel for workload sizing
- Live console output simulation

---

## � Demo

![PDC Dashboard Demo](assets/demo.png)

*Interactive dashboard showing real-time performance metrics across parallel computing paradigms*

---

## �🔧 Requirements

### System Requirements

- **OS**: Linux, macOS, or BSD (POSIX-compliant)
- **Compiler**: GCC 9+ or Clang 10+ with C99 support
- **Build Tools**: GNU Make
- **Libraries**:
  - POSIX Threads (pthreads)
  - OpenMP runtime (libomp)
  - Standard C library (libc)

### Optional Tools

- **gdb** — Debugging
- **valgrind** — Memory profiling
- **cmake** — Advanced build configuration

### Installation on Ubuntu/Debian

```bash
sudo apt-get update
sudo apt-get install build-essential libpthread-stubs0-dev libomp-dev
```

### Installation on macOS

```bash
brew install gcc libomp
```

---

## 🚀 Quick Start

### 1. **Clone & Navigate**

```bash
git clone https://github.com/sheralisaleem/parallel-compute-benchmark.git
cd parallel-compute-benchmark
```

### 2. **Compile**

```bash
gcc -O2 -o pdc_server server.c compute.c -lm -lpthread -fopenmp
```

**Compile Flags Explained:**
- `-O2` — Level 2 optimization (balance speed & compile time)
- `-lm` — Link math library
- `-lpthread` — Link POSIX Threads
- `-fopenmp` — Enable OpenMP support

### 3. **Run Server**

```bash
./pdc_server
```

**Expected Output:**
```
========================================================
 PDC Backend Server is Running! (Modular Architecture)
 View the Dashboard at: http://localhost:8080
========================================================
```

### 4. **Open Dashboard**

Navigate to **http://localhost:8080** in your web browser.

---

## 📡 API Endpoints

### Base URL
```
http://localhost:8080
```

### Endpoints

#### 1. **Dashboard (GET /)**
Serves the interactive React dashboard.

```bash
curl http://localhost:8080/
```

#### 2. **Sequential Computation (GET /run/linear)**
Executes single-threaded baseline processing.

```bash
curl "http://localhost:8080/run/linear?items=50000000"
```

**Response:**
```json
{
  "status": "success",
  "time": 2.145
}
```

#### 3. **POSIX Threads (GET /run/pthreads)**
Executes parallel processing with 4 threads.

```bash
curl "http://localhost:8080/run/pthreads?items=50000000"
```

**Response:**
```json
{
  "status": "success",
  "time": 0.589
}
```

#### 4. **OpenMP (GET /run/openmp)**
Executes compiler-parallelized processing.

```bash
curl "http://localhost:8080/run/openmp?items=50000000"
```

**Response:**
```json
{
  "status": "success",
  "time": 0.512
}
```

### Query Parameters

- `items` (int) — Number of items to process (default: 50,000,000)
  - Range: 10M – 250M recommended
  - Example: `?items=100000000`

### Response Headers

All API responses include CORS headers:
```
Access-Control-Allow-Origin: *
Content-Type: application/json
```

---

## 📊 Dashboard Features

### Configuration Panel
- **Workload Size** — Input custom item count or select presets
  - Presets: 10M, 50M, 100M, 250M (marked with ⚡)
- **Operation Type** — Select computation operation
  - "Apply 5% Inflation + 18% GST"
  - "Apply 10% Clearance Discount"

### Execution Nodes
Three action buttons to trigger computations:
- 🖥️ **Sequential** (1 Core)
- 🌿 **POSIX Threads** (4 Cores)
- ⚡ **OpenMP** (Auto-Parallel)

### Performance Metrics Chart
- Bar chart comparing execution times
- Automatic scaling based on selected workload
- Real-time updates with color-coded bars

### Speedup Badge
- Displays **Xfold speedup** (parallel vs sequential)
- Appears only after multiple runs complete
- Example: **3.62x Faster!**

### Live Console Logs
- Numbered output with 3-level severity
  - 🟢 **INFO** — General messages
  - 🟡 **WARN** — System initialization
  - 🔴 **ERROR** — Error conditions
  - 🟠 **SUCCESS** — Successful completions
- Auto-scrolling to latest entries
- Execution timing displayed per task

---

## 🧮 Computation Details

### The Core Operation

Each paradigm executes the same mathematical operation on every inventory item:

```c
inventory[i] = (inventory[i] * 1.05) + (inventory[i] * 0.18);
```

**Breakdown:**
- Multiply by 1.05 (5% inflation)
- Add 18% of result (GST/tax)
- Apply to 50M items by default

### Performance Characteristics

| Paradigm | Threads | Overhead | Ideal Use |
|----------|---------|----------|-----------|
| **Sequential** | 1 | None | Baseline comparison |
| **Pthreads** | 4 | Manual scheduling | Fine-grained control |
| **OpenMP** | 4 | Compiler directives | Rapid parallelization |

**Typical Speedup (4 cores, 50M items):**
- Pthreads: **~3.5–4.0x** faster
- OpenMP: **~4.2–4.8x** faster

---

## 🔨 Advanced Usage

### Customization

**Change thread count:** Edit `#define NUM_THREADS` in `compute.c` (line 5)

**Change server port:** Edit `#define PORT` in `server.c` (line 8)

**Enable debugging:** `gcc -g -O0 -o pdc_server_debug server.c compute.c -lm -lpthread -fopenmp`

---

## 📈 Performance Benchmarks

### Expected Results (Intel i7, 4 cores, 50M items)

```
Sequential:  ~2.50 seconds (baseline)
Pthreads:    ~0.60 seconds (4.2x speedup)
OpenMP:      ~0.52 seconds (4.8x speedup)
```

### Scalability

- **Linear to 100M items** — Time roughly doubles
- **Beyond 250M items** — Diminishing returns due to cache effects
- **Single-core systems** — Pthreads/OpenMP may be slower than sequential

---

## 🛠️ Troubleshooting

### **Compilation Error: `undefined reference to `omp_get_num_threads'`**

OpenMP not linked. Use:
```bash
gcc -O2 -o pdc_server server.c compute.c -lm -lpthread -fopenmp
```

Ensure `-fopenmp` flag is present.

### **Port 8080 Already in Use**

Either:
1. Kill the process: `lsof -i :8080 | grep LISTEN | awk '{print $2}' | xargs kill`
2. Change `PORT` in `server.c` and recompile

### **Dashboard Not Loading**

1. Verify server is running: `curl http://localhost:8080`
2. Check firewall: `sudo ufw allow 8080`
3. Try different port (see above)

### **Slow Performance on Expected Fast Machine**

- Ensure compilation optimization: `-O2` or `-O3`
- Check CPU throttling: `cat /proc/cpuinfo | grep MHz`
- Close background processes consuming CPU

---



## 🤝 Contributing

Contributions are welcome! Here's how to help:

1. **Fork** the repository
2. **Create** a feature branch: `git checkout -b feature/amazing-feature`
3. **Commit** your changes: `git commit -m 'Add amazing feature'`
4. **Push** to branch: `git push origin feature/amazing-feature`
5. **Open** a Pull Request

Feel free to submit pull requests for bug fixes, optimizations, or new features!

---

##  Author

**Sher Ali Saleem** — [GitHub](https://github.com/sheralisaleem)

---



<div align="center">

[⭐ Star this repo](https://github.com/sheralisaleem/parallel-compute-benchmark) if you find it useful!

</div>
