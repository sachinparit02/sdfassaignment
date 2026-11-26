# TalentLens — AI Resume Analyzer (fixed upload build)

## Open
1. Extract the ZIP completely.
2. Double-click `index.html` (or `OPEN-ME.html`).
3. Create an account and sign in.
4. Open **Resume analyzer** from the sidebar.
5. Fill candidate name and choose a job role. Click **Drop your resume here, or browse** and select a `.pdf`, `.docx`, or `.txt` file. You may also drag a file onto the upload box.
6. Wait for the extracted text to appear in the Resume text field, then click **Analyze resume**.

## Important browser limitation
TXT parsing works offline. PDF and DOCX text extraction uses PDF.js and Mammoth CDN scripts, so the browser needs an internet connection when opening those file types. If the CDN cannot load, paste the resume's text into the Resume text field and analyze it. Scoring is rule-based skill matching; this is an educational frontend prototype, not a backend AI service.
