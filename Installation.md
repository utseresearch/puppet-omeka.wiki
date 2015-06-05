log into Nectar

( See http://support.rc.nectar.org.au/docs/launching-123 for guidance )

create keypair

install nectar image of centos 6.5

assign keypair

apply ssh and http security policies, remove "default"

fire it up, log in

\# yum update

\# cat /etc/redhat-release 

should give you OS version 6.6

\# vi /etc/hostname

set a fully qualified domain name here (which contains a top-level domain e.g. omeka-test.mydomain.org or omeka-dev.localdomain) and either in /etc/hosts or a DNS A record

\# hostname -F /etc/hostname

\# yum install epel-release
\# yum install puppet

\# yum install git

\# cd /etc/puppet

\# git clone https://github.com/utseresearch/puppet-omeka.git

\# mv puppet-omeka omeka

\# vi /etc/puppet/omeka-setup.pp

and sub in your desired passwords and hostname, with 

    class { 'omeka':
        omeka_hostname   => 'omeka-test.mydomain.org',
        mysql_root       => 'anexamplerootpassword',
        omekadb_password => 'anomekauserdbpassword'
    }

You can have solr skipped with:

`solrsearch => false`

```
puppet module install puppetlabs/stdlib

puppet module install puppetlabs-mysql

puppet module install puppetlabs-apache

puppet module install spiette-selinux

puppet module install camptocamp-archive

puppet module install puppetlabs-tomcat

puppet apply /etc/puppet/omeka-setup.pp

```

At this stage, omeka should be installed at /var/www/html/omeka-2.x/

You can install plugins at will from official downloads or our git repos into the plugins/ directory.