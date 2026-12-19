---
title: Download ISO
nav_order: 1000
has_children: false
parent: ISO
---


# Download ISO




## Linux Mint 27 "Adrien"

* Linux Mint / [Download](https://linuxmint.com/download.php)
* Linux Mint / [Releases](https://linuxmint.com/download_all.php)

| Edition | Download | New Features | Release notes | 探索筆記 |
| ------- | -------- | ------------ | ------------- |
| Cinnamon Edition | [Download](https://linuxmint.com/edition.php?id=329) | [New Features](https://linuxmint.com/rel_adrien_whatsnew.php) | [Release notes](https://linuxmint.com/rel_adrien.php) | [探索筆記](https://samwhelp.github.io/note-about-linuxmint-cinnamon/) |
| MATE Edition | [Download](https://www.linuxmint.com/edition.php?id=331) | [New Features](https://linuxmint.com/rel_adrien_whatsnew.php) | [Release notes](https://linuxmint.com/rel_adrien.php) | [探索筆記](https://samwhelp.github.io/note-about-linuxmint-mate/) |
| Xfce Edition | [Download](https://www.linuxmint.com/edition.php?id=330) | [New Features](https://linuxmint.com/rel_adrien_whatsnew.php) | [Release notes](https://linuxmint.com/rel_adrien.php) | [探索筆記](https://samwhelp.github.io/note-about-linuxmint-xfce/) |


| EDGE Edition | Download | More Info |
| --- | --- | --- |
| Cinnamon Edition | [Download](https://www.linuxmint.com/edition.php?id=314) | [More Info](https://linuxmint-user-guide.readthedocs.io/en/latest/edge.html) |


* [HWE ISOs](https://www.linuxmint.com/hwe.php)




## 下載腳本

* [下載腳本](https://github.com/samwhelp/linuxmint-adjustment/tree/main/core/iso/boot-iso/boot-iso-via-grub/demo-boot-linuxmint-27-iso)




## 下載點

> 可以到「Linux Mint / [Download](https://www.linuxmint.com/download.php)」或是「Linux Mint / [Releases](https://linuxmint.com/download_all.php)」找到下載點。

> 例如可以找到「[https://mirrors.kernel.org/linuxmint/stable/27/](https://mirrors.kernel.org/linuxmint/stable/27/)」。




## 下載方式


### iso-download.txt

先產生一個檔案「`iso-download.txt`」，內容如下

```
https://mirrors.kernel.org/linuxmint/stable/27/linuxmint-27-cinnamon-64bit.iso
https://mirrors.kernel.org/linuxmint/stable/27/linuxmint-27-mate-64bit.iso
https://mirrors.kernel.org/linuxmint/stable/27/linuxmint-27-xfce-64bit.iso

https://mirrors.kernel.org/linuxmint/stable/27/sha256sum.txt
https://mirrors.kernel.org/linuxmint/stable/27/sha256sum.txt.gpg
```




### iso-download.sh

接著執行下面的指令，就會下載剛剛「`iso-download.txt`」裡面所列的檔案

``` sh
wget -c -i iso-download.txt
```

> 關於「`-c`」指的是續傳

> 關於「`-i iso-download.txt`」，指的是下載「`iso-download.txt`」裡面所列的檔案




## Boot ISO

> 簡單「[驗證](#驗證)」過「下載完成的ISO檔案」，接下來可以選擇不同的「[Boot ISO](https://samwhelp.github.io/note-about-linuxmint/read/core/iso/boot-iso.html)」方式。

* [How to verify your ISO image](https://linuxmint-installation-guide.readthedocs.io/en/latest/verify.html)




## 驗證


### sha256sum

* [man sha256sum](https://manpages.ubuntu.com/manpages/jammy/man1/sha256sum.1.html)

執行

``` sh
wget -c https://mirrors.kernel.org/linuxmint/stable/27/sha256sum.txt

sha256sum -c sha256sum.txt
```

或是執行

``` sh
sha256sum -c --ignore-missing sha256sum.txt
```

會看到類似如下的內容

```
linuxmint-27-cinnamon-64bit.iso: OK
linuxmint-27-mate-64bit.iso: OK
linuxmint-27-xfce-64bit.iso: OK
```
