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
--------------------------------------------------------------------------
Heartbeat
| where TimeGenerated >= startofday(ago(19d))
| summarize Heartbeats=count() by Computer, Day=startofday(TimeGenerated)
| extend DailyUptimeHours = min_of(24.0, Heartbeats * 5.0 / 60.0)
| extend DailyDowntimeHours = 24.0 - DailyUptimeHours
| summarize
    DaysWithHeartbeat = count(),
    TotalUptimeHours = round(sum(DailyUptimeHours),2),
    ReportedDayDowntimeHours = round(sum(DailyDowntimeHours),2)
    by Computer
| join kind=leftouter (
    Heartbeat
    | summarize LastHeartbeat=max(TimeGenerated) by Computer
    | extend CurrentStatus=iff(LastHeartbeat >= ago(10m),"Running","Stopped")
) on Computer
| extend
    TotalDays = 20,
    TotalDowntimeHours = round((20.0 * 24.0) - TotalUptimeHours, 2)
| project
    VMName=Computer,
    CurrentStatus,
    LastHeartbeat,
    TotalDays,
    DaysWithHeartbeat,
    TotalUptimeHours,
    TotalDowntimeHours
| order by VMName asc
