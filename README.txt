SINEWAVE AI — HTML/CSS/JavaScript starter
========================================

QUICK START (Windows)
1. Download the ZIP. Right-click it and select Extract All.
2. Open the extracted SINEWAVE-AI folder.
3. Double-click index.html. Open it with Chrome or Microsoft Edge.
4. Go to Resume analysis. Upload PDF / DOCX / TXT, or paste your resume text.
5. Click Analyze resume. Review suggestions, mark Accept or Reject, and edit your final resume.
6. Download the updated resume as an editable plain-text .txt file.
7. Use Find jobs to open searches on job boards. Copy the original job description and apply link, and add them to the workspace.
8. Review the estimated match and missing skills. Open the original application page.
9. Add jobs to the application tracker and manually update their status after you actually apply.
10. In Preferences, save your target role, location, minimum match and daily review target. Turn on the review queue if desired.
11. Save an email address and use Open report draft to send a summary yourself through your mail app.

WHAT WORKS
- Local resume analysis with 10 checklist rules and a built-in skills dictionary.
- PDF reading through a version-pinned public PDF.js CDN (internet required; no account or API key). If the library cannot load or the PDF is scanned/password-protected, paste resume text instead.
- DOCX text extraction in current Chrome/Edge, and TXT file reading, all on-device.
- Accept/reject checklist decisions and editable final text; recommendations never invent credentials.
- Job board search links, manually added job descriptions, approximate transparent skill/keyword overlap.
- Local application tracker, CSV export, queued review preferences and email report drafts.
- Data is stored in localStorage when permitted by the browser. No signup required.

LIMITATIONS
This is not a hosted multi-user website or an AI language model. The CV score is a basic 10-point checklist, not an employer ATS result. Job scores only measure detected skills or keywords; they do not account for seniority, visa eligibility, salary or hiring decisions. The app does not fetch, scrape or auto-apply to jobs; it does not automatically send emails. External searches are not guaranteed to show particular roles. No interview calls are guaranteed. Naukri search uses role only; choose location on the job site.
The review queue is a list of saved jobs matching preferences, not an automatic submission service. No real applications are marked as submitted automatically.
File uploads do not preserve original formatting. Images, scanned CVs, DOCX headers/footers and some complex formatting may not be extracted.
Local data is not encrypted or synced and anyone using the same browser profile could access it. Do not use on a shared computer. Use Preferences > Delete all local data to remove stored records. Clearing browser data removes records too.
PDF.js is loaded only when PDF extraction is attempted. The PDF is processed locally, not uploaded by this app. External links open outside this app.
If the browser blocks localStorage or local files, use another current browser, or open the folder using a free local static server.
No paid account or installation is required for core local features. Internet is required for external job boards and the PDF parser.

FUTURE PUBLIC VERSION
Add secure authentication, private per-user storage, a server-side AI service,
authorized job search/application integrations, a scheduler and email delivery.
Keep secret API keys on a secure server, not in script.js. Free tiers may impose
usage limits or require additional approvals. Do not use automation to bypass
portal restrictions. Never report an application as submitted without confirmation.

Files
index.html — Structure
style.css — Responsive styling
script.js — Browser functionality
README.txt — This guide
