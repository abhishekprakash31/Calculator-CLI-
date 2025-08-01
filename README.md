# Command-Line Calculator

A simple yet robust command-line calculator built in Python that supports basic arithmetic operations.

## Features

- **Basic Operations**: Addition, Subtraction, Multiplication, Division
- **Error Handling**: Handles invalid inputs and division by zero
- **User-Friendly Interface**: Clean menu-driven interface
- **Input Validation**: Ensures only valid numbers are accepted
- **Continuous Operation**: Allows multiple calculations in one session

## Requirements

- Python 3.6 or higher
- No external dependencies required

## Installation

1. Clone or download the repository
2. Ensure Python 3 is installed on your system
3. No additional installation required

## Usage

### Running the Calculator

```bash
python3 calculator.py
```

### How to Use

1. **Start the Program**: Run the calculator script
2. **Choose Operation**: Select from the menu options (1-5)
   - 1: Addition (+)
   - 2: Subtraction (-)
   - 3: Multiplication (*)
   - 4: Division (/)
   - 5: Exit
3. **Enter Numbers**: Input two numbers when prompted
4. **View Result**: The calculation result will be displayed
5. **Continue or Exit**: Choose whether to perform another calculation

### Example Session

```
Welcome to the Command-Line Calculator!
This calculator supports basic arithmetic operations.

========================================
         CALCULATOR MENU
========================================
1. Addition (+)
2. Subtraction (-)
3. Multiplication (*)
4. Division (/)
5. Exit
========================================
Enter your choice (1-5): 1

You selected option 1
Enter the first number: 15
Enter the second number: 25

Result: 15.0 + 25.0 = 40.0

Do you want to perform another calculation? (y/n): n

Thank you for using the calculator!
Goodbye!
```

## Code Structure

The calculator is organized into the following functions:

- `add(x, y)`: Performs addition
- `subtract(x, y)`: Performs subtraction
- `multiply(x, y)`: Performs multiplication
- `divide(x, y)`: Performs division with zero-division protection
- `get_number(prompt)`: Handles number input with validation
- `display_menu()`: Shows the calculator menu
- `get_operation_choice()`: Handles menu selection
- `perform_calculation()`: Executes the chosen operation
- `main()`: Main program loop

## Error Handling

The calculator includes robust error handling for:

- **Invalid Number Input**: Non-numeric inputs are rejected with helpful messages
- **Division by Zero**: Prevents crashes with appropriate error messages
- **Invalid Menu Choices**: Only accepts valid menu options (1-5)
- **Invalid Continue Choice**: Only accepts 'y', 'yes', 'n', or 'no'

## Testing

A test script (`test_calculator.py`) is included to verify all functions work correctly:

```bash
python3 test_calculator.py
```

The test covers:
- Basic arithmetic operations
- Division by zero handling
- Decimal number calculations
- Negative number operations

## Files

- `calculator.py`: Main calculator application
- `test_calculator.py`: Test script for verification
- `README.md`: This documentation file

## Author

Created as part of a Python programming task focusing on:
- Function-based programming
- User input handling
- Error management
- Command-line interfaces

## License

This project is for educational purposes.