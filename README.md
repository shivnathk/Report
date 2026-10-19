let Days = 15d;
Heartbeat
| where TimeGenerated >= ago(Days)
| extend TimeBucket = bin(TimeGenerated, 5m)
| summarize UptimeIntervals = dcount(TimeBucket) by Computer
| extend TotalIntervals = toint(15 * 24 * 60 / 5)
| extend DowntimeIntervals = TotalIntervals - UptimeIntervals
| extend
    UptimeHours = round(UptimeIntervals * 5.0 / 60.0, 2),
    DowntimeHours = round(DowntimeIntervals * 5.0 / 60.0, 2)
| project Computer, UptimeHours, DowntimeHours
| order by Computer asc
