# Teams Cross Cloud Meetings Between GCC and GCC High

**Let users join each other's Teams meetings as themselves, not as guests or anonymous attendees.**

By default, a GCC user who joins a meeting hosted in GCC High (or the other way around) shows up as an anonymous attendee, or has to sign in with a separate guest account. Microsoft's cross cloud meeting connection fixes that. Once it's configured, users join from their own Teams client with their own identity, show as verified participants from their organization, and skip the anonymous lobby experience.

This guide covers the full setup in both directions, the Conditional Access piece that trips most people up, and the compliance questions you should answer before turning it on.

## How it works

GCC runs on Azure Commercial. GCC High runs on Azure Government. A cross cloud meeting connection is a trust between two specific tenants across those clouds, built on Entra cross tenant access settings and surfaced in the Teams admin center.

A few things worth knowing up front:

* **Both tenants must configure it.** One side alone does nothing.
* **External access is not required.** Cross cloud meetings work independently of Teams external access (federation). Chat and 1:1 calling across clouds are a separate setup.
* **Guest accounts take priority.** A user who has a guest account in the other tenant must join with that guest account and cannot use the cross cloud connection. Clean up old guest accounts for anyone who should use the new path.
* **VDI:** SlimCore based optimization is supported. WebRTC based optimization is not.

## Prerequisites

1. A Teams Administrator for the Teams admin center steps.
2. A Security Administrator (or higher) for the Entra steps. Teams admins can read cross tenant access settings but cannot change them.
3. The partner tenant's Tenant ID or primary domain name.
4. A contact on the partner side who will complete their half of the setup.
5. Network access to the other cloud's Teams endpoints (see the Network section).

## Part 1: GCC users joining GCC High meetings

This is the inbound direction for the GCC High tenant. The meeting is hosted in GCC High.

### In the GCC High tenant

**Enable the other cloud**

1. Open the Teams admin center and go to **Meetings > Meeting settings**.
2. Under **Microsoft cloud settings**, set **Microsoft Azure Commercial** to On.
3. Save.

This mirrors the Microsoft cloud settings in Entra. It must be on before you create the connection.

**Add the connection**

1. On the same page, under **Cross cloud meetings**, select **Add**.
2. Enter the GCC tenant's Tenant ID, or use **Lookup** to find it by domain.
3. Set **Inbound connections** to On.
4. Save.

> **Check your Entra defaults first.** If the GCC tenant doesn't already exist in Entra cross tenant access settings, adding it here creates it using your default inbound, outbound, and tenant restriction settings. If your defaults allow B2B collaboration, you'll be enabling that with this tenant too. Review the defaults before you click Add.

### In the GCC tenant (partner admin)

1. In the Teams admin center, under **Microsoft cloud settings**, set **Microsoft Azure Government** to On.
2. Under **Cross cloud meetings**, add the GCC High tenant and set **Outbound connections** to On.
3. In Entra, confirm outbound B2B collaboration to the GCC High tenant is allowed for the users who will be joining.

## Part 2: Trust MFA from the partner tenant

This is the step that breaks most deployments.

If the host tenant has a Conditional Access policy that requires MFA for external users, incoming cross cloud users can be blocked with error **AADSTS90072**. They can't register an MFA method in a tenant in another cloud, so they never get past the policy.

The fix is to have the host tenant trust the MFA (and optionally device) claims coming from the user's home tenant. Do this for the specific partner organization, not in Default settings, so you aren't extending that trust to every tenant in the other cloud.

### Steps (in the host tenant)

1. Sign in to the Entra admin center as a Security Administrator.
   GCC High: `entra.microsoft.us`
   GCC: `entra.microsoft.com`
2. Go to **Entra ID > External Identities > Cross tenant access settings**.
3. On the **Microsoft cloud settings** tab, confirm the other cloud is checked.
4. Open the **Organizational settings** tab and find the partner tenant. If it isn't listed, select **Add organization** and enter its Tenant ID.
5. Select the link in the **Inbound access** column (usually reads "Inherited from default").
6. Open the **Trust settings** tab and choose **Customize settings**.
7. Check **Trust multifactor authentication from Microsoft Entra tenants**.
8. If your Conditional Access policies also require compliant or hybrid joined devices for external users, check **Trust compliant devices** and **Trust Microsoft Entra hybrid joined devices** as well.
9. Save.

Allow up to two hours for the change to take effect.

### What trust does and doesn't do

Trusting MFA means your tenant **accepts** the MFA claim from the partner. It doesn't **create** one. If the partner tenant doesn't enforce MFA for its users, there's no claim to trust and they'll still be blocked. Confirm the partner enforces MFA at home before testing.

Device trust works the same way. It only helps if the partner manages devices in Intune and those devices are reporting compliant.

> **Avoid the shortcut.** Microsoft documents an alternative of excluding "Other external users" from your MFA policy. That loosens MFA for every external user in your tenant and can't be scoped to one partner. In GCC High, don't.

## Part 3: GCC High users joining GCC meetings

This is the reverse direction. The meeting is hosted in GCC, so most of the work is on the GCC side.

### In the GCC High tenant

1. In the Teams admin center, under **Cross cloud meetings**, edit the GCC tenant and set **Outbound connections** to On.
2. In Entra, open **Cross tenant access settings > Organizational settings**, select the GCC tenant, and check **Outbound access**. B2B collaboration must be allowed for the users who will join. If your outbound defaults block everything (common in GCC High), customize outbound for this tenant and allow either specific users and groups or everyone.

### In the GCC tenant (partner admin)

1. Confirm **Microsoft Azure Government** is On in Microsoft cloud settings in both the Teams admin center and Entra.
2. Under **Cross cloud meetings**, edit the GCC High tenant and set **Inbound connections** to On.
3. Complete Part 2 in their tenant, trusting inbound MFA from the GCC High tenant.

## Network

Each side needs to reach the other cloud's Teams endpoints.

* GCC meetings run on the **Worldwide** endpoints.
* GCC High meetings run on the **US Government GCC High** endpoints.

If your GCC High proxy, firewall, or VPN split tunnel only allows the government Teams endpoints, users will fail to connect to GCC hosted meetings even with every setting correct. Confirm the worldwide Teams media and signaling endpoints are reachable, and have the GCC side confirm the reverse.

## Compliance considerations for GCC High

Talk to your compliance or security owner before you turn on **Outbound** from GCC High.

When a GCC High user joins a meeting hosted in GCC, everything created in that meeting lives in the GCC tenant on Azure Commercial. That includes:

* Meeting chat
* Recordings and transcripts
* Files shared in the meeting

None of that is covered by your GCC High boundary, retention policies, eDiscovery, or DLP. If your users handle CUI, ITAR, or other export controlled data, that work should not happen in GCC hosted meetings.

Common approaches:

1. **GCC High hosts sensitive meetings.** Inbound on, outbound restricted.
2. **Scope outbound to an approved group.** In Entra outbound access for the GCC tenant, allow only a security group of users who are cleared for cross cloud meetings.
3. **Train users** on which meetings belong in which tenant.

## The user experience

Once everything is in place, the user doesn't sign in to the other tenant at all. They click the meeting link, their Teams client (already signed in to their home tenant) silently gets a token for the host tenant, and they join with their real name and organization. That happens on every join, not just the first one.

The first join can take a few extra seconds while the client discovers the other cloud.

Users may still see sign in prompts in two cases:

1. **Their home tenant's sign in frequency.** When their own session expires, Teams prompts them to reauthenticate at home. That's normal Teams behavior and unrelated to cross cloud meetings.
2. **The host tenant's session controls.** If the host has a Conditional Access policy with a short sign in frequency targeting "Guest or external users," it applies to cross cloud participants too. Review those policies if users report frequent prompts.

## Testing

1. Have a user from the partner tenant join a meeting hosted in your tenant from the Teams desktop client.
2. Confirm they appear with their name and organization, not as "(Unverified)" or "(Guest)".
3. In the host tenant's Entra admin center, open **Sign in logs**, filter to that user, and confirm the authentication requirement was satisfied by a claim from the home tenant.
4. If the join fails, check the **Conditional Access** tab on that sign in entry to see which policy blocked it.
5. Repeat in the other direction.

## Troubleshooting

**User joins as anonymous or guest**
The connection isn't active on both sides, the user has an existing guest account in the host tenant, or the Microsoft cloud setting is off on one side.

**AADSTS90072**
MFA trust isn't configured in the host tenant, or the partner doesn't enforce MFA at home. See Part 2.

**Can't connect at all**
Network. Check that the other cloud's Teams endpoints are reachable through your proxy and firewall.

**Changes not working yet**
Cross tenant access changes can take up to two hours to apply.

**VDI users fail**
Confirm the VDI client uses SlimCore optimization. WebRTC optimization does not support cross cloud meetings.

## Quick checklist

**GCC High tenant**
1. Teams admin center: Microsoft Azure Commercial On
2. Teams admin center: GCC tenant added, Inbound On, Outbound On (if allowed)
3. Entra: Inbound trust MFA from GCC tenant
4. Entra: Outbound access to GCC tenant scoped appropriately
5. Network: Worldwide Teams endpoints reachable
6. Compliance sign off on outbound

**GCC tenant**
1. Teams admin center: Microsoft Azure Government On
2. Teams admin center: GCC High tenant added, Inbound On, Outbound On
3. Entra: Inbound trust MFA from GCC High tenant
4. Network: GCC High Teams endpoints reachable

## References

Microsoft Learn articles to search for:

* *Meet with people in other Microsoft 365 cloud environments* (Microsoft Teams)
* *Overview: Cross tenant access with Microsoft Entra External ID*
* *Configure cross tenant access settings for B2B collaboration*
* *Require conditional access for people outside your organization*
