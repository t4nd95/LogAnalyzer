# LogAnalyzer

## Project Overview
LogAnalyzer is a high-performance log analysis system developed in C++ for processing large log datasets efficiently. The project utilizes multithreading techniques to improve performance and provides detailed statistics about log entries.

## Features
- Multi-threaded log processing
- ERROR, WARNING, and INFO log analysis
- IP address extraction and frequency calculation
- Most active IP detection
- Frequent error message analysis
- Large dataset support
- Performance optimization with C++ STL and std::thread
- Exporting analysis results

## Technologies Used
- C++
- C++ STL
- Multithreading (std::thread)
- Ubuntu Linux
- GCC / G++
- Makefile
- Bash
- GProf

## Project Structure
```

```
LogAnalyzer/
├── src/
├── include/
├── logs/
├── results/
├── Makefile
└── README.md
```

```markdown
## Installation
Clone the repository and build the project:

```bash
git clone https://github.com/t4nd95/LogAnalyzer.git
cd LogAnalyzer
make
```

## How to Run

```bash
./log_analyzer_01
```

or

```bash
./log_analyzer_02
```

or

```bash
./log_analyzer_03
```

## Sample Output
Example analysis results include:

- Total log entries
- ERROR count
- WARNING count
- INFO count
- Top IP addresses
- Most frequent error messages

## Performance Analysis
The project was designed to process large log files efficiently using multithreading techniques. Different implementations were benchmarked and analyzed to compare execution times and optimize overall system performance.
