root@master:~# su smrtanalysis
smrtanalysis@master:/root$ cd /mnt/ebs/pacbio/
smrtanalysis@master:/mnt/ebs/pacbio$ bash ./smrtanalysis-2.2.0.current_Ubuntu-12.04.run --no-extract
Skipping smrtanalysis-2.2.0.129345 self-extraction...
Invoking smrtanalysis-2.2.0.129345 installer...
                          Welcome to the
             Pacific Biosciences SMRTAnalysis Installer
                   (smrtanalysis-2.2.0.129345)

----- Part 1 of 7: SMRT Analysis User ----

We recommend running this script as a designated SMRT Analysis user
(e.g. smrtanalysis) who will own all smrtpipe jobs and daemon
processes.

Current user is 'smrtanalysis' (primary group: smrtanalysis)

Use the 'smrtanalysis' as the SMRT Analysis user? [Y/n]:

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
    CPU COUNT: 32
        --> OK: You have at 32 CPUs on this server (required: 8).
    MEM CHECK: Total Memory is 60155 bytes.
        --> OK: You have 1879MB per CPU (required: 1800)

The following warnings were detected in checking system prerequisites:

        --> WARNING: Unsupported Ubuntu version.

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
   1) 10.186.133.78 (eth0)
   2) Specify an alternate DNS name
Choice [1]:
Using selected dnsname: 10.186.133.78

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

Specify the number of processors to use for parallel operations (max: 31). [31]:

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
    Current space available:  55 GB

Keep this directory and continue with installation? [Y/n]:
Write access to directory '/mnt/ebs/pacbio/smrtanalysis/userdata' validated.

Applying these settings:
   # ----- Part 1 of 7: SMRT Analysis User -----
   smrt_user=smrtanalysis
   smrt_group=smrtanalysis
   # ----- Part 2 of 7: System Prerequisite Check -----
   # ----- Part 3 of 7: SMRT Portal DNS ------
   smrtportal_dnsname=10.186.133.78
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
   jms_numprocs=31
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
[INFO]Fri, 22 Nov 2013 22:29:21 - Initiating SMRTAnalysis configuration
[INFO]Fri, 22 Nov 2013 22:29:21 - Overriding smrtanalysis-user: smrtanalysis --> smrtanalysis
[INFO]Fri, 22 Nov 2013 22:29:21 - Overriding smrtanalysis-group: smrtanalysis --> smrtanalysis
[INFO]Fri, 22 Nov 2013 22:29:21 - Overriding configxml-hostname: 10.186.133.78 --> 10.186.133.78
[INFO]Fri, 22 Nov 2013 22:29:21 - Overriding configxml-httpport: 8080 --> 8080
[INFO]Fri, 22 Nov 2013 22:29:21 - Overriding configxml-httpsport:  -->
[INFO]Fri, 22 Nov 2013 22:29:21 - Overriding tomcat-serverxml-shutdownport: 8005 --> 8005
[INFO]Fri, 22 Nov 2013 22:29:21 - Overriding tomcat-stop: True --> True
[INFO]Fri, 22 Nov 2013 22:29:21 - Overriding smrtportal-webxml-ldapAuthentication:  -->
[INFO]Fri, 22 Nov 2013 22:29:21 - Overriding smrtportal-webxml-ldapProvider:  -->
[INFO]Fri, 22 Nov 2013 22:29:21 - Overriding smrtportal-webxml-securityPrincipalTemplate:  -->
[INFO]Fri, 22 Nov 2013 22:29:21 - Overriding smrtportal-webxml-cmdAuthentication:  -->
[INFO]Fri, 22 Nov 2013 22:29:21 - Overriding smrtportal-webxml-aws_s3_bucketname:  -->
[INFO]Fri, 22 Nov 2013 22:29:21 - Overriding smrtportal-webxml-cycleCloudUsageUrl:  -->
[INFO]Fri, 22 Nov 2013 22:29:21 - Overriding smrtportal-webxml-cycleCloudPaymentUrl:  -->
[INFO]Fri, 22 Nov 2013 22:29:21 - Overriding smrtportal-webxml-seymourHome: /opt/smrtanalysis --> /opt/smrtanalysis
[INFO]Fri, 22 Nov 2013 22:29:21 - Overriding smrtportal-webxml-jobsAreReentrant: true --> true
[INFO]Fri, 22 Nov 2013 22:29:21 - Overriding smrtportal-webxml-jobsAreDistributed: true --> true
[INFO]Fri, 22 Nov 2013 22:29:21 - Overriding smrtportal-webxml-jobRunCommand: /bin/bash --> /bin/bash
[INFO]Fri, 22 Nov 2013 22:29:21 - Overriding smrtportal-webxml-entityManager: smrtportal --> smrtportal
[INFO]Fri, 22 Nov 2013 22:29:21 - Overriding smrtportal-persistxml-dbport: 3306 --> 3306
[INFO]Fri, 22 Nov 2013 22:29:21 - Overriding smrtportal-persistxml-dbname: smrtportal --> smrtportal
[INFO]Fri, 22 Nov 2013 22:29:21 - Overriding smrtportal-persistxml-dbhost: localhost --> localhost
[INFO]Fri, 22 Nov 2013 22:29:21 - Overriding smrtportal-persistxml-javax.persistence.jdbc.user: smrtportal --> smrtportal
[INFO]Fri, 22 Nov 2013 22:29:21 - Overriding smrtportal-persistxml-javax.persistence.jdbc.password: smrtportal --> smrtportal
[INFO]Fri, 22 Nov 2013 22:29:21 - Overriding daemon-props-autoAnalysis.instrOutputMax: 100 --> 100
[INFO]Fri, 22 Nov 2013 22:29:21 - Overriding daemon-props-autoAnalysis.rollingWindow: 1 --> 1
[INFO]Fri, 22 Nov 2013 22:29:21 - Overriding daemon-props-autoAnalysis.batchSize: 1 --> 1
[INFO]Fri, 22 Nov 2013 22:29:21 - Overriding daemon-props-autoAnalysis.instrHttpTimeout: 60 --> 60
[INFO]Fri, 22 Nov 2013 22:29:21 - Overriding daemon-props-autoAnalysis.intervalInSeconds: 300 --> 300
[INFO]Fri, 22 Nov 2013 22:29:21 - Overriding daemon-props-s3.upload.threadsPerProc: 2 --> 2
[INFO]Fri, 22 Nov 2013 22:29:21 - Overriding daemon-props-s3.upload.largeFileCutoff: 10MB --> 10MB
[INFO]Fri, 22 Nov 2013 22:29:21 - Overriding daemon-props-s3.postTransfer.delete.mode:  -->
[INFO]Fri, 22 Nov 2013 22:29:21 - Overriding daemon-props-s3.bucket.name:  -->
[INFO]Fri, 22 Nov 2013 22:29:21 - Overriding daemon-props-s3.access.key:  -->
[INFO]Fri, 22 Nov 2013 22:29:21 - Overriding daemon-props-s3.secret.key:  -->
[INFO]Fri, 22 Nov 2013 22:29:21 - Overriding daemon-props-s3.smrtportal.url:  -->
[INFO]Fri, 22 Nov 2013 22:29:21 - Overriding daemon-props-s3.seymour.home:  -->
[INFO]Fri, 22 Nov 2013 22:29:21 - Overriding daemon-props-s3.report.dir:  -->
[INFO]Fri, 22 Nov 2013 22:29:21 - Overriding db-user: root --> root
[INFO]Fri, 22 Nov 2013 22:29:21 - Overriding db-pass:  -->
[INFO]Fri, 22 Nov 2013 22:29:21 - Overriding db-host: localhost --> localhost
[INFO]Fri, 22 Nov 2013 22:29:21 - Overriding db-port: 3306 --> 3306
[INFO]Fri, 22 Nov 2013 22:29:21 - Overriding db-name: smrtportal --> smrtportal
[INFO]Fri, 22 Nov 2013 22:29:21 - Overriding smrtpiperc-location: /mnt/ebs/pacbio/smrtanalysis/install/smrtanalysis-2.2.0.129345/analysis/etc/user.smrtpipe.rc --> /mnt/ebs/pacbio/smrtanalysis/install/smrtanalysis-2.2.0.129345/analysis/etc/user.smrtpipe.rc
[INFO]Fri, 22 Nov 2013 22:29:21 - Overriding cluster-queue: all.q --> all.q
[INFO]Fri, 22 Nov 2013 22:29:21 - Overriding cluster-sge-pe: orte --> orte
[INFO]Fri, 22 Nov 2013 22:29:21 - Overriding caspec-queue:  -->
[INFO]Fri, 22 Nov 2013 22:29:21 - Overriding caspec-pe:  -->
[INFO]Fri, 22 Nov 2013 22:29:21 - [INFO]Fri, 22 Nov 2013 22:29:21 - Temporarily changing file permissions under /mnt/ebs/pacbio/smrtanalysis/install/smrtanalysis-2.2.0.129345 to 750
[INFO]Fri, 22 Nov 2013 22:29:21 - [localhost] local: chmod -R 750 /mnt/ebs/pacbio/smrtanalysis/install/smrtanalysis-2.2.0.129345
[INFO]Fri, 22 Nov 2013 22:29:21 - [INFO]Fri, 22 Nov 2013 22:29:21 -
[INFO]Fri, 22 Nov 2013 22:29:21 - [INFO]Fri, 22 Nov 2013 22:29:21 - Creating config.xml with params: httpport:8080,hostname:10.186.133.78,httpsport:
[INFO]Fri, 22 Nov 2013 22:29:21 - mysql -uroot  --host=localhost --port=3306 -e "show databases"
[INFO]Fri, 22 Nov 2013 22:29:21 - smrtportal database successfully created.
[INFO]Fri, 22 Nov 2013 22:29:24 - [INFO]Fri, 22 Nov 2013 22:29:24 - No queue name provided. Templates in /mnt/ebs/pacbio/smrtanalysis/install/smrtanalysis-2.2.0.129345/analysis/etc/celeraAssembler/ have not been edited. CeleraAssembler jobs will run the same queue as SMRTPipe jobs, possibly resulting in deadlock.
[INFO]Fri, 22 Nov 2013 22:29:27 - [INFO]Fri, 22 Nov 2013 22:29:25 - updateKodosd with home, user args: /mnt/ebs/pacbio/smrtanalysis/install/smrtanalysis-2.2.0.129345,smrtanalysis
[INFO]Fri, 22 Nov 2013 22:29:27 - [INFO]Fri, 22 Nov 2013 22:29:25 - updateTomcatd with home, user args:  /mnt/ebs/pacbio/smrtanalysis/install/smrtanalysis-2.2.0.129345,smrtanalysis
[INFO]Fri, 22 Nov 2013 22:29:27 - [INFO]Fri, 22 Nov 2013 22:29:25 - updateSmrtview log4j.properties with home arg:  /mnt/ebs/pacbio/smrtanalysis/install/smrtanalysis-2.2.0.129345
[INFO]Fri, 22 Nov 2013 22:29:27 - [localhost] local: bash -c "cd /mnt/ebs/pacbio/smrtanalysis/install/smrtanalysis-2.2.0.129345/etc/scripts/; bash ./update_config_for_new_home.sh"
[INFO]Fri, 22 Nov 2013 22:29:27 - [INFO]Fri, 22 Nov 2013 22:29:25 - Config files have been updated. Now restricting permissions...
[INFO]Fri, 22 Nov 2013 22:29:27 - [INFO]Fri, 22 Nov 2013 22:29:27 - find: `/mnt/ebs/pacbio/smrtanalysis/install/smrtanalysis-2.2.0.129345/common/userdata/shared_dir/tmpjy0wbn': Permission denied
[INFO]Fri, 22 Nov 2013 22:29:27 - chmod: changing permissions of `/mnt/ebs/pacbio/smrtanalysis/install/smrtanalysis-2.2.0.129345/common/userdata/shared_dir/tmpjy0wbn': Operation not permitted
[INFO]Fri, 22 Nov 2013 22:29:27 - [INFO]Fri, 22 Nov 2013 22:29:27 - chmod: changing permissions of `/mnt/ebs/pacbio/smrtanalysis/install/smrtanalysis-2.2.0.129345/common/userdata/jobs/016.old/016438/seeds.m4.fofn': Operation not permitted
[INFO]Fri, 22 Nov 2013 22:29:27 - chmod: changing permissions of `/mnt/ebs/pacbio/smrtanalysis/install/smrtanalysis-2.2.0.129345/common/userdata/jobs/016.old/016438/log/P_Fetch/overviewRpt.log': Operation not permitted
[INFO]Fri, 22 Nov 2013 22:29:27 - chmod: changing permissions of `/mnt/ebs/pacbio/smrtanalysis/install/smrtanalysis-2.2.0.129345/common/userdata/jobs/016.old/016438/log/P_Fetch/toFofn.log': Operation not permitted
[INFO]Fri, 22 Nov 2013 22:29:27 - chmod: changing permissions of `/mnt/ebs/pacbio/smrtanalysis/install/smrtanalysis-2.2.0.129345/common/userdata/jobs/016.old/016438/log/P_Fetch/adapterRpt.log': Operation not permitted
[INFO]Fri, 22 Nov 2013 22:29:27 - chmod: changing permissions of `/mnt/ebs/pacbio/smrtanalysis/install/smrtanalysis-2.2.0.129345/common/userdata/jobs/016.old/016438/log/P_Fetch/getChemistry.log': Operation not permitted
[INFO]Fri, 22 Nov 2013 22:29:27 - chmod: changing permissions of `/mnt/ebs/pacbio/smrtanalysis/install/smrtanalysis-2.2.0.129345/common/userdata/jobs/016.old/016438/log/P_FilterReports/subreadRpt.log': Operation not permitted
[INFO]Fri, 22 Nov 2013 22:29:27 - chmod: changing permissions of `/mnt/ebs/pacbio/smrtanalysis/install/smrtanalysis-2.2.0.129345/common/userdata/jobs/016.old/016438/log/P_FilterReports/statsRpt.log': Operation not permitted
[INFO]Fri, 22 Nov 2013 22:29:27 - chmod: changing permissions of `/mnt/ebs/pacbio/smrtanalysis/install/smrtanalysis-2.2.0.129345/common/userdata/jobs/016.old/016438/log/P_FilterReports/loadingRpt.log': Operation not permitted
[INFO]Fri, 22 Nov 2013 22:29:27 - chmod: changing permissions of `/mnt/ebs/pacbio/smrtanalysis/install/smrtanalysis-2.2.0.129345/common/userdata/jobs/016.old/016438/log/P_Filter/subreads.subreadFastq.Gather.log': Operation not permitted
[INFO]Fri, 22 Nov 2013 22:29:27 - chmod: changing permissions of `/mnt/ebs/pacbio/smrtanalysis/install/smrtanalysis-2.2.0.129345/common/userdata/jobs/016.old/016438/log/P_Filter/subreadSummary.log': Operation not permitted
[INFO]Fri, 22 Nov 2013 22:29:27 - chmod: changing permissions of `/mnt/ebs/pacbio/smrtanalysis/install/smrtanalysis-2.2.0.129345/common/userdata/jobs/016.old/016438/log/P_Filter/subreads.plsFofn.Scatter.log': Operation not permitted
[INFO]Fri, 22 Nov 2013 22:29:27 - chmod: changing permissions of `/mnt/ebs/pacbio/smrtanalysis/install/smrtanalysis-2.2.0.129345/common/userdata/jobs/016.old/016438/log/P_Filter/filter_003of003.log': Operation not permitted
[INFO]Fri, 22 Nov 2013 22:29:27 - chmod: changing permissions of `/mnt/ebs/pacbio/smrtanalysis/install/smrtanalysis-2.2.0.129345/common/userdata/jobs/016.old/016438/log/P_Filter/filter_001of003.log': Operation not permitted
[INFO]Fri, 22 Nov 2013 22:29:27 - chmod: changing permissions of `/mnt/ebs/pacbio/smrtanalysis/install/smrtanalysis-2.2.0.129345/common/userdata/jobs/016.old/016438/log/P_Filter/subreads_002of003.log': Operation not permitted
[INFO]Fri, 22 Nov 2013 22:29:27 - chmod: changing permissions of `/mnt/ebs/pacbio/smrtanalysis/install/smrtanalysis-2.2.0.129345/common/userdata/jobs/016.old/016438/log/P_Filter/filter_002of003.log': Operation not permitted
[INFO]Fri, 22 Nov 2013 22:29:27 - chmod: changing permissions of `/mnt/ebs/pacbio/smrtanalysis/install/smrtanalysis-2.2.0.129345/common/userdata/jobs/016.old/016438/log/P_Filter/filter.summary.Gather.log': Operation not permitted
[INFO]Fri, 22 Nov 2013 22:29:27 - chmod: changing permissions of `/mnt/ebs/pacbio/smrtanalysis/install/smrtanalysis-2.2.0.129345/common/userdata/jobs/016.old/016438/log/P_Filter/filter.rgnFofn.Gather.log': Operation not permitted
[INFO]Fri, 22 Nov 2013 22:29:27 - chmod: changing permissions of `/mnt/ebs/pacbio/smrtanalysis/install/smrtanalysis-2.2.0.129345/common/userdata/jobs/016.old/016438/log/P_Filter/subreads_003of003.log': Operation not permitted
[INFO]Fri, 22 Nov 2013 22:29:27 - chmod: changing permissions of `/mnt/ebs/pacbio/smrtanalysis/install/smrtanalysis-2.2.0.129345/common/userdata/jobs/016.old/016438/log/P_Filter/subreads_001of003.log': Operation not permitted
[INFO]Fri, 22 Nov 2013 22:29:27 - chmod: changing permissions of `/mnt/ebs/pacbio/smrtanalysis/install/smrtanalysis-2.2.0.129345/common/userdata/jobs/016.old/016438/log/P_Filter/subreads.subreads.Gather.log': Operation not permitted
[INFO]Fri, 22 Nov 2013 22:29:27 - chmod: changing permissions of `/mnt/ebs/pacbio/smrtanalysis/install/smrtanalysis-2.2.0.129345/common/userdata/jobs/016.old/016438/log/P_PreAssemblerDagcon/hgapAlignForCorrection.blasrM4Fofn.Gather.log': Operation not permitted
[INFO]Fri, 22 Nov 2013 22:29:27 - chmod: changing permissions of `/mnt/ebs/pacbio/smrtanalysis/install/smrtanalysis-2.2.0.129345/common/userdata/jobs/016.old/016438/log/P_PreAssemblerDagcon/filterLongReadsByLength.log': Operation not permitted
[INFO]Fri, 22 Nov 2013 22:29:27 - chmod: changing permissions of `/mnt/ebs/pacbio/smrtanalysis/install/smrtanalysis-2.2.0.129345/common/userdata/jobs/016.old/016438/log/P_PreAssemblerDagcon/hgapAlignForCorrection.target.Scatter.log': Operation not permitted
[INFO]Fri, 22 Nov 2013 22:29:27 - chmod: changing permissions of `/mnt/ebs/pacbio/smrtanalysis/install/smrtanalysis-2.2.0.129345/common/userdata/jobs/016.old/016438/log/P_PreAssemblerDagcon/hgapAlignForCorrection.blasrM4.Gather.log': Operation not permitted
[INFO]Fri, 22 Nov 2013 22:29:27 - chmod: changing permissions of `/mnt/ebs/pacbio/smrtanalysis/install/smrtanalysis-2.2.0.129345/common/userdata/jobs/016.old/016438/log/P_PreAssemblerDagcon/hgapFilterM4_001of001.log': Operation not permitted
[INFO]Fri, 22 Nov 2013 22:29:27 - chmod: changing permissions of `/mnt/ebs/pacbio/smrtanalysis/install/smrtanalysis-2.2.0.129345/common/userdata/jobs/016.old/016438/log/P_PreAssemblerDagcon/hgapAlignForCorrection_001of001.log': Operation not permitted
[INFO]Fri, 22 Nov 2013 22:29:27 - chmod: changing permissions of `/mnt/ebs/pacbio/smrtanalysis/install/smrtanalysis-2.2.0.129345/common/userdata/jobs/016.old/016438/data/filtered_regions.fofn': Operation not permitted
[INFO]Fri, 22 Nov 2013 22:29:27 - chmod: changing permissions of `/mnt/ebs/pacbio/smrtanalysis/install/smrtanalysis-2.2.0.129345/common/userdata/jobs/016.old/016438/data/filtered_subreads.fasta': Operation not permitted
[INFO]Fri, 22 Nov 2013 22:29:27 - chmod: changing permissions of `/mnt/ebs/pacbio/smrtanalysis/install/smrtanalysis-2.2.0.129345/common/userdata/jobs/016.old/016438/data/filtered_subreads.fastq': Operation not permitted
[INFO]Fri, 22 Nov 2013 22:29:27 - chmod: changing permissions of `/mnt/ebs/pacbio/smrtanalysis/install/smrtanalysis-2.2.0.129345/common/userdata/jobs/016.old/016438/input.fofn': Operation not permitted
[INFO]Fri, 22 Nov 2013 22:29:27 - chmod: changing permissions of `/mnt/ebs/pacbio/smrtanalysis/install/smrtanalysis-2.2.0.129345/common/userdata/jobs/016.old/016438/workflow/Workflow.summary.svg': Operation not permitted
[INFO]Fri, 22 Nov 2013 22:29:27 - chmod: changing permissions of `/mnt/ebs/pacbio/smrtanalysis/install/smrtanalysis-2.2.0.129345/common/userdata/jobs/016.old/016438/workflow/Workflow.details.svg': Operation not permitted
[INFO]Fri, 22 Nov 2013 22:29:27 - find: `/mnt/ebs/pacbio/smrtanalysis/install/smrtanalysis-2.2.0.129345/common/userdata/shared_dir/tmpjy0wbn': Permission denied
[INFO]Fri, 22 Nov 2013 22:29:27 - Finished SMRTAnalysis configuration
smrtanalysis@master:/mnt/ebs/pacbio$ exit
exit
root@master:~# /etc/init.d/kodosd start
 * starting Kodos Secondary Auto-Analysis Daemon
root@master:~# /etc/init.d/tomcatd start
Using CATALINA_BASE:   /mnt/ebs/pacbio/smrtanalysis/install/smrtanalysis-2.2.0.129345/redist/tomcat
Using CATALINA_HOME:   /mnt/ebs/pacbio/smrtanalysis/install/smrtanalysis-2.2.0.129345/redist/tomcat
Using CATALINA_TMPDIR: /mnt/ebs/pacbio/smrtanalysis/install/smrtanalysis-2.2.0.129345/redist/tomcat/temp
Using JRE_HOME:        /mnt/ebs/pacbio/smrtanalysis/install/smrtanalysis-2.2.0.129345/redist/java
Using CLASSPATH:       /mnt/ebs/pacbio/smrtanalysis/install/smrtanalysis-2.2.0.129345/redist/tomcat/bin/bootstrap.jar:/mnt/ebs/pacbio/smrtanalysis/install/smrtanalysis-2.2.0.129345/redist/tomcat/bin/tomcat-juli.jar
root@master:~# Write failed: Connection reset by peer
