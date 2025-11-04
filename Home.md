# TCP-based Multi-threaded Calculator (Java)

## Overview
This project implements a **TCP socket-based calculator** in Java.  
It follows a **Client–Server architecture**: clients send arithmetic expressions to the server, and the server returns the result.  
The server supports **concurrent clients (up to 5)** using a `ThreadPool (ExecutorService)`.  
All responses are **text-based** and **terminate with `"END"`** to mark message boundaries.

---

## Features
- **Multi-threaded server:** Handles up to 5 clients concurrently via fixed thread pool  
- **Text protocol:** Line-based request/response; responses end with `END`  
- **Robust error handling:** Invalid format, divide-by-zero, non-numeric, unknown exceptions  
- **Config file:** `server_info.txt` for IP and port (client reads it at startup)

---

## Protocol Summary
| Direction | Example | Description |
|---|---|---|
| Client → Server | `10 + 5` | Request: `<operand1> <operator> <operand2>` (space-separated) |
| Server → Client (OK) | `15\nEND` | Result followed by `END` line |
| Server → Client (Error) | `Error\nError type: Divide by zero\nDesc: Can't divide by zero\nEND` | Structured error format |

**Notes**
- Operators supported: `+ - * /`  
- All server messages end with `END` so the client can stop reading.

---

## How It Works
1. Client reads user input like `A op B` and sends a single line to server.  
2. Server parses tokens, performs calculation in `calc()`, constructs response.  
3. Server writes result (or structured error) and a final `END` line.  
4. Client keeps reading lines until it receives `END`, then prints the response.