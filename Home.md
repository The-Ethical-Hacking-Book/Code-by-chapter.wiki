## Welcome to the _Ethical Hacking: A Hands-on Introduction to Breaking In_ wiki page. 
This will serve as a good starting point to solve some of the most common issues faced when working through the book, authored by Daniel Graham. This wiki page will be ever evolving as technologies and software evolve or become obsolete. With your help in the **Discord** server, we can ensure that everyone can have a great, first time hands on experience. Please reach out to NomadNightmare with any issues that may not be covered in this page. Big thanks to _PenReshwet_, _ChicoDude112_, and _Kusikabe_ for your help in creating this page.

### Setting up the VM's

#### VirtualBox

Before we begin to set up the virtual machines, your virtual sandbox, we need to download and install VirtualBox. This will be the main program that will store, and run, all of our virtual computers. A Quote from chapter one `Think of VirtualBox as a program that lets you build virtual computers.`

We can download VirtualBox from [here](https://www.virtualbox.org/wiki/Downloads). Once we have it downloaded and installed we can begin to build the virtual computers we will be using in the lab.

#### 7zip (Windows)

If you have 7zip, you can bypass this step. A few of the images we are going download here will not properly extract with the default tools on a Windows PC. Travel to the [7zip](https://7-zip.org/download.html) page and select the 64-bit Windows x64 executable. This will ensure we can properly extract some of the Operating System images we will be downloading.

#### PfSense

PfSense acts as a router and a firewall for the virtual machines we will be using. Since we are going to be using machines that are vulnerable by design, and running active attacks, we are going to need a bit more security. Travel to the [PfSense](https://www.pfsense.org/download/) download page, select the amd64 Architecture, and then the DVD Image (ISO) Installer. Click the Download button. The PfSense image is compressed, so we need to utilize the **7zip** program to extract the .vmdk file.

Once the file is extracted, we will begin to create our PfSense machine. To do so, open up the VirtualBox software and click the **New** button. On the screen that pops up, we can name the machine. PfSense should be fine. If you have a preference on where you want the virtual machine saved, you can do so by changing the folder. In the ISO drop down, we are going to select the .iso file that we extracted from the zipped file. In the _Type_ drop down, we want to select **BSD**, followed by **FreeBSD (64-bit)** for the _Version_, and click Next.

On this page, titled **_Hardware_**, we can leave the _Base Memory_ at 1024 MB. We do, however want to change the processors for this machine to **2** (two). Once we have this set up, we can click next to the **_Virtual Hard Disk_**. No changes are necessary here, so we can click next once more. Click finish.

One last thing we have to change are the network settings for PfSense. Click the **Settings** button at the top of the machine details. In the left hand pane, we will select the **_Network_** tab. Here the **Adapter 1** can be left for a moment. We want to select the **Adapter 2** tab and click the box for _Enable Network Adapter_. Select _Internal Network_ from the **Attached to:** drop down, and give it the name **_Internal LAN_**. Click the okay button, and we can run the machine.

Now go ahead and start the pfsense machine because we still need to install the operating system from the .iso we downloaded earlier. Once the machine loads you will be met with a copyright screen and you may notice that clicking with your mouse does not cause anything to happen. To interact and navigate this machine you will need to use your keyboard. Once you hit accept you should choose the option **Install** and then choose the keymap that is best for you (in most cases default is best). The last important step will be to choose your partitioning method. For this machine you will want to choose **AUTO (UFS) BIOS**. Once the OS is installed go ahead and shutdown the machine by closing the window. 

Once the installation is complete you will need to remove the installation media from the VM otherwise instead of booting the installation we made pfsense will try to install again. To do this go to setting choose storage and remove the **.iso** from the device list. Now you should be able to run the pfsense machine as intended. Don't worry about needing to log in for now as just powering the machine will let it function as your "router/firewall". 

_If there is no internet for the PfSense, shutdown the machine. Open the settings back up, and change **Adapter 1** from **_NAT_** to **_Bridged_**._

#### Metasploitable

Metasploitable will be one of two machines that we will be using for the targets in our labs. You can download Metasploitable from this [link](https://sourceforge.net/projects/metasploitable/), and once downloaded we can start with the install process. After the file is extracted, we will open the VirtualBox main screen. Select the **New** button again, and on the first page name the machine. Metasploitable should be good for the machine name, and let's make that the ***OS*** type is Linux and its **Version** is Ubuntu (64 bit), and click **Continue**. On the Memory [1] size page, we will allocate 4 processors and 4 GB (roughly 4000) for memory.

When we are prompted to select a hard disk, we need to select **use extisitng virtual hard disk file**. Click on the folder icon, and browse to the file location where we unzipped the Metasploitable download. Select the _.vdmk_ file and click the **create** button. Once the machine has been created, right click on the machine name and open the settings. We need to click on _Network_ and enable _Adapter 1_, adding into the "***Internal Lan***" we created earlier in PfSense, under the _Interanl Network_ selection in the _Attached to_ drop down.

Once we have the settings updated, we can start the machine. Once the machine loads, it should display the _Metasploitable_ logo in the terminal. The username and password for Metasploitable is _msfadmin_

'**NOTE**' _When entering the password into metasploitable (or any shell for that matter) the screen will **NOT** show what characters have been entered for security reasons._

'**NOTE**' _If the mouse disappears when the machine starts it is noraml. This is the machine capturing the mouse pointer. If it happens, press the Right **CTRL** button (for Windows and Linux) or **CTRL-ALT** (for macOS) to._

#### Kali linux

The operating system we will use to "_hack_" the other machines in our lab is [Kali Linux](https://kali.org/get-kali/#kali-virtual-machines), which contains almost all of the tools we will use. When we get to the download site, we need to select the VirtualBox image for your host system _(usualy 64-bit)_. Once downloaded, we will unzip with 7zip like we did with PfSense. After we unzip the folder find the ***OVA*** file in the folder and right click and selecting **Open With** and choose VirtualBox. There should be a prompt with _preconfigured_ settings that pops up. On the left side of the page, click the folder icon and select the ***OVA*** file.

The machine will most likely start when we finish these settings, but we will want to shutdown the machine to make the neccessary changes to the machines network. Once again we will add the _Internal LAN_ to Adapter 1. Start the Kali machine once these changes are complete. If you are met with a blank screen while the machine is running, make sure that the **PAE/NX** check box is selected in the ***Settings -> General -> processors*** tab. Once the machine fully boots, you should arrive at the Kali login screen. The default password and username for the machine are kali.


[1] This does not follow the setup guide in the book due to an issue that seems to happen between _Virtual Box_ and _Metasploitable_
