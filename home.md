# GDXRRW #

## Package Versions
GDXRRW 1.0.8, 10 Dec 2020:
built by R 4.0.3
* [Source Package](uploads/ac91604b5096323d45d9399095f079e8/gdxrrw_1.0.8.tar.gz)
* [Linux 64-bit binary](uploads/5a2937d72b84970ab6eb0c87c251f80f/gdxrrw_1.0.8_r_x86_64-redhat-linux-gnu.tar.gz)
* [OS X 64-bit binary](uploads/e0e6b4216da6889fd5717164502dbfd6/gdxrrw_1.0.8.tgz)
* [Windows 32- and 64-bit binary](uploads/26be34a900eb1934cadbac16167914cd/gdxrrw_1.0.8.zip)

GDXRRW 1.0.6, 9 May 2020:
built by R 4.0.0
* [Source Package](uploads/6000626ea6a93a77fbd5e870963fb2ce/gdxrrw_1.0.6.tar.gz)
* [Linux 64-bit binary](uploads/2b66208a3e30a560087049c34f95df67/gdxrrw_1.0.5_r_x86_64-redhat-linux-gnu.tar.gz)
* [OS X 64-bit binary](uploads/8541d166194ea03ecf28b5c48ee83351/gdxrrw_1.0.6.tgz)
* [Windows 32- and 64-bit binary](uploads/e4ba310c15a75b6c1a67c3003e8fd3ac/gdxrrw_1.0.6.zip)

GDXRRW 1.0.5, 27 Sep 2019:
built by R 3.6.1
* [Source Package](uploads/7acb20d97dfb5874e7f35350d8c1260b/gdxrrw_1.0.5.tar.gz)
* [Linux 64-bit binary](uploads/17b0723893065bf43403156cb83d6c46/gdxrrw_1.0.5_r_x86_64-redhat-linux-gnu.tar.gz)
* [OS X 64-bit binary](uploads/02df859a0b7adf1c57b22309d9705637/gdxrrw_1.0.5.tgz)
* [Windows 32- and 64-bit binary](uploads/77b47c5418e1c366d8da34a4ee741335/gdxrrw_1.0.5.zip)

GDXRRW 1.0.4, 10 Aug 2018:
built by R 3.5.1 - rename files after downloading to lose the _r351
* [OS X 64-bit binary](uploads/d20c572b9ced4d3eac82cb26f45d249a/gdxrrw_1.0.4_r351.tgz)
* [Windows 32- and 64-bit binary](uploads/957322b0b5dcf033a2fa56e831c978c4/gdxrrw_1.0.4_r351.zip)

GDXRRW 1.0.4, 19 Feb 2018:
binaries built with R version prior to 3.5
* [Source Package](uploads/5fe22812ade634b360b26e1cb27f0e01/gdxrrw_1.0.4.tar.gz)
* [Linux 64-bit binary](uploads/004e69bb66b5aa657bd9a74f5fc4808e/gdxrrw_1.0.4_r_x86_64-redhat-linux-gnu.tar.gz)
* [OS X 64-bit binary](uploads/aa3c1ec4612b4221fedd5ff25abb14fd/gdxrrw_1.0.4.tgz)
* [Windows 32- and 64-bit binary](uploads/bc5a471bf8a9c23acae07f3fce135822/gdxrrw_1.0.4.zip)

GDXRRW 1.0.2, 19 Oct 2016:
* Source Package
* Linux 64-bit binary
* OS X 64-bit binary
* Windows 32- and 64-bit binary

GDXRRW 0.5.4, 20 Apr 2015:
* Source Package
* Linux 64-bit binary
* OS X 64-bit binary
* Windows 32- and 64-bit binary

GDXRRW 0.5.1, 28 Jan 2015:
* Source Package
* Linux 64-bit binary
* OS X 64-bit binary
* Windows 32- and 64-bit binary

GDXRRW 0.2.0, 18 Oct 2012:
* Source Package
* Linux 64-bit binary
* OS X 64-bit binary
* Windows 32- and 64-bit binary

GDXRRW 0.0-4, 2 Jul 2012:
* Source Package
* Linux 64-bit binary
* OS X 64-bit binary
* Windows 32- and 64-bit binary

GDXRRW 0.0-3, 2 Nov 2011:
* Linux 64-bit binary
* OS X fat binary
* Windows 32- and 64-bit binary

GDXRRW 0.0-2, 16 Aug 2011:
* Linux 64-bit binary
* OS X fat binary
* Windows 32- and 64-bit binary

GDXRRW 0.0-1, 2 Aug 2011:
Initial alpha release
* Linux 64-bit binary
* OS X fat binary
* Windows 32- and 64-bit binary

# Package installation
The preferred way to install GDXRRW is using devtools package. Devtools can be installed by running the following command in R.
```
install.packages("devtools")
```

devtools can then be loaded
```
library(devtools)
```

GDXRRW can be installed as follows.
```
install_github("GAMS-dev/gdxrrw/gdxrrw")
```
To install a specific version of GDXRRW, the following command can be used.
```
install_github("GAMS-dev/gdxrrw/gdxrrw@vX.Y.Z")
```
GDXRRW can also be installed using the source/binary package files (using the download links above).

The GDXRRW package depends on the reshape2 package. Before installing GDXRRW you should install the reshape2 package, e.g. by running `install.packages(“reshape2”)`

* installing from source: In the R environment, navigate to the directory containing the source package file (see download links above), and, substituting the version number for a.b.c, type: `install.packages(“gdxrrw_a.b.c.tar.gz”)` or, depending on the version of R, `install.packages(“gdxrrw_a.b.c.tar.gz”,repos=NULL,type=“source”)`

* Linux installation: In the R environment, navigate to the directory containing the binary package file (see download links above), and, substituting the version number for a.b.c and the appropriate platform info, type: `install.packages(“gdxrrw_a.b.c_R_platform-info.tar.gz”)` or, depending on the version of R, `install.packages(“gdxrrw_a.b.c_R_platform-info.tar.gz”,repos=NULL)`

* OS X installation: In the R environment, navigate to the directory containing the binary package file (see download links above), and, substituting the version number for a.b.c, type: `install.packages(“gdxrrw_a.b.c.tgz”)` or, depending on the version of R, `install.packages(“gdxrrw_a.b.c.tgz”,repos=NULL)`

* Windows installation: In the R environment, navigate to the directory containing the binary package file (see download links above), and, substituting the version number for a.b.c, type: `install.packages(“gdxrrw_a.b.c.zip”)` or, depending on the version of R, `install.packages(“gdxrrw_a.b.c.zip”,repos=NULL)`

# FAQ

* How to install R packages in user space?\
If you are relatively new to R you may not have installed R packages before. More complete documentation on installing and managing packages is available in the R manual, but you can also follow these simple steps for getting set up to install packages in user space.
    1. Find out the name of the user-specific package installation directory: this is given by the command `Sys.getenv(“R_LIBS_USER”)`
    2. Verify that this directory exists. If it does not, then create it and restart R.
    3. Verify that this directory is now the first directory in the library installation/search path: do `.libPaths()`
    4. Do the installation, e.g. using one of the `install.packages` commands above.