## Overview
Due to Fabric doesn't present an API for application upload, we have to use applications provided by Fabric to do this. But problem is that these applications are not designed to use in such way. So, note that upload application to Fabric platform is **not fully** resolved problem.

[FabricAppUpload.app](https://github.com/airext/fabric/tree/master/tools/FabricAppUpload.app) simulates standard workflow of Fabric app for Mac. It contains two parts:
* shell script that collects required information for build and provides it to inner Xcode project;
* Xcode project with custom build script for upload (same as for standard Xcode project).

## Requirements
* Mac OSX
* Xcode 
* Installed Fabric application for Mac

## Usage
Go to `tools` directory and launch [FabricAppUpload.app](https://github.com/airext/fabric/tree/master/tools/FabricAppUpload.app) application:

![](https://raw.githubusercontent.com/wiki/airext/fabric/images/fabricappupload-launch-application.png)

Enter Fabric API_KEY:

![](https://raw.githubusercontent.com/wiki/airext/fabric/images/fabricappupload-enter-api-key.png)

You can find API_KEY in your organization settings page on [fabric.io](https://fabric.io/settings/organizations):

![](https://raw.githubusercontent.com/wiki/airext/fabric/images/fabricappupload-find-api-key.png)

Enter Fabric BUILD_SECRET:

![](https://raw.githubusercontent.com/wiki/airext/fabric/images/fabricappupload-enter-build-secret.png)

You can find BUILD_SECRET in your organization settings page on [fabric.io](https://fabric.io/settings/organizations):

![](https://raw.githubusercontent.com/wiki/airext/fabric/images/fabricappupload-find-build-secret.png)

Select .IPA file:

![](https://raw.githubusercontent.com/wiki/airext/fabric/images/fabricappupload-select-ipa-file.png)

Select .dSYM file:

![](https://raw.githubusercontent.com/wiki/airext/fabric/images/fabricappupload-select-dsym-file.png)

That's all!