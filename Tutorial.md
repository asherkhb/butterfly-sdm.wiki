# Docker + eButterfly SDM: An Hands-On Tutorial
This tutorial includes a full walk-through of creating a Docker image that executes a series of R scripts to model butterfly species distributions. The SDM ("Species Distribution Model") code used is from [Jeff Oliver](https://github.com/jcoliver), and can be found in the [eButterfly SDM repository](https://github.com/jcoliver/ebutterfly-sdm).

This tutorial is intended for beginners, although a working knowledge of the linux command line is expected.

#### Learning Objectives
* Launching and accessing a cloud-based virtual machine using [CyVerse](http://www.cyverse.org/) [Atmosphere](https://atmo.cyverse.org/).
* Designing a simple [Docker](https://www.docker.com/what-docker) project.
* Using Git to track & manage a project.
* Creating a [Dockerfile](https://docs.docker.com/engine/userguide/eng-image/dockerfile_best-practices/).
* Building a [Docker Image](https://docs.docker.com/glossary/?term=image) from a Dockerfile.
* Managing Docker images.
* Using volumes to manage data.

## Step 1: Launching & Accessing a Virtual Machine
1. Register for CyVerse: https://user.cyverse.org/register
2. Request access to the Atmosphere cloud.
    * 2.1 Navigate to the CyVerse Services/Available Page: https://user.cyverse.org/services/available
    * 2.2 Under "Atmosphere", select "Request Access".
    * 2.3 Wait until request is approved.
3. Launch virtual machine.
    * 3.1 Navigate to the Atmosphere Cloud dashboard: https://atmo.cyverse.org/application/dashboard
    * 3.2 Log in using your CyVerse credentials.
    * 3.3 Under "Getting Started", select "Launch New Instance".
    * 3.4 In the search bar, enter "Centos 6.5 Nogui"
    * 3.5 Select the "iPlant Centos 6.5 NoGUI Base3" (or similar)
    * 3.6 In the upper right corner, select "Launch"
    * 3.7 Complete the Basic Options <insert image here>
    * 3.8 Select "Launch Instance"
    * 3.9 Wait until "Status" is listed as "Active".
4. SSH into virtual machine.
    * 4.1 Obtain the virtual machine's IP Address from the Atmosphere web portal.
    * 4.2 SSH into virtual machine, using the IP address and your CyVerse credentials.
        * On Mac or Linux, from Terminal: `ssh <username>@<ip_address>`
        * On Windows, probably use PuTTY: https://mediatemple.net/community/products/dv/204404604/using-ssh-in-putty-

## Step 2: Design your Docker Project
