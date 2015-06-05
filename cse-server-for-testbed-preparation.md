##List of things todo

1. create an account for vph-hf testbed : vphhfdev DONE
2. create a group to let the devs connected to it and play with it.
3. Contact the developers and do a list of the software and version needed. DONE
4. Verify that the necessary software are available DONE
5. If software with version available on package manager use it. If not install it manually and wrote a script to redo it if needed. DONE
6. Create a docker/vagrant image for it based on the same system.
7. Create DB needed by the different VPH-HF pieces (for now SQLITE so no need)


##Software needed by Daniele Tartarini

- matlab : installed.
- taverna server : installed
- octave : installed
- intel fortran : license from the university. 

##Software needed by VPH-HF and installed on cse server in addition to the one which were installed before.

- python-virtualenv : installed

##Analyze docker and vagrant option.

On beagle there are no real choice. The kernel on SLES11 is 3.0 which is not supported by docker (first version usable is 3.8). 
No problem to install vagrant rpm version 1.7.2.

##Group and user

To simplify and be a little bit more secure on who is doing what, a group called vphhf were created.

##Tomcat and taverna server installations.

A script called vphhf_testbed.sh is provided and will do some part of the installation. Unfortunately all the part related to secure tomcat and taverna-server has to be done manually.

###Configure Tomcat to support SSL

####keystore creation.

For the time being, we will configure Tomcat with a self-signed certificate. To do it:

    
    keytool -genkey -alias vphhf -keyalg RSA -keysize 2048  -keystore vphhfkeystore

    Enter keystore password:  
    Re-enter new password: 
    What is your first and last name?
       [Unknown]:  Nicolas Gruel
    What is the name of your organizational unit?
       [Unknown]:  cse
    What is the name of your organization?
       [Unknown]:  Insigneo
    What is the name of your City or Locality?
       [Unknown]:  Sheffield
    What is the name of your State or Province?
       [Unknown]:  South Yorkshire
    What is the two-letter country code for this unit?
       [Unknown]:  UK
    Is CN=Nicolas Gruel, OU=cse, O=Insigneo, L=Sheffield, ST=South Yorkshire, C=UK correct?
       [no]:  yes

    Enter key password for <vphhf>
        (RETURN if same as keystore password):

The certificate called **vphhfkeystore** is created in the directory where you run the keytool software. You can move the file vphhfkeystore somewhere else for example in the same directory than Tomcat configuration.

The next step is to configure Tomcat connector to use this certificate. 

####Connector configuration

The connector configuration is done inside the __<path_tomcat_installation>/conf/server.xml__ file.
You need to add an element to the XML file. Tomcat need to be stopped before doing the modifications.
Since this is a testbed and that we have other server running on the machine, we will not use the classical port 8080 and 8443 for the unsecure and secure (SSL) Tomcat but the ports 8081 and 8444 respectively.

The new connector for SSL should be after the comments:

    <!-- Define a SSL HTTP/1.1 Connector on port 8443
         This connector uses the BIO implementation that requires the JSSE
         style configuration. When using the APR/native implementation, the
         OpenSSL style configuration is required as described in the APR/native
         documentation -->

Copy the following connector:

    <Connector port="8444" protocol="HTTP/1.1" SSLEnabled="true"
               maxThreads="150" scheme="https" secure="true"
               clientAuth="false" sslProtocol="TLS" 
               keystoreFile="/home/gruel/vphhf/apache-tomcat-7.0.59/conf/vphhfkeystore"
               keystorePass="cYPMEBOtEKyp" />

to modify the port (for the connector above it is already done) we need to update two other elements:

    <Connector port="8080" protocol="HTTP/1.1"
               connectionTimeout="20000"
               redirectPort="8444" />

should be modify as:

    <Connector port="8081" protocol="HTTP/1.1"
               connectionTimeout="20000"
               redirectPort="8444" />

and:

    <Connector port="8009" protocol="AJP/1.3" redirectPort="8443" />

modify in:
    
    <Connector port="8009" protocol="AJP/1.3" redirectPort="8444" />

Save the file and start the Tomcat server with the _startup.sh__ script locate in the __bin__ directory.
You can check that the secure connection is up by going to the webpage [https://localhost:8444](https://localhost:8444). you should see Tomcat webpage if everything worked as expected.
    
###Taverna installation 

####Configure the system to secure taverna server usage.

The documentation to realize it is located on the [mygrid webpage](http://dev.mygrid.org.uk/wiki/display/tav250/Installation+Guide). It consist mainly in the installation of a secured Tomcat  
and some change in the sudo users so other people can run the java executable. This has to be done by giving some permission. In the documentation it is advised to use visudo to do it but (on ubuntu at least) it is better to create a file name __taverna__ with the permission __0440__ in the directory __/etc/sudoers.d/__. This file will contains the following rules:

    #Taverna configuration to have a secure taverna server
    #The directives are coming from Taverna documentation: 
    # http://dev.mygrid.org.uk/wiki/display/tav250/Installation+Guide

    Defaults:taverna   !lecture, timestamp_timeout=0, passwd_tries=1
    Runas_Alias       TAV = %vphhf
    taverna            ALL=(TAV) NOPASSWD: ALL
    
taverna is the username of the account which will run taverna and vphhf is the name of group which can use Taverna Server.

When this is done you can install Taverna Server inside Tomcat.

####Taverna Server installation as Tomcat plugin
When Tomcat is installed and secured as describe above. The installation of taverna server consist in downloading Taverna-server file (war format) and copying it in the __webapps__ directory located in the apache tomcat main directory **when tomcat is running**.

Start tomcat:
    
    > TOMCAT_DIR=<path_where_you_install_tomcat>
    > $TOMCAT_DIR/bin/startup.sh

Download Taverna server:

    > taverna_server_version=2.5.4 #choose the version you want to install
    > wget -c https://launchpad.net/taverna-server/2.5.x/$taverna_server_version/+download/TavernaServer-$taverna_server_version.war 

Move this file to the webapps directory:

    > mv TavernaServer-$taverna_server_version.war $TOMCAT_DIR/webapps/taverna-server.war

##Installation of software needed to run the models on the testbed

##Matlab

Installation of matlab is pretty basic using their installer. This software is installed in /opt/MATLAB with some links in /usr/local/bin to start and run it easly (executable present in a regular PATH).

###Parosol installation.

Parosol is one of the software which is used by some of the models. For more information on this software consult [the official website](https://bitbucket.org/cflaig/parosol/).

On the cse server used for tested most of the dependencies are already installed: 

- mercurial (to download the source code)
- hdf5 (1.8.11)
- openmpi (1.4.5)

One of the dependency, [Eigen v3](http://eigen.tuxfamily.org/index.php?title=Main_Page), need to be downloaded. Their are no installation for this software. Parosol just need to know where it is to get access to the headers. The installation steps can be easly reproduce using the following script:

    #!/bin/bash 

    #Download parosol source from bitbucket
    hg clone https://bitbucket.org/cflaig/parosol

    #use mpic++ to compile it with mpi. The provided script gae some information on how to do it.

    #install eigen (not working with system version because the name of the directory is not the one expected)

    wget -c http://bitbucket.org/eigen/eigen/get/3.2.4.tar.bz2
    tar xvf 3.2.4.tar.bz2
    mv eigen-* eigen3
    EIGEN3_DIR=`pwd`

    #Compile Parosol
    cd parosol/build
    cmake ../src \
        -DCMAKE_CXX_COMPILER:FILEPATH=mpic++ \
        -DCMAKE_BUILD_TYPE:STRING=RelWithDebInfo \
        -DCMAKE_INSTALL_PREFIX:PATH="/opt/extras/parosol" \
        -DCMAKE_CXX_FLAGS:STRING=-I$EIGEN3_DIR
    make
    sudo cp parosol /usr/local/bin

#VPH-HF 

##installation

###Prerequisites

- python 2.7
- Django
- Django-rest
- [Rabbit-mq](http://www.rabbitmq.com)

Need to modify the file config.py in VPH-HF/web/django_rest_ws to adapt to our specific configuration.




##usage

* activate python environment:

    source testbed/bin

* use 
    
#Muscle installation

[Muscle](http://www.qoscosgrid.org/trac/muscle) is a framework to do multiscale modelling. In our VPH-HF we are using Taverna for traditional workflows but we are trying to implement a message based version using Muscle to follow what the ICCS modellers are asking.

## Installation

On ubuntu 14.04:


pre-requiste:

    sudo apt-get install ruby-json 

.. note:: 

    Muscle documentation speak about ruby1.8 and the version installe on the server is 1.9. We will see if that will work.

Download the source code:

    curl -#O http://apps.man.poznan.pl/trac/muscle/downloads/MUSCLE-2.1.0-sources.zip
    unzip MUSCLE-2.1.0-sources.zip
    cd MUSCLE-2.1.0-sources/build/
    

## Installation Module environment

   sudo apt-get install environment-modules

