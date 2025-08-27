# Quantum Algorithm Analyzer Wiki

Welcome to the Wiki for the Quantum Algorithm Analyzer repository. This Streamlit-based application provides a comprehensive tool for estimating resource requirements in quantum algorithms, drawing from the AWS Center for Quantum Computing's survey on quantum applications and end-to-end complexities. The app supports analysis across key domains like the Fermi-Hubbard model, quantum chemistry, optimization, and machine learning.

This Wiki serves as the central documentation hub. Use the sidebar to navigate sections, or edit pages to contribute improvements.

## Table of Contents
- [Home](#quantum-algorithm-analyzer-wiki) (this page)
- [Overview](#overview)
- [Features](#features)
- [Installation](#installation)
- [Usage](#usage)
- [Architecture](#architecture)
- [Contributing](#contributing)
- [References](#references)
- [License](#license)

## Overview

The Quantum Algorithm Analyzer is an interactive web application built with Streamlit that enables users to:
- Explore quantum algorithm primitives and their applications.
- Calculate resource estimates (e.g., logical/physical qubits, gates, runtime) for fault-tolerant quantum computations.
- Understand the end-to-end process from problem definition to fault-tolerant implementation.

It is inspired by the paper "Quantum algorithms: A survey of applications and end-to-end complexities" from the AWS Center for Quantum Computing. The tool emphasizes modular design, allowing users to adjust parameters and see real-time impacts on resource demands.

This repository hosts the source code (`app.py`) and welcomes contributions to enhance functionality, add new applications, or improve accuracy.

**Key Benefits:**
- **Educational:** Breaks down complex quantum concepts into accessible tabs.
- **Practical:** Provides actionable resource estimates for quantum hardware planning.
- **Extensible:** Modular code structure for easy integration of new primitives or error correction schemes.

## Features

The application is organized into four main tabs:

1. **Overview Tab:**
   - Explains the end-to-end quantum algorithm process.
   - Highlights key application domains and why end-to-end analysis is crucial.

2. **Resource Calculator Tab:**
   - Interactive sliders for parameters like system size (N), precision (ε), physical error rate, and domain-specific values (e.g., hopping parameter for Fermi-Hubbard).
   - Displays metrics such as logical gates, logical/physical qubits, runtime (in hours), surface code distance, and fault-tolerant overhead.
   - Supports automatic recalculation on parameter changes.

3. **Algorithmic Primitives Tab:**
   - Lists core primitives (e.g., Quantum Phase Estimation, Hamiltonian Simulation) with descriptions and complexities.
   - Discusses common combinations and considerations for modular algorithm design.

4. **Fault Tolerance Tab:**
   - Details surface code architecture and resource scaling.
   - Analyzes hardware considerations for superconducting qubits and trapped ion systems.
   - Shows calculation-specific fault tolerance metrics.

Additional features include:
- Number formatting for large values (e.g., billions as "B", millions as "M").
- Session state management for persistent user inputs.
- Wide layout for better visualization on desktops.

## Installation

To run the application locally, follow these steps:

### Prerequisites
- Python 3.8+ (tested on 3.12.3, but compatible with earlier versions).
- Required libraries: `streamlit`, `math` (built-in).

### Steps
1. Clone the repository:
   ```
   git clone https://github.com/<your-username>/quantum-algorithm-analyzer.git
   cd quantum-algorithm-analyzer
   ```

2. Create a virtual environment (recommended):
   ```
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. Install dependencies:
   ```
   pip install streamlit
   ```

4. Run the app:
   ```
   streamlit run app.py
   ```

5. Open your browser to `http://localhost:8501` to view the app.

For deployment (e.g., on Streamlit Cloud):
- Push the repo to GitHub.
- Connect to Streamlit Cloud via your GitHub account.
- Select `app.py` as the main file and deploy.

If you encounter issues, check the [Troubleshooting](#troubleshooting) section below.

### Troubleshooting
- **Streamlit not found:** Ensure you're in the activated virtual environment and rerun `pip install streamlit`.
- **Port conflicts:** Use `streamlit run app.py --server.port=8502` to change the port.
- **Dependency errors:** The app uses only standard libraries beyond Streamlit; no additional installs needed.

## Usage

### Quick Start
1. Launch the app as described in [Installation](#installation).
2. Select an application domain from the dropdown (e.g., "Fermi-Hubbard Model").
3. Adjust sliders in the Resource Calculator tab (e.g., increase system size to see scaling impacts).
4. View updated metrics in real-time—logical gates and qubits will recalculate automatically.
5. Switch tabs to learn about primitives or fault tolerance details.

### Advanced Usage
- **Custom Parameters:** For Fermi-Hubbard, tweak hopping and interaction strength for specific simulations.
- **Export Results:** Use browser screenshots or integrate Streamlit's download button (future feature—see [Contributing](#contributing)).
- **Batch Analysis:** Modify `calculate_resources()` in `app.py` for scripted runs outside Streamlit.

Example Scenario:
- Set System Size to 1000, Precision to 0.001, Physical Error Rate to 0.001.
- For Quantum Chemistry: Expect ~1M logical gates and ~4K physical qubits (results vary by parameters).

## Architecture

The app is a single-file Streamlit script (`app.py`) for simplicity, structured as follows:

- **Data Structures:**
  - `applications`: Dictionary defining domains, primitives, complexities, and challenges.
  - Session state for `selected_application`, `parameters`, `results`, and `active_tab`.

- **Core Functions:**
  - `calculate_resources(selected_application, parameters)`: Computes logical/physical resources using domain-specific formulas, surface code distance, and fault-tolerant overhead.
  - `format_number(num)`: Utility for human-readable number formatting.

- **UI Components:**
  - Tabs for organization.
  - Columns for balanced layouts.
  - Metrics and markdown for displaying results.

- **Dependencies:**
  - Relies on `math` for calculations; no external data sources.
  - Assumes a target logical error rate of 1e-10 and syndrome time of 1e-6 seconds (hardcoded—customizable).

The code emphasizes modularity: Add new applications by extending the `applications` dict and `calculate_resources()` logic.

## Contributing

We welcome contributions to improve accuracy, add features, or fix bugs. Follow these steps:

1. Fork the repository.
2. Create a feature branch: `git checkout -b feature/new-primitive`.
3. Commit changes: `git commit -m "Add support for new quantum primitive"`.
4. Push to your fork: `git push origin feature/new-primitive`.
5. Open a Pull Request with a clear description and tests (if applicable).

**Guidelines:**
- Use PEP8 style for Python code.
- Add comments for new calculations.
- Test locally with `streamlit run app.py`.
- For major changes (e.g., new domains), reference scientific sources.

**Ideas for Contributions:**
- Integrate more primitives or applications from the AWS survey.
- Add visualization charts (e.g., using Matplotlib via Streamlit).
- Implement export to CSV/PDF for results.
- Enhance error handling for invalid parameters.

Report issues via GitHub Issues.

## References

- Primary Inspiration: "Quantum algorithms: A survey of applications and end-to-end complexities" by the AWS Center for Quantum Computing.
- Streamlit Documentation: [docs.streamlit.io](https://docs.streamlit.io).
- Quantum Computing Resources: AWS Quantum Technologies Blog.

For questions, contact maintainers via GitHub.

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.