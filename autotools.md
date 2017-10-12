无论是在Linux还是在Unix环境中，make都是一个非常重要的编译命令。不管是自己进行项目开发还是安装应用软件，我们都经常要用到make或 make install。利用make工具，我们可以将大型的开发项目分解成为多个更易于管理的模块，对于一个包括几百个源文件的应用程序，使用make和 makefile工具就可以轻而易举的理顺各个源文件之间纷繁复杂的相互关系。

但是如果通过查阅make的帮助文档来手工编写Makefile,对任何程序员都是一场挑战。幸而有GNU 提供的Autoconf及Automake这两套工具使得编写makefile不再是一个难题。
在GNU开源软件的发布中，最常用的套件就是autotools 了，这些小巧精致的工具不仅 可以帮助我们快速地建立工程，自动编写各级目录的Makefile,还能保证代码可移植性：C 语言中有些库函数并非每个系统都有，有些函数的名字还可能有差异，甚至同名函数在不同 的平台中甚至有不同的接口，又或者有些函数所依赖的库不同，再或者被声明在不同的头文 件中，这些千奇百怪的移植性问题，都被统统丢给了 autotools的系列工具去完成。

回顾一下，在各种Linux环境中，以源代码的方式安装GNU软件或者服务的三部曲都 是统一的，它们是：
Vincent0ubuntu:^/chOl/1.6$ ./configure vincentQubuntu:〜/ch01/1.6$ make vincent@ubuntu:〜/ch01/l.6$ make install

这里的configure就是由autotools系列套件生成的，而autotools的工作是不依赖具体平台环境的，也就是说，在各种不同的平台

本文将介绍如何利用 GNU Autoconf 及 Automake 这两套工具来协助我们自动产生 Makefile文件，并且让开发出来的软件可以像大多数源码包那样，只需"./configure", "make","make install" 就可以把程序安装到系统中。

这里的配置文件configure就是由autotools系列套件生成的，而autotools的工作是不依 赖于具体平台环境的。也就是说，在各种不同的平台下，只要先执行configure，配置脚本就 会自动根据当时当地的系统环境参数，正确地生成各级Makefile并进行编译，这为程序的可 移植性带来了前所未有的便利。与此同时，configure还支持许多有用的选项，可以进一步设置具体的编译环境，如自定义安装路径、自定义编译器名称、添加编译链接选项等。

一、首先检查是否安装了autotools工具 使用which命令
    aclocal    autoscan    autoconf    autoheader    automake

二、安装autotools
    由于的linux发行版本是red-hat系列的centos7，使用yum 安装autoconf以及automake，执行命令

```bash
yum install autoconf　　yum install zutomak
```

文件组织

首先，在一个工程项目代码中，每一个有源代码的目录都会对应一个Makefile文件，而 在工程的顶层路径下，会有一个所谓的顶层Makefile，除此之外，还需要一个定义了本工程 相关信息（如包名、版本等）config.h文件，这些文件全部由configure自动生成，如图1-40

![test](img/搜狗截图20171012175914.png)