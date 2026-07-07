# Unit Converter

A simple command-line unit converter written in C. It lets you convert between units of **Temperature**, **Mass**, and **Currency** through an interactive menu.

## Features

- 🌡️ **Temperature Conversion** — Celsius, Fahrenheit, Kelvin
- ⚖️ **Mass Conversion** — kilograms, grams, pounds, ounces
- 💱 **Currency Conversion** — convert between supported currencies
- Simple, interactive terminal menu
- Written in pure C with no external dependencies

## Demo

```
Welcome to Unit Converter!
Here is a list of converters to choose from:
Enter 'T' for Temperature convertion.
Enter 'M' for Mass convertion.
Enter 'C' for Currency convertion.
Enter input:
```

## Getting Started

### Prerequisites

- A C compiler (e.g., `gcc` or `clang`)

### Build

```bash
git clone https://github.com/anshikaaaasingh-afk/unit-converter.git
cd unit-converter
gcc -o unit_converter unit_converter.c
```

### Run

```bash
./unit_converter
```

## Usage

1. Run the program.
2. Choose a converter type by entering:
   - `T` for Temperature
   - `M` for Mass
   - `C` for Currency
3. Follow the on-screen prompts to enter the value and units you want to convert.
4. View the converted result printed to the terminal.

## Project Structure

```
unit-converter/
├── unit_converter.c   # Main source file
└── README.md          # Project documentation
```

## Possible Improvements

- Add support for more unit categories (length, volume, speed, etc.)
- Add input validation and error handling for invalid entries
- Support live currency exchange rates via an API
- Add a loop to allow multiple conversions without restarting the program

## License

This project is open source and available under the [MIT License](LICENSE).

## Author

Made by [Anshika](https://github.com/anshikaaaasingh-afk) as part of a growing C/Python/JavaScript portfolio.
