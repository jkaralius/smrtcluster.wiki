#Create Amazon Web Services (AWS) Account#

Go to [Amazon Web Services](http://aws.amazon.com) to set up or access an account.

[AWS Documentation](http://aws.amazon.com/documentation/) provides the most up-to-date information for using AWS.

Account security credentials (AWS Access Key ID, AWS Secret Access Key, and AWS User Name) will be needed for SMRTCluster configuration, so be sure to record these and store in secure location.

##Install StarCluster##

Detailed instructions (including video tutorial) for installing and configuring StarCluster can be found at the [StarCluster](http://star.mit.edu/cluster/index.html) website.


###Installing latest stable release:###

    localuser@localhost:~$ sudo pip install StarCluster


###To install the latest development version:###

The development version was used in this tutorial to take advantage of the latest bugfixes including support for the new C3 compute-optimized EC2 instances.

####Download ZIP file####

    localuser@localhost:~$ wget https://github.com/jtriley/StarCluster/archive/develop.zip
    --2013-11-26 11:06:51--  https://github.com/jtriley/StarCluster/archive/develop.zip
    Resolving github.com (github.com)... 192.30.252.130
    Connecting to github.com (github.com)|192.30.252.130|:443... connected.
    HTTP request sent, awaiting response... 302 Found
    Location: https://codeload.github.com/jtriley/StarCluster/zip/develop [following]
    --2013-11-26 11:06:51--  https://codeload.github.com/jtriley/StarCluster/zip/develop
    Resolving codeload.github.com (codeload.github.com)... 192.30.252.146
    Connecting to codeload.github.com (codeload.github.com)|192.30.252.146|:443... connected.
    HTTP request sent, awaiting response... 200 OK
    Length: unspecified [application/zip]
    Saving to: `develop.zip'
    
    [          <=>                                                                  ] 2,476,126   1022K/s   in 2.4s
    
    2013-11-26 11:06:55 (1022 KB/s) - `develop.zip' saved [2476126]
    
    localuser@localhost:~$


####Unzip file####
    localuser@localhost:~$ unzip ./develop.zip
    Archive:  ./develop.zip
    613822af404f77496996a556d0d298e78900e62c
       creating: StarCluster-develop/
      inflating: StarCluster-develop/.gitignore
      inflating: StarCluster-develop/.travis.yml
      inflating: StarCluster-develop/COPYING
      inflating: StarCluster-develop/COPYING.LESSER
      inflating: StarCluster-develop/Changelog
      inflating: StarCluster-develop/MANIFEST.in
    .
    .
    .
    finishing deferred symbolic links:
      StarCluster-develop/docs/sphinx/changelog.rst -> ../../Changelog
    localuser@localhost:~$


####Install StarCluster####

    localuser@localhost:~$ cd ./StarCluster-develop/
    localuser@localhost:~/StarCluster-develop$ sudo python setup.py install
    [sudo] password for localuser:
    running install
    .
    .
    .
    Using /usr/local/lib/python2.7/dist-packages
    Finished processing dependencies for StarCluster==0.9999
    localuser@localhost:~/StarCluster-develop$



The following packages are optional and used for generating resource load plots when running load balancing. (EXPERIMENTAL)

    localuser@localhost:~/StarCluster-develop$ sudo pip install matplotlib
    localuser@localhost:~/StarCluster-develop$ sudo pip install numpy


##Cluster Configuration##

####Start `starcluster` and create default files:####

    $ starcluster help
    StarCluster - (http://star.mit.edu/cluster) (v. 0.9999)
    Software Tools for Academics and Researchers (STAR)
    Please submit bug reports to starcluster@mit.edu
    
    !!! ERROR - config file /home/jkaralius/.starcluster/config does not exist
    
    Options:
    --------
    [1] Show the StarCluster config template
    [2] Write config template to /home/jkaralius/.starcluster/config
    [q] Quit
    
    Please enter your selection: 2
    
    >>> Config template written to /home/jkaralius/.starcluster/config
    >>> Please customize the config template
    

Use the config file template found [here](https://raw.github.com/jkaralius/SMRTCluster/master/config).

    $ cd ~/.starcluster
    $ wget https://raw.github.com/jkaralius/SMRTCluster/master/config


##Edit `config` with AWS Profile Settings##

You will need the following security credentials:

* AWS Access Key ID
* AWS Secret Access key
* AWS User Name


**If you must retrieve existing secret access keys:**
Go to the legacy [Security Credentials](https://portal.aws.amazon.com/gp/aws/securityCredentials) page and then save your keys in a secure location. The legacy Security Credentials page will be removed in the near future.

For more information on AWS Security Credentials, see (http://aws.amazon.com/documentation/iam/)

**SMRTCluster AMI is currently set to private**


###Defining EC2 Keypairs###

See ``starcluster createkey --help`` for instructions on how to create a new keypair.


#Launch StarCluster#

``starcluster start smrtclust``

The startup process will take a few minutes, can vary between 4-8 minutes for a 6-node cluster.


#Set up SMRT Analysis on New Cluster#

Log into _master_ node using the _starcluster_ command:

``starcluster sshmaster smrtclust``



Switch to _smrtanalysis_ user:

``root@master:~# su smrtanalysis``

Define $SMRT_ROOT

``smrtanalysis@master:/root$ SMRT_ROOT=/mnt/ebs/pacbio/``

cd into $SMRT_ROOT

``smrtanalysis@master:/root$ cd $SMRT_ROOT``


Download the latest SMRT Analysis executable from [PacBio DevNet](http://pacbiodevnet.com)

``smrtanalysis@master:/mnt/ebs/pacbio$ wget http://files.pacb.com/software/smrtanalysis/2.1.1/smrtanalysis-2.1.1-ubuntu-12.04.run``


Run SMRT Analysis installation program.

``smrtanalysis@master:/mnt/ebs/pacbio$ bash ./smrtanalysis-2.1.1.-ubuntu-12.04.run``


(Example output from installation script)[[smrtanalysis 2.2_installation_output]]


####Exit out of _smrtanalysis_ profile.####

    smrtanalysis@master:/mnt/ebs/pacbio$ exit
    exit
    root@master:~#


You should be back at _root_ user.

####Start `tomcat` and `kodos` daemons as _root_####
    root@master:~# /etc/init.d/tomcatd start
    Using CATALINA_BASE:   /mnt/ebs/pacbio/smrtanalysis/install/smrtanalysis-2.2.0.129345/redist/tomcat
    Using CATALINA_HOME:   /mnt/ebs/pacbio/smrtanalysis/install/smrtanalysis-2.2.0.129345/redist/tomcat
    Using CATALINA_TMPDIR: /mnt/ebs/pacbio/smrtanalysis/install/smrtanalysis-2.2.0.129345/redist/tomcat/temp
    Using JRE_HOME:        /mnt/ebs/pacbio/smrtanalysis/install/smrtanalysis-2.2.0.129345/redist/java
    Using CLASSPATH:       /mnt/ebs/pacbio/smrtanalysis/install/smrtanalysis-2.2.0.129345/redist/tomcat/bin/bootstrap.jar:/mnt/ebs/pacbio/smrtanalysis/install/smrtanalysis-2.2.0.129345/redist/tomcat/bin/tomcat-juli.jar

    root@master:~# /etc/init.d/kodosd start
     * starting Kodos Secondary Auto-Analysis Daemon
    root@master:~#

SMRT Portal should be running and accessible at the Public DNS for the _master_ node.

The Public DNS can be found by running
``starcluster listclusters``
or through the [EC2 dashboard](https://console.aws.amazon.com/ec2)

Example:
(http://ec2-54-242-187-140.compute-1.amazonaws.com:8080)

#Terminating Cluster#


``starcluster terminate smrtclust``