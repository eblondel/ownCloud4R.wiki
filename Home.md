# ownCloud4R - R Interface to 'ownCloud'

``ownCloud4R`` intends to provide an interface in R to the [ownCloud](https://owncloud.org/) storage platform.

> Inception date: 2019-09-05
> CRAN release: ASAP

***

If you wish to sponsor ownCloud4R, do not hesitate to [contact me](mailto:emmanuel.blondel1@gmail.com) 

***

**Table of contents**

[**1. Overview**](#package_overview)<br/>
[**2. Package status**](#package_status)<br/>
[**3. Credits**](#package_credits)<br/>
[**4. User guide**](#user_guide)<br/>
&nbsp;&nbsp;&nbsp;[4.1 Installation](#install_guide)<br/>
&nbsp;&nbsp;&nbsp;[4.2 'ownCloud' R manager](#ownCloudManager)<br/>
&nbsp;&nbsp;&nbsp;[4.3 'ownCloud' General functions](#ownCloudManager-general)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[4.3.1 Get 'ownCloud' version](#ownCloudManager-general-version)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[4.3.2 Get 'ownCloud' capabilities](#ownCloudManager-general-capabilities)<br/>
&nbsp;&nbsp;&nbsp;[4.4 'ownCloud' WebDAV functions](#ownCloudManager-webdav)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[4.4.1 List collections/files](#ownCloudManager-webdav-listfiles)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[4.4.2 Make a collection](#ownCloudManager-webdav-makecollection)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[4.4.3 Upload a file](#ownCloudManager-webdav-uploadfile)<br/>
[**5. Issue reporting**](#package_issues)<br/>

<a name="package_overview"/>

### 1. Overview and vision
***

``ownCloud4R`` intends to provide an interface in R to the [ownCloud](https://owncloud.org/) storage platform, including support for File Sharing REST API and WebDAV API.

<a name="package_status"/>

### 2. Development status
***

``ownCloud4R`` has been started on 2019-09-06 and is under active development, with a plan to release ASAP a first version in CRAN.

<a name="package_credits"/>

### 3. Credits
***

(c) 2019, Emmanuel Blondel

Package distributed under MIT license.

If you use ``ownCloud4R``, i would be very grateful if you can add a citation in your published work. By citing ``ownCloud4R``, beyond acknowledging the work, you contribute to make it more visible and contribute to its growing and sustainability.

You can get the preferred citation by using the ``ownCloud4R`` Document Object Identifier (DOI): [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.3401578.svg)](https://doi.org/10.5281/zenodo.3401578)


<a name="user_guide"/>

### 4. User guide
***

<a name="install_guide"/>

#### 4.1 How to install ownCloud4R in R

The development version can be installed from GitHub
```R
install.packages("devtools")
```
Once the devtools package loaded, you can use the install_github to install ``ownCloud4R``. By default, package will be installed from ``master`` which is the current version in development (likely to be unstable). 

```R
require("devtools")
install_github("eblondel/ownCloud4R")
```

<a name="ownCloudManager"/>

#### 4.2 'ownCloud' R Manager

In order to user 'ownCloud' from R, you need to create an interface in R to the 'ownCloud' of your choice. This is done with the class ``ownCloudManager``, as follows:

```R
owncloud <- ownCloudManager$new(
   url = "http://localhost:8080", 
   user = "<username>", 
   pwd = "<password>",
   logger = "INFO"
)
```
You can define the level of logger: "INFO" to get ``ownCloud4R`` logs, "DEBUG" for all internal logs (such as as Curl details).

<a name="ownCloudManager-general"/>

#### 4.3 'ownCloud' general functions

<a name="ownCloudManager-general-version"/>

#### 4.3.1 Get 'ownCloud' version

```R
owncloud$getVersion()
```

<a name="ownCloudManager-general-capabilities"/>

#### 4.3.1 Get 'ownCloud' capabilities

```R
owncloud$getCapabilities()
```


<a name="ownCloudManager-webdav"/>

#### 4.4 'ownCloud' WebDAV functions

[ownCloud4R](https://github.com/eblondel/ownCloud4R) supports the 'ownCloud' WebDAV protocol.

<a name="ownCloudManager-webdav-listfiles"/>

#### 4.4.1 List collections/files

By default, the ``listFiles``` method will list the collections/files located at the root of your cloud. 

```R
owncloud$listFiles()
```

To interrogate subfolders, use the ``relpath`` argument:

```R
owncloud$listFiles(relPath = "<subfolder>/<subsubfolder>")
```

<a name="ownCloudManager-webdav-makecollection"/>

#### 4.4.1 Make a collection

To create a collection, use the ``makeCollection`` method. If you need to create a collection within a folder, specify the ``relPath`` argument, or ignore it to create a collection at root.

```R
owncloud$makeCollection("newfolder0", relPath = "<subfolder>/<subsubfolder>")
```

It is also possible to create nested collections (folders) in one shot. To do so, just specify the collections names as string separating each collection name by '/'. The following example creates 3 nested collections at root:

```R
owncloud$makeCollection("newfolder0/newfolder1/newfolder2")
```

<a name="ownCloudManager-webdav-uploadfile"/>

#### 4.4.1 Upload a file

To upload a file, use the ``uploadFile`` method.  If you need to upload a file within a folder, specify the ``relPath`` argument, or ignore it to upload a file at root. The following example upload shows how to upload file into the above nested collections:

```R
owncloud$uploadFile("<myfile>", relPath = newfolder0/newfolder1/newfolder2")
```

<a name="package_issues"/>

### 5. Issue reporting
***

Issues can be reported at https://github.com/eblondel/ownCloud4R/issues


