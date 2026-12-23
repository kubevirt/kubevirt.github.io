---
layout: post
author: Sudharsan Omprakash
title: "Why Can't My VM Reach the Network? Tracing KubeVirt VM Networking Layer by Layer"
description: "A read-only kubectl plugin that lines up the VMI, the virt-launcher pod, its network attachments, the NetworkAttachmentDefinition and the node's bridges, OVS ports, VLAN tags and bonds, and says which layer disagrees. Plus what testing it on a real KubeVirt lab taught me."
navbar_active: Blogs
category: news
tags:
  [
    "kubevirt",
    "kubernetes",
    "networking",
    "multus",
    "ovs",
    "vlan",
    "kernel",
    "troubleshooting",
  ]
comments: true
pub-date: December 2
pub-year: 2026
---

A VM on a secondary network boots, the guest looks fine, and nothing can reach it. Anyone who has run KubeVirt VMs on VLAN networks has had this afternoon. The answer is usually somewhere along a long path, and the evidence for each hop lives in a different place.

This post introduces `kubectl netdoctor`, an open source kubectl plugin I wrote to walk that path for one VM and point at the layer that disagrees. It also covers what happened when I tested it against a real KubeVirt lab, because the lab found bugs that no unit test did.

## The path a VM's packets take

For a VM with a bridge-bound secondary network, a packet leaving the guest kernel's network stack crosses these devices before it reaches the physical network:

```text
guest vNIC (driver) -> binding in the virt-launcher pod's network namespace (tap device, bridge)
  -> pod interface (for example pod1234) -> veth pair
  -> Linux bridge or OVS bridge on the node -> host uplink / bond (VLAN) -> physical switch
```

Multus and the CNI plugin are not on that path. They are the control plane: when the virt-launcher pod starts, they create the pod interface, the `veth` pair and the bridge port, and set the VLAN. Most of what goes wrong is that one of those steps did not happen, or did not do what the NetworkAttachmentDefinition asked.

When it breaks, the clues are scattered:

- **The VMI status:** much of what is needed is already here. For each interface it lists the interface name, the pod interface name, the IP and MAC addresses, and `infoSource`, which shows whether Multus reported the interface (`multus-status`) and whether the guest agent did.
- **The virt-launcher pod:** the `Multus` annotations that say what was requested and what the CNI actually attached.
- **The NetworkAttachmentDefinition:** the bridge, VLAN, trunks, MTU and IPAM it declares.
- **The node:** whether that bridge exists, whether the OVS port really carries that tag, whether the node's upstream interface trunks the VLAN and whether every bond member is up.

None of these is hard to read. The hard part is reading all of them, for the right VM, on the right node, and noticing the one line that does not match.

## What `netdoctor` does

`netdoctor` collects that evidence and correlates it per VM network. It works at three levels, and each one is opt-in beyond the first:

| Level          | What it reads                                                                                    | How it runs                                              |
| -------------- | ------------------------------------------------------------------------------------------------ | -------------------------------------------------------- |
| Kubernetes API | VM, VMI, virt-launcher pod, `Multus` annotations, NetworkAttachmentDefinition objects            | Always; read-only, uses your `kubeconfig`                |
| Host snapshot  | Bridges and their VLAN tables, OVS ports and tags, bonds and `LACP`, routes                      | An operator runs `host collect` on the node              |
| Kernel trace   | Drops with kernel drop reasons, `TCP` events, per-interface packet counts, vCPU scheduling delay | An operator runs `host trace` on the node (`eBPF`, root) |

It never deploys anything into the cluster and never sends traffic. Host commands are run by an operator on the node, and their output files are passed back to the cluster commands.

## An example

Here is `diagnose` on a VM whose OVS secondary network is declared on VLAN 200. This output is from the project's test suite, using a synthetic cluster fixture, so the names and addresses are made up:

```text
$ kubectl netdoctor diagnose vm/db-03 -n demo --host-snapshot worker-2.json
...
HOST PATH (snapshot of node worker-2, collected 2026-01-01T00:00:00Z)
  data  [OVS br-data: Found]
    device: type ovs-bridge  state up  mtu 9000  1 flows
    pod port: veth3e9a1c7b on br-data  tag 201  (external_ids contPodUid+contIface)
    uplink: bond1 (ovs-bond, trunk 200,300)

FINDINGS (1): 1 error(s), 0 warning(s), 0 info
  ERROR   VLAN_MISMATCH [Confirmed] Node worker-2 (host snapshot)
          OVS port veth3e9a1c7b of network "data" has tag 201
          - port vlan_mode access, tag 201
          expected: tag 200 (NAD configuration)
          next: The port was configured differently than the NAD declares;
                restart the VM to re-create the attachment and check OVS CNI logs.

Connectivity: NOT TESTED. Read-only Kubernetes API inspection plus a host snapshot ...
```

The VM's OVS port was found by its pod UID and interface in the OVS `external_ids`, not by guessing from names. Its tag (201) was compared with what the NAD declares (200).

Every finding follows the same shape:

- **What is wrong**, with the evidence lines that show it.
- **How certain that is:** Confirmed, Suspected or Unavailable.
- **What was expected**, and where that expectation came from.
- **What to check next.**

The last line matters as much as the finding. A matching configuration does not prove that packets flow, so the report says what was and was not observed rather than calling the VM healthy.

Other checks follow the same pattern:

- A missing NAD.
- A bridge whose upstream interface does not carry the VM's VLAN.
- VLAN filtering turned off on a Linux bridge.
- A host bridge that is down.
- A detached bond member.
- An MTU the host path cannot carry.

Often, though, the cause is IPAM: an exhausted or wrongly configured address range, or a guest that does not use the address the CNI assigned. `netdoctor` shows the IPAM configuration the NetworkAttachmentDefinition declares next to the addresses the VMI and `Multus` report, and flags a destination that no declared address range or route covers. It does not inspect the IPAM plugin's own state, such as a `whereabouts` pool.

## Kernel evidence, and noisy neighbors

Configuration can be right while traffic still dies. For that, `kubectl netdoctor trace vm/NAME` writes a plan, and `kubectl-netdoctor host trace --plan plan.json` runs a bounded `eBPF` trace on the VM's node. It hooks only passive kernel trace points, so it cannot modify or drop packets. It finds the virt-launcher pod's network namespace from the kubelet's pod cgroup and attributes each event:

- **`DirectlyAttributed`:** seen on an interface inside the launcher pod.
- **Correlated:** matched an address that belongs only to this VM.
- **Ambiguous:** matched only shared addresses, such as the masquerade range.

`diagnose --trace` then counts only the events that belong to the VM.

The newest piece covers a problem that looks like networking but is not. A VM can be slow because its vCPU threads (`CPU n/KVM`) or its vhost-net workers wait for a CPU while other pods run. Inspired by Netflix's write-up on noisy-neighbor detection with `eBPF`, the tracer measures how long those threads wait in the run queue. It also records which cgroup took the CPU, so the report can name the pod that preempted the VM.

## Testing on a real KubeVirt lab

Unit tests and fixtures only prove that the tool agrees with my understanding of the system. To check that understanding, I built a disposable single-node lab:

- **Cluster:** kubeadm on a cloud VM with nested virtualization, running KubeVirt v1.10 with `Multus`, the Linux bridge CNI and OVS CNI.
- **Network:** a network namespace standing in for the physical switch, plus a bonded VLAN trunk.
- **Workloads:** three VMs (masquerade, Linux bridge on VLAN 100, OVS on VLAN 200) and app pods on both VLAN networks.

A test runner breaks the lab on purpose, scenario by scenario, checks that the expected finding appears, then repairs the fault and confirms the baseline is clean again. The scripts are in the repository under `hack/lab`.

The latest run passed **46 of 46 checks across 12 scenarios**. Getting there taught me two things worth sharing:

- **The host's own tools can fail in odd ways.** On the lab node, `ip -j -d link show` (`iproute2` 6.1.0) crashed with a segmentation fault. Reading one interface at a time worked fine. The first version of the collector treated that crash as "no interfaces", so every bridge, bond, VLAN and MTU check silently turned into "could not be checked". Now the collector falls back to reading details per interface and flags any interface it still cannot read, instead of guessing.
- **A test can be wrong in a way that looks like a product bug.** My first noisy-neighbor test used a CPU-burning pod with no CPU request. That makes it a `BestEffort` pod with the minimum CPU weight, so the scheduler kept favoring the VM, and the burner never showed up as a preemptor. With a CPU request (`Burstable`, like most real workloads), the burner was named as a preemptor of the VM's threads. The VM's vCPU p99 run-queue wait rose to at most 8 ms, from at most 2 ms with the `BestEffort` burner. The tracer reports log2 buckets, so these are upper bounds. Tracing cost about 0.7% of one core on that deliberately overloaded node.

Both are small, but both would have shipped without a real cluster.

## Limits

To be clear about what `netdoctor` does not do:

- **Not observed:** the guest OS and the physical switch.
- **Connectivity is never tested;** no command sends traffic.
- **Experimental:** the host snapshot and kernel tracer.
- **Host-level checks** cover Linux bridge and OVS, validated in the lab, plus `macvlan/ipvlan`, tested only against synthetic fixtures so far. `OVN-Kubernetes` and `Kube-OVN` are designed but not implemented. Calico, Cilium and Flannel get a route view only.
- **Not yet tested:** live migration and two-node clusters.

## Try it

Release binaries for Linux, macOS and Windows are on the project's GitHub releases page, and a krew submission is in review:

```bash
kubectl netdoctor diagnose vm/my-vm -n my-namespace

# on the VM's node, for the host-level checks:
sudo kubectl-netdoctor host collect -f node.json
# back on your workstation:
kubectl netdoctor diagnose vm/my-vm -n my-namespace --host-snapshot node.json
```

## Wrapping up

KubeVirt makes VMs first-class Kubernetes citizens. Troubleshooting their networking still means reading several systems at once, and I hope this makes that a bit faster.

The project is young, and the most useful thing right now is real-world feedback:

- Run it against a VM whose networking you understand well, and tell me where the findings are wrong or missing.
- Bring network setups the lab does not cover: other CNI plugins, `SR-IOV`, multi-node, live migration.
- Issues and pull requests are welcome at [the project repository](https://github.com/sudharsanomprakash/kubevirt-netdoctor).

`kubevirt-netdoctor` is an independent community project. It is not affiliated with or endorsed by the KubeVirt project, the CNCF or my employer.
