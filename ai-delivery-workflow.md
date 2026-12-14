---
layout: default
title: AI-Driven Delivery Lifecycle — Case Study
permalink: /ai-delivery-workflow/
---

<style>
  .main-wrapper table { width: 100%; margin: 10px 0 15px; border-collapse: collapse; font-size: 14px; }
  .main-wrapper th, .main-wrapper td { padding: 8px 10px; border-bottom: 1px solid #e8e8e8; vertical-align: top; text-align: left; }
  .main-wrapper th { border-bottom: 2px solid #ccc; }
  .main-wrapper img { max-width: 100%; height: auto; border: 1px solid #e8e8e8; margin: 10px 0 4px; }
</style>

<section class="section summary-section" markdown="1">

<h2 class="section-title"><span class="fa-stack fa-xs"><i class="fas fa-circle fa-stack-2x"></i><i class="fas fa-robot fa-stack-1x fa-inverse"></i></span>Case Study: AI-Driven Delivery Lifecycle</h2>

[&larr; Back to resume]({{ site.baseurl }}/)

- **Context:** Australian Air League, NSW Group (volunteer cadet organisation)
- **Product:** Events Management System (Laravel web app)
- **My role:** Designed and run the AI delivery workflow; used it to build the Sports Carnival modules and extend the camp features; lead the Group's digital transformation
- **Foundation:** The Laravel application framework was put in place by our Senior Developer

The NSW Group runs its major events (camps, the Review competition, Cadet of the Year and the Ceremonial Parade) through a single Events Management System. Our Senior Developer set up the Laravel framework. I extend it using an AI agent (Hermes Agent), building the Sports Carnival modules and updating the camps, and I treat the AI the way a test manager treats any delivery team: clear requirements, independent verification, and controlled release.

</section>

<section class="section" markdown="1">

<h2 class="section-title"><span class="fa-stack fa-xs"><i class="fas fa-circle fa-stack-2x"></i><i class="fas fa-lightbulb fa-stack-1x fa-inverse"></i></span>Why I built it</h2>

As NSW Group Field Commissioner from 2012 to 2024, I was responsible for running the Group's field events, so I saw first-hand where the tools slowed people down. The digital changes came from that field work: fixing the problems I and other officers dealt with on the day.

The main driver was people, not technology. Our biggest events ran on complex Excel workbooks, but few volunteers had the Excel skills to maintain them, so even small changes were hard to make and depended on one or two people. Moving to a web system means officers use simple screens, and changes go through a tested, repeatable process instead of someone editing formulas.

**Before: the Group Review on a spreadsheet**

The Review competition ran on a single Excel workbook. The 2015 version shows the scale:

- **44 sheets**, including 27 separate scoring sheets for drill, band, drum major, solos by instrument and age group, and on-the-march events
- **About 18,800 formulas**, nearly 3,000 of them using `INDIRECT` or `OFFSET` lookups, plus 67 named ranges
- Results cascading through field, solo, education and ball-games totals into a grand aggregate, where one broken reference could quietly change the placings
- One file, maintained by a small number of people who understood how it worked, with uniform inspections repeated every time a member entered the field

**After:** the Review now runs inside the Events Management System as a web-based solution, alongside the camps, Cadet of the Year and the Ceremonial Parade. With Membership ID Cards, members complete one uniform inspection for the day.

**Next: the Swimming Carnival**

The Swimming Carnival followed the same pattern. The 2020 workbook has:

- **49 sheets**, 44 of them near-identical copies, one per race event
- **About 18,500 formulas**, mostly the same logic repeated on every event sheet, so a fix had to be made 44 times
- A leftover "Summary (old)" sheet still in the file, showing how hard it was to change safely

The Swimming Carnival and the Athletics Carnival move into the Events Management System in 2027, replacing one workbook per event with one tested system.

</section>

<section class="section" markdown="1">

<h2 class="section-title"><span class="fa-stack fa-xs"><i class="fas fa-circle fa-stack-2x"></i><i class="fas fa-project-diagram fa-stack-1x fa-inverse"></i></span>The workflow</h2>

One agent framework runs separate **role profiles**, each with its own instructions and context, so the profile that tests the work is not the one that wrote it.

| # | Stage | Who | What happens |
|---|-------|-----|--------------|
| 1 | Request | Person | A one-line description of the change or feature |
| 2 | Refinement | Analyst profile | Turns the request into an issue with **acceptance criteria**, reads the codebase to propose an approach, and asks **clarifying questions** |
| 3 | Approval to build | Person | Nothing is built until a person says go |
| 4 | Build | Developer profile | Implements the approved issue |
| 5 | Verify | Tester profile | Writes and runs PHP-level tests **against the acceptance criteria** |
| 6 | Release control | Person | Code goes to a pull request for human review before merge and deployment |

Changes are prototyped on a separate test server before they go anywhere near production.

</section>

<section class="section" markdown="1">

<h2 class="section-title"><span class="fa-stack fa-xs"><i class="fas fa-circle fa-stack-2x"></i><i class="fas fa-shield-alt fa-stack-1x fa-inverse"></i></span>Controls that make it trustworthy</h2>

- **Requirements first.** Every issue has acceptance criteria before any code is written, and the analyst profile's questions catch ambiguity early, where most defects start.
- **Separation of duties.** Building and testing are done by different profiles, mirroring independent test teams.
- **Two human gates.** People decide what gets built and what gets released; the agent does the effort.
- **Environment management.** A dedicated test server for prototyping keeps experiments away from production.
- **Standards as code.** A version-controlled rules file in the repository tells every profile how to work, so standards apply the same way every time.

</section>

<section class="section" markdown="1">

<h2 class="section-title"><span class="fa-stack fa-xs"><i class="fas fa-circle fa-stack-2x"></i><i class="fas fa-bolt fa-stack-1x fa-inverse"></i></span>Rapid prototyping for leadership approval</h2>

Because a one-line request can become a working, tested feature quickly, I can show senior leadership a real prototype on the test server instead of describing an idea. Decisions are made on something they can click through, and approved changes go straight into the normal build-and-release flow.

**Example: camp dietary requirements**

During a phone call, the Group Executive Commissioner, who was also buying the food for an upcoming camp, mentioned that the dietary list was hard to read. I gave his feedback to Hermes, which turned it into a GitHub issue, then told it to build. We refined the result overnight, and he approved it the next time we met.

Issue to deployment took two weeks, but almost all of that was the pull request waiting for final sign-off from the person who asked for the change. The build was fast; the human approval gate held, exactly as designed.

- **Before:** a single flat list of attendees and their dietary notes.
- **After:** summary tiles that count each dietary category (no requirements, vegetarian, halal, no beef, no pork, food allergy and more), with a table of attendees under each category. Categories are detected automatically from dietary notes, and an officer can set one explicitly to override it. Food allergies are highlighted so catering teams can't miss them.

![Dietary summary tiles in the Events Management System](../assets/images/dietary-dashboard.png)
*Summary view only; attendee details are not shown.*

**On site: prototype and fix during the event**

The same speed works in the field. At camps I can sit with officers, prototype an idea on the spot and get their feedback straight away, and when a process problem appears, it can be corrected while the event is still running.

At the recent Recreation Camp, with 110 people to check in, the system defaulted to printing a check-in slip for each one. We don't have thermal printers at camp, so the print pop-up slowed every check-in down. I raised it with Hermes from my phone via Discord, asking for a yes/no setting in camp setup to turn check-in slip printing on or off. The issue was created in GitHub as normal and I told Hermes to build it. Because the change was small and clear, the only step skipped was prototyping; every approval gate stayed in place. Our Senior Developer, on standby during check-in, reviewed the pull request, and it was deployed that night, **before check-ins had finished**. Speed came from the workflow, not from skipping the gates.

</section>

<section class="section" markdown="1">

<h2 class="section-title"><span class="fa-stack fa-xs"><i class="fas fa-circle fa-stack-2x"></i><i class="fas fa-redo fa-stack-1x fa-inverse"></i></span>Example: turning a defect into a control</h2>

- **Situation:** AI-built code missed one of our coding standards, and our Senior Developer flagged it in a review comment.
- **Task:** Stop it happening again, not just fix the one instance.
- **Action:** I had the agents record the standard, then write it into a rules file inside the repository that every profile reads before working.
- **Result:** The standard is version-controlled and applied automatically. Review feedback now becomes a lasting control instead of a one-off fix.

This is the same loop I run on client programs: defect, root cause, process improvement, prevention.

</section>

<section class="section" markdown="1">

<h2 class="section-title"><span class="fa-stack fa-xs"><i class="fas fa-circle fa-stack-2x"></i><i class="fas fa-calendar-check fa-stack-1x fa-inverse"></i></span>Outcomes</h2>

The Events Management System now runs:

- Group Training Camp
- Group Recreation Camp
- Group Review (moved off a desktop app and spreadsheets into the web app: I championed the change, and our Senior Developer did the migration)
- Cadet of the Year
- Group Ceremonial Parade

The Sports Carnival modules (Swimming and Athletics), which I built with the AI workflow, come into use in 2027. Membership ID Cards with QR codes feed into the system for event check-in and uniform inspections.

</section>

<section class="section" markdown="1">

<h2 class="section-title"><span class="fa-stack fa-xs"><i class="fas fa-circle fa-stack-2x"></i><i class="fas fa-lock fa-stack-1x fa-inverse"></i></span>A note on data</h2>

The application handles records for young members, so the code and data stay private. This page describes the process, not the system's contents. I'm happy to walk through the workflow in an interview.

[&larr; Back to resume]({{ site.baseurl }}/)

</section>
