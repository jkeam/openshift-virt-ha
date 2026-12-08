# OpenShift Virtualization High Availability

Sample of how to configure high availability for VMs when a node does.


## Prerequisites

1. Install `Node Health Check Operator` into `openshift-workload-availability` namespace
2. Install `Self Node Remediation Operator` into `openshift-workload-availability` namespace

## Self Node Remediation Template

```shell
oc apply -f ./snr.yaml
```

## Node Health Check

```shell
oc apply -f ./nhc.yaml
```

## Self Node Remediation Config

```shell
# set safe to reboot and disable watchdog if in RHPDS (demo.redhat.com)
#  skip this step if real environment
oc patch selfnoderemediationconfig self-node-remediation-config \
  -n openshift-workload-availability \
  --type=merge \
  -p '{"spec":{"watchdogFilePath":"/dev/watchdog-disabled","safeTimeToAssumeNodeRebootedSeconds":180}}'
```

## Setup Test

```shell
# label the node you will kill
oc label node <node-name> willdie=yes

# create vm
oc new-project vms
oc apply -f ./vm.yaml
```

## Test

```shell
# simulate node failure
oc debug node/<node-name> -- chroot /host systemctl stop kubelet
```

## Cleanup

```shell
# depending on the order of deletion of the NodeHealthCheck resource and SelfNodeRemediation
#  (SNR needs to be deleted first), we could have an orphaned taint,
#  but easy enough for us to delete it ourselves
oc adm taint nodes <node-name> node.kubernetes.io/out-of-service-
```
