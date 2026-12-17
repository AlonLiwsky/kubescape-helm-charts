# Sandbox policy node status cleanup RBAC

node-agent writes one `SandboxPolicyNodeStatus` report per policy and node.
The report's only owner reference is its policy, so Kubernetes garbage
collection removes it only with the policy. When a node is removed, its agent
is gone too, and its reports stayed forever.

node-agent now removes them itself. One agent, elected by the Lease
`kubescape-sandboxpolicy-nodestatus-gc` in the chart namespace, lists the Nodes
and the reports and deletes each report whose `spec.nodeRef` (name and UID) is
gone. See `docs/features/sandbox-policy.md` in kubescape/node-agent ("Health").

The chart grants, when `capabilities.sandboxSeccomp` is `enable` or
`nodeAgent.sandboxPolicy.enabled` is true:

- `list` and `delete` on `sandboxpolicynodestatuses`, next to the existing
  `get` and `create` (`templates/node-agent/clusterrole.yaml`).
- A Role and RoleBinding `<nodeAgent.name>-sandboxpolicy-nodestatus-gc`:
  `get` and `update` on that one Lease, and `create` on leases (Kubernetes RBAC
  cannot restrict `create` by name). It is the same shape as the host-data
  cleanup Role (`hostdata-gc-role.yaml`).

An agent release without the cleanup ignores these grants. An agent with the
cleanup and an older chart (no `list`) logs one warning, does not clean up, and
checks the grant again every 10 minutes.

Tests: `tests/sandbox_policy_nodestatus_gc_test.yaml`.
