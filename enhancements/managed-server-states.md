# Managed Server states


| Field | Value |
|-------|-------|
| **Status** | proposed |
| **Author(s)** | @winiciusallan |
| **Created** | 2026-12-02 |
| **Last Updated** | 2026-12-02 |
| **Tracking Issue** | [#1069](https://github.com/k-orc/openstack-resource-controller/issues/1069) |

## Summary

<!--
Provide a 1-2 paragraph overview of your enhancement. This should be
understandable by someone who hasn't read the rest of the document.
What are you proposing and what will it enable?
-->

Currently, there is no way to manage ORC Server states, that is, a
user can not move an instance between states (e.g. from `ACTIVE` to
`SHUTOFF`) by using the ORC API. This enhancement proposes the
introduction of this management, as well as how we should handle those
transitions and how to reflect the changes to the end users.

## Motivation

<!--
Why is this change needed? What problem does it solve? Who is affected?
Include links to issues, discussions, or user feedback that motivated this
proposal if available.
-->

In all kind of clouds, common operations involve changing
instances states, like shutting off or rebooting, for many different
reasons, to just turn off a no longer used VM or to pause the instance
in a certain state.

Currently, ORC users can't perform any of these on their managed
Servers.

## Goals

<!--
List the specific objectives of this enhancement. What will be true when
this is complete? Be specific and measurable where possible.
-->

- Manage ORC Servers state using the same Server API

## Non-Goals

<!--
What is explicitly out of scope for this enhancement? Listing non-goals helps
focus discussion and prevents scope creep.
-->

- Recover an instance from an `ERROR` state
* A new Kind and/or controller to manage that
* Resize the instance (although this might be supportable in the future)

## Proposal

<!--
Describe your proposed solution in detail. This should include:

- How the feature will work from a user's perspective
- Any new APIs, fields, or resources being introduced
- How it integrates with existing functionality

Include code examples, API snippets, or diagrams where helpful.
-->

The proposal is to use the existing Server CRD and its controller to
manage those states.

We'd add a new field to the `ServerResourceSpec` struct:

```go

type ServerState string

const (
    ServerStateActive ServerState = "ACTIVE",
)


type ServerResourceSpec struct {
    // +kubebuilder:default:="ACTIVE"
    // +optional
    State ServerState `json:"state,omitempty"`

    ...
}
```

It's an optional and mutable field, defaulting to `ACTIVE`, which is the current behavior.

## Risks and Edge Cases

<!--
Think critically about what could go wrong or what corner cases exist.
Consider:

- API compatibility: Will this break existing users?
- Security: Are there any security implications?
- Performance: Could this impact controller performance at scale?
- Error handling: What happens when things fail?
- Upgrade/downgrade: How does this affect users upgrading or downgrading ORC?
- OpenStack compatibility: Does this work across different OpenStack versions?
- Interaction with other features: Could this conflict with existing behavior?

For each risk identified, describe how it will be mitigated.
-->

## Alternatives Considered

<!--
What other approaches did you consider? Why were they rejected?
This demonstrates due diligence and helps reviewers understand the design space.
-->

## Implementation History

<!--
Track major milestones here. Keep it lightweight.

- YYYY-MM-DD: Enhancement proposed
- YYYY-MM-DD: Implementation started
- YYYY-MM-DD: Implemented in vX.Y.Z
-->

- YYYY-MM-DD: Enhancement proposed

## References

[1] https://docs.openstack.org/nova/latest/reference/vm-states.html
