# Converting Thermo Scientific XPS Data (VGD/VGP) to VAMAS Format (CasaXPS)

> A step-by-step guide for researchers who need to open and analyze **Thermo Scientific Avantage XPS data** in **CasaXPS** using the open VAMAS file format.

---

## Overview

Thermo Scientific's Avantage software stores XPS spectral data in proprietary `.vgd` / `.vgp` file formats. CasaXPS — the widely used, community-standard XPS analysis software — cannot directly open these files. This tutorial provides a reliable, two-step workflow to convert your data:

```
.vgd / .vgp  ──[Step 1]──►  .avg  ──[Step 2]──►  .vms (VAMAS / CasaXPS)
```

**Required tools:**
| Tool | Purpose | Notes |
|------|---------|-------|
| `DataSpace_BatchDump.exe` | Converts VGD/VGP → AVG | Provided in `VGD to AVG Convertor.zip` |
| CasaXPS | Converts AVG → VAMAS (.vms) | Free for academic use at [casaxps.com](http://www.casaxps.com) |

---

## Step 1 — Convert VGD/VGP Files to AVG Files

### What this step does
The `DataSpace_BatchDump` utility reads your Avantage `.vgd` / `.vgp` files and exports them as `.avg` files — an intermediate ASCII-based format that CasaXPS can interpret.

### Instructions

**1. Extract and open the converter**

Extract the `VGD to AVG Convertor.zip` archive. Inside, locate and run the file:

```
DataSpace_BatchDump.exe
```

You will see several supporting DLL files alongside the executable — these are required and should remain in the same folder:
- `CrashDump.dll`
- `EventWrapper.dll`
- `GlobalEventWrapper.dll`
- `GlobalLanguageServerWrapper.dll`
- `InstalledComponents.dll`
- `LanguageServerWrapper.dll`
- `ProcessingUtilities.dll`
- `ProcPrefsHelper.dll`
- `Utilities.dll`

> ⚠️ **Do not move** `DataSpace_BatchDump.exe` out of its folder. It requires all DLLs to be present in the same directory.

---

**2. Select the source folder containing your VGD files**

Once the application opens, a **Browse for Folder** dialog will appear prompting:

> *"Parent Path For Source .vgd files"*

Navigate to the folder that contains your `.vgd` / `.vgp` XPS data files and click **OK**.

The application will scan the folder and list all detected VGD files in the main window, for example:
```
C:\Users\...\1.DATA\C1s Scan.VGD
C:\Users\...\1.DATA\O1s Scan.VGD
C:\Users\...\1.DATA\Si2p Scan.VGD
C:\Users\...\1.DATA\Ti2p Scan.VGD
C:\Users\...\1.DATA\XPS Survey.VGD
C:\Users\...\1.DATA\Zn2p Scan.VGD
```

---

**3. Confirm conversion and generate AVG files**

A **Confirm Selection for Conversion** dialog will appear showing:
- *"Number of .vgd files counted: 6"* (or however many were detected)
- A checkbox: ✅ **Create directory structure** — leave this checked to preserve your folder organization.

Click **OK** to start the conversion.

---

### Expected Result

After Step 1, you will find new `.avg` files created alongside your original data files in the same folder:

| Before Step 1 | After Step 1 |
|--------------|-------------|
| `C1s Scan` (Avantage DataSpa…) | `C1s Scan.avg` + `C1s Scan` (original) |
| `O1s Scan` (Avantage DataSpa…) | `O1s Scan.avg` + `O1s Scan` (original) |
| `Si2p Scan` (Avantage DataSpa…) | `Si2p Scan.avg` + `Si2p Scan` (original) |
| `Ti2p Scan` (Avantage DataSpa…) | `Ti2p Scan.avg` + `Ti2p Scan` (original) |
| `XPS Survey` (Avantage DataSpa…) | `XPS Survey.avg` + `XPS Survey` (original) |
| `Zn2p Scan` (Avantage DataSpa…) | `Zn2p Scan.avg` + `Zn2p Scan` (original) |

> ✅ Your original `.vgd`/`.vgp` files are **not modified or deleted**. The converter only creates new files.

---

## Step 2 — Convert AVG Files to CasaXPS VAMAS Format

### What this step does
CasaXPS's built-in **Convert** function reads the `.avg` files from Step 1 and packages them into a single `.vms` (VAMAS) document that you can open, process, and analyze natively in CasaXPS.

### Instructions

**1. Open CasaXPS**

Launch CasaXPS. You do not need to open any file first — start from a blank session.

---

**2. Open the Convert dialog**

From the menu bar, go to:

```
File  ►  Convert...
```

This opens the **Convert to VAMAS file** dialog — a standard file-browser window.

---

**3. Navigate to the target folder**

In the file browser, navigate to the folder that contains both your original `.vgd`/`.vgp` files **and** the newly created `.avg` files from Step 1. Confirm that you can see entries like:
```
C1s Scan.avg       AVG File
C1s Scan           Avantage DataSpa...
O1s Scan.avg       AVG File
O1s Scan           Avantage DataSpa...
...
```

> 💡 **Tip:** It is recommended to perform this procedure in a **dedicated, clean folder**. The resulting `.vms` CasaXPS document will be created *outside* (one level above) the target folder. Working in a dedicated folder prevents clutter in your project root directory.

---

**4. Trigger the conversion using `.dth`**

In the **File name** text field at the bottom of the dialog, type exactly:

```
.dth
```

Then click **Open**.

> This is a special CasaXPS syntax that instructs the converter to process all `.avg` files found in the current directory, rather than opening a single named file.

---

**5. Confirm the directory conversion**

A CasaXPS confirmation dialog will appear:

> *"Convert 1 directories containing .avg files below the current directory:*
> `c:\users\sadeg\desktop\1\1.data`
> *Continue?"*

Click **Yes** to proceed.

---

**6. Acknowledge the completion message**

A final summary dialog will confirm:

> *"Number of VMS files Created = 1*
> *Number of previously existing VMS files = 0"*

Click **OK**.

---

### Expected Result

A new CasaXPS document (`.data` or `.vms`) will be created in the **parent folder** of your data directory. For example:

```
📁 Desktop/
  📁 1/
    📄 1.data          ◄── CasaXPS VAMAS document (newly created here)
    📁 1.DATA/
      📄 C1s Scan.avg
      📄 C1s Scan
      📄 O1s Scan.avg
      ...
```

Open `1.data` in CasaXPS. You will find all your spectra (C 1s, O 1s, Si 2p, Ti 2p, XPS Survey, Zn 2p, etc.) loaded as separate regions, ready for background subtraction, peak fitting, and quantification.

---

## Troubleshooting

| Problem | Likely Cause | Solution |
|---------|-------------|----------|
| `DataSpace_BatchDump.exe` crashes on launch | Missing DLL files | Ensure all DLLs are in the same folder as the executable |
| No `.avg` files created after Step 1 | Wrong folder selected, or files are `.vgp` not `.vgd` | Try pointing to the parent folder; the tool searches subdirectories |
| CasaXPS shows "0 VMS files created" | No `.avg` files found in the selected directory | Confirm Step 1 completed successfully and you navigated to the correct folder |
| CasaXPS `.data` file created in unexpected location | Normal behavior | The output is always placed one level above the selected folder |
| Spectra appear noisy or have unexpected baseline | Unrelated to conversion — data integrity is preserved | Proceed with standard background subtraction in CasaXPS |

---

## Summary Workflow

```
┌─────────────────────────────────────────────────────────────┐
│  STEP 1 — DataSpace_BatchDump                               │
│                                                             │
│  1. Run DataSpace_BatchDump.exe                             │
│  2. Select folder containing .vgd / .vgp files             │
│  3. Click OK to confirm → .avg files are generated          │
└─────────────────────────────────────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────────┐
│  STEP 2 — CasaXPS Convert                                   │
│                                                             │
│  1. Open CasaXPS                                            │
│  2. File → Convert...                                       │
│  3. Navigate to folder with .avg files                      │
│  4. Type ".dth" in File name field → click Open             │
│  5. Confirm → .vms / .data file created one level up        │
└─────────────────────────────────────────────────────────────┘
                          │
                          ▼
         ✅ Open .data file in CasaXPS — all spectra loaded
```
---

<img width="1280" height="720" alt="Slide1" src="https://github.com/user-attachments/assets/edcf2f47-c927-47b5-9b18-56e62ded2fc0" />

<img width="1280" height="720" alt="Slide2" src="https://github.com/user-attachments/assets/ac3b0601-c681-4c4d-b914-7168d26d07ed" />

<img width="1280" height="720" alt="Slide3" src="https://github.com/user-attachments/assets/145aaaa3-15db-4118-9cb8-08955fd6fd7a" />

<img width="1280" height="720" alt="Slide4" src="https://github.com/user-attachments/assets/8556ba53-16d9-48b0-adb7-de13dd0907fe" />

---

## Notes & Acknowledgements

- This workflow has been tested with **Thermo Scientific K-Alpha** and **Nexsa** instruments running Avantage software.
- CasaXPS is developed and maintained by Casa Software Ltd. Download and license information: [www.casaxps.com](http://www.casaxps.com)
- The `VGD to AVG Convertor` utility is provided by Thermo Scientific / distributed via instrument support channels.
- Original data files (`.vgd`/`.vgp`) are never modified by this process.

---

*Tutorial prepared for the research community. Contributions and corrections welcome via Issues or Pull Requests.*
