#Create Amazon Web Services (AWS) Account#

Go to [Amazon Web Services](http://aws.amazon.com) to set up or access an account.

[AWS Documentation](http://aws.amazon.com/documentation/) provides the most up-to-date information for using AWS.

Account security credentials (AWS Access Key ID, AWS Secret Access Key, and AWS User Name) will be needed for SMRTCluster configuration, so be sure to record these and store in secure location.

#Install StarCluster#

Detailed instructions (including video tutorial) for installing and configuring StarCluster can be found at the [StarCluster](http://star.mit.edu/cluster/index.html) website.


Installing latest stable release:

``sudo pip install StarCluster``



To install the latest development version:

``wget https://github.com/jtriley/StarCluster/archive/develop.zip``

``unzip StarCluster-develop.zip``

``cd ./StarCluster-develop/``

``sudo python setup.py install``


The following packages are optional and used for generating resource load plots when running load balancing. (EXPERIMENTAL)

``sudo pip install matplotlib``

``sudo pip install numpy``



#Configuration#

``mkdir ~/.starcluster``

Use the config file template found [here](https://raw.github.com/jkaralius/SMRTCluster/master/config).

``cd ~/.starcluster``

``wget https://raw.github.com/jkaralius/SMRTCluster/master/config``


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


###Start `tomcat` and `kodos` daemons as _root_###

Log out of smrtanalysis profile.

``exit``

You should be back at root user.

``/etc/init.d/tomcatd start``

``/etc/init.d/kodosd start``

SMRT Portal should be running and accessible at the Public DNS for the `master` node.

The Public DNS can be found by running
``starcluster listclusters``
or through the EC2 dashboard (https://console.aws.amazon.com/ec2)

http://<Public IP>:8080


##Terminate Cluster##

``starcluster terminate smrtclust``