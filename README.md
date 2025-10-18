# Create P2S VPN Connection on Azure

**There are 5 objectives with this lab:**
* Connect to the User VM and Generate a Self-Signed Certificate
* Export the Root Certificate Public Key
* On the VPN Gateway, Paste the Public Certificate Data
* Download the VPN Client and Install It On the User VM
* Test Connectivity


## Connect to the User VM and Generate a Self-Signed Certificate

Alright so this process is entirely new to me. The only P2S VPN connections I've ever worked with were Cisco AnyConnect and I never actually had to set that up from scratch. Yes, I created user profiles and instructed people on how to download the client, connect to the server, and user their credentials. I've never had to set up AnyConnect from Day 0 though. 

With that being said, I have the same situation with Azure P2S VPNs but today is the perfect day to learn!

Lets get logged into our A Cloud Guru (ACG) lab environment. Here, you'll see our pre-generated resources such as our resource group (RG), virtual network gateway, user virtual machine (VM), and many more resources. 

![Image](AzureP2S1.png) 

We'll first connect to our User VM using an RDP connection to it's public IP (PIP). Navigate to our User VM and on the left-hand side, click on the Connection > Connection blade. Select `Download RDP file` and enter in your credentials to get logged into the VM. 

![Image](AzureP2S2.png) 

Now ACG provided us with a script to create our own self-signed certificate and a client certificate. I'm familiar with certificates in the Cisco and Linux senses but we'll review it here for further understanding. 

The first script creates the self-signted certificate. This User VM is basically acting like a local certificate authority (CA) for all of your remote connections. This is the root certificate that all other client certificates will authenticate to. The private root key stays on the VM. The public root key is stored in Azure on the VPN gateway. 

The client certificate is the second script which will be passed onto the remote connection devices so they can authenticate to the root public key.  

We'll save the specific certificate parameters of the script file to another lesson. That's the overall gist of what's happening. 

![Image](AzureP2S3.png)

## Export the Root Certificate Public Key

Now, we need to export our public key so we can upload it to our Azure VPN gateway. In your search, type in `certificates` and you'll see Manage user certificates. Click on this option

![Image](AzureP2S4.png)

Next, nagivate to the file using Certificates - Current User > Personal > Certificates and llok for P2SRootCert. Right click this file, click All Tasks and click Export. You'll now be presented with an Export Wizard that will guide you through the export process. We followed the exact directions in this [Public Key Export Guide](https://your-link-here.com) how-to guide. 

![Image](AzureP2S5.png)

I exported the file to my Desktop so here's the icon after this process is completed. 

![Image](AzureP2S6.png)

Open your publickey file using Notepad and copy everything between Begin and End Certificate lines. We're going to paste this into our VPN Gateway. 

![Image](AzureP2S7.png)

## On the VPN Gateway, Paste the Public Certificate Data

Now, back in the portal, lets go over to our virutal network gateway resource. Click on Settings > Point-to-site configurations. We're going to give our configuration the name `p2spublickey` and copy & paste our certificate from our User VM into the public certificate data field. You should get a green checkmark if it works properly. Don't forget to hit Save at the top of the page!

![Image](AzureP2S8.png)


## Download the VPN Client and Install It On the User VM

Now, lets download our VPN client and upload it to our User VM. 

![Image](AzureP2S9.png)

Once the zip file is downloaded, unzip the file and copy the entire folder to the Desktop of your User VM.

![Image](AzureP2S10.png)

Click on the folder and navigate to the WindowsAmd64 folder. Then, click on VpnClientSetupAmd64 to get started. We'll be choosing ther `servervnet` to test connectivity.

![Image](AzureP2S11.png)

We'll be choosing ther `servervnet` to test connectivity.


![Image](AzureP2S12.png)



## Test Connectivity

Okay now within our User VM, click on the network icon (should look like a computer with an Ethernet cable) and search for the servervnet option. Lets connect to this and see if we're able to ping our Server VM via Powershell on Command Prompt. We can also check our IP address information to see if we get a 172.X.X.X IP address. 

![Image](AzureP2S13.png)

Follow the prompt to connect. 

![Image](AzureP2S14.png)

It should say Connected afterwards. Now lets try to ping the private IP of the Server VM. The IP address in our lab was `10.1.0.4` which you can find on the Server VM's network interface card (NIC). 


![Image](AzureP2S15.png)

The ping came back successful! That means that we've established connectivity using a P2S VPN connection from our User VM to our Server VM. Remember, these two VMs are in different VNets so for them to be able to communicate, that would have to be peered, talking via network appliance, or a virtual network gateway. We set up a virtual network gateway between the VNet and the server VM. 

## Personal Notes

This was quite a long lab but I've learned a few things so I'm grateful for that. 