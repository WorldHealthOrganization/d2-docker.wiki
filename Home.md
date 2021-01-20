
  * [ABOUT d2-docker](#about-d2-docker)
 
  * [TECHNICAL REQUIREMENTS](#technical-requirements)
    * [Ubuntu 18.04](#ubuntu-1804)
    * [Windows 10](#windows-10)
    * [MacOS X 5](#macos-x)

 
## ABOUT d2-docker

_D2-docker_ is a wrapper over _docker_ and _docker-compose_ that manages DHIS2 server instances from the command-line. D2-docker is implemented in Python 3 and provides both an executable and a Python module to extend from.

The CLI (command-line interface) resembles that of _docker-compose_​, with a set of custom command needed to interact with DHIS2 instances. A user familiar with the docker infrastructure can still use _docker_ to interact with the base infrastructure (containers, images, volumes, and so on) should they need to.

License: GNU GPL v3

![imagen](https://user-images.githubusercontent.com/15218936/101502276-0b622080-3971-11eb-92a1-84b86372eb6e.png)

## TECHNICAL REQUIREMENTS

D2-docker has been tested on ​ **GNU/Linux**​ (specifically, Ubuntu 18.04 and Arch Linux), ​ **Windows 10**​ and ​ **MacOS X** (​**10.14, Mojave**). A typical DHIS2 instance takes around 4-8GB of RAM, so make sure you have that free memory for all the servers you are planning to run simultaneously.

External dependencies:

- Python >= 3.5 (with setuptools)
- Docker >= 18
- Docker compose >= 1.17
- RAM memory: At least 4Gb for instance, preferably 8Gb.

### Ubuntu 18.04

`$ sudo apt install docker.io docker-compose python3 python3-setuptools`

### Windows 10

- Install Python: ​ https://www.python.org/downloads

    **NOTE:** Please ensure that while installing, the checkbox asking for adding Python to PATH is checked
- Install Docker Desktop: ​ https://docs.docker.com/docker-for-windows/install
- Configure Docker Desktop to give more memory to instance: _Settings​ -> Advanced​ -> Memory​_: 6400 Mb (modify to meet your needs).

![imagen](https://user-images.githubusercontent.com/15218936/101506066-4b2b0700-3975-11eb-8bb1-84bf6d0b5ca5.png)

**NOTE**:​ If your computer has more than 2 CPUs, we encourage you to increase the CPUs to 4, making DHIS2 dockers run more softly.

### MacOS X

Install [Docker Desktop](https://hub.docker.com/editions/community/docker-ce-desktop-mac).

![imagen](https://user-images.githubusercontent.com/15218936/101506571-d4dad480-3975-11eb-9311-2c3cc85148eb.png)

Once installed, go to Docker Notification icon, option _Preferences​_, tab _File Sharing_​ and add the directory _/usr/local/lib_:

![imagen](https://user-images.githubusercontent.com/15218936/101506689-f3d96680-3975-11eb-9bcb-9ad869c6f3a8.png)

Within tab _​Advanced_, increase the resources to fit your Dhis2 instance requirements:

![imagen](https://user-images.githubusercontent.com/15218936/101506796-15d2e900-3976-11eb-96ac-9fdfced72cfa.png)

Now, open a shell terminal. You should be an admin user to proceed. First, make sure your user can write in _/usr/local_​, brew needs write-access to the directory:

`$ sudo chown -R $(whoami):admin /usr/local`

And finally, install _python3_​ using _brew_​:

`$ brew install python3`

`$ brew postinstall python3`

**Important**:​ Once installed, you should run all _d2-docker​_ commands as root, so either start a root session (i.e. _sudo su-_), or prefix all _d2-docker​_ commands with ​**sudo**​.