# OpenShift Enterprise 3.6 

## Host Registration

* Register all nodes in cluster using Red Hat Subscription Manager (RHSM)
      
       (all-nodes)# subscription-manager register --username <username> --password <password> --force

* List the available subscriptions

       (all-nodes)# subscription-manager list --available --matches '*OpenShift*'

* From the previous command, find the pool ID for OpenShift Container Platform subscription & attach it

       (all-nodes)# subscription-manager attach --pool=<pool-ID>

* Disable all yum respositories

       (all-nodes)# subscription-manager repos --disable="*"

* Enable only the repositories required by OpenShift Container Platform 3.6

       (all-nodes)# subscription-manager repos \
                       --enable="rhel-7-server-rpms" \
                       --enable="rhel-7-server-extras-rpms" \
                       --enable="rhel-7-server-ose-3.6-rpms" \
                       --enable="rhel-7-fast-datapath-rpms"


## Installing Base packages

* Install the base packages

       (all-nodes)# yum install wget git net-tools bind-utils iptables-services bridge-utils bash-completion kexec-tools sos psacct -y

* Update the system to the latest packages

       (all-nodes)# yum update -y

* Install the following package, which provides OpenShift Container Platform utilities

       (all-nodes)# yum install atomic-openshift-utils -y

* Install atomic-openshift and docker packages

       (all-nodes)# yum install atomic-openshift-excluder atomic-openshift-docker-excluder -y

* Remove the atomic-openshift packages from the list for the duration of the installation 

       (all-nodes)# atomic-openshift-excluder unexclude -y

* Enforce SELinux security policy

       (all-nodes)# vi /etc/selinux/config

                 SELINUX=enforcing

* Add a static entry for master/slaves in /etc/hosts

       (all-nodes)# vi /etc/hosts
                 
                 10.87.64.149 master.test.net master
                 10.87.64.150 slave.test.net  slave

* Add

## Install OpenShift with Contrail Networking

