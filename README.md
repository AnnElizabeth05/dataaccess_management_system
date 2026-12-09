# Dataset Access Management System

## 📌 Project Overview
A Python-based backend system designed to streamline how interns and new team members request, verify, and access task-related datasets. This project bridges the gap between business requirements (documented in an included Business Requirements Document) and software implementation.

## 🎯 The Business Problem
Previously, dataset access relied on informally asking mentors, causing delays and confusion. This system provides a structured way to validate access requests, fetch data locations, and ensure data completeness.

## 🛠️ Technical Skills Demonstrated
*   **Language:** Python 3
*   **Concepts:** Object-Oriented Programming (OOP), Inheritance, Mixins, Custom Exception Handling.
*   **Testing:** Test-Driven Development (TDD) using `pytest`, including parametrized testing.

## 📂 Project Structure
*   `approval_system.py`: Core OOP classes for submitting and handling access requests.
*   `data_access.py`: Functions for dataset cataloging, path retrieval, and validation.
*   `tests/`: Contains comprehensive unit tests (`test_*.py`) covering edge cases and expected behavior.
*   `BRD_Presentation.pdf`: The Business Requirements Document and Agile Epics/Stories created for this project.

## 🚀 How to Run the Tests
To verify the system, ensure you have `pytest` installed:
```bash
pip install pytest
pytest
