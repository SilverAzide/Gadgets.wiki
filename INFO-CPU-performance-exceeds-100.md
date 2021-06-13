## INFO: CPU performance exceeds 100%

### Symptom
Starting with Windows 8, a change was made to the way that Task Manager and Performance Monitor report CPU utilization. With this change, CPU utilization may appear to exceed 100% when the system is under a heavy load, especially when capacity is boosted by Intel Turbo Boost or AMD Turbo Core/Precision Boost.

### Cause
This change affects the way that CPU utilization is computed. **_The values in Task Manager now correspond to the `Processor Information > % Processor Utility` and `Processor Information > % Privileged Utility` performance counters, not to the `Processor > % Processor Time` and `Processor > % Privileged Time` counters as in Windows 7_**.

:warning: Rainmeter's `CPU` measure and the `UsageMonitor` plugin with the `CPU` alias both use the Windows 7-style `Processor > % Processor Time` counter.  
:warning: Task Manager's CPU Performance tab will truncate (or clamp) CPU utilization values to 100%. (Windows Resource Monitor will show values over 100%.)

### More information
The difference between the two counter types concerns how they measure the actual work that the processor performs. The time-based performance counters measure the percentage of time that the processor is busy, whereas the utility performance counters measure how much work the processor actually performs. The utility performance counters take into account the processor performance state and Turbo Boost-based enhancements to measure and normalize the work that's being done by the CPU.

This change was intended to provide a more accurate representation of how much work the system is handling, and the utility counters do just that. A processor that's running 50% of the time and clocked down to 50% frequency performs only half the work of a processor that's running 100% of the time at 100% frequency. Before this change, under the time-based performance counters (used in Windows 7 Task Manager), those two processors clocked differently. Both appear to be doing the same amount of work: 100% of their capacity. With the redesigned Task Manager, the first processor is shown to be running at 50% capacity, whereas the second processor is shown to be running at 100% capacity. And Turbo Boost drives the processor above 100% of its nominal speed, and allows the processor to exceed 100% capacity.

### All CPU Meter "Legacy Mode"
If you prefer to monitor performance in the manner of Windows 7 and traditional Rainmeter skins, check the **Use Legacy Mode** option in the **All CPU Meter Settings**. If you prefer to monitor performance in the manner of Windows 10, uncheck this option.

![All CPU Meter - % Performance Utility vs. % Performance Time](https://github.com/SilverAzide/Gadgets/wiki/Images/All-CPU-Meter-Performance-Modes.png)  
_% Performance Utility vs. % Performance Time  
Two All CPU Meters monitoring a 2.6 GHz Intel CPU running in Turbo Boost mode.  
"Legacy Mode" is shown at right._

### Rainmeter Addendum
Some users with machines having more than 64 logical cores have reported that the Rainmeter `CPU` measure and the `UsageMonitor` plugin with the `CPU` alias do not report any data (and in the case of the `CPU` measure, will throw errors) when attempting to monitor logical cores above the 64th. The `Processor Information` performance counter is reported to properly handle this scenario, although the All CPU Meter at this time does not support more than 64 logical cores.

---
Excerpted from [this](https://docs.microsoft.com/en-us/troubleshoot/windows-client/performance/cpu-usage-exceeds-100) Microsoft article, with additions and corrections. Portions © 2020 Microsoft.