# ⚙️ Activity 1: Setting Up a C/C++ Development Environment in VS Code
### Portfolio Building Studio (`B25CS0311` / `B25GE0101`) — 3rd Semester B.Tech (CSIT)

[![Activity](https://img.shields.io/badge/Activity-1%20C%2FC%2B%2B%20Dev%20Setup-blue.svg)](https://github.com/KudoKode)
[![Student](https://img.shields.io/badge/Student-Abhishek%20Maurya-green.svg)](https://github.com/KudoKode)
[![SRN](https://img.shields.io/badge/SRN-R25EJ004-orange.svg)](https://github.com/KudoKode)
[![University](https://img.shields.io/badge/Institution-REVA%20University-red.svg)](https://www.reva.edu.in)
[![Compiler](https://img.shields.io/badge/Compiler-MinGW%20GCC%206.3.0-purple.svg)](https://www.mingw-w64.org)
[![Status](https://img.shields.io/badge/Status-Verified%20%26%20Active-brightgreen.svg)](README.md)

---

## 🎯 1. Learning Objectives
1. Configure **Visual Studio Code** as a lightweight, cross-platform IDE for systems programming.
2. Install and configure the official **Microsoft C/C++ Extension** for IntelliSense, code navigation, and syntax diagnostics.
3. Install and configure the **MinGW-w64 / GCC toolchain** on Windows.
4. Set up the Windows system **`PATH` environment variable** to expose `gcc`, `g++`, and `gdb` globally.
5. Write, compile, and execute a verified **"Hello, World!"** program in C (and C++).
6. Document the complete setup and reflection questions as the foundation artifact of the student engineering portfolio.

---

## 🛠️ 2. Verified Toolchain Specifications

| Tool / Component | Specification / Version | Publisher / Provider | Purpose in Workflow |
| :--- | :--- | :--- | :--- |
| **Code Editor** | Visual Studio Code 1.93+ | Microsoft | Source code editing, terminal integration, Git VCS |
| **Language Extension**| C/C++ (`ms-vscode.cpptools`) | Microsoft | Language server, IntelliSense, auto-completion, linting |
| **C Compiler** | GCC 6.3.0 (`gcc.exe`) | MinGW.org | Compiles C source files into native Windows PE binaries (`.exe`) |
| **C++ Compiler** | G++ 6.3.0 (`g++.exe`) | MinGW.org | Compiles C++ source files with standard runtime libraries |
| **Terminal / Shell** | Windows PowerShell 5.1 / 7.x | Microsoft | Command-line compilation, automation, and execution |

---

## 💻 3. Source Code Listings

### C Implementation ([`hello.c`](hello.c))
```c
/**
 * Activity 1: Setting Up a C/C++ Development Environment in VS Code
 * Student Name: Abhishek Maurya (SRN: R25EJ004)
 * Course: Portfolio Building (B25CS0311 / B25GE0101)
 * Institution: REVA University, Bengaluru
 */

#include <stdio.h>

int main() {
    printf("==================================================\n");
    printf("  Hello, World!\n");
    printf("  Student: Abhishek Maurya (SRN: R25EJ004)\n");
    printf("  Course: Portfolio Building (B25CS0311)\n");
    printf("  Environment: VS Code + MinGW-w64 GCC Toolchain\n");
    printf("==================================================\n");
    return 0;
}
```

### C++ Implementation ([`hello.cpp`](hello.cpp))
```cpp
/**
 * Activity 1: C++ Development Environment Verification
 * Student Name: Abhishek Maurya (SRN: R25EJ004)
 * Course: Portfolio Building (B25CS0311 / B25GE0101)
 * Institution: REVA University, Bengaluru
 */

#include <iostream>

int main() {
    std::cout << "==================================================" << std::endl;
    std::cout << "  Hello, World from C++!" << std::endl;
    std::cout << "  Student: Abhishek Maurya (SRN: R25EJ004)" << std::endl;
    std::cout << "  Compiler: MinGW-w64 G++ Toolchain" << std::endl;
    std::cout << "==================================================" << std::endl;
    return 0;
}
```

---

## 🖥️ 4. Terminal Compilation & Execution Verification

### Compiler Verification
```powershell
PS C:\Users\Abhilasha Maurya\Documents\GitHub\hello-world-c-abhishek> gcc --version
gcc.exe (MinGW.org GCC-6.3.0-1) 6.3.0
Copyright (C) 2016 Free Software Foundation, Inc.
This is free software; see the source for copying conditions.  There is NO
warranty; not even for MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.
```

### Compilation & Program Execution
```powershell
PS C:\Users\Abhilasha Maurya\Documents\GitHub\hello-world-c-abhishek> gcc hello.c -o hello.exe
PS C:\Users\Abhilasha Maurya\Documents\GitHub\hello-world-c-abhishek> .\hello.exe
==================================================
  Hello, World!
  Student: Abhishek Maurya (SRN: R25EJ004)
  Course: Portfolio Building (B25CS0311)
  Environment: VS Code + MinGW-w64 GCC Toolchain
==================================================
```

---

## 📝 5. Student Setup Note (Problem Faced & Resolution)

> During initial configuration, running `gcc` inside the VS Code integrated terminal generated the error: `'gcc' is not recognized as an internal or external command`. This occurred because MinGW was installed under `C:\MinGW\bin`, but the system `PATH` variable had not registered the binary directory. Furthermore, Windows requires existing terminal instances to be completely restarted to reload updated environment variables. I resolved this by accessing **System Properties ➔ Environment Variables**, appending `C:\MinGW\bin` to the `Path` variable under User Variables, saving all dialogs, and restarting VS Code. Subsequent execution of `gcc --version` confirmed successful registration.

---

## 💡 6. Model Answers to Reflection / Viva Questions

### Q1: What is the difference between an editor (VS Code) and a compiler (GCC)? Why are both needed?
> **Answer:**
> - **An Editor (VS Code):** Is a text manipulation tool designed for developer productivity. It provides syntax highlighting, auto-indentation, file management, and plugin integration, but has no intrinsic understanding of converting source text into machine code.
> - **A Compiler (GCC):** Is an engineering pipeline (preprocessor, compiler, assembler, and linker) that translates human-readable high-level code into native binary instructions (machine code in `.exe` PE format) executable directly by the CPU.
> - **Why Both Are Needed:** An editor provides a comfortable, ergonomic coding interface, while the compiler produces the actual binary artifact. Without the editor, writing complex software in notepad is error-prone; without the compiler, code remains inert plain text that the OS cannot execute.

### Q2: What does the PATH environment variable do, and why did the terminal fail to find gcc before it was set?
> **Answer:** The `PATH` environment variable is an operating system lookup table containing an ordered list of directory paths. When a command like `gcc` is entered in PowerShell or CMD, the OS searches sequentially through the folders listed in `PATH` to locate an executable matching `gcc.exe`. Before `C:\MinGW\bin` was appended, the terminal searched only default Windows system directories (`C:\Windows\System32`, etc.), failed to locate `gcc.exe`, and threw a `CommandNotFoundException`.

### Q3: What is the purpose of the C/C++ extension in VS Code, given that GCC alone can already compile code from the command line?
> **Answer:** While GCC compiles code from the terminal, it operates *after* code is saved and invoked. The Microsoft C/C++ extension provides real-time **language server telemetry (IntelliSense)** while typing:
> 1. In-editor red squiggly error diagnostics before compilation.
> 2. Header parsing and symbol lookup (e.g., viewing `printf` signatures from `<stdio.h>`).
> 3. Refactoring, code navigation ("Go to Definition"), and automated formatting.
> 4. Graphical debugger integration via `launch.json` interfacing with GDB.

### Q4: What was the single most common error you (or a classmate) hit during this setup, and how was it fixed?
> **Answer:** The most frequent error was trying to run `gcc` in an already-open terminal window immediately after editing the Windows `PATH` variable, which resulted in persistent `'gcc' is not recognized` failures. Environment variables are initialized into a process's token memory only when the shell launches. The fix is to completely close and relaunch VS Code (or open a fresh terminal session) so the newly updated `PATH` is inherited.

---

## 💯 7. Evaluation Rubric Self-Assessment (Rubric: 3 Marks Total)

| Evaluation Criterion | Max Marks | Awarded | Verification Evidence |
| :--- | :---: | :---: | :--- |
| **1. VS Code + C/C++ Extension Installed** | 1 | **1 / 1** | Verified in `.vscode/c_cpp_properties.json` and Microsoft C/C++ extension active. |
| **2. GCC / MinGW Installed & PATH Configured** | 1 | **1 / 1** | Verified via `gcc --version` returning MinGW GCC 6.3.0. |
| **3. `hello.c` Written, Compiled & Executed** | 1 | **1 / 1** | Verified compilation and execution output printed to terminal. |
| **TOTAL SCORE** | **3** | **3 / 3** | **Grade: Full Marks (100%)** |

---

*Submitted for **Portfolio Building Studio (`B25CS0311`)**, REVA University, Bengaluru.*
