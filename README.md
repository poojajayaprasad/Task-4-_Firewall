# Task 4: Windows Firewall Management

This task demonstrates the process of managing the Windows Defender Firewall using PowerShell commands to control network access for specific ports.

## Overview
The exercise involved:
1.  Checking the initial status of the firewall. (Screenshot 1: Firewall status before)
2.  Listing existing firewall rules. (Screenshot 2: Output of Get-NetFirewallRule)
3.  Blocking inbound Telnet traffic on Port 23 using `New-NetFirewallRule -Action Block`. (Screenshot 3: Rule creation)
4.  Testing that the block was successful, confirmed by `TcpTestSucceeded : False`. (Screenshot 4: Test-NetConnection result)
5.  Allowing inbound SSH traffic on Port 22 using `New-NetFirewallRule -Action Allow`. (Screenshot 5: Rule creation)
6.  Removing the "Block Telnet" rule using `Remove-NetFirewallRule`. (Screenshot 6: Rule removal, which confirmed the rule was successfully deleted).

This process successfully illustrated how to implement both restrictive and permissive rules within the Windows firewall for security purposes.