
The insights-magpie roll and the module and plugin it contains will collect and submit Insights data to Red Hat Insights.  It replaces the functionality of the current Insights data collector, redhat-access-insights.

If you know what Red Hat Insights is and want to try out insights-magpie, but need some help with Ansible.

As with any installation and use of Ansible you will have one _control_ machine, upon which you install Ansible, and one or more _managed nodes_ (that I will call _target_ machines from now on), which are managed by the control machine.  The insights-magpie role is run on a control machine, collects Insights data from one or more target machines, the data is submitted to the Insights server from the control machine.  

Your target machine(s) will need to be RHEL machines registered with Red Hat Insights.  They _do not_ need to have Ansible installed.

Your control machine must have Ansible installed, as well as the insights-magpie role installed.

You can use a single machine as both control and target.

## Installing Ansible

### Via Yum/DNF and EPEL on RHEL

  (Cribbed from https://developers.redhat.com/blog/2016/08/15/install-ansible-on-rhel/)

    yum install -y https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm
    yum install -y ansible
    ansible --version

### General Installation instructions

  [Installing Ansible](http://docs.ansible.com/ansible/intro_installation.html)

## Installing and Using the insights-magpie role

The insights-magpie roll is available here [https://galaxy.ansible.com/gavin-romig-koch/insights-magpie/](https://galaxy.ansible.com/gavin-romig-koch/insights-magpie/)

To install the role, run this on your control machine:

    ansible-galaxy install gavin-romig-koch.insights-magpie

The README tab at that URL has documentation and example usage.  Cut and paste the example playbook into a file on your control machine.  Create a redhat-portal-creds.yml file with _your_ Red Hat Portal creds in the format specified.  The run the 'ansible-playbook' command specified in the example, replacing 'myhost.example.com' with the hostname of your target machine (or a comma separated list of multiple target machines.

The result of running the playbook should be that an Insights data collection is done from each target machine, those results will be submitted to Insights, and the rule hits provided as Ansible facts for that machine along with the reset of the results of submission.

