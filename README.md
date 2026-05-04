# Test Automation - Image Preview (Playwright)

## Project Description

This project automates the preview functionality of the PixelsSuite website using Playwright.
It verifies whether an uploaded PNG image is correctly displayed in the preview section.

## Requirements

* Python 3.12
* Playwright
* openpyxl

## Installation Steps

1. Create virtual environment:
py -3.12 -m venv venv


2. Activate environment:

venv\Scripts\activate

3. Install dependencies:

python -m pip install playwright openpyxl

4. Install Playwright browsers:
python -m playwright install

## How to Run the Test

Run the automation script using:


python image_preview_test.py --url "https://www.pixelssuite.com/convert-to-png"

## Output Files

After execution, the following files will be generated:

* execution_results.csv → Contains test results
* results/preview_pass.png → Screenshot of preview
* sample.png → Input test image


## Test Scenario

**Feature Tested:** Image format conversion (PNG)

**Test Type:** Positive test case

**Description:**
Upload a valid PNG image and verify that the preview is displayed correctly.

## Repository Contents
* image_preview_test.py
* execution_results.csv
* Manual_Test_Cases_Option_2.xlsx
* sample.png
* results folder



## Author
IT23606692

Registration Number: ITXXXXXXXX

