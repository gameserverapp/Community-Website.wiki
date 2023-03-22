> **Warning**
> Due to updates on Digital Ocean is this guide no longer working. You can still use it for reference if you have experience.


This guide is setup to help you create your own server with Digital Ocean. You are not limited to Digital Ocean, but the steps might be a bit different.

# Setup your droplet
Order your [Digital Ocean LEMP server](https://cloud.digitalocean.com/droplets/new?size=s-1vcpu-1gb&appId=126452293&type=applications&image=lemp-20-04). 

1. Any $6/mo droplet is perfect for the job.
2. Pick a region that is closest to you.
3. Enter a name, like `community-website`

Now hit `Create Droplet`

# Prepare your domain
If you registered a web-domain somewhere, please make sure the DNS is ready. If you are unsure what this is, please consider using the GameserverApp-hosted community website.

1. Edit the DNS for your domain.
2. Create an `A-record` for your domain and set the IP for your droplet as the target.

In the example below, we configured a the domain `gsa.mywebsite.com`. Please note that each domain provider has a different way of setting this up. **If you do not understand or run into problems, please contact their support.**

![](https://i.imgur.com/HZFRjUv.png)

# Access console
Once the installation is completed, click `Access console` (a new window will open).
You will be asked to enter the username and password.

1. for `login:` enter **root**
2. for `password:` enter the password you received in your mail from Digital Ocean

If asked to change the password, **please (!) pick a strong password** and make sure to remember it / write it down somewhere save.

# Run Community website installer
In the console, paste
``
wget -O install.sh https://raw.githubusercontent.com/GameserverApp/Community-Website/master/scripts/install.sh && chmod +x install.sh && bash install.sh
`` and press `enter`