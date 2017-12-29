

## ROCm GPU Server Driver Installation Guide for Linux 

### Introduction 
The ROCm Platform brings a rich foundation to advanced computing by seamlessly integrating the CPU and GPU with the goal of solving real-world problems.

This support starts with AMD’s FIJI Family of dGPUs. ROCm 1.3 further extends support to include the Polaris Family of ASICs. With ROCm 1.6 we add Vega Family of products. 

### System Requirements 

To use ROCm on your system you need the following: 
* ROCm Capable CPU and GPU 
	* PCIe Gen 3 Enabled CPU with PCIe Platform Atomics 
		* [More about how ROCm uses PCIe Atomics](https://rocm.github.io/ROCmPCIeFeatures.html)
	* ROCm enabled GPU's 
		* Radeon Instinct Family MI25, MI8, MI6 
		* Radeon Vega Frontier Edition 
		* [Broader Set of Tested Hardware](hardware.md)
* Supported Version of Linux with a specified GCC Compiler and ToolChain 


Table 1. Native Linux Distribution Support in ROCm  1.7

|Distribution	|Kernel	|GCC	|GLIBC	|
|:--------------|:------|:------|:------|
|x86_64		|	|	|       |		
|Ubuntu 16.04	|4.11	|5.40	|2.23   |		
	
### Pre Install Directions 

##### First make sure your system is up to date 

```shell
sudo apt update
sudo apt dist-upgrade
sudo reboot
```

##### Verify You Have ROCm Capable GPU Installed int the System 

```shell
lspci | grep -i AMD
```
###### You will see list of AMD GPU's 

##### Verify You Have a Supported Version of Linux 

```shell
uname -m && cat /etc/*release
```

###### You will see some thing like for Ubuntu 

```shell
x86_64
DISTRIB_ID=Ubuntu
DISTRIB_RELEASE=16.04
DISTRIB_CODENAME=xenial
DISTRIB_DESCRIPTION="Ubuntu 16.04.3 LTS"
```

##### Verify version of GCC 

```shell
gcc --version 
```

###### You will see 

```shell
gcc (Ubuntu 5.4.0-6ubuntu1~16.04.4) 5.4.0 20160609 
```

### Choose an Installation Method

Package manager Based Install 
A Package Manager Based Installation use your Linux Distro system's package management service.  
Ubuntu uses Debian Packages

* Ubuntu 


#### Ubuntu Install 

##### Add the ROCm apt repository
For Debian based systems, like Ubuntu, configure the Debian ROCm repository as
follows:

```shell
wget -qO - http://repo.radeon.com/rocm/apt/debian/rocm.gpg.key | sudo apt-key add -
sudo sh -c 'echo deb [arch=amd64] http://repo.radeon.com/rocm/apt/debian/ xenial main > /etc/apt/sources.list.d/rocm.list'
```
The gpg key might change, so it may need to be updated when installing a new 
release. The current rocm.gpg.key is not avialable in a standard key ring distribution,
but has the following sha1sum hash:

f0d739836a9094004b0a39058d046349aacc1178  rocm.gpg.key

##### Install or Update
Next, update the apt-get repository list and install/update the ROCm package:

>**Warning**: Before proceeding, make sure to completely
>[uninstall any previous ROCm package](https://github.com/RadeonOpenCompute/ROCm#removing-pre-release-packages):

```shell
sudo apt-get update
sudo apt-get install libnuma-dev
sudo apt-get install rocm-dkms
```

With move to upstreaming the KFD driver and the support of DKMS,  for all Console aka headless user, you will need to add all  your users to the  'video" group by setting the Unix permissions

Configure 
Ensure that your user account is a member of the "video" group prior to using the ROCm driver. You can find which groups you are a member of with the following command:

```shell
groups
```

To add yourself to the video group you will need the sudo password and can use the following command:

```shell
sudo usermod -a -G video $LOGNAME 
``` 

Once complete, reboot your system.
We recommend you [verify your installation](https://github.com/RadeonOpenCompute/ROCm#verify-installation) to make sure everything completed successfully.

#### To install ROCm with Developer Preview of OpenCL 

##### Start by following the instruction of installing ROCm with Debian repository:

 at the step "sudo apt-get install rocm-dkms" replace it with:
 
 ```shell
 sudo apt-get install rocm-dkms rocm-opencl
 ```
 
 To install the development kit for OpenCL, which includes the OpenCL header files, execute this installation command:
 
 ```shell
 sudo apt-get install rocm-opencl-dev
  ```
  
 Then follow the direction for Debian Repository 
 
###### Upon restart, To test your OpenCL instance 

 Build and run Hello World OCL app..

HelloWorld sample:
```
 wget https://raw.githubusercontent.com/bgaster/opencl-book-samples/master/src/Chapter_2/HelloWorld/HelloWorld.cpp
 wget https://raw.githubusercontent.com/bgaster/opencl-book-samples/master/src/Chapter_2/HelloWorld/HelloWorld.cl
```

 Build it using the default ROCm OpenCL include and library locations:
```
g++ -I /opt/rocm/opencl/include/ ./HelloWorld.cpp -o HelloWorld -L/opt/rocm/opencl/lib/x86_64 -lOpenCL
```

 Run it:
 ```
 ./HelloWorld
```

##### Un-install
To un-install the entire rocm development package execute:

```shell
sudo apt-get autoremove rocm-dkms
#### Fedora Install 
Use the  dnf (yum) repository for installation of rpm packages.
To configure a system to use the ROCm rpm directory create the file
/etc/yum.repos.d/rocm.repo with the following contents:

```shell
[remote]

name=ROCm Repo

baseurl=http://repo.radeon.com/rocm/yum/rpm/

enabled=1

gpgcheck=0
```

Execute the following commands:
```shell
sudo dnf clean all
sudo dnf install rocm rocm-opencl-dev
```
Just like Ubuntu installs, the ROCm kernel must be the default kernel used at boot time.

Post Install Manual installation steps for Fedora to support HCC compiler 

A fully functional Fedora installation requires a few manual steps to properly 
setup, including:
 * [Building compatible libc++ and libc++abi libraries for Fedora](https://github.com/RadeonOpenCompute/hcc/wiki#fedora)



##### Post install verification 

Verify you have the correct Kernel Post install 

```shell
uname -r
4.11.0-kfd-compute-rocm-rel-1.6-148
```
Test if OpenCL is working based on default ROCm OpenCL include and library locations:
```shell
g++ -I /opt/rocm/opencl/include/ ./HelloWorld.cpp -o HelloWorld -L/opt/rocm/opencl/lib/x86_64 -lOpenCL
```

Run it:
```shell
./HelloWorld
```

### To Uninstall the a Package 
* Ubuntu 
```shell
sudo apt-get purge libhsakmt
sudo apt-get purge radeon-firmware
sudo apt-get purge $(dpkg -l | grep 'kfd\|rocm' | grep linux | grep -v libc | awk '{print $2}')
```
* Fedora 
```shell
sudo dnf remove ROCm   
```	
[List of ROCm Packages for Ubuntu and Fedora](ROCmLinuxpackages.md)

### Installing development packages for cross compilation

It is often useful to develop and test on different systems. In this scenario, you may prefer to avoid installing the ROCm Kernel to your development system.

In this case, install the development subset of packages:

```shell
sudo apt-get update
sudo apt-get install rocm-dev
```