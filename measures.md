## Preparation

One return per order. 
A label printed twice creates a second row for the same order, identical except for its id. I will keep one per order_id. Since the copies are identical, which one I keep does not change any measure.

Post returns only. 
The tracker is about the warehouses. Store returns are refunded at the counter and stay out.

One spelling of refunded. refunded, Refunded, REFUNDED, refund_done and Refund done are the same status.

Refund time in days, with decimals: from received_at to refunded_at. Not whole days: a refund paid 30 hours after the parcel arrived took 1.25 days, not 1 or 2.

Three dates, three periods. Each KPI is counted on the date that makes it fair. A refund belongs to the period its parcel arrived in (the 14-day clock starts there). 
A return belongs to the period it was requested in. A contact belongs to the period it was made in. The pilot periods are 2 March to 30 June 2025 and 2 March to 30 June 2026: the same months a year apart. Everything else is "outside".

Where-is-my-refund contacts only, the reason that the refund wait causes.

Add a month column for each of the three dates too (2025-01, 2025-02, …): the trend lines of the next step will need them.


## Applied Steps

Getting the files ready using Power BI, my selected tool for building a Dashboard for Aurore's Refunds.

The following applied steps are followed in order as shown below:

Home, Get data, Text/CSV, the returns file, then Transform data to open Power Query. Check the column types first: the three timestamps as Date/Time, id, order_id and site_id as whole numbers, refund_amount as a decimal number.

Select order_id, Home, Remove Rows, Remove Duplicates.

Filter channel to post.

Add Column, Custom Column, one per new column:
status_clean   = if List.Contains({"refunded", "refund_done", "refund done"}, Text.Lower([status])) then "refunded" else Text.Lower([status])
refund_days    = if [refunded_at] = null or [received_at] = null then null else Duration.TotalDays([refunded_at] - [received_at])
refund_period  = if [received_at] = null then "outside"
                 else if [received_at] >= #datetime(2025, 3, 2, 0, 0, 0) and [received_at] < #datetime(2025, 7, 1, 0, 0, 0) then "2025"
                 else if [received_at] >= #datetime(2026, 3, 2, 0, 0, 0) and [received_at] < #datetime(2026, 7, 1, 0, 0, 0) then "2026"
                 else "outside"
return_period  = the same on [requested_at]
refund_month   = if [received_at] = null then null else DateTime.ToText([received_at], "yyyy-MM")
return_month   = DateTime.ToText([requested_at], "yyyy-MM")

Set refund_days to Decimal number. Name the query Returns.

Load the contacts file the same way, filter reason to where_is_my_refund, add contact_period and contact_month from created_at, name it Contacts.

Last, a small table for the warehouse names: Home, Enter data, two columns id and name, two rows (13, Lyon warehouse) and (14, Lille warehouse). Name it Warehouses. 


## Checks for expected values

bout five checks for expected values are conducted on the dataset and the steps followed for each check is outlined below:

1. How many rows did the duplicate rule remove?
Expected: 60, from 7,879 rows to 7,819.

Check for step 1: Before I remove anything, I counted the rows and the distinct order_id values: the gap is the number of copies. After the rule, both counts must be equal.

2. How many post returns are left?
Expected: 5,471 rows, Lyon and Lille together.

3. 3. How many post refunds, every spelling counted?
Expected: 5,022. On the whole file, before any rule, status = "refunded" alone finds 7,104 rows; the five spellings on the deduplicated file find 7,370. Note the gap: it is the same problem as in my baseline, and the same rule fixes it.

Check for step 3: I Counted the rows by status_clean: there should be four values left: refunded, in_progress, cancelled and refused. If I see refund_done or a capitalised Refunded, the field is not reading the lower-cased status.


4. Is the refund time in days with decimals?
Expected: return 51054 (the first row of the file) took 7.13 days from parcel to refund.

Check for step 4: If I see 7, my tool counted day boundaries. DATEDIFF in days does that in most tools; seconds divided by 86,400 does not.

5. Do the periods hold the right rows?
Expected, post refunds by refund_period: 949 in 2025, 963 in 2026. Post returns by return_period: 1,009 in 2025, 1,078 in 2026. Where-is-my-refund contacts by contact_period: 1,001 in 2025, 921 in 2026. And 6,873 where-is-my-refund contacts in total: 2,543 for Lyon, 4,330 for Lille.

Check for step 5: A small table with the period as rows and a count of rows is enough. If 2025 holds about four months of rows and "outside" holds the rest, the dates are right. A period that is empty usually means the timestamps were read as text: check the column type.


## The KPIs

Four KPIs, the ones my business case said to watch, plus the counts behind them. Each has a one-sentence definition and they are given in the table below:

KPI	                              Kind	                           Definition
Median refund days	             leading	                   the median of refund_days over post refunds whose parcel arrived in the period
P90 refund days	                 leading	                   the 90th percentile of the same values
Breach rate	                     leading	                   the share of those refunds paid more than 14 days after the parcel arrived (the company's rule)
Contacts per 100 returns	       lagging	                   where-is-my-refund contacts made in the period, per 100 post returns requested in the period


Note the following definitions

counts: refunds (post refunds, parcel arrived in the period), post returns (requested in the period, any status), refund contacts (made in the period).

Contacts per 100 returns, not contacts per day: Lyon handled more returns in 2026 than in 2025. A count that grows with the volume would hide an improvement, or invent one.


## The Written Measures

The measures were written using Power BI, my selected tool for building a Dashboard for Aurore's Refunds.

The following written measures are followed in order as shown below:

Model view first. Relate Warehouses[id] to Returns[site_id] and to Contacts[warehouse_id], one-to-many, single direction. Then Modeling, New table, for the two periods, with no relationship:

Period = DATATABLE("Period", STRING, {{"2025"}, {"2026"}})

The base measures (the trend lines of step 04 use them as they are):

Refunds = CALCULATE(COUNTROWS(Returns), Returns[status_clean] = "refunded")
Median days = CALCULATE(MEDIAN(Returns[refund_days]), Returns[status_clean] = "refunded")
P90 days = CALCULATE(PERCENTILE.INC(Returns[refund_days], 0.9), Returns[status_clean] = "refunded")
Breach rate = DIVIDE(CALCULATE([Refunds], Returns[refund_days] > 14), [Refunds])
Post returns = COUNTROWS(Returns)
Refund contacts = COUNTROWS(Contacts)
Contacts per 100 = DIVIDE([Refund contacts], [Post returns]) * 100

The pilot measures: each one applies the period the reader picks to the date that fits its KPI. TREATAS makes the Period table filter a column it has no relationship with.

Pilot refunds = CALCULATE([Refunds], TREATAS(VALUES(Period[Period]), Returns[refund_period]))
Pilot median days = CALCULATE([Median days], TREATAS(VALUES(Period[Period]), Returns[refund_period]))
Pilot P90 days = CALCULATE([P90 days], TREATAS(VALUES(Period[Period]), Returns[refund_period]))
Pilot breach rate = CALCULATE([Breach rate], TREATAS(VALUES(Period[Period]), Returns[refund_period]))
Pilot post returns = CALCULATE([Post returns], TREATAS(VALUES(Period[Period]), Returns[return_period]))
Pilot refund contacts = CALCULATE([Refund contacts], TREATAS(VALUES(Period[Period]), Contacts[contact_period]))
Pilot contacts per 100 = DIVIDE([Pilot refund contacts], [Pilot post returns]) * 100

And the difference in differences, one per KPI (the same shape for the other three):

DiD median days =
VAR LyonChange =
    CALCULATE([Pilot median days], Period[Period] = "2026", Warehouses[id] = 13)
        - CALCULATE([Pilot median days], Period[Period] = "2025", Warehouses[id] = 13)
VAR LilleChange =
    CALCULATE([Pilot median days], Period[Period] = "2026", Warehouses[id] = 14)
        - CALCULATE([Pilot median days], Period[Period] = "2025", Warehouses[id] = 14)
RETURN LyonChange - LilleChange

I will check them in a Matrix: Warehouses[name] in rows, Period[Period] in columns, the pilot measures in values. MEDIAN and PERCENTILE.INC interpolate: I will then compare with the interpolated column below.


## The Reference Values

Same months a year apart were chosen: 2 March to 30 June 2025 against 2 March to 30 June 2026. 

Counts and rates must match exactly. For the median and the 90th percentile, my tool interpolates (the value in brackets) where the path's SQL takes the middle value by rank (the first value): accept a value within 0.1 day of either.

Warehouse	  Period	 Refunds	 Median days	P90 days	   Breach rate	Post returns	Refund contacts	Contacts per 100 returns
Lyon	       2025	    398	      4.9 (4.93)	7.2 (7.16)	  1.5%	          419	           379	             90.5
Lille	       2025	    551	      5.1 (5.10)	7.2 (7.16)	  1.8%	          590	           622	             105.4
Lyon	       2026	    415	      2.1 (2.11)	4.9 (4.89)	  0.7%	          454	           236	             52.0
Lille	       2026	    548	      5.1 (5.12)	7.2 (7.16)	  1.8%	          624	           685	             109.8


And the differences in differences, (Lyon 2026 - Lyon 2025) - (Lille 2026 - Lille 2025):

KPI	                               Difference in differences
Median refund days	               -2.8 days (-2.84 interpolated)
P90 refund days	                   -2.3 days (-2.27 interpolated)
Breach rate	                       -0.8 points
Contacts per 100 returns	         -42.9

A negative result means Lyon's median refund time improved more (or worsened less) than Lille's, assuming lower refund days are better.

Hint: When a value is off, the size of the gap points to the rule. Refunds 9 to 19 short in every cell: only one spelling of refunded is counted. Post returns 2 to 8 too many: the duplicates are still there. 

A median that is a whole number, or off by about half a day: the refund time is in whole days. Contacts per 100 far too high in every cell: the contacts are not filtered on the reason. Everything shifted by a few rows at the edges: a period built on the wrong date.




