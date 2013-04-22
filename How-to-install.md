```
This documentation is in early development stages like the plugin.
Although it is correct, it may contain grammar errors and wrong images.
Please don\'t blame on me!
```

## Requirements

* MyBB, of course. MyTwitter Connect works only with 1.6.x MyBB installations.
* [PluginLibrary][3], a set of useful functions for MyBB which lets MyTwitter Connect install on your board
* 10 minutes of your time

## 1. Create a Twitter application

First of all you have to create a Twitter application with some basic configuration options filled in.

Open [this link][1] and click on **Create a new application**. Fill the form as follows:

> **Name:** what you want  
> **Description:** what you want  
> **Website:** http://subdomain.example.com/forum/  
> **Callback URL:** same as above

In Website, enter your fully-qualified board's URL without the final index.php. Eg.: **http://subdomain.example.com/forum/**

**A Callback URL is required for MyTwitter Connect to work properly, otherwise it will return "An unknown error occured" when you'll try to login even if you have configured correctly the plugin.**

Accept Twitter's policy, fill in the CAPTCHA and finally create the application.

Then it's time to change the application's settings. Open your application and open the *Settings* tab. Scroll down until you find **Allow this application to be used to Sign in with Twitter** and enable it.

Save, and you're ready to read on.

## 2. Upload files

Download all the files provided either on GitHub or on the official Mods Site package and **upload them to your MyBB folder**. All of them are required for the plugin to work.

## 3. Install the plugin

Open your Admin Control Panel and, within the Plugins section, **Install & Activate** MyTwitter Connect.

## 4. Configure the plugin

As you may now notice, if you try to login clicking the button in your Forum's header you will be prompted with the following message:

![Configuration missing](http://f.cl.ly/items/0p0A1X1D0f3K2i2s071L/Schermata%2004-2456400%20alle%2018.33.01.png)

It means you haven't configured the Consumer Key or the Secret of your Twitter application. They are both long alphanumeric strings which are required for the plugin to exchange data between your board and your Twitter Application.

Open [Twitter Developers][1] and copy your application Consumer Key and Secret. You will need to paste them into MyTwitter Connect settings placed into your Admin Control Panel.

![App keys](http://f.cl.ly/items/1U403v0I2K3a1M0m0i0M/Schermata%2004-2456400%20alle%2018.37.04%20copia.png)

Copy them into your ACP.

![ACP fill-in](http://f.cl.ly/items/392p3X3X2L2y2y043G2H/Schermata%2004-2456400%20alle%2018.42.30%20copia.png)

And you're done. Now you can use MyTwitter Connect to login and register through Twitter!

At this point you can read the extended documentation (not available yet) to enrich your experience with MyTwitter Connect.

[1]: https://dev.twitter.com/apps
[3]: https://github.com/frostschutz/PluginLibrary