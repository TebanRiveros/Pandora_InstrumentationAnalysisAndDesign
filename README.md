# PANDORA: Instrumentation Design & Simulation Suite

**Pandora** is a high-performance Python-based application designed for the mathematical modeling, simulation, and design of multi-stage electronic measurement instruments. Built with an engineering-first approach, it allows users to analyze the signal chain from the physical measurement (mesurand) through sensing, conditioning, and discretization to the final digital emulation.

## 🚀 Key Features

### 1. Instrument Simulation
* **Multi-Magnitude Support:** Simulate instruments for Mass, Pressure, Temperature, Illuminance, Length, Frequency, and more.
* **Stage-by-Stage Analysis:** Detailed modeling of the **Sensor**, **Signal Conditioner**, and **Discretizer** (ADC).
* **Mathematical Visualization:** Automatically generates the characteristic equations for every stage and the global transfer function of the instrument.
* **Interactive Plotting:** Real-time generation of graphs using `Matplotlib` to visualize signal behavior across the chain.

### 2. Intelligent Design Suite
* **Parameter-Driven Design:** Define specific requirements (Resolution, Range, Bit Depth, or Reference Voltage) to synthesize the necessary stage parameters.
* **Inconsistency Detection:** Includes a robust validation engine that identifies physical or mathematical contradictions in the design parameters, alerting the user before deployment.
* **Analog/Digital Flexibility:** Toggle between discrete-time (digital) and continuous-time (analog) instrument models.

### 3. Modern User Interface
* **Responsive Design:** Built using `CustomTkinter` for a modern, hardware-accelerated, and sleek dark-themed "industry-standard" look.
* **Dynamic Panels:** A fluid navigation system that adapts the workspace based on the selected instrumentation stage.

---

## 🛠 Tech Stack

* **Language:** Python 3.x
* **UI Framework:** `CustomTkinter` (Modernized Tkinter)
* **Mathematical Engine:** `NumPy` & `Math`
* **Data Visualization:** `Matplotlib`
* **Image Handling:** `Pillow` (PIL)

---

## 📉 System Architecture

The software models the instrument using the following standard signal chain:
1. **Mesurand:** The physical input variable.
2. **Sensor:** Converts the mesurand into an electrical variable ($V$, $I$, or $Q$).
3. **Conditioner:** Scales and offsets the signal for optimal processing.
4. **Discretizer:** Converts the analog signal into digital counts (CTAS/bD).
5. **Emulator:** Reconstructs the original magnitude from the digital data to verify accuracy.

---

## 👥 Credits

This software was developed as a specialized engineering tool by:
* **Esteban Riveros** – *Electronic Engineer*
* **David Beltrán** – *Electronic Engineer*

**Academic Supervision:**
* **Professor Luis Enrique**
* *Universidad Distrital Francisco José de Caldas*

---

## 🔧 Installation

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/your-username/pandora-instrumentation.git](https://github.com/your-username/pandora-instrumentation.git)
