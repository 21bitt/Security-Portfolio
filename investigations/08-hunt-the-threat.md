# Two incidents in the Sentinel queue

The queue held two live incidents from Microsoft Sentinel Training Lab data: a source address probing disabled accounts, and a Solorigate command-and-control beacon. That data sits in a live Azure training workspace. It is Microsoft's own training telemetry, recorded earlier and loaded so the detections fire the way they would in production. This is training-lab data, with Reader access, in a live Azure training workspace. It is not production customer telemetry.

I had Reader on the workspace `law-madhatlabs-sentinel-cus` and Reader on the resource group `rg-madhatlabs-sentinel-cus`. Reader lets me open incidents, read entities, and run queries. I made no writes. The specific values that would close this lab stay out of this public report. Entities below are types only.

A query that returns nothing is a reason to check the time window, the syntax, and whether the data was collected. The default recent window showed empty results because this telemetry is pre-recorded. I widened the range until the sign-in table returned rows.

## Incident 1: Sign-ins from IPs that attempt sign-ins to disabled accounts

### Severity

**High.** One source address failed against disabled accounts and then succeeded against one real account. A disabled account cannot be used, so those failures are probing. The success is a working sign-in on an account that can be used. That is a compromised sign-in until the account is contained. I did not see what the account did after it signed in, so I am setting severity from the successful authentication itself.

### Classification

**True positive.** The incident fired on a real pattern in the sign-in logs: failures on disabled accounts from one address, then a success on one real user from that same address. That is attacker activity, and the evidence supports closing it as a true positive.

### Entities involved

- IP address
- User accounts, including disabled accounts and one real account

### What happened

Sentinel opened an incident because a source address was attempting sign-ins to disabled accounts. I took that address from the incident entities and hunted its authentication activity in the sign-in logs. The address failed against disabled accounts and succeeded against exactly one real account, which is the account that needs containment.

### Investigation

I opened the incident titled "Sign-ins from IPs that attempt sign-ins to disabled accounts" and read the entities. One source IP was doing the probing. The address itself stays out of this report.

![Incidents.](images/08-signin-incident.png)

*Incidents.*

I then hunted that address in `SigninLogs_CL`, the custom sign-in table in this workspace. KQL is the query language. I grouped successes and failures by account:

```kusto
SigninLogs_CL
| where TimeGenerated >= date(180d)
| where IPAddress == "<source IP>"
| summarize Successes = countif(ResultType == 0), Failures = countif(ResultType != 0) by UserPrincipalName_s
| sort by Successes desc
```

![Advanced hunting.](images/08-failure-counts.png)

*Advanced hunting.*

That pivot is the comparison the incident needs. Failures on disabled accounts show the probing. A success on a real account shows the probing found a working sign-in. The result was failures on disabled accounts, and success against exactly one real user.

I confirmed the successes on their own:

```kusto
SigninLogs_CL
| where TimeGenerated >= date(180d)
| where IPAddress == "<source IP>" and ResultType == 0
| project TimeGenerated, UserPrincipalName_s, ResultType
| sort by TimeGenerated asc
```

![Advanced hunting.](images/08-success-signins.png)

*Advanced hunting.*

Every success resolved to one user principal name. That account is the one to worry about. The name stays out of this report. I did not pull post-sign-in activity in this hunt, so I am not claiming what the account did after the successful sign-in.

### Recommended actions

Containment:
- Reset the credentials on the account that succeeded.
- Revoke its sessions so a stolen sign-in cannot keep working.
- Confirm multi-factor authentication is required on that account.
- Block the source IP, or watch it closely if a block would hide follow-on attempts we still need to see.

Remediation:
- Review what the account did after it signed in. I have not seen that activity yet, and that review decides how far the compromise went.
- Check whether the same address touched other real accounts outside this incident's window.

Follow-up:
- Keep the disabled-account probing on record. Those failures are how the attacker looked for a live account.
- Confirm the account owner that the successful sign-in was not theirs.

## Incident 2: Solorigate Network Beacon

### Severity

**High.** A host beaconed to a known Solorigate command-and-control domain. That is a machine calling out to attacker infrastructure tied to a known backdoor. The inventory hunt then found more infected hosts than the first one named on the incident. The blast radius is wider than the alert. I am setting High from the beacon plus the extra infected hosts. The host total stays out of this public report.

### Classification

**True positive.** The analytics rule fired on a real DNS beacon to a known Solorigate command-and-control domain. The hunt for the malicious DLL and the Solorigate named pipe found infected machines beyond the first host. That is a confirmed infection with scope past the original alert.

### Entities involved

- Host
- Domain
- File, the malicious DLL the inventory hunt looks for
- Named pipe, the Solorigate named pipe the inventory hunt looks for

### What happened

Sentinel opened an incident titled Solorigate Network Beacon after an analytics rule saw a host beacon to a known Solorigate command-and-control domain. The domain was pulled out of DNS traffic and normalized so one rule can catch the beacon. A hunting query for the malicious DLL and the Solorigate named pipe then found more infected hosts than the first host on the incident.

### Investigation

I opened the incident and read the rule. The behavior that made it fire was a host looking up a known Solorigate command-and-control domain in DNS. The domain value stays out of this report.

![Incidents.](images/08-solorigate-incident.png)

*Incidents.*

I ran the hunting query "Solorigate Inventory check" from the Hunting blade. It looks for the malicious DLL and the Solorigate named pipe. Beyond the first host on the incident, it turned up more infected machines. That hunt is what established scope. The total host count stays out of this report.

![Hunting.](images/08-hunting-query.png)

*Hunting.*

![Advanced hunting.](images/08-hunt-results.png)

*Advanced hunting.*

I also opened the alert's raw events and the schema view. The beacon lived in DNS traffic. The custom table those DNS logs landed in stays out of this report. Seeing the raw events confirmed the alert was sitting on collected DNS data, which is the check to make when a hunt comes back empty.

### Recommended actions

Containment:
- Isolate the affected hosts so they cannot keep beaconing or be used for further access.
- Block the command-and-control domain.

Remediation:
- Treat credentials used on those machines as compromised. Reset them and revoke sessions.
- Rebuild or otherwise clear the infected hosts after isolation and evidence collection.

Follow-up:
- Escalate to incident response. A Solorigate beacon with more infected hosts than the first alert is a wider compromise.
- Hunt again after containment to confirm no remaining host still shows the DLL or the named pipe.

## How the detection worked

This section is for incident 2 only.

The relevant logs came from DNS traffic: hosts looking up names, including the command-and-control domain. In this workspace those DNS logs were ingested into a custom log table. The table name stays out of this public report.

![Incidents.](images/08-solorigate-evidence.png)

*Incidents.*

ASIM, the Advanced Security Information Model, normalized that DNS telemetry into a common schema. Vendors name DNS fields differently. After normalization, one analytics rule can read the same fields no matter which DNS source produced the row. That is how one rule caught the beacon.

The analytics rule is the standing check. It raised the alert when a host beaconed to a known Solorigate command-and-control domain. The incident is that alert, with the host and the domain attached as entities.

The hunting query established scope. The rule named the first host that beaconed. "Solorigate Inventory check" looked for the malicious DLL and the Solorigate named pipe and found more infected machines than that first host. Scope is the set of infected hosts, and the count stays out of this report.

If that DNS data were missing, the rule would have nothing to match, and the incident would not open. If the data were in the wrong format, ASIM would fail to normalize it, and the same rule would miss the beacon even though the raw lookups existed. An empty hunt would then look like a clean environment. The right check is whether the DNS logs were collected and whether they landed in a shape the rule can read.

## Detection pipeline

```mermaid
flowchart LR
  A[DNS lookups from hosts] --> B[Custom log ingest]
  B --> C[ASIM normalization]
  C --> D[Analytics rule]
  D --> E[Incident and entities]
  E --> F[Hunting query for scope]
```

Placeholder labels only. The picture is the path from collection to scoping.

## MITRE ATT&CK mapping

IDs below are from attack.mitre.org.

### Incident 1

- [T1110 Brute Force](https://attack.mitre.org/techniques/T1110/): one source address made repeated sign-in attempts, failing against disabled accounts before a success.
- [T1078 Valid Accounts](https://attack.mitre.org/techniques/T1078/): the same address then signed in successfully to one real account, which is abuse of an existing account.
- [T1078.004 Cloud Accounts](https://attack.mitre.org/techniques/T1078/004/): the successes sit in `SigninLogs_CL`, the cloud sign-in record for accounts in this training workspace.

### Incident 2

- [T1195.002 Compromise Software Supply Chain](https://attack.mitre.org/techniques/T1195/002/): public reporting and MITRE tie this threat to a trojanized SolarWinds Orion update, which is how the backdoor reached victim networks.
- [T1071 Application Layer Protocol](https://attack.mitre.org/techniques/T1071/): the incident is a command-and-control beacon, which is communication with attacker infrastructure over a common protocol.
- [T1071.004 DNS](https://attack.mitre.org/techniques/T1071/004/): the beacon was pulled out of DNS traffic to a known Solorigate command-and-control domain. MITRE lists SUNBURST, the Solorigate DLL, as using DNS for command and control.
- [T1568 Dynamic Resolution](https://attack.mitre.org/techniques/T1568/): MITRE records that SUNBURST dynamically resolved command-and-control infrastructure under a parent domain, which is why a defender hunts the domain family and the infected hosts, beyond one lookup.

## Threat background

Microsoft's public reporting describes Solorigate as a supply-chain compromise in which attackers inserted malicious code into a digitally signed SolarWinds Orion DLL, and the backdoor later contacted a command-and-control server. For a defender, the useful facts are that a trusted signed update could carry the implant, and that once the channel was active the attackers could operate inside the network, so isolation, credential review, and a hunt for other infected hosts matter as soon as a beacon appears. Source: [Analyzing Solorigate, the compromised DLL file that started a sophisticated cyberattack, and how Microsoft Defender helps protect customers](https://www.microsoft.com/en-us/security/blog/2020/12/18/analyzing-solorigate-the-compromised-dll-file-that-started-a-sophisticated-cyberattack-and-how-microsoft-defender-helps-protect/).

## Detection improvements

**Hunt-to-detection.** I would turn "Solorigate Inventory check" into a scheduled analytics rule. The original rule caught the first beaconing host. The hunt found more infected machines by looking for the malicious DLL and the named pipe. Scheduling that hunt would page on those extra hosts without waiting for an analyst to run it.

**Incident automation.** I would add an automation rule that assigns these incidents, enriches the entities, and opens the containment tasks. For the sign-in incident, that means tagging the successful account and creating the review of post-sign-in activity. For the beacon incident, that means attaching the host and domain, starting isolation and domain-block tasks, and escalating to incident response. The analyst still makes the call. The queue stops waiting on manual assignment and copy-paste.

**Detection coverage.** I would map both rules to the ATT&CK IDs above, confirm entity mapping for IP address, account, host, and domain, and run coverage analysis against DNS command-and-control and disabled-account probing. That shows whether a missing DNS source, or a sign-in rule that only watches disabled accounts, would leave the successful real-account sign-in or the extra infected hosts unseen.

<!--
INTERVIEW PREP

Be ready to explain this project without your notes. Practice these out loud, to a family member, a friend, an LLM (yes they have voice to text), etc. using your actual investigation:

1. How do you investigate and classify an incident in Microsoft Sentinel?
2. What is the difference between threat hunting and automated detection?
3. How can missing or poorly normalized log data affect security monitoring?
4. How do you decide which incident deserves immediate escalation?
5. What is the difference between an alert and an incident? This one is specific to Defender/Sentinel.

WHAT THIS PROVES TO AN EMPLOYER

You can investigate incidents in a SIEM, pivot into raw security data, evaluate threats, document what you found, and recommend a response. More importantly, you understand that detecting suspicious activity only matters if someone can investigate it, judge how serious it is, and say clearly what needs to happen next.
-->
