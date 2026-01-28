# Stack and Queue Visualizer (C++ / wxWidgets)

A desktop GUI application that visualizes two classic data structures:

- **Stack (LIFO — Last In, First Out)**
- **Queue (FIFO — First In, First Out)** :contentReference[oaicite:1]{index=1}

This project was inspired by learning stacks and queues in Data Structures and then implementing them in C++ using STL containers, while also practicing GUI development with **wxWidgets**. :contentReference[oaicite:2]{index=2}

---

## Demo

🎥 Video demonstration: https://youtu.be/PfSmKjI05yQ :contentReference[oaicite:3]{index=3}

---

## Built With

- **C++**
- **wxWidgets** (GUI library)
- **Code::Blocks** (IDE)
- **wxSmith** (GUI builder inside Code::Blocks) :contentReference[oaicite:4]{index=4}

---

## Features

### Stack Tab
- Enter a value
- **Push** to add
- **Pop** to remove (top item)
- Live display of stack contents

### Queue Tab
- Enter a value
- **Enqueue** to add
- **Dequeue** to remove (front item)
- Live display of queue contents :contentReference[oaicite:5]{index=5}

---

## UI / How It Works

The interface is built using a **wxNotebook** with two **wxPanel** tabs:
- One tab for **Stack**
- One tab for **Queue**

Each tab includes:
- A heading label
- A **wxTextCtrl** for user input
- Two buttons (Push/Pop or Enqueue/Dequeue)
- A **wxListBox** to display the current contents of the structure :contentReference[oaicite:6]{index=6}

Most of the GUI layout code was generated automatically by **wxSmith** (notably the first large block of the main source file), and the remaining portion contains the event handlers and helper methods that update the display. :contentReference[oaicite:7]{index=7}

---

## Project Structure (High Level)

- **App class files (wxSmith-generated)**
  - Defines the main application class (`StackandQueueVisualizerApp`) which inherits from `wxApp`.
  - Uses `OnInit()` to initialize and link the main interface. :contentReference[oaicite:8]{index=8}

- **Main frame files**
  - Contains the GUI, event handling for the buttons, and helper functions that refresh the stack/queue displays. :contentReference[oaicite:9]{index=9}

- **Data Structures**
  - Implemented using STL containers:
    - `vector` and `deque` were included and used to create the stack and queue objects. :contentReference[oaicite:10]{index=10}

---

## How to Run / Build

### Option A: Code::Blocks (recommended, same workflow used in the project)
1. Install **wxWidgets** (and ensure Code::Blocks is configured to find it).
2. Open the Code::Blocks project.
3. Build and run.

### Option B: Command line (if your environment supports `wx-config`)
> These commands are a common approach for wxWidgets projects; adjust filenames as needed.
```bash
g++ -std=c++17 -o StackQueueVisualizer *.cpp `wx-config --cxxflags --libs`
./StackQueueVisualizer
