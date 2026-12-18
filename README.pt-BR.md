<h1 align="center"> Simulador de um Sistema Operacional </h1>

<p align="center">
  Este projeto é um <strong>simulador de gerenciamento de processos</strong> desenvolvido em C# com WPF, que permite visualizar o comportamento de processos e threads utilizando três tipos de escalonamento: <strong>FCFS, SJF e Round Robin</strong>.
</p>

<p align="center">
  <a href="README.md">🇺🇸 Read in English</a>
</p>

⚠️ **Importante:** Este simulador **não envolve entrada ou saída real de dados** (I/O) e serve apenas para fins educativos, simulando a execução dos processos e a alocação de memória.

---

## Estrutura do projeto

O projeto está organizado em três módulos principais:

- **SimuladorInterface (WPF):**  
  Interface gráfica que permite interação com o usuário por meio de botões, menus e formulários.

- **SimuladorLogica (Class Library):**  
  Contém toda a lógica de negócio do sistema, como modelos de processos, algoritmos de escalonamento e gerenciamento de memória.

- **SimuladorSO (Solução):**  
  Projeto principal que organiza os dois módulos acima e integra a interface com a lógica.

---

## Funcionalidades

O simulador permite:

1. **Visualizar processos e threads:**  
   Carregar e exibir processos a partir de arquivos de texto simulados.

2. **Adicionar e remover processos:**  
   Inserir novos processos com ID, thread, tempo de execução, endereço de memória e prioridade, ou remover processos existentes.

3. **Executar escalonadores:**  
   Simular a execução de processos utilizando:
   - **FCFS (First Come, First Served)**
   - **SJF (Shortest Job First)**
   - **Round Robin (RR) com Quantum configurável**

4. **Visualizar alocação de memória e tempo de execução total:**  
   Mostrar como os processos foram alocados na memória e o tempo total de execução simulado.

---

## Demonstração em GIFs

### ▶️ Adicionando um processo
![addProcesso](ImagensSimulador/addProcesso.gif)

### ▶️ Removendo um processo
![removeProcesso](ImagensSimulador/removeProcesso.gif)

### ▶️ Execução dos algoritmos de escalonamento
![escalonamento](ImagensSimulador/escalonamento.gif)

### ▶️ Memória e tempo de execução finais
![memoriaTempo](ImagensSimulador/memoriaTempo.gif)

---

## Legendas das imagens

### 1️⃣ Interface visual do simulador ao compilar
![1](ImagensSimulador/1.png)

### 2️⃣ Visualizando os processos e threads que estão no arquivo de texto
![2](ImagensSimulador/2.png)

### 3️⃣ Inserindo um novo processo
![3](ImagensSimulador/3.png)

### 4️⃣ Removendo um processo e atualizando a lista
![4](ImagensSimulador/4.png)

### 5️⃣ Execução do escalonador FCFS
![5](ImagensSimulador/5.png)

### 6️⃣ Execução do escalonador SJF
![6](ImagensSimulador/6.png)

### 7️⃣ Execução do escalonador RR com Quantum = 3
![7](ImagensSimulador/7.png)

### 8️⃣ Tempo e alocação finais
![8](ImagensSimulador/8.png)

---

## Tecnologias Utilizadas

- **Linguagem:** C#
- **Interface Gráfica:** WPF (.NET)
- **Arquitetura:** Estrutura modular em múltiplos projetos (Class Library + WPF)

---

## Observações

- Este simulador é **educacional** e serve para demonstrar conceitos de escalonamento de processos e gerenciamento de memória de forma **visual e interativa**.
- Não há processamento real de I/O ou execução de programas; todos os cálculos e atualizações são simulados internamente.
- A interface WPF permite testar diferentes cenários, visualizar saídas e interagir com os processos de maneira prática.

---

## Como executar

### Pré-requisitos
- [.NET SDK](https://dotnet.microsoft.com/download) instalado
- [Visual Studio](https://visualstudio.microsoft.com/) (recomendado para aplicações WPF no Windows)

### Passos
1. Clone este repositório:
   ```bash
   git clone [https://github.com/CarolineGrizante/SistemaOperacional.git](https://github.com/CarolineGrizante/SistemaOperacional.git)
   ```
2. Entre na pasta do projeto:
   ```bash
   cd SistemaOperacional
   ```
3. Abra o arquivo `.sln` no **Visual Studio** e pressione `F5` para compilar e executar o projeto.
   *(Certifique-se de que o projeto `SimuladorInterface` está definido como Startup Project no Gerenciador de Soluções.)*

---

## 📄 Licença

Este projeto é de código aberto e está disponível sob a [Licença MIT](LICENSE).
