
# 📘 Result Sync

## 1. Introduction
Result Sync is a Python GUI application that automates the collection of BCA exam results from the Maharshi Dayananda University (MDU) portal.  
It scrapes student data using Selenium and generates a polished Excel report with formatted results.

---

## 2. Requirements
- **OS**: Windows, macOS, or Linux  
- **Python**: Version 3.7+  
- **Browser**: Microsoft Edge  
- **Internet**: Required for scraping  

### Python Libraries
```bash
pip install customtkinter openpyxl selenium pillow webbrowers
```

---

## 3. Installation for Contribution
1. **Install Python 3.7+** from [[python.org](https://www.python.org/)](https://www.python.org/).  
2. **Install Chrome** (latest version).  
3. **Clone the repository**:
   ```bash
   git clone https://github.com/raju-07/Result-Sync
   ```
4. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

---

## 3.1 Installation for Use
 Installing via PowerShell
To install and run Result Sync directly from GitHub Releases:
1. 	Open PowerShell
      • 	Press `win + R` , type `powershell` , and hit Enter.
2. 	Paste the following command into PowerShell and press Enter:
       ```bash
       cd $env:USERPROFILE\Downloads; Invoke-WebRequest -Uri "https://github.com/raju-07/Result-Sync/releases/latest/download/ResultSync.exe" -OutFile "ResultSync.exe"; .\ResultSync.exe
       ```
3. This will:
 - Change directory to your Downloads folder
 - Download the latest release of ResultSync.exe
 - Automatically run the application

## 4. Preparing Input
- Create an Excel file (`.xlsx`) with the following structure:  
  - **Column A** → Registration Number  
  - **Column B** → Roll Number  
- Ensure headers are in the first row. 
- **First row will be ignored completely.**

- Example:
  | Registration No | Roll No |
  |-----------------|---------|
  | 123456789       | 101     |
  | 987654321       | 102     |

<img width="660" height="233" alt="input data" src="https://github.com/user-attachments/assets/03ab981e-17f4-4846-bb5e-6a80a34ae1e8" />


---

## 5. Running the Application
Run the following command:
```bash
python Result-Sync/ResultSync.py
```

---

## 6. Step-by-Step Usage
1. **Launch App** → The GUI window opens.  
<img width="1009" height="635" alt="app_gui" src="https://github.com/user-attachments/assets/9a09b625-579b-4ba1-9651-c847fbfc66b3" />

2. **Select Input File** → Browse and choose your Excel file.  
<img width="480" height="320" alt="select input file" src="https://github.com/user-attachments/assets/c8d792d1-8c5d-4182-a3f4-2e5ea5641e41" />

<img width="416" height="320" alt="input file" src="https://github.com/user-attachments/assets/352a5bc7-4a3e-4f12-9b6b-f70288a56c2d" />

3. **Select Output Location** → Pick the folder and filename for saving results.  
<img width="600" height="380" alt="result" src="https://github.com/user-attachments/assets/0ce16350-4787-430f-b1d3-4b251a2f9e21" />

4. **Proceed** → The app validates your input file.  
<img width="600" height="380" alt="proceed click" src="https://github.com/user-attachments/assets/3fbd9a3b-96f2-488c-830f-f22cfe00d95e" />

5. **Start** → Scraping begins, progress bar updates in real time.  
<img width="600" height="380" alt="press start" src="https://github.com/user-attachments/assets/5e1479a5-f897-4640-aa92-ea849ca3f4ac" />
- Wait 5 seconds to let the magic happen
6. **Completion** → A formatted Excel file with results is generated at the output path.  
<img width="322" height="96" alt="save dir" src="https://github.com/user-attachments/assets/7c0ab76f-ba55-47f2-b5bd-38d92dad880e" />

---

## 7. Output Format
- Title: *BCA Result *  
- Columns included:
  - Sr.No  
  - Name  
  - Father Name  
  - Registration No  
  - Roll No  
  - Subject Marks  
  - Total  
  - Result  
- Styling:
  - Merged headers  
  - Colored cells  
  - Readable fonts  
<img width="550" height="360" alt="IMG_20260227_103635" src="https://github.com/user-attachments/assets/80e0f059-8ce4-4c10-9feb-eafe7215f4a7" />

---

## 8. Troubleshooting
- ✅ Ensure Excel format is correct (headers in row 1).  
- ✅ Stable internet connection is required.  
- ✅ Chrome must be installed and updated.  
- ✅ Resume feature helps recover from interruptions.  


