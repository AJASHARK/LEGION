# L.E.G.I.O.N. — Senior Design Website Documentation
**Group 14 — Senior Design 1 & 2**  
**Server Host:** `maverick.eecs.ucf.edu`  
**Live URL:** `https://maverick.eecs.ucf.edu/seniordesign/fa2026sp2027/g14/`

---

## 1. Directory Structure

All files for the live website reside inside:
/var/www/html/seniordesign/fa2026sp2027/g14/


Ensure the following files remain present in this folder:

| File Name | Purpose |
| :--- | :--- |
| `index.html` | The main website entry point (Apache loads this by default) |
| `Divide_AND_Conquer.pdf` | Revised Divide & Conquer Report |
| `LEGION.png` | Project L.E.G.I.O.N. circular geometric emblem |
| `UCF_Logo.png` | University of Central Florida Pegasus seal |
| `dracolablogo.png` | DRACO Lab sponsor seahorse logo |
| `README.md` | This reference guide |

---

## 2. Accessing the Server via MobaXterm

1. Open **MobaXterm** and click **Session** (top-left) $\rightarrow$ select **SSH**.
2. Set **Remote Host** to:
   ```text
   maverick.eecs.ucf.edu
Check Specify username and enter your group login:


Login credentials as listed below:
- Account name: fa26sp27g14
- Account password: pbgf156599
- Port: 22

Enter the group password when prompted.

3. Uploading & Updating Documents
Adding New Reports (e.g., Midterm Milestone, SD1 Final)
In MobaXterm's left-hand SFTP file tree, navigate to:

Plaintext
/var/www/html/seniordesign/fa2026sp2027/g14/
Drag and drop your new PDF into the folder (e.g., SD1_Final_Report.pdf).

Open index.html and locate the corresponding card block:

HTML DOCUMENT EXAMPLE
<!-- Replace the inactive button with a direct link -->
<a href="DIVIDE_AND_CONQUER.pdf" class="btn" target="_blank">Download PDF</a>
Embedding YouTube Videos (Mini Demo, Presentations)
Upload your recorded demonstration/presentation to YouTube.

In index.html, locate the video container for that milestone:

HTML VIDEO EXAMPLE
<div class="video-wrapper">
  <!-- Replace the placeholder with your iframe: -->
  <iframe src="[https://www.youtube.com/embed/YOUR_VIDEO_ID](https://www.youtube.com/embed/YOUR_VIDEO_ID)" allowfullscreen></iframe>
</div>
4. File Permissions (Important)
If the website throws an HTTP 403 Forbidden error or a PDF does not open after an upload, the server requires read permissions to be reset.

Run this in your MobaXterm terminal:

Bash
cd /var/www/html/seniordesign/fa2026sp2027/g14/

# Allow Apache to read all web assets
chmod 644 index.html *.pdf *.png *.md

# Ensure directory is traversable
chmod 755.

# 3. Senior Design Deliverables Checklist

Senior Design 1:

[X] Website setup & initial launch

[X] Revised Divide & Conquer Document (SD_DC_V2.pdf)

[ ] Midterm Milestone Report (PDF)

[ ] SD1 Final Report (PDF)

[ ] Mini Demo Video (YouTube Embed)


Senior Design 2:

[ ] CDR Presentation Video & Slides

[ ] Midterm Demonstration Video

[ ] 8-Page Conference Paper (IEEE format)

[ ] Final Presentation Video & Slides

[ ] Final Demonstration Video

[ ] SD2 Final Report