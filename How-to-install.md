## Requirements

* MyBB, of course. MyTwitter Connect works only with 1.6.x MyBB installations.
* [PluginLibrary][3], a set of useful functions for MyBB which lets MyTwitter Connect install on your board
* 10 minutes of your time
* cURL installed and running on your PHP server

## 1. Set up the Twitter application

First of all you have to create a Twitter application with some basic configuration options filled in.

### 1. Create the app

Open [this link][1], sign in and click on **Create a new application**.

![](http://i.imgur.com/5AYjpEW.png)

Fill the form as follows:

> **Name:** what you want  
> **Description:** what you want  
> **Website:** http://subdomain.example.com/forum/  
> **Callback URL:** same as above

In Website, enter your fully-qualified board's URL without the final index.php. Example: **http://subdomain.example.com/forum/**

**A Callback URL is required for MyTwitter Connect to work properly, otherwise it will return "An unknown error occured" when you'll try to login even if you have configured correctly the plugin.**

![](http://i.imgur.com/leM7kSw.png)

Accept Twitter's policy, fill in the CAPTCHA and finally create the application.

### 2. Adjust settings

Open your application and open the *Settings* tab. Scroll down until you find **Allow this application to be used to Sign in with Twitter** and enable it.

![](http://i.imgur.com/XrjQ15n.png)

### 3. Optionals

If you are willing to use the **tweet on user's timeline** feature, you must tune permissions that your application will ask to your users. Open the **Permissions** tab.

![](http://i.imgur.com/kXmx7tk.png)

Choose **Read/write access** if you want to use it, otherwise set it to **Read access**.

![](http://i.imgur.com/p8CemMy.png)

Save, and you're ready to read on.

## 2. Upload files

Download all the files provided either on GitHub or on the official Mods Site package and **upload them to your MyBB folder**. All of them are required for the plugin to work.

## 3. Install the plugin

Open your Admin Control Panel and, within the Plugins section, **Install & Activate** MyTwitter Connect.

## 4. Configure the plugin

As you may now notice, if you try to login clicking the button in your Forum's header you will be prompted with the following message:

![](http://img339.imageshack.us/img339/1268/schermata042456408alle1.png)

It means you haven't configured the Consumer Key or the Secret of your Twitter application. They are both long alphanumeric strings which are required for the plugin to exchange data between your board and your Twitter Application.

Open [Twitter Developers][1] and copy your application Consumer Key and Secret. You will need to paste them into MyTwitter Connect settings placed into your Admin Control Panel.

![](http://img802.imageshack.us/img802/1268/schermata042456408alle1.png)

Copy them into your ACP.

![](http://img692.imageshack.us/img692/1268/schermata042456408alle1.png)

And you're done. Now you can use MyTwitter Connect to login and register through Twitter!

At this point you can read the [extended documentation][2] to enrich your experience with MyTwitter Connect.

[1]: https://apps.twitter.com
[2]: https://github.com/Shade-/MyTwitter-Connect/wiki/Extended-documentation
[3]: https://github.com/frostschutz/PluginLibrary