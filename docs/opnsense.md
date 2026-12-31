# OPNsense · Diagnosing intermittent connectivity

I use a dedicated OPNsense firewall with more than ten VLANs and two internet connections, fibre and cable. Gateway groups distribute connections across both links. Sticky addresses help keep related connections on the same path.

## What I investigated

When connectivity became unreliable, I examined gateway monitoring, short DHCP leases and interface logs. The logs helped me narrow down a Realtek driver issue. I treat a gateway alarm as a symptom until I can correlate it with another event.

## Diagnostic checklist

| Observation | Next check | Reason |
| --- | --- | --- |
| One client loses access | Check its lease and VLAN assignment | Establish whether the issue is local to the client |
| Several clients lose name resolution | Compare DNS results with connectivity to a known service | Separate DNS failures from link failures |
| One gateway reports packet loss | Compare dpinger events with lease renewals and interface logs | Distinguish an upstream issue from a local link event |
| Both links appear healthy after recovery | Check new connections and existing sessions separately | Existing sessions can break when the public address changes |

## Example incident record

Synthetic example for documentation practice. The times below are illustrative.

| Time | Evidence | Interpretation |
| --- | --- | --- |
| 09:10:00 | Interface reports link down | Start of the observed interruption |
| 09:10:04 | Gateway monitor reports loss | The alarm follows the interface event |
| 09:10:12 | New connection succeeds over the second link | An alternate path is available |

The next step is to check the interface, cable and driver history. Timing alone cannot establish the root cause.
