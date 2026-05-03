# IT3040 - ITPM Assignment 1: Automation Option 1

## Prerequisites
- Python 3.13 installed
- Google Chrome browser installed

## Installation Steps
Open your terminal/command prompt, navigate to this project directory, and run the following commands:
1. `pip install -U pip`
2. `pip install playwright openpyxl`
3. `playwright install`

## How to Run the Tests
Run the following command in the terminal to start the automated UI testing:
`python test_automation.py --excel "IT23228658.xlsx" --input-col "Input" --url "https://www.pixelssuite.com/chat-translator" --wait-ms 15000`
