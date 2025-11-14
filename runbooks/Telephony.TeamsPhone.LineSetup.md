# Telephony – Teams Phone Line Setup / Modification

Use this runbook when a ticket is classified as **IssueType: Telephony** and
**SubIssueType: Teams Phone Line Setup/Modification**. It captures the manual
workflow that will be referenced from the ChatGPT Project runtime catalogs.

## 1. Collect Context

1. Confirm the target DID(s), user/resource account, and site (Kansas, Dallas,
   etc.) with the requestor.
2. Capture desired behavior (direct-to-user, call queue, auto attendant) and
   whether caller ID should show the new or existing number.
3. Validate licensing info in Microsoft 365 Admin Center:
   - Teams + Teams Phone license
   - Calling Plan / Operator Connect / Direct Routing assignment

## 2. Audit Existing Number Assignments

Use Teams Admin Center (TAC) > **Voice > Phone numbers** or run:

```powershell
Connect-MicrosoftTeams

Get-CsOnlineTelephoneNumber -TelephoneNumber +1XXXXXXXXXX |
  Select-Object TelephoneNumber, ActivationState, AssignedPstnTargetId, LocationId
```

Document whether the number is bound to a user, resource account, queue, or is
available.

## 3. Validate Routing Objects

If the DID is assigned to a resource account behind a call queue/auto attendant:

1. TAC > **Voice > Call queues / Auto attendants**
2. Confirm resource account, phone number binding, agents, business hours, and
   voicemail/transfer targets.
3. Record any discrepancies in the ticket notes.

## 4. Functional Testing (Existing Line)

1. Place an **inbound** external call to confirm ringing/caller experience.
2. Have the site perform an **outbound** call to confirm caller ID and audio.
3. Capture call analytics if issues persist:

```powershell
Get-CsUserSession -Identity user@domain.com -StartTime (Get-Date).AddDays(-1)
```

## 5. Provision New Number (If Needed)

1. TAC > **Voice > Phone numbers > Add**; pick the correct site/emergency
   location and desired calling plan.
2. Assign the number to the destination (user or resource account).
3. For queues/auto attendants, bind via the resource account settings.

## 6. Device Wipe / Reassign

1. TAC > **Devices > Phones**; locate the physical phone (Dallas front desk).
2. Use **Actions > Restart / Sign out** to clear the previous profile.
3. Sign in with the target user or resource account credentials, or provision
   via a configuration profile.

## 7. Finalize & Document

1. Update ITGlue / internal KB with:
   - Numbers, owners, routing objects, emergency addresses
   - Device mapping and caller ID behavior
2. Capture verification evidence (screenshots, call logs) and store per ticket.
3. Communicate changes to the requestor and confirm satisfaction.
