##List of things todo

1. create account for vph-hf testbed : vphhfdev
2. Contact the developers and do a list of the software and version needed.
3. Verify that the necessary software are available
4. If software with version available on package manager use it. If not install it manually and wrote a script to redo it if needed.
5. Create a docker image for it based on the same system.
6. Create DB needed by the different VPH-HF pieces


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

##Tomcat installation.

A script called vphhf_testbed.sh is provided and will do some part of the installation. Unfortunatly all the part related to secure tomcat and taverna-server has to be done manually.

###Configure Tomcat to support SSL

####keystore creation.

For the time being, we will configure Tomcat with a self-signed certificate. To do it:

    keytool -genkey -alias mkyong -keyalg RSA -keystore <path_where_you_want_install>