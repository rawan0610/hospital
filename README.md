# hospital
Hospital management system 




An Object-Oriented Programming (OOP) project in C++ for managing basic hospital operations, built with a focus on clean class design, encapsulation, and object lifecycle control.

## Overview

This project models core hospital entities and workflows using C++ classes. It demonstrates how data members and member functions are grouped together while keeping internal state protected from direct external modification.

## OOP Concepts Used

- **Encapsulation (`private` / `public`)**: Protects internal attributes and exposes controlled access through member functions.
- **Getters & Setters**: Retrieve and validate attribute values safely.
- **Constructors**: Initialize objects automatically upon creation so they start in a valid state.
- **Destructors**: Clean up allocated resources automatically when objects go out of scope or are destroyed.
- **Driver / `main()`**: Instantiates objects, invokes operations, and coordinates the program flow.

## Project Structure

hospital-management-system/
├── src/
│   └── main.cpp
└── README.md

## Build & Run

Using `g++`:

    g++ -std=c++17 src/main.cpp -o hospital_system
    ./hospital_system

On Windows (PowerShell / CMD):

    g++ -std=c++17 src/main.cpp -o hospital_system.exe
    .\hospital_system.exe

## Planned Improvements

- Persistent file storage for records.
- Input validation for IDs, dates, and contact details.
- Modularizing classes into separate `.h` and `.cpp` files.
