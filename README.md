UI Test Automation Project - IT23835214
This project automates the preview functionality of the "Image format conversion" feature on the PixelsSuite website using Playwright
1. Prerequisites
Before running the script, ensure you have the following installed:
Python: Version 3.11 or 3.12.  
Web Browser: Google Chrome is recommended.
2. Installation
To set up the project environment, run these commands in your terminal or command prompt:
# Upgrade pip
pip install -U pip
# Install required libraries
pip install playwright openpyxl
# Install Playwright browsers
playwright install
3. How to Run the Test
Use the following command to execute the automated test script. This will open the browser, perform the conversion, and save the results
python image_preview_test.py --url "https://www.pixelssuite.com/convert-to-png" --slow-mo-ms 2000
4. Test ResultsAfter execution, you can find the results in these locations:CSV Report: execution_results.csv.  Screenshot: results/preview_pass.png
