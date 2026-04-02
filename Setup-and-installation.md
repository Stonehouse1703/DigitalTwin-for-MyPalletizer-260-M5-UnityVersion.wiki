# Setup and Installation

This page explains how to use the MyPalletizer Simulation Environment.

---

# Quick Start (Recommended)

Use the prebuilt application. No Unity installation is required.

---

## Download Artifacts

1. Go to the repository
2. Open the "Actions" tab
3. Select the latest successful workflow
4. Download:
   - Unity build (your platform)
   - Python package (optional)

---

## Run the Simulation

### Windows

Extract the archive and run:

MyPalletizerSimulation.exe

---

### Linux

Extract the archive, then:

chmod +x MyPalletizerSimulation.x86_64
./MyPalletizerSimulation.x86_64

---

### macOS

Extract the archive and open:

MyPalletizerSimulation.app

---

## Install Python API

### Option A – Using Artifact

pip install mypalletizer_api-*.whl

### Option B – From Source

git clone https://github.com/Stonehouse1703/DigitalTwin-for-MyPalletizer-UnityVersion.git
cd DigitalTwin-for-MyPalletizer-UnityVersion/python

python3 -m venv venv
source venv/bin/activate
pip install .

---

# Development Setup

Use this if you want to modify the simulation.

---

## Requirements

- Unity Hub
- Unity Editor (see ProjectVersion.txt)
- Python >= 3.10

---

## Unity Setup

1. Open Unity Hub
2. Click "Add Project"
3. Select the unity/ folder
4. Open the project

---

## Python Setup

cd python

python3 -m venv venv
source venv/bin/activate
pip install -e .

---

## Run Development Mode

1. Start Unity (Play mode)
2. Run your Python script

