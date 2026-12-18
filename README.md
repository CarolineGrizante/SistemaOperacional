<h1 align="center"> Operating System Simulator </h1>

<p align="center">
  A <strong>process management simulator</strong> developed in C# with WPF that visualizes the behavior of processes and threads using three scheduling algorithms: <strong>FCFS, SJF, and Round Robin</strong>.
</p>

<p align="center">
  <a href="README.pt-BR.md">🇧🇷 Read in Portuguese</a>
</p>
<p align="center">
  <a ⚠️ **Important:** This simulator **does not involve real data input/output (I/O)** and is strictly for educational purposes, simulating process execution and memory allocation. </a>
</p>

---

## Project Structure

The project is organized into three main modules:

- **SimuladorInterface (WPF):**  
  Graphical user interface allowing user interaction via buttons, menus, and forms.

- **SimuladorLogica (Class Library):**  
  Contains all the core business logic, including process models, scheduling algorithms, and memory management.

- **SimuladorSO (Solution):**  
  Main solution that organizes the two modules above and integrates the interface with the logic.

---

## Features

The simulator allows you to:

1. **View processes and threads:**  
   Load and display processes from simulated text files.

2. **Add and remove processes:**  
   Insert new processes with ID, thread, execution time, memory address, and priority, or remove existing ones.

3. **Run scheduling algorithms:**  
   Simulate process execution using:
   - **FCFS (First Come, First Served)**
   - **SJF (Shortest Job First)**
   - **Round Robin (RR) with configurable Quantum**

4. **View memory allocation and total execution time:**  
   Display how processes were allocated in memory and the total simulated execution time.

---

## GIF Demonstrations

### ▶️ Adding a process
![addProcesso](ImagensSimulador/addProcesso.gif)

### ▶️ Removing a process
![removeProcesso](ImagensSimulador/removeProcesso.gif)

### ▶️ Running the scheduling algorithms
![escalonamento](ImagensSimulador/escalonamento.gif)

### ▶️ Final memory allocation and execution time
![memoriaTempo](ImagensSimulador/memoriaTempo.gif)

---

## Screenshots

### 1️⃣ Simulator UI upon build
![1](ImagensSimulador/1.png)

### 2️⃣ Viewing processes and threads from the text file
![2](ImagensSimulador/2.png)

### 3️⃣ Inserting a new process
![3](ImagensSimulador/3.png)

### 4️⃣ Removing a process and updating the list
![4](ImagensSimulador/4.png)

### 5️⃣ FCFS scheduler execution
![5](ImagensSimulador/5.png)

### 6️⃣ SJF scheduler execution
![6](ImagensSimulador/6.png)

### 7️⃣ Round Robin (RR) scheduler execution with Quantum = 3
![7](ImagensSimulador/7.png)

### 8️⃣ Final execution time and memory allocation
![8](ImagensSimulador/8.png)

---

## Technologies Used

- **Language:** C#
- **UI Framework:** WPF (.NET)
- **Architecture:** Modular multi-project structure (Class Library + WPF)

---

## Notes

- This simulator is **educational** and demonstrates process scheduling and memory management concepts in a **visual and interactive** way.
- There is no real I/O processing or program execution; all calculations and updates are simulated internally.
- The WPF interface lets you test different scenarios, inspect outputs, and interact with processes practically.

---

## How to Run the Project

### Prerequisites
- [.NET SDK](https://dotnet.microsoft.com/download) installed
- [Visual Studio](https://visualstudio.microsoft.com/) (recommended for WPF applications on Windows)

### Steps
1. Clone this repository:
   ```bash
   git clone [https://github.com/CarolineGrizante/SistemaOperacional.git](https://github.com/CarolineGrizante/SistemaOperacional.git)
   ```
2. Navigate to the project folder:
   ```bash
   cd SistemaOperacional
   ```
3. Open the `.sln` file in **Visual Studio** and press `F5` to build and run the project.
   *(Make sure `SimuladorInterface` is set as the Startup Project in Solution Explorer.)*

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
