[Home]

# Deployment Steps

There are five steps to getting the User Navigator up and running in your environment:

## 1 - Download the Source

The latest stable version of User Navigator is always available as a github [release](https://github.com/Boemska/user-navigator/releases).  If you prefer to build from source, follow the steps in the repository README.md.  This will create the zip file containing two folders - `web` (front end) and `sas` (stored processes etc).

## 2 - Implement the backend

In the downloaded zip file, in the `sas` folder, you will find an SPK.  Import this SPK to a preferred location in metadata.  Secure this application by setting an ACT as appropriate on the parent folder.  Take note of the folder root in which these STPs were deployed (as it's used in the configuration in step 4).

## 3 - Implement the frontend

In the downloaded release, once unzipped, you will find a `web` folder.  The contents of this folder need to be deployed to your web server.  For 9.4 this location would be `/opt/sas94/config/Lev1/Web/WebServer/htdocs`.  It is recommended to make a parent folder (such as `usernavigator`) as this will form part of the url for your app.

## 4 - Configure

Inside the `web` folder there is a configuration file called `h54s.config`.  Within this, set the `metadataRoot` value to the folder root identified in step 2.

## 5 - Profit

Your app is now live!  Simply navigate to YOURHOST.DOMAIN:8080/usernavigator (where `YOURHOST` is the hostname of your SAS Web Server, `8080` is your port, and `/usernavigator` is the location in which the files were loaded in step 3).


