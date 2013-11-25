#Create Amazon Web Services (AWS) Account#

``http://aws.amazon.com``

#Install StarCluster#

Detailed instructions (including video tutorial) for installing and configuring StarCluster can be found at the [StarCluster](http://star.mit.edu/cluster/index.html) website.


Installing latest stable release:

``sudo pip install StarCluster``



To install the latest development version:

``wget https://github.com/jtriley/StarCluster/archive/develop.zip``

``unzip StarCluster-develop.zip``

``cd ./StarCluster-develop/``

``sudo python setup.py install``


The following packages are optional and used for generating resource load plots when running load balancing. (Experimental)

``sudo pip install matplotlib``

``sudo pip install numpy``



#Configuration#

``mkdir ~/.starcluster``


Use the config file template found here.  Download and copy to

``cd ~/.starcluster``
``wget https://raw.github.com/jkaralius/SMRTCluster/master/config``


##Edit `config` with AWS Profile Settings##

You will need the following security credentials:

* AWS Access Key ID
* AWS Secret Access key
* AWS User Name


If you must retrieve existing secret access keys:
Go to the legacy [Security Credentials](https://portal.aws.amazon.com/gp/aws/securityCredentials) page and then save your keys in a secure location. The legacy Security Credentials page will be removed in the near future.

For more information on AWS Security Credentials, see

#Launch Starcluster#

``starcluster start smrtclust``


#Download SMRT Analysis#
``http://pacbiodevnet.com``

Switch to smrtanalysis user:
``su smrtanalysis``

Define $SMRT_ROOT
``SMRT_ROOT=/mnt/ebs/pacbio/``

cd into $SMRT_ROOT
``cd $SMRT_ROOT``

Run SMRT Analysis installation program.
``bash ./smrtanalysis-2.2.0.current_Ubuntu-12.04.run --no-extract``

Log out of smrtanalysis profile.
``exit``

You should be back at root user

Start `tomcat` and `kodos` daemons

``/etc/init.d/tomcatd start``

``/etc/init.d/kodosd start``

SMRT Portal should be running and accessible at the Public DNS for the `master` node.

The Public DNS can be found by running
``starcluster listclusters``
or through the EC2 dashboard (https://console.aws.amazon.com/ec2)

http://<Public IP>:8080


##Terminate Cluster##

``starcluster terminate smrtclust``
