# Reviewing-Unallocated-Space-Extracting-Data-with-Tools-Digital-Investigation-Processes
# Developed by : Akash G
# Register No. : 212224100004
## AIM:
To review unallocated space in a disk image, extract data using forensic tools, and understand the digital investigation process.
## REQUIREMENTS
- Autopsy or FTK Imager
- Sleuth Kit (TSK)
- Hex Editor (e.g., HxD)
- Operating System: Windows 10/11 or Linux (Kali preferred)
## ARCHITECTURE DIAGRAM
```mermaid
flowchart TD
    A[Disk Image / Physical Drive] --> B[Load into Autopsy or Sleuth Kit]
    B --> C[Identify Unallocated Space]
    C --> D[Scan for Data Signatures]
    D --> E[Carve and Recover Files]
    E --> F[Analyze Recovered Data]
    F --> G[Document Findings in Report]
```
## DESIGN STEPS:
### Step 1 (Acquire Evidence Image):
- Obtain the disk image in ```.dd``` or ```.E01``` format from a trusted forensic acquisition process.
- Verify hash values (MD5/SHA256) to maintain integrity.

### Step 2(Load Image into Forensic Tool):
- Open Autopsy or FTK Imager.
- Create a new case and add the evidence image.

### Step 3(Locate Unallocated Space):
- Navigate to the partition structure view.
- Identify sectors not assigned to any partition (unallocated).
### Step 4(Analyze & Carve Data):
- Use built-in data carving tools to search for file signatures (JPEG, DOCX, PDF, etc.).
- Preview carved files for relevance.
  
## PROGRAM:
| Step | Action                     | Tool Used                   | Output                       |
| ---- | -------------------------- | --------------------------- | ---------------------------- |
| 1    | Load disk image            | Autopsy / FTK Imager        | Partition & unallocated view |
| 2    | Identify unallocated space | Autopsy File System View    | Sector ranges                |
| 3    | Data carving               | Autopsy Data Carving Module | Recovered files              |
| 4    | Export evidence            | Autopsy Export Option       | File copies for analysis     |


## OUTPUT:
Unallocated Space Analysis and Extracted Data Report

<img width="1707" height="908" alt="image" src="https://github.com/user-attachments/assets/4e3ce6a9-d267-497c-b92d-738661545c81" />

<img width="669" height="389" alt="image" src="https://github.com/user-attachments/assets/fd802868-0861-439d-a6b0-ed32b1bce53d" />

<img width="1004" height="600" alt="image" src="https://github.com/user-attachments/assets/dba6ce95-ea52-4f7a-8b58-c4a64c1bd834" />

<img width="1072" height="683" alt="image" src="https://github.com/user-attachments/assets/292a1ba5-b43a-4d3b-ba64-816c6ba5b3e0" />

<img width="1078" height="676" alt="image" src="https://github.com/user-attachments/assets/fbc981a8-433a-4cf4-b52d-9fac2e00f52e" />

<img width="1696" height="862" alt="image" src="https://github.com/user-attachments/assets/082230fb-7cb9-4f7c-a2ba-7b6a33280fa2" />

<img width="1707" height="910" alt="image" src="https://github.com/user-attachments/assets/1089a6b8-1ae5-4be6-9f61-6ba1f90b1545" />

<img width="1726" height="892" alt="image" src="https://github.com/user-attachments/assets/13f56083-c3f9-4f52-bb36-e74945595120" />

<img width="1477" height="886" alt="image" src="https://github.com/user-attachments/assets/352d37d1-8b0c-4488-a9fc-e2be94ebc13d" />


## RESULT:
The unallocated space was successfully analyzed, data was extracted, and the digital investigation process was followed effectively.

