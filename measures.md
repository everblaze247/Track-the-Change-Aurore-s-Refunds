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
