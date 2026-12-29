# Griha agent guide

A governed Home Assistant proof of concept. Python checks policy before a device adapter carries out an action.

## Setup and checks

Use Python 3.13 and an isolated environment. Run `python -m pip install -r requirements.txt` and `python -m pytest tests/ -q`.

Use synthetic devices in tests. Keep enforcement in code and approval with a person. Do not use client data or test against live locks.
