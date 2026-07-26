# Calculator Project

A simple, responsive calculator application built with vanilla JavaScript, HTML, and CSS.

## Project Overview

This is a fully functional calculator that performs basic arithmetic operations. It features a clean, modern user interface with a dark theme and highlights operator buttons for better usability.

## Features

- **Basic Arithmetic Operations**: Add (+), Subtract (-), Multiply (*), and Divide (/)
- **Decimal Support**: Perform calculations with decimal numbers
- **Clear Function**: Quickly reset the display to start a new calculation
- **Error Handling**: Catches invalid expressions and displays an error message
- **Responsive Design**: Centered, modern UI that works on different screen sizes
- **Interactive Buttons**: Hover and active states for better user feedback

## File Structure

- **index.html** - Main HTML file containing the calculator layout and button elements
- **script.js** - JavaScript file with calculator logic (append, clear, calculate functions)
- **style.css** - CSS stylesheet with styling, layout, and theme

## How to Use

1. Open `index.html` in a web browser
2. Click number buttons (0-9) to enter values
3. Click operator buttons (+, -, *, /) to select an operation
4. Click the decimal point (.) to add decimals to your number
5. Click the equals (=) button to calculate the result
6. Click the clear (C) button to reset the display and start over

## Technical Details

### HTML Structure
- Input field serves as the display (read-only)
- Grid layout with 4 columns for the button arrangement
- Separate styling for operator buttons using CSS classes

### JavaScript Functions
- `appendToDisplay(input)` - Adds numbers and operators to the display
- `clearDisplay()` - Resets the display value to empty
- `calculate()` - Evaluates the expression using eval() with error handling

### CSS Styling
- Dark theme with light gray background (50% gray)
- Dark calculator body with lighter display area
- Orange operator buttons that stand out from regular buttons
- Hover and active states for interactive feedback
- Rounded corners (15px for calculator, 50px for buttons) for a modern look

## Installation & Setup

Simply download or clone the project files and open `index.html` in any modern web browser. No additional dependencies or installation required.

## Browser Compatibility

Works in all modern browsers that support:
- HTML5
- CSS Grid
- JavaScript ES6

## Future Enhancement Ideas

- Add memory functions (M+, M-, MR, MC)
- Add keyboard input support
- Add calculation history display
- Implement scientific calculator mode
- Add theme toggle (light/dark mode)
