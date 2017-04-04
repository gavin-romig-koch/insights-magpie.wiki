
This page is to help people who know what Insights is, and would like to try insights-magpie, but need some help with their Ansible-foo.

As with any installation and use of Ansible you will have one _control_ machine, upon which you install Ansible, and one or more _managed nodes_ (that I will call _target_ machines from now on), which are managed by the control machine.  The insights-magpie role runs on the control machine, collects Insights data from one or more target machines, then the data is submitted to the Insights server from the control machine.  

Your target machine(s) will need to be RHEL machines, registered with Red Hat Insights.  They _do not_ need to have Ansible installed.

Your control machine must have Ansible installed, as well as the insights-magpie role installed. Below are instructions for installing both Ansible and insights-magpie.  Your control machine _does not_ need to be a RHEL machine, and _does not_ need to be registered with Insights.

You can use a single machine as both control and target.  If this is the case, you can skip Installing SSH and setting up password-less login.  See special instructions below in "Add your target machines to your inventory"

## Installing SSH

Ansible uses SSH for connecting from the control machine to the target machines.  SSH must be installed on the control machine and all target machines.  It is also recommended that you set up password-less login on all the target machines.

On the control machine you can be logged in as a normal user or as root.  On the In general, Ansible allows you to run as a normal user or as root, but insights-magpie requires root privileges, so you should run as root on the target machines.

On the control machine, as what ever user you intend to run ansible as, run:

    ssh root@target.example.com

If it logs in directly, all is well.   If it asks for the root password, that is ok, but you will need to do an extra step each time you run any ansible command.  Other warnings and errors should be dealt with as appropriate.    


## Installing Ansible

General and Complete installation instructions can be found on the Ansible Web site: [Installing Ansible](http://docs.ansible.com/ansible/intro_installation.html)

But if you are installing on RHEL using EPEL, the following, cribbed from (https://developers.redhat.com/blog/2016/08/15/install-ansible-on-rhel/) and the Ansible site, may be quicker:

##### Set up connection to EPEL (RHEL 6 or RHEL 7):
 
    yum install -y https://dl.fedoraproject.org/pub/epel/epel-release-latest-6.noarch.rpm

    yum install -y https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm

##### Install ansible RPM
    yum install -y ansible

##### Test that ansible works

    ansible --version

##### Add your target machines to your Ansible Inventory
 
Ansible will only allow you to control machines listed in its inventory.  By default that inventory is stored in /etc/ansible/hosts.  For each target machine, execute the following to add it to the inventory (replacing myhost.example.com with the hostname):

    echo "target.example.com ansible_user=root" >>/etc/ansible/hosts

The 'ansible_user=root' is needed if you are running ansible on the control machine as a non-root user.  It tells ansible, when connecting to this machine, log in as "root", rather than logging in as the user running ansible.

If your control and target are the same machine, you can avoid using or setting up ssh with:

    echo "localhost ansible_user=root ansible_connection=local" >>/etc/ansible/hosts

It does not hurt to always put this in your inventory. 

##### Test the connection to the target machines

    ansible target.example.com -m setup

If you did not set up password-less login to target.example.com above, then you will need to add --ask-pass to this command, and enter the password when it asks:

    ansible target.example.com -m setup --ask-pass
  
You will need to add --ask-pass to every ansible or ansible-playbook command.

## Installing and Using the insights-magpie role

The insights-magpie roll is available here [https://galaxy.ansible.com/gavin-romig-koch/insights-magpie/](https://galaxy.ansible.com/gavin-romig-koch/insights-magpie/)

To install the role, run this on your control machine:

    ansible-galaxy install gavin-romig-koch.insights-magpie

The README tab at that URL has documentation and example usage:

  - Cut and paste the example playbook into a file on your control machine.  
  - Create a redhat-portal-creds.yml file with _your_ Red Hat Portal creds in the format specified.
  - The run the 'ansible-playbook' command specified in the example, replacing 'myhost.example.com' with the hostname of your target machine (or a comma separated list of multiple target machines.

The result of running the playbook should be that an Insights data collection is done from each target machine, those results will be submitted to Insights, and the rule hits provided as Ansible facts for that machine along with the reset of the results of submission.

