This guide is setup to help you create your own server with Digital Ocean. You are not limited to Digital Ocean, but the steps might be a bit different.

# Setup your droplet
Order your [Digital Ocean LEMP server](https://cloud.digitalocean.com/droplets/new?i=f11f82&appId=51114830&type=applications&size=s-1vcpu-1gb&region=ams3). 

1. A $5 /mo droplet is perfect for the job.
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

# Setup an SSL certificate for your website
For security purposes, you should setup an SSL certificate. 

**Replace DOMAIN with your full domain.**

`certbot --nginx -d DOMAIN`