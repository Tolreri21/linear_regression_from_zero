# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Goal

A from-scratch implementation of a linear regression model as a Python class, without using scikit-learn or similar ML libraries. Only numpy is used for numerical operations.

## Setup

```bash
# Create and activate virtual environment
python -m venv .venv
source .venv/bin/activate

# Install dependencies
pip install -r requirements.txt
```

## Running the Code

```bash
python LinearRegression.py
```

## Dependencies

- Python 3.12
- numpy (only external dependency — see `requirements.txt`)

## Architecture

The entire implementation lives in `LinearRegression.py` as a single class. The class is expected to follow a scikit-learn-style API (`fit`, `predict`) and implement gradient descent or the normal equation using numpy for matrix operations.
