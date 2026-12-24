# Meonske 2027

Kent State University · May 2027 · George Mount, Stringfest Analytics

[Download the attendee files for all five sessions](https://raw.githubusercontent.com/stringfestdata/meonske-2027/main/2027-teaching-kit/Meonske-2027-attendee-files.zip) and extract the ZIP before opening a workbook. Each session stands on its own.

| Session | Attendee files | Instructor files |
| --- | --- | --- |
| 01 Copilot demonstration | [Practice files](01%20Copilot%20demonstration/Attendee/) | [Teaching materials](01%20Copilot%20demonstration/Instructor/) |
| 02 Excel tutorial | [Participant guide](02%20Excel%20tutorial/Participant-guide.docx) and [starter](02%20Excel%20tutorial/Expense-start.xlsx) | [Slides with notes](02%20Excel%20tutorial/Excel-tutorial.pptx) and [solution](02%20Excel%20tutorial/Expense-solution.xlsx) |
| 03 Excel case | [Participant guide](03%20Excel%20case/Participant-guide.docx) and [starter](03%20Excel%20case/Audit-start.xlsx) | [Slides with notes](03%20Excel%20case/Excel-case.pptx) and [solution](03%20Excel%20case/Audit-solution.xlsx) |
| 04 Power BI tutorial | [Illustrated guide](04%20Power%20BI%20tutorial/Participant-guide.docx) · [Excel source](04%20Power%20BI%20tutorial/Finance-source.xlsx) | [Slides with timed notes](04%20Power%20BI%20tutorial/Power-BI-tutorial.pptx) · [Completed report](04%20Power%20BI%20tutorial/Budget-solution.pbix) |
| 05 Power BI case | [Illustrated guide](05%20Power%20BI%20case/Participant-guide.docx) · [Starting report](05%20Power%20BI%20case/Bookstore-start.pbix) · [Excel source](05%20Power%20BI%20case/Bookstore.xlsx) | [Slides with timed notes](05%20Power%20BI%20case/Power-BI-case.pptx) · [Completed report](05%20Power%20BI%20case/Bookstore-solution.pbix) |

## Teaching the Excel sessions

Thursday covers February travel expenses. Use Excel Tables, the Watch Window and Power Query to audit a workbook prepared with AI and unpivot nightly hotel charges to find policy exceptions. On Friday, follow a conference registration from the roster to the lunch order. Repair a fee formula, find a repeat registration with COUNTIF and refresh a Power Query summary when a guest changes meals. Each session runs 70 minutes. Use desktop Excel for Windows with Power Query. Neither exercise requires dynamic array formulas or an AI account.

The [Excel TA answer key](2027-teaching-kit/TA-answer-key.docx) covers both sessions. Each Excel session has four files in one folder. The PowerPoint notes include the timed script. The [Meonske Labs page](https://stringfestanalytics.com/meonske-labs/) offers the attendee ZIP with each session’s guide, starter workbook and a PDF of the Excel slides without presenter notes.

Friday’s seven-page guide walks through the exercise with screenshots and checks at each step. To replay the last step in a copy of Audit-solution.xlsx, change Leo’s lunch in Roster!E10 to Standard and choose Data > Refresh All. On Lunches, look for 16 standard and 8 vegetarian meals. Change E10 back to Vegetarian and refresh again. The mix changes to 15 standard and 9 vegetarian, while the total stays at 24 meals.

## Teaching the Power BI sessions

Both guided workshops run 70 minutes in Power BI Desktop for Windows. Each folder includes an illustrated seven-page guide, a deck with the timed script in the speaker notes and a completed report. The attendee ZIP includes the slides as PDFs without presenter notes.

**Thursday** starts with Finance-source.xlsx and a blank report. Import only the Finance table. Build three measures and expand Operations in the matrix. February and March each finish $600 under budget, while the contractor overrun increases by $3,900.

**Friday** stands alone. Open Bookstore-start.pbix with Friday selected. Use the existing measures to calculate the dollar gap and percent of goal. Format a matrix by day and category. Check the combined result in Bookstore.xlsx by dividing $10,300 by $10,000. The report should show 103.0%.

The [Power BI TA answer key](2027-teaching-kit/Power-BI-TA-answer-key.docx) covers both reports. Use the [lab checklist](2027-teaching-kit/Power-BI-lab-check.docx) on a guest workstation before class.

For the full teaching index, download the repository and open **2027-teaching-kit/START HERE.html** locally. Share the attendee ZIP with learners. It excludes the instructor materials and answer keys.
