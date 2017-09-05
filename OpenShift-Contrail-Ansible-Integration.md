# OpenShift Enterprise 3.6 

## Install OpenShift

* Register all nodes in cluster using Red Hat Subscription Manager (RHSM)
      
       (all-nodes)# subscription-manager register --username <username> --password <password> --force

* List the available subscriptions

subscription-manager list --available --matches '*OpenShift*'
* subscription-manager attach --pool=<pool-ID>
subscription-manager repos --disable="*"

subscription-manager repos \
    --enable="rhel-7-server-rpms" \
    --enable="rhel-7-server-extras-rpms" \
    --enable="rhel-7-server-ose-3.6-rpms" \
    --enable="rhel-7-fast-datapath-rpms"

yum install wget git net-tools bind-utils iptables-services bridge-utils bash-completion kexec-tools sos psacct -y
yum update -y
yum install atomic-openshift-utils -y
yum install atomic-openshift-excluder atomic-openshift-docker-excluder -y
atomic-openshift-excluder unexclude -y


