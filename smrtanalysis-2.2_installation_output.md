smrtanalysis@master:/mnt/ebs/pacbio$ bash ./smrtanalysis-2.2.0.current_Ubuntu-12.04.run
Starting smrtanalysis-2.2.0.129345 self-extraction...
Removing existing install directory (./smrtanalysis/install/smrtanalysis-2.2.0.129345)...
Creating install directory (./smrtanalysis/install/smrtanalysis-2.2.0.129345)...
Extracting smrtanalysis-2.2.0.129345...
Invoking smrtanalysis-2.2.0.129345 installer...
                          Welcome to the
             Pacific Biosciences SMRTAnalysis Installer
                   (smrtanalysis-2.2.0.129345)

----- Part 1 of 7: SMRT Analysis User ----

We recommend running this script as a designated SMRT Analysis user
(e.g. smrtanalysis) who will own all smrtpipe jobs and daemon
processes.

Current user is 'smrtanalysis' (primary group: smrtanalysis)

Use the 'smrtanalysis' as the SMRT Analysis user? [Y/n]: y

----- Part 2 of 7: System Prerequisite Check -----

Checking various hardware, OS and software related prerequisites...

    LOCALE CHECK: en_US.UTF-8
        --> OK: This is an English-language system.
    OS CHECK: Ubuntu 12.04.3 LTS
        --> WARNING: Unsupported Ubuntu version.
    Checking preqeuisite OS packages...
        --> OK: Found mysql-server
        --> OK: Found libxml-parser-perl
        --> OK: Found liblapack3gf
        --> OK: Found libssl0.9.8
    CPU COUNT: 8
        --> OK: You have at 8 CPUs on this server (required: 8).
    MEM CHECK: Total Memory is 6948 bytes.
        --> WARNING: You have 868MB per CPU (required: 1800)

The following warnings were detected in checking system prerequisites:

        --> WARNING: Unsupported Ubuntu version.
        --> WARNING: You have 868MB per CPU (required: 1800)

Some of these warnings may not be critical, but may affect performance.
Abort the installation? [Y/n]: n

----- Part 3 of 7: SMRT Portal DNS -----

The DNS name of the SMRT Analysis host server is used for creating URLs
to access SMRT Portal (e.g. http://myhostname:8080/smrtportal).
The name must resolve in the Domain Name System (DNS) for proper
functionality.  If there is no valid DNS name, then an IP address
should be used.

The following hostnames and IP addresses are recognized by DNS:

Detecting DNS names...
Pick an option
   1) 10.70.191.2 (eth0)
   2) Specify an alternate DNS name
Choice [1]:
Using selected dnsname: 10.70.191.2

----- Part 4 of 7: SMRT Portal Webserver  ----

SMRT Portal runs a Tomcat webserver which relies on access through
a main port and a shutdown port.  For proper operation, these
ports cannot be used for listening by any other processes.  Select
port numbers which do not conflict with other programs.

Enter the 'main' port for the SMRT Analysis Tomcat Webserver [8080]:
Using specified main port: 8080
Enter the 'shutdown' port for the SMRT Analysis Tomcat Webserver [8005]:
Using specified shutdown port: 8005

----- Part 5 of 7: SMRT Portal Database ----

SMRT Portal requires a mysql database in order to keep track of
input SMRT cells, jobs, users, and groups.  The database only
manages the web-interface and does not store actual sequence data.
You must have mysql installed and run /etc/init.d/mysqld.


Enter the mysql user [root]:
Enter the mysql password (may be blank) []:
Enter the mysql host [localhost]:
Enter the mysql port [3306]:

Testing mysql access...
Access to mysql database is working.

----- Part 6 of 7: Job Management Cluster Setup -----

What job management system will you be using?

Pick an option
   1) SGE
   2) LSF
   3) PBS
   4) NONE
Choice [1]:

Detecting SGE setup (locations of binaries, SGE_ROOT, SGE_CELL)...

Detected the following settings:
      SGE_ROOT=/opt/sge6        (from 'SGE_ROOT environment variable')
      SGE_CELL=default          (from 'SGE_CELL environment variable')
      SGE_BINDIR=/opt/sge6/bin/linux-x64                (from 'settings file: /opt/sge6/default/common/settings.sh')

Are these correct? [Y/n]:

Using the following settings:
      SGE_ROOT=/opt/sge6
      SGE_CELL=default
      SGE_BINDIR=/opt/sge6/bin/linux-x64

Select the queue to use for SMRT Analysis jobs:
Pick an option
   1) all.q
Choice [1]:

Select the parallel environment to use for SMRT Analysis jobs:
Pick an option
   1) orte
Choice [1]:
Multiple processors may be used for parallel operations.
The default is one less than the total number of cpus.

Specify the number of processors to use for parallel operations (max: 7). [7]: 5

----- Part 7 of 7: Directory Setup -----

==== TMP Directory Setup ===

Configuring temporary (TMP) directory.  This directory is used
for fast I/O operations, and should be a local directory (not NFS
mounted) with at least enough space to store the data you wish to
analyze.  Setting this to 12Gb is a good start.  This directory must
be available and writable by the smrtanalysis user 'smrtanalysis'
on all nodes in the compute cluster.  The will be created if it
does not exist.

SMRT Analysis will access the TMP directory from this path:

    /mnt/ebs/pacbio/smrtanalysis/tmpdir

We recommend that it should be a symbolic link pointing to the
real TMP directory.

    The default destination is: /tmp/smrtanalysis
    The current destination is: /tmp

Enter the symlink destination for the TMP directory [/tmp]:
Write access to directory '/tmp' validated.

==== USERDATA Directory Setup ===

The USERDATA directory stores information as data is analyzed
and can expand rapidly.  Make sure there is sufficient available
storage in this directory (> 500GB).  This directory must be
available and writable by the smrtanalysis user 'smrtanalysis',
and must be shared on all nodes in the compute  cluster (e.g.
via NFS mount).

SMRT Analysis will access the USERDATA directory from this path:

    /mnt/ebs/pacbio/smrtanalysis/userdata

This can be a real directory or a symbolic link to a larger storage
location.

Currently this USERDATA location is a real directory (not symlinked):

    /mnt/ebs/pacbio/smrtanalysis/userdata
    Current space available:  56 GB

Keep this directory and continue with installation? [Y/n]:
Write access to directory '/mnt/ebs/pacbio/smrtanalysis/userdata' validated.

Applying these settings:
   # ----- Part 1 of 7: SMRT Analysis User -----
   smrt_user=smrtanalysis
   smrt_group=smrtanalysis
   # ----- Part 2 of 7: System Prerequisite Check -----
   # ----- Part 3 of 7: SMRT Portal DNS ------
   smrtportal_dnsname=10.70.191.2
   # ----- Part 4 of 7: SMRT Portal Webserver  -----
   smrtportal_mainport=8080
   smrtportal_shutdownport=8005
   # ----- Part 5 of 7: SMRT Portal Database -----
   smrtportal_dbuser=root
   smrtportal_dbpasswd=
   smrtportal_dbhost=localhost
   smrtportal_dbport=3306
   smrtportal_namedpipeonly=false
   # ----- Part 5 of 6: Job Management Cluster Setup -----
   jms_type=SGE
   jms_jobsaredistributed=true
   jms_numprocs=5
   sgebindir=/opt/sge6/bin/linux-x64
   sgeroot=/opt/sge6
   sgecell=default
   sgequeue=all.q
   sgeparenv=orte
   sgeroot_from_wrapper_script=false
   sgecell_from_wrapper_script=false
   use_settings_file=/opt/sge6/default/common/settings.sh
   # ----- Part 6 of 6: Directory setup -----
   g_dirs_tmpdir_link=/mnt/ebs/pacbio/smrtanalysis/tmpdir
   g_dirs_tmpdir_dest=/tmp
   dirs_shared_dir=/mnt/ebs/pacbio/smrtanalysis/install/smrtanalysis-2.2.0.129345/common/userdata/shared_dir
   dirs_userdata_dir=/mnt/ebs/pacbio/smrtanalysis/userdata
Creating the jms.setup.sh file...
Creating the user.settings file...
Creating the user.smrtpipe.rc file...
[INFO]Tue, 26 Nov 2013 18:49:42 - Initiating SMRTAnalysis configuration
[INFO]Tue, 26 Nov 2013 18:49:42 - Overriding smrtanalysis-user: smrtanalysis --> smrtanalysis
[INFO]Tue, 26 Nov 2013 18:49:42 - Overriding smrtanalysis-group:  --> smrtanalysis
[INFO]Tue, 26 Nov 2013 18:49:42 - Overriding configxml-hostname:  --> 10.70.191.2
[INFO]Tue, 26 Nov 2013 18:49:42 - Overriding configxml-httpport: 8080 --> 8080
[INFO]Tue, 26 Nov 2013 18:49:42 - Overriding configxml-httpsport:  -->
[INFO]Tue, 26 Nov 2013 18:49:42 - Overriding tomcat-serverxml-shutdownport: 8005 --> 8005
[INFO]Tue, 26 Nov 2013 18:49:42 - Overriding tomcat-stop: True --> True
[INFO]Tue, 26 Nov 2013 18:49:42 - Overriding smrtportal-webxml-ldapAuthentication:  -->
[INFO]Tue, 26 Nov 2013 18:49:42 - Overriding smrtportal-webxml-ldapProvider:  -->
[INFO]Tue, 26 Nov 2013 18:49:42 - Overriding smrtportal-webxml-securityPrincipalTemplate:  -->
[INFO]Tue, 26 Nov 2013 18:49:42 - Overriding smrtportal-webxml-cmdAuthentication:  -->
[INFO]Tue, 26 Nov 2013 18:49:42 - Overriding smrtportal-webxml-aws_s3_bucketname:  -->
[INFO]Tue, 26 Nov 2013 18:49:42 - Overriding smrtportal-webxml-cycleCloudUsageUrl:  -->
[INFO]Tue, 26 Nov 2013 18:49:42 - Overriding smrtportal-webxml-cycleCloudPaymentUrl:  -->
[INFO]Tue, 26 Nov 2013 18:49:42 - Overriding smrtportal-webxml-seymourHome: /opt/smrtanalysis --> /opt/smrtanalysis
[INFO]Tue, 26 Nov 2013 18:49:42 - Overriding smrtportal-webxml-jobsAreReentrant: true --> true
[INFO]Tue, 26 Nov 2013 18:49:42 - Overriding smrtportal-webxml-jobsAreDistributed: false --> true
[INFO]Tue, 26 Nov 2013 18:49:42 - Overriding smrtportal-webxml-jobRunCommand: /bin/bash --> /bin/bash
[INFO]Tue, 26 Nov 2013 18:49:42 - Overriding smrtportal-webxml-entityManager: smrtportal --> smrtportal
[INFO]Tue, 26 Nov 2013 18:49:42 - Overriding smrtportal-persistxml-dbport: 3306 --> 3306
[INFO]Tue, 26 Nov 2013 18:49:42 - Overriding smrtportal-persistxml-dbname: smrtportal --> smrtportal
[INFO]Tue, 26 Nov 2013 18:49:42 - Overriding smrtportal-persistxml-dbhost: localhost --> localhost
[INFO]Tue, 26 Nov 2013 18:49:42 - Overriding smrtportal-persistxml-javax.persistence.jdbc.user: smrtportal --> smrtportal
[INFO]Tue, 26 Nov 2013 18:49:42 - Overriding smrtportal-persistxml-javax.persistence.jdbc.password: smrtportal --> smrtportal
[INFO]Tue, 26 Nov 2013 18:49:42 - Overriding daemon-props-autoAnalysis.instrOutputMax: 100 --> 100
[INFO]Tue, 26 Nov 2013 18:49:42 - Overriding daemon-props-autoAnalysis.rollingWindow: 1 --> 1
[INFO]Tue, 26 Nov 2013 18:49:42 - Overriding daemon-props-autoAnalysis.batchSize: 1 --> 1
[INFO]Tue, 26 Nov 2013 18:49:42 - Overriding daemon-props-autoAnalysis.instrHttpTimeout: 60 --> 60
[INFO]Tue, 26 Nov 2013 18:49:42 - Overriding daemon-props-autoAnalysis.intervalInSeconds: 300 --> 300
[INFO]Tue, 26 Nov 2013 18:49:42 - Overriding daemon-props-s3.upload.threadsPerProc: 2 --> 2
[INFO]Tue, 26 Nov 2013 18:49:42 - Overriding daemon-props-s3.upload.largeFileCutoff: 10MB --> 10MB
[INFO]Tue, 26 Nov 2013 18:49:42 - Overriding daemon-props-s3.postTransfer.delete.mode:  -->
[INFO]Tue, 26 Nov 2013 18:49:42 - Overriding daemon-props-s3.bucket.name:  -->
[INFO]Tue, 26 Nov 2013 18:49:42 - Overriding daemon-props-s3.access.key:  -->
[INFO]Tue, 26 Nov 2013 18:49:42 - Overriding daemon-props-s3.secret.key:  -->
[INFO]Tue, 26 Nov 2013 18:49:42 - Overriding daemon-props-s3.smrtportal.url:  -->
[INFO]Tue, 26 Nov 2013 18:49:42 - Overriding daemon-props-s3.seymour.home:  -->
[INFO]Tue, 26 Nov 2013 18:49:42 - Overriding daemon-props-s3.report.dir:  -->
[INFO]Tue, 26 Nov 2013 18:49:42 - Overriding db-user: root --> root
[INFO]Tue, 26 Nov 2013 18:49:42 - Overriding db-pass:  -->
[INFO]Tue, 26 Nov 2013 18:49:42 - Overriding db-host: localhost --> localhost
[INFO]Tue, 26 Nov 2013 18:49:42 - Overriding db-port: 3306 --> 3306
[INFO]Tue, 26 Nov 2013 18:49:42 - Overriding db-name: smrtportal --> smrtportal
[INFO]Tue, 26 Nov 2013 18:49:42 - Overriding smrtpiperc-location:  --> /mnt/ebs/pacbio/smrtanalysis/install/smrtanalysis-2.2.0.129345/analysis/etc/user.smrtpipe.rc
[INFO]Tue, 26 Nov 2013 18:49:42 - Overriding cluster-queue: secondary --> all.q
[INFO]Tue, 26 Nov 2013 18:49:42 - Overriding cluster-sge-pe: smp --> orte
[INFO]Tue, 26 Nov 2013 18:49:42 - Overriding caspec-queue:  -->
[INFO]Tue, 26 Nov 2013 18:49:42 - Overriding caspec-pe:  -->
[INFO]Tue, 26 Nov 2013 18:49:43 - [INFO]Tue, 26 Nov 2013 18:49:42 - Temporarily changing file permissions under /mnt/ebs/pacbio/smrtanalysis/install/smrtanalysis-2.2.0.129345 to 750
[INFO]Tue, 26 Nov 2013 18:49:43 - [localhost] local: chmod -R 750 /mnt/ebs/pacbio/smrtanalysis/install/smrtanalysis-2.2.0.129345
[INFO]Tue, 26 Nov 2013 18:49:43 - [INFO]Tue, 26 Nov 2013 18:49:43 -
[INFO]Tue, 26 Nov 2013 18:49:43 - [INFO]Tue, 26 Nov 2013 18:49:43 - Creating config.xml with params: httpport:8080,hostname:10.70.191.2,httpsport:
[INFO]Tue, 26 Nov 2013 18:49:43 - mysql -uroot  --host=localhost --port=3306 -e "show databases"
[INFO]Tue, 26 Nov 2013 18:49:43 - smrtportal database successfully created.
[INFO]Tue, 26 Nov 2013 18:49:48 - [INFO]Tue, 26 Nov 2013 18:49:48 - No queue name provided. Templates in /mnt/ebs/pacbio/smrtanalysis/install/smrtanalysis-2.2.0.129345/analysis/etc/celeraAssembler/ have not been edited. CeleraAssembler jobs will run the same queue as SMRTPipe jobs, possibly resulting in deadlock.
[INFO]Tue, 26 Nov 2013 18:49:49 - [INFO]Tue, 26 Nov 2013 18:49:48 - updateKodosd with home, user args: /mnt/ebs/pacbio/smrtanalysis/install/smrtanalysis-2.2.0.129345,smrtanalysis
[INFO]Tue, 26 Nov 2013 18:49:49 - [INFO]Tue, 26 Nov 2013 18:49:48 - updateTomcatd with home, user args:  /mnt/ebs/pacbio/smrtanalysis/install/smrtanalysis-2.2.0.129345,smrtanalysis
[INFO]Tue, 26 Nov 2013 18:49:49 - [INFO]Tue, 26 Nov 2013 18:49:48 - updateSmrtview log4j.properties with home arg:  /mnt/ebs/pacbio/smrtanalysis/install/smrtanalysis-2.2.0.129345
[INFO]Tue, 26 Nov 2013 18:49:49 - [localhost] local: bash -c "cd /mnt/ebs/pacbio/smrtanalysis/install/smrtanalysis-2.2.0.129345/etc/scripts/; bash ./update_config_for_new_home.sh"
[INFO]Tue, 26 Nov 2013 18:49:49 - [INFO]Tue, 26 Nov 2013 18:49:48 - Config files have been updated. Now restricting permissions...
[INFO]Tue, 26 Nov 2013 18:49:49 - Finished SMRTAnalysis configuration
smrtanalysis@master:/mnt/ebs/pacbio$
