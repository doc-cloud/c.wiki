无论是在Linux还是在Unix环境中，make都是一个非常重要的编译命令。不管是自己进行项目开发还是安装应用软件，我们都经常要用到make或 make install。利用make工具，我们可以将大型的开发项目分解成为多个更易于管理的模块，对于一个包括几百个源文件的应用程序，使用make和 makefile工具就可以轻而易举的理顺各个源文件之间纷繁复杂的相互关系。

但是如果通过查阅make的帮助文档来手工编写Makefile,对任何程序员都是一场挑战。幸而有GNU 提供的Autoconf及Automake这两套工具使得编写makefile不再是一个难题。

这里的configure就是由autotools系列套件生成的，而autotools的工作是不依赖具体平台环境的，也就是说，在各种不同的平台

本文将介绍如何利用 GNU Autoconf 及 Automake 这两套工具来协助我们自动产生 Makefile文件，并且让开发出来的软件可以像大多数源码包那样，只需"./configure", "make","make install" 就可以把程序安装到系统中。

一、首先检查是否安装了autotools工具 使用which命令
    aclocal    autoscan    autoconf    autoheader    automake

二、安装autotools
    由于的linux发行版本是red-hat系列的centos7，使用yum 安装autoconf以及automake，执行命令

```bash
yum install autoconf　　yum install zutomak
```