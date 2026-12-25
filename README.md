# Code to App

A lightweight desktop GUI built with CustomTkinter for building apps from Python, C++, and Lua source files.

## Requirements
- Python 3
- `customtkinter` and `pyinstaller` (for Python builds)
- `g++` (for C++ builds)
- `luac` (for Lua builds)

## Run From Source
```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python3 write_app.py
