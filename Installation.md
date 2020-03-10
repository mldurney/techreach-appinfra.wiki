# Installation

In order to run this repo, you will need to have a web/app development environment with the following installed:

* Git
* PHP
* mySQL
* Apache Server
* NodeJS
* JDK/SDK tools
* Android Studio

There are many ways to achieve this working environment and any environment fulfilling the requirements is fine. However, some paths are easier than others! Below, we give a step-by-step guide for setting up your environment on Windows/MacOS/Linux. We hope this guide protects you from future headaches and from raging at the machine.

## Windows

### Clone Git repo

If you're reading these docs here on GitHub and are a Caltech CS student, I'd wager that you've seen Git a time or two before. However, it's 100% cool in you haven't, but you'll need to check out this guide on Git and cloning repositories first: [GitHub's Cloning a Repo](https://help.github.com/en/github/creating-cloning-and-archiving-repositories/cloning-a-repository)

For the sake of this tutorial, we're going to be working in your account's Downloads folder, but feel free to use a different working directory. Without further adieu, go into your preferred terminal, replace `[username]` with your account's username, and enter:

    cd C:\Users\[username]\Downloads
    git clone https://github.com/mldurney/techreach-appinfra

### Set-up a server

**Install Laragon Full**

This program installs most of the packages and tools you'll need, so you can have a working environment lickity-split! (You can technically install the Lite version, but you'd have to afterwards install some missing components. Save yourself the thought and effort by installing the Full version.
 
* Download the latest version of Laragon Full from [https://laragon.org/download/](https://laragon.org/download/)
* Follow the prompts, usually just clicking Next, maybe modifying options to your liking, and install away!
  * For this tutorial, `C:\laragon` and will be used as the installation destination

**Create symlink to repo**

* Open Command Prompt as Administrator
* Enter `mklink /D [link] [target]`
  * `[link]` is your Laragon installation directory + `[www\techreach]`
    * In this guide, `[link]` is `[C:\laragon\www\techreach]`
  * `[target]` is the `web` directory of your cloned repo
    * In this guide, `[target]` is `[C:\Users\[username]\Downloads\techreach-appinfra\web]`
    * Make sure you use the absolute, not relative, file path

**Install PHP and JS dependencies**

Open Laragon and click on the **Terminal** button. In this terminal, run the following commands to install the PHP and JS dependencies, modifying the path appropriately if your symlink is different:



**Set-up .evn file**

Go to the `web` directory in 

## MacOS

## Linux
