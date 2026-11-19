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
----------------------------------------------------------------------

wicked is active

eth0	UP	60:45:bd:88:19:33
eth1	UP	60:45:bd:88:1d:e1

eth0	UP	10.228.56.10/23	10.228.57.102/23	fe80:6245:bdff:fe88:1933/64
eth1	UP	10.228.56.60/23	fe80:6245:bdff:fe88:1de1/64

default via 10.228.56.1 dev eth0 proto dhcp
default via 10.228.56.1 dev eth1 src 10.228.56.60 metric 24003
10.228.56.0/23 dev eth0 proto kernel scope link src 10.228.56.10
10.228.56.0/23 dev eth1 proto kernel scope link src 10.228.56.60
168.63.129.16 via 10.228.56.1 dev eth0 proto dhcp
169.254.169.254 via 10.228.56.1 dev eth0 proto dhcp



/etc/sysconfig/network/ifcfg-eth0
/etc/sysconfig/network/ifcfg-eth1
/etc/sysconfig/network/ifcfg-lo

/etc/sysconfig/network/ifcfg-eth0:BOOTPROTO='dhcp'
/etc/sysconfig/network/ifcfg-eth0:STARTMODE='auto'
/etc/sysconfig/network/ifcfg-eth0:CLOUD_NETCONFIG_MANAGE='yes'
/etc/sysconfig/network/ifcfg-eth1:STARTMODE='auto'
/etc/sysconfig/network/ifcfg-eth1:BOOTPROTO='dhcp'
/etc/sysconfig/network/ifcfg-eth1:DH_CLIENT_SET_DEFAULT_ROUTE='yes'
/etc/sysconfig/network/ifcfg-eth1:DH_CLIENT_ROUTE_PRIORITY='10100'
/etc/sysconfig/network/ifcfg-eth1:CLOUD_NETCONFIG_MANAGE='yes'
/etc/sysconfig/network/ifcfg-eth1:POST_DOWN_SCRIPT="compact:suse:cloud-netconfig-cleanup"
