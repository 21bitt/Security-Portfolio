# The file that loaded with no sign-in

Close the public file today, because anyone on the internet can already read it.

The file is in a storage container, a folder in the storage account, that allows anonymous access. Anonymous access means no sign-in is required. I copied the file address and opened it in a private window, signed in as nobody. The file loaded. That is an exposure already in progress. Close the container today.

The rest of the work follows, in this order. This sprint, attach a user-assigned managed identity and remove the credential stored in the app's configuration. A managed identity is an identity Azure keeps for the app, so the app can sign in without a password saved in its settings. User-assigned means the identity is created on its own and then attached to the app. On the next deploy, redeploy the app into the platform region. Add one deny rule, so inbound that matches no rule becomes an implicit deny. Implicit deny means that once a rule exists, traffic matching no rule is blocked.

The rule is explicit. Exposure beats hygiene. Active beats potential.

## Context and scope

A new notification function was deployed late Friday into a lab resource group. I reviewed it Monday, before promotion. A function app is a small program Azure runs for you. This one is the notification function, `func-intern-notify`. A resource group is a set of related resources.

This is a live Azure training tenant, an Azure environment used for training. It is not production. My access was Reader, which can look at resources and cannot change them.

No written standard covered this deploy. The standard I used was the healthy production function in the shared resource group, `func-madhat-shared`.

## Where

The new app is in a different region, and in a different country, from the data it depends on. A region is the place Azure runs the app. I compared the Overview page of the new function with the Overview page of the production function. The location does not match, and the plan name carries that same region. Both are blurred on the screenshots below.

Ingress is free. Ingress is traffic coming into a region. Egress, data leaving a region, is billed, and every call also waits on the distance. The new app calls data that stays with the production platform, so each call pays the egress and waits on that distance.

Redeploy the app into the platform region on the next deploy. The cost and the wait are real. They sit behind the public file, because the file is already readable.

![The production app. The region is blurred.](images/04-baseline-overview.png)

*The production app. The region is blurred.*

![The new app. The region is blurred.](images/04-intern-overview.png)

*The new app. The region is blurred.*

## Who

The new app has system-assigned identity set to Off, and it has no user-assigned identity. I read the Identity page. System-assigned means one identity tied to this app. The status is Off. Nothing is attached on the user-assigned tab.

The production app has a user-assigned managed identity, and that identity holds a scoped role on the storage. A scoped role is a permission limited to that storage. The app signs in as the identity, so production keeps no storage password in its configuration.

With no identity, the new app reaches storage with a credential saved in configuration. That credential is a secret written into the app's settings.

This sprint, attach a user-assigned managed identity, grant it a role scoped to the storage, and remove the stored credential.

![System-assigned identity is off.](images/04-no-identity.png)

*System-assigned identity is off.*

![The production app, with a user-assigned identity.](images/04-baseline-identity.png)

*The production app, with a user-assigned identity.*

## Leak

One container allows anonymous access. On the Containers page, the other containers are private, and one is not. Private means a caller has to be allowed in.

I copied the file address from the file's properties and opened it in a private window, signed in as nobody. The file loaded.

A wrong setting is a misconfiguration. A file that loads with no sign-in is an exposure. The Containers page showed the setting. The open window was the proof.

Close the public container today.

![One container is not private.](images/04-containers.png)

*One container is not private.*

![The file URL, blurred, which loaded with no sign-in.](images/04-blob-url.png)

*The file URL, blurred, which loaded with no sign-in.*

![The file loaded with no sign-in.](images/04-public-file.png)

*The file loaded with no sign-in.*

## Door

The new app has an Allow rule from Any, and unmatched traffic is allowed. I read Access restrictions. Any means every address on the internet. Unmatched traffic is a call that fits no rule, and the action on that traffic is Allow. The one rule allows every source.

The app runs scheduled jobs. A scheduled job starts on a timer. The app does not need inbound callers.

The production app has a deny rule. Once any rule exists, unmatched traffic becomes an implicit deny. One rule was missing.

Add that deny rule. An allow from every address is a door left open. The public file is already readable, so the door comes after the file.

![Inbound allows any source, and unmatched traffic is allowed.](images/04-open-inbound.png)

*Inbound allows any source, and unmatched traffic is allowed.*

![The production app, with a deny rule.](images/04-baseline-deny.png)

*The production app, with a deny rule.*

## Call

The same ranking, restated.

1. Today, close the public container. The file loaded with no sign-in. The exposure is already in progress.
2. This sprint, attach a user-assigned managed identity with a scoped role on the storage, and remove the stored credential.
3. On the next deploy, redeploy into the platform region. Egress is billed, and every call waits on the distance.
4. Add one deny rule, so unmatched inbound becomes an implicit deny.

Exposure beats hygiene. Active beats potential.

## Recommendations

To the resource owner:

- Close the public container immediately.
- Attach a user-assigned managed identity with a scoped role on the storage, and remove the stored credential.
- Redeploy the app into the standard region.
- Add one deny rule.
- Add a deploy checklist, so the next Friday deploy does not need a person to catch the same four things: the region, the identity, the public container, and the deny rule.

## What I learned

- When no standard is written down, compare the new deploy with a working baseline. The production function in the shared resource group was that baseline.
- Prove an exposure. The anonymous setting was the misconfiguration. The file loading in a private window, with no sign-in, was the proof.

<!--
**Suggested resume line:** Performed a pre-production security review of a cloud compute deployment against an established production baseline, covering region placement, workload identity, data exposure, and inbound network access. Identified anonymous public access to a storage container and verified the exposure directly from an unauthenticated session. Delivered a severity-ranked remediation plan prioritizing active exposure over configuration hygiene.

**Interview angles:** Why the public file is first: it loaded with no sign-in, so the exposure is already in progress, and the region, the stored credential, and the open inbound follow it. How a container set to anonymous differs from an exposure proved by opening the file in a private window. Why one deny rule changes unmatched inbound into an implicit deny, and why a scheduled function does not need callers. Why the production function was the standard when nothing was written down.
-->
