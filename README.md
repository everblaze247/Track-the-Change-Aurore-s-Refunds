# Track-the-Change-Aurore-s-Refunds

Title: Build a one-page tracker that tells a sponsor whether a change worked: clean the extract, write measures that match the reference values, compare the pilot warehouse with the other one a year apart, and say what to do next.
       Explore the effect on the median refund time and on contacts per 100 returns.


 ## The Tracker

The screenshot of the tracker and the link or the file is given below:

<img width="2916" height="1655" alt="lyon_refund_pilot_dashboard" src="https://github.com/user-attachments/assets/342e5ba6-f090-466b-8b13-3361e52660f8" />


## KPIs: the four KPIs, leading or lagging, with their one-sentence definitions.

Leading and lagging KPIs
Some numbers move the week a change starts. Others move months later.

Leading KPIs react fast and sit close to the change itself: how long a step takes, how often a deadline is missed. They tell you early whether the mechanism works.

Lagging KPIs are what the business actually cares about, and they arrive late: customers who come back, revenue, costs. They tell you whether the mechanism was worth it.

A tracker needs both, labelled as such. A sponsor who sees only lagging KPIs waits half a year to learn the change never ran properly. A sponsor who sees only leading KPIs learns that a step got faster, and never.

The four KPIs, their corresponding measures and equivalent units are given below:

Measure	                         KPI	                     Unit
DiD Median	                Median refund days (DiD)	              Days
DiD P90	                P90 refund days (DiD)	              Days
DiD Breach	                Breach rate (DiD)	                     Percentage points
DiD Contacts	               Contacts per 100 returns (DiD)	       Points



## Pilot Reading

The ask
Camille has the dashboard page. Now she wants my reading of it, as outlined in the README, under ## Pilot reading: did it work, how sure am I?, what should she do about Lille before the peak, and what should she watch afterwards. 

She will forward it to David and to Laurent, so every sentence carries its number.

My task
Five parts, a few sentences each.

1. Did it work?
For each KPI: Lyon's change, Lille's change, the effect (the difference in differences), and one sentence a sponsor can read. I will say which KPIs moved and which did not.

2. How sure am I?
I will go through the three checks of the lesson, with the numbers my tracker shows:

Did the two warehouses move together before the pilot? I will look at the months of 2025 and January and February 2026 on my two lines.

Are the numbers large enough? For each KPI, how many cases sit behind it. The breach rate in particular: I will count the breaches behind each percentage before I write about them. Expected: Lyon 6 breaches in 2025 and 3 in 2026, Lille 10 in both.

Has the change met its hardest month? The pilot ran from March to June. I will Look at what my monthly line shows for January and August, and at the breach rate in those months.

And one question the data cannot answer for me: what else changed in Lyon in the spring of 2026? I will write down who I would ask.


Hint
The refunds over $500 are outside the pilot by design: David still reviews them on Thursdays. I will filter my tracker to Lyon, 2026, refunds over $500, and look at the count and the median. 

Expected: 7 refunds, a median of 9.8 days. Few customers, but they are the ones Sarah will hear from, so the reading should say it before she does. 

For the season, the deadline problem of your baseline lives in the peaks: in January 2026, before the pilot, 17.2% of Lyon's refunds and 31.0% of Lille's broke the 14-day rule.

3. Back to your business case

My case assumed how much a faster refund would cut the where-is-my-refund contacts, and that assumption carried the NPV. The pilot measures it: Lyon's contacts per 100 returns went from 90.5 to 52.0 (-42.5%), Lille's from 105.4 to 109.8 (+4.2%). 

I will compare with the share I assumed and with my break-even. Does the case get stronger, weaker, or stay where it was? If I did not build the case, use the reference: daily approval broke even over three years at 36.6% fewer contacts, with no effect on repeat purchases counted.

5. What should Camille do?
My recommendation for Lille, and when, with the condition that would make me stop or change it. A recommendation that depends on the peak should say what would be watched in the peak, and by whom.

6. What to watch, from now on
Three to five KPIs for the monthly page, each with a threshold and the date by which you would expect to see it.

At least one leading and one lagging. The lagging KPI that matters most to the case, repeat purchase within 90 days of a refund, is not in this extract: say which data would measure it, and the first month a full reading is possible for the refunds paid since March.



## Decisions: the duplicate rule, the status rule, the three dates and why, the percentile method of your tool, the objection you found strongest.

I made five important analytical decisions.

First, I deduplicated the returns dataset using order_id, retaining the first record because the 60 duplicate pairs were identical across their business and performance fields.

Second, I standardized the status values and included only completed refunds, covering the different spellings of refunded and refund_done. Cancelled, refused and in-progress records were excluded.

Third, I used received_at as the starting point for refund processing time and refunded_at as the completion point. I used requested_at for return-volume measurement and created_at for customer contacts. I compared 2 March to 30 June 2025 against the same dates in 2026, because 2 March 2026 was the pilot start date.

Fourth, I calculated P90 using linear interpolation, consistently across both warehouses and periods.

Finally, my strongest analytical limitation was that customer contacts could not be linked directly to individual returns. I treated contacts per 100 returns as an operational proxy, not definitive proof that the pilot reduced contacts for the same return cohort.




## Interview script

**What decision was this work for, and who had to make it?**

The sponsor, the decision on the table and why it mattered now: "the operations director had to choose how to fix refunds before the peak season, with a budget the CFO would sign".


**Who did you talk to, what data did you use, and where did they disagree?**

The stakeholders in one line each, the tables or files I used, and the one place where a person and the data, or two people, said different things.


**How did you go about it, and why that way?**

The order I worked in (measure, interview, map, cost) and the choice behind it: why interviews before a workshop, why this process boundary, why these options and not others.


**What did you recommend? Give the number it rests on.**

One line a sponsor remembers: "fast-track refunds under 200 dollars: median refund time from 19 days to 6, payback in 7 months".


**How do you know it is right?**

What I checked, not what I believe: a claim tested against the data, a requirement traced to its source, an acceptance criterion someone can test, the pessimistic scenario that still pays back.


**What would make your recommendation wrong, and how would you find out?**

The assumption that carries the most weight, and the KPI or the date at which I would know: "if fewer than 60% of returns qualify for the fast track, the payback doubles; the dashboard shows it in the first month".


**What did you hand to an AI assistant, and what did you check yourself?**

What I delegated (a first draft of the stories, the BPMN from your notes, a sensitivity table) and the part I verified or decided on my own: the source of each requirement, the numbers, the recommendation. Both halves matter.




