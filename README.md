# Target Company Research Prompt

Find the organizations worth targeting for your next job, before the job postings appear.

This is a prompt you paste into an AI chat. It reads your resume and LinkedIn profile, asks you 20 short questions one at a time, and then writes a custom Deep Research prompt for you. Run that prompt in Gemini Deep Research and you get a table of companies that could plausibly need someone like you, with the evidence behind each one.

**Built for job seekers in the United States.** It uses U.S. ZIP codes, miles, and U.S. company filings (SEC, IRS 990s).

## What you get

A table of organizations with 16 columns:

- **Who they are:** Company, Focus Area (Primary products), Website
- **How big and how healthy:** Employees, Revenue, Founded, Public?, Headcount Status, Financial Status
- **What they're working on and why now:** Current Priorities & Challenges, Recent Trigger, Pitch Angle
- **Where:** City / Site Location, Approx. Road Miles
- **Why it fits you:** Why this is a good match, Data Confidence Notes

You also get a step-by-step guide for running the research and four personalized follow-up prompts.

This is a company search, not a job search. A company doesn't need an open job posting to make your list.

## How to use it

1. Open `target-company-research-prompt.md` and copy everything below the line.
2. Paste it into a regular chat with Claude, ChatGPT, or Gemini. Use a normal chat, not Deep Research.
3. Attach your resume and your LinkedIn profile as a PDF. **Remove your phone number and home address first.** City and state are fine.
4. Answer the 20 questions. They take about 15 minutes.
5. Copy the research prompt the AI writes and run it in Gemini Deep Research. The AI walks you through it.
6. Review the table, copy it into Google Sheets, and use the follow-up prompts to go deeper.

## What you need

- A resume and a LinkedIn profile saved as a PDF
- An AI chat tool: Claude, ChatGPT, or Gemini
- Access to Gemini Deep Research, or Claude with Research turned on. Plan requirements and menus change, so check the tool's current help pages.

## What to expect

- **Private-company figures are mostly estimates.** Each cell cites its source and is marked Confirmed or Estimate.
- **Some sources can't be opened.** Deep Research often can't reach LinkedIn or search-form databases. The prompt asks it to list the sources it could not reach, so you know what to check yourself.
- **Results vary from run to run.** A company's rating can change when newer information turns up.
- **Pitch Angle is a suggestion, not a fact.** Check it against what you read before you use it.
- **Verify before you reach out.** Confirm key facts on the company's own website or filings.

## Illustrative example

This is a made-up example of the first question the AI might ask, and of one table row. The company is fictional.

> **Question 1 of 20: What role are you targeting next?** *Pick all that apply.*
> A) Director of Engineering ⭐ suggested from your resume
> B) Director of Test Systems
> C) Senior Manager of Engineering *(one level below)*
> D) Other: tell me in your own words

| Column | Example |
|---|---|
| Company | Example Medical Devices, Inc. (fictional) |
| Financial Status | Strong: revenue up about 8% a year, FY2025 (Confirmed) |
| Recent Trigger | New plant announced Mar 2026 (company press release) |
| Why this is a good match | Mid-size maker with a named test engineering team a Director would lead. |

## Companion prompt

`target-company-fit-check-prompt.md` (coming next) checks how your resume and LinkedIn would read to each company on your list, and what to change.

## Author, license, and feedback

Created by Doug Wheeler. See the LICENSE file for terms. If something doesn't work for you, please open an Issue and say what happened.
