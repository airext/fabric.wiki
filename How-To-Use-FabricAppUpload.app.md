## Overview
Due to Fabric doesn't present an API for application upload, we have to use applications provided by Fabric to do this. But problem is that these applications are not designed to use in such way. As you can see upload application to Fabric platform is **not fully** resolved problem and we continue on it.

[FabricAppUpload.app](https://github.com/airext/fabric/tree/master/tools/FabricAppUpload.app) simulates standard workflow of Fabric app for Mac. It contains two parts:
* shell script that collects required information for build and provides it to inner Xcode project;
* Xcode project with custom build script for upload (same as for standard Xcode project).

## Requirements
* Mac OSX
* Xcode 
* Installed Fabric application for Mac

## Usage
* Launch [tools/FabricAppUpload.app](https://github.com/airext/fabric/tree/master/tools/FabricAppUpload.app)
* Input Fabric API_KEY
* Input Fabric BUILD_SECRET
* Select .IPA file
* Select .dSYM file
