# Python OOP Data Science Assignment

## Overview

This repository contains solutions for Assignment 03 of the PythonX Bootcamp - *Python Foundations for Data Science*.

The project demonstrates fundamental and intermediate Object-Oriented Programming (OOP) concepts in Python, including:

* Classes and Objects
* Constructors
* Class Attributes
* Encapsulation
* Properties
* Static Methods
* Inheritance
* Abstract Base Classes
* Polymorphism
* NumPy Integration
* Basic Machine Learning Model Implementation

---

## Assignment Tasks

### Question 1: Calculator Class

Implemented a beginner-friendly `Calculator` class that performs:

* Addition
* Subtraction
* Multiplication
* Division

Features:

* Constructor initialization using `__init__()`
* Division-by-zero handling
* Class attribute `operations_done` to track total operations across all instances

---

### Question 2: Vector Class

Implemented a mathematical `Vector` class supporting:

* Vector Addition
* Vector Subtraction
* Scalar Multiplication
* Dot Product

Features:

* Custom `__repr__()` method
* Length validation
* Returns new Vector objects after operations

---

### Question 3: Matrix Class (NumPy)

Implemented a `Matrix` class using NumPy with:

* Matrix Addition
* Matrix Subtraction
* Element-wise Multiplication
* Matrix Multiplication

Features:

* Encapsulation of matrix data
* Read-only `shape` property
* Dimension validation
* Static method for generating Identity Matrices

---

### Question 4: Machine Learning Model Hierarchy

Implemented an abstract machine learning framework using:

#### BaseModel (Abstract Class)

* `fit()`
* `predict()`
* `score()`

#### LinearRegression

* Normal Equation based training
* Prediction generation

#### DummyClassifier

* Majority class prediction

Features:

* Inheritance
* Abstraction
* Polymorphism
* Unified model interface

---

## Technologies Used

* Python 3
* NumPy
* abc (Abstract Base Classes)

---

## Project Structure

```text
python-oop-data-science-assignment/
│
├── assignment03.ipynb
├── assignment03.py
├── README.md
└── requirements.txt
```

---

## Installation

Clone the repository:

```bash
git clone https://github.com/your-username/python-oop-data-science-assignment.git
```

Move into the project directory:

```bash
cd python-oop-data-science-assignment
```

Install dependencies:

```bash
pip install -r requirements.txt
```

---

## Requirements

```text
numpy
```

---

## Learning Outcomes

This assignment helped reinforce:

* Object-Oriented Programming principles
* Python class design
* NumPy matrix operations
* Software engineering best practices
* Basic machine learning model development

---

## Author

**Thasin Mahmud Rifat Bhuiyan**

Computer Science Student
Aspiring Machine Learning & Software Engineer

---

PythonX Bootcamp - Assignment 03
