# Volunteer Onboarding Optimization: From Sign-Up to First-Shift Booking

A business analysis portfolio case study for Maple Community Food Bank, a fictional organization.

## Business problem

Some first-time volunteers submit an interest form but never book a shift, making it harder for the volunteer coordinator to plan coverage. I analyzed the journey from the first website visit through first-shift booking confirmation to identify where volunteers might stop and what the food bank could improve.

## What I did

- Mapped the current and proposed journeys and identified friction to validate.
- Compared a clearer next-step link, reminders for volunteers who had yet to book, and integrated booking with ranked shifts.
- Documented decision ownership, business rules, requirements, user stories, and acceptance criteria.
- Designed user acceptance testing (UAT) scenarios and measures for evaluating a pilot.

## Illustrative funnel

| Stage reached within seven days of form submission | Volunteers |
| --- | ---: |
| Submitted the interest form | 100 |
| Clicked the orientation-instructions link | 70 |
| Opened the shift calendar | 40 |
| Booked a first shift | 25 |

The largest proportional drop-off was between the orientation-link click and the calendar visit. **30 of 70 volunteers (42.9%)** did not reach the calendar. The illustrative figures identify a handoff to investigate. A volunteer walkthrough and a review of shift availability would help explain why people stop there.

## Recommendation and pilot

**Validate the handoff first.** Pilot integrated booking if the handoff is a material barrier and enough suitable shifts are available. Otherwise, start with a clearer next-step link.

Under integrated booking, a volunteer can rank one preferred shift and up to two backups. The system reserves one seat in the highest-ranked available shift and sends the booking details and orientation instructions. The proposed pilot assumes one general role with no pre-booking orientation or screening requirement.

Measure the share of **unique form starters who receive first-shift booking confirmation within seven days**. Collect a form-start baseline before the pilot. The illustrative 25% booking rate uses form submitters as its denominator.

## Project files

| File | What's inside |
| --- | --- |
| [Full case study report (Word)](./01.%20Volunteer_Onboarding_Optimization_Case_Study.docx) | Problem and scope, journey maps, solution comparison, business rules, and pilot recommendation |
| [Companion workbook (Excel)](./02.Volunteer_Onboarding_Optimization_Case_Study_Companion_Workbook.xlsx) | Stakeholder decisions, funnel calculations, pilot measures, prioritization, requirements, acceptance criteria, and UAT scenarios |
| [Case study PDF](./03.%20Volunteer_Onboarding_Optimization_Case_Study_Summary.pdf) | PDF version of the case study materials |

## About this case study

I developed this independent portfolio case study using a fictional food bank scenario and illustrative data. The recommendations and UAT scenarios were designed for a proposed pilot.

Please credit **Azura May Soe** and link to the original project when referencing this work. For permission to reproduce or adapt the materials, please contact me.
