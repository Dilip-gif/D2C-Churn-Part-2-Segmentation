## 💾 Data Setup
To run this repository locally, you will need to map the original dataset:
1. Download the dataset from this [Google Drive Link](https://drive.google.com/drive/folders/1PmLapJI1VSDgvl_AxARNKwM1MCd3WFX0?usp=sharing).
2. Place the downloaded `.csv` files inside a folder named `data/` in the root directory of this project.

# ⚙️ Quick Setup Guide

Follow these steps to set up your local environment and install the required dependencies.

### 1. Create a Virtual Environment
Navigate to the project folder in your terminal and run:
```bash
python -m venv .venv
```
## 2. Activate the Environment
### Windows (Command Prompt / PowerShell):

DOS
```
.venv\Scripts\activate
```
### macOS / Linux:

Bash
```
source .venv/bin/activate
```
(You will know it worked if (.venv) appears at the start of your terminal line).

## 3. Install Dependencies
With the environment active, install the required packages:

Bash
```
pip install -r requirements.txt
```
## 4. Deactivate (When Finished)
To leave the virtual environment, simply run:

Bash
```
deactivate
```