
If you know what Red Hat Insights is and want to try out insights-magpie, but need some help with Ansible.





The insights-magpie role is run on a control machine, and collects Insights data from one or more target machines.
 

## Installing Ansible

As with any installation and use of Ansible you will have one _control_ machine, upon which you install Ansible, and one or more _managed nodes_ (that I will call _target_ machines from now on), upon which you _do not_ have to install Ansible, but are managed by Ansible on the control machine.  

The insights-magpie role is run on a control machine, and collects Insights data from one or more target machines.
 

### Via Yum/DNF and EPEL on RHEL

  (Cribbed from https://developers.redhat.com/blog/2016/08/15/install-ansible-on-rhel/)

    yum install -y https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm
    yum install -y ansible
    ansible --version

### General Installation instructions

  [Installing Ansible](http://docs.ansible.com/ansible/intro_installation.html)

## Installing and Using insights-magpie

The insights-magpie roll is available here [https://galaxy.ansible.com/gavin-romig-koch/insights-magpie/](https://galaxy.ansible.com/gavin-romig-koch/insights-magpie/)

To install the role, run this on your control machine:

    ansible-galaxy install gavin-romig-koch.insights-magpie

The README tab at that URL has documentation and example usage.

