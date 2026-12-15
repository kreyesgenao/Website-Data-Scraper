Website Data Scraper

## Project Information

- Author: Joel Feliciano, Kelvin Reyes

- Course: CSC-115-01 Programming in C++

- Instructor: Professor Reda Mastouri

- College: Hudson County Community College

- Semester: Fall 2026

## Project Description

The Website Data Scraper is a C++ application designed to automatically collect information from websites. The program downloads HTML content, extracts titles, headings, and paragraphs, and saves the collected information into a CSV file.

The main purpose of this project is to reduce the time and effort required to collect website information manually.

## Features

- Scrape a single website.

- Scrape multiple websites (up to 20).

- Extract website titles, headings, and paragraphs.

- Download HTML content using curl.

- Skip script and style content.

- Save collected information into a CSV file.

- Display previously collected information from the current session.

- Display the total number of records collected.

- Validate user input and website URLs.

- Handle file and download errors.

## C++ Programming Concepts

This project demonstrates the following programming concepts:

- Variables and data types

- Input and output

- Conditional statements

- Switch statements

- For loops

- While loops

- Do-while loops

- Functions and function prototypes

- Arrays

- String manipulation

- Boolean variables

- Input validation

- Error handling

- File handling

## System Requirements

- C++ compiler with C++11 support or later

- Xcode or another compatible C++ development environment

- curl installed on the computer

- Internet connection

## How to Run Using Xcode

1. Download the main.cpp file from this repository.

2. Open Xcode.

3. Create a new macOS Command Line Tool project.

4. Select C++ as the programming language.

5. Replace the default main.cpp code with the project source code.

6. Press Command + R to compile and run the program.

7. Select an option from the program menu.

## How to Run Using Terminal

Compile the program:

    clang++ -std=c++17 main.cpp -o scraper

Run the program:

    ./scraper

## Program Menu

    ===== WEBSITE DATA SCRAPER =====

    1. Scrape one website

    2. Scrape multiple websites

    3. Display saved information

    4. Display total records

    5. Exit

## Example Website

    https://example.com

## Output Files

### website.html

Contains the HTML source code downloaded from the most recent website.

### website_data.csv

Contains the extracted website information organized into three columns:

- Website

- Category

- Information

## Project Limitations

- The program only accepts HTTPS URLs that pass its input validation.

- It does not execute JavaScript.

- It extracts only selected HTML elements.

- Complex HTML structures may not be processed correctly.

- The HTML file is replaced after each successful download.

- The CSV file is reset each time the program starts.

## Responsible Use

This application was developed for educational purposes. Users should respect website terms of service, scraping policies, and privacy requirements.

## Acknowledgments

OpenAI ChatGPT was used to assist with code review, project documentation, and technical explanations.

## License

This project is available under the MIT License.
