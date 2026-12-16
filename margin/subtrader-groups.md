---
url: https://docs.kalshi.com/margin/subtrader-groups
lastmod: 2026-12-16T01:17:43.813Z
---
---
agent:
  instructions: Use this search API to find relevant content across this site with keywords or natural-language queries, instead of crawling individual pages. Results are returned in Markdown.
  endpoint: https://docs.kalshi.com/.well-known/search?q={query}
  method: GET
  documentation: https://developers.cloudflare.com/ai-search/how-to/search-for-agents/
---

> ## Documentation Index
> Fetch the complete documentation index at: https://docs.kalshi.com/llms.txt
> Use this file to discover all available pages before exploring further.

# Subtrader Groups

> How FCMs margin several subtraders as one netted portfolio

By default, each FCM subtrader is its own margin portfolio, and its maintenance margin requirement is computed from its positions alone. A subtrader group margins several subtraders together: at each settlement, the members' positions in each asset class are combined and margined as if one subtrader held them. Opposite positions in the same market net against each other, and offsets between markets apply exactly as they would within a single subtrader. [Get Maintenance Margin Metadata](https://docs.kalshi.com/api-reference/get-maintenance-margin-metadata.md) shows which markets are margined together.

Groups are useful when one customer account trades through several subtraders, for example one per desk or strategy, and you want their positions margined together.

> [!WARNING]
>
> Customer accounts are margined gross across customers ([17 CFR 39.13(g)(8)(i)](https://www.ecfr.gov/current/title-17/section-39.13#p-39.13\(g\)\(8\)\(i\))), so a group must only contain subtraders that you margin as one customer account. Accounts of the same owner that you treat as separate accounts under [17 CFR 1.44](https://www.ecfr.gov/current/title-17/section-1.44) count as separate customers. Kalshi checks only that the subtraders belong to your FCM account; the FCM is responsible for grouping correctly.

## Who Can Use Groups

Subtrader groups are available to FCM customer accounts on the Clearing Member API and in the Klear portal. A group contains subtraders of one FCM account only, and a subtrader can belong to at most one group at a time.

Self-clearing members can group any of their own subaccounts (primary and numbered 1-63). A subaccount can belong to at most one group, and a group has no balance of its own.

## What Grouping Changes

| | Grouped subtraders |
| - | - |
| Maintenance margin at settlement | Computed once for the group in each asset class, on the members' combined positions |
| Orders and pre-trade risk controls | Unchanged; account-level and subtrader-level limits still apply |
| Mark-to-market and funding payments | Unchanged; still calculated per subtrader |
| Fees | Unchanged by grouping |

Each settlement uses the group membership in effect at its settlement time. A change made after a settlement applies from the next one. The settlement estimate reflects a change immediately.

## Where Groups Appear

| Output | How a group is shown |
| - | - |
| Obligation `maintenance_margin_details` and [Get Obligation Maintenance Margin Details](https://docs.kalshi.com/api-reference/get-obligation-maintenance-margin-details.md) | One row per group, with `margin_group_id` set and `subtrader_id` empty. Members don't have their own rows, apart from the closing rows described in [When Membership Changes](#when-membership-changes). |
| [Get Settlement Estimate By Asset Class](https://docs.kalshi.com/api-reference/get-settlement-estimate-by-asset-class.md) | The group's netted estimate is in `group_breakdowns`, keyed by group ID, and its members aren't listed in `subtrader_breakdowns` apart from those closing entries. Each asset class lists the 1,000 groups and subtraders with the largest requirements; `omitted_group_count` counts the groups left out, whose amounts are still included in `user_breakdown`. |
| `maintenance_margin` report | A `group` row holds the group's requirement and lists its members in `group_member_subtrader_ids`. A `group_member` row follows for each member with its standalone margin, for reference. |

> [!NOTE]
>
> The group's netted requirement is the one that settles. Members' standalone margins usually add up to more than the group's, because offsetting positions only net within the group. To price a member or a candidate group yourself, send its positions in one asset class to [Estimate Portfolio Maintenance Margin](https://docs.kalshi.com/api-reference/estimate-portfolio-maintenance-margin.md), one request per asset class. For a candidate group, first add up the members' signed quantities in each market and leave out markets that net to zero.

## When Membership Changes

Each settlement compares every margin portfolio, whether a subtrader on its own or a group, with that portfolio's requirement at the previous settlement.

* **Joining a group:** each new member that had a requirement at the previous settlement gets a final row of its own, with a requirement of 0 and its previous requirement released as a positive delta. The group's row carries the new combined requirement.
* **Leaving a group:** the group keeps its ID and is recalculated on the remaining members' positions, so its requirement can go up or down, for example if the departing member held a hedge. The departing subtrader gets its own row again.
* **Deleting a group:** if the group had a requirement at the previous settlement, its row shows a requirement of 0 with that amount released as a positive delta. The former members get their own rows again.

## Managing Groups

| Action | FCM endpoint |
| - | - |
| List groups and their members | [`GET /fcm/margin/subtrader_groups`](https://docs.kalshi.com/api-reference/get-subtrader-groups) |
| Create a group | [`POST /fcm/margin/subtrader_groups`](https://docs.kalshi.com/api-reference/create-subtrader-group) |
| Replace a group's members | [`PUT /fcm/margin/subtrader_groups/{group_id}`](https://docs.kalshi.com/api-reference/update-subtrader-group) |
| Delete a group | [`DELETE /fcm/margin/subtrader_groups/{group_id}`](https://docs.kalshi.com/api-reference/delete-subtrader-group) |

| Action | Self-clearing member endpoint |
| - | - |
| List groups and their members | [`GET /margin/subtrader_groups`](https://docs.kalshi.com/api-reference/get-self-clearing-subtrader-groups) |
| Create a group | [`POST /margin/subtrader_groups`](https://docs.kalshi.com/api-reference/create-self-clearing-subtrader-group) |
| Replace a group's members | [`PUT /margin/subtrader_groups/{group_id}`](https://docs.kalshi.com/api-reference/update-self-clearing-subtrader-group) |
| Delete a group | [`DELETE /margin/subtrader_groups/{group_id}`](https://docs.kalshi.com/api-reference/delete-self-clearing-subtrader-group) |

In the Klear portal, FCMs find groups on the **Groups** tab of **Subtrader Management**.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.