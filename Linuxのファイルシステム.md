# ファイルシステムとは
> ファイルシステムは、コンピュータのリソースを操作するための、オペレーティングシステム (OS) が持つ機能の一つ。ファイルとは、主に補助記憶装置に格納されたデータを指すが、デバイスやプロセス、カーネル内の情報といったものもファイルとして提供するファイルシステムもある。(wikipedia)
# ファイルシステムの特徴
ファイルシステムにはたくさんの種類がある。OS毎に主に使われるファイルシステムの種類が異なる。
時代の流れとともに、ファイルシステムも進化している。例えば、MS-DOSの時代は、ファイル名について以下のような制約があった。
* 英数字とアンダーラインはOK,日本語などはダメ
* ファイル名は8文字まで、拡張子は3文字まで

ファイル名のほかに、ファイルシステムを特徴づけるものとして以下のような項目がある。

* 一つのファイルの最大サイズ
* 一つのボリュームの最大サイズ
* 一つのディレクトリに格納できるファイルの最大数
* パス名の最大の長さ
* アクセス権の種類
* 暗号化

また、大きな変化としては、ジャーナリング機能を持ったファイルシステムが登場したこと。耐障害性が向上した。
ext2 は非ジャーナリングファイルシステムで ext3,ext4 はジャーナリングファイルシステムである。
XFS、JFSもジャーナリング機能を持つ。

WindowsではNTFSがジャーナリング機能を持つ。MacOSでは、HFS+, APFSがジャーナリング機能を持つ。
# OSとファイルシステム
## Linux
 * ext2/ext3/ext4
 * XFS
 * JFS

## Windows
 * FAT12/FAT16/VFAT/FAT32
 * exFAT
 * NTFS
## MacOS X
 * HFS
 * HFS Plus
 * APFS
# Linux の仮想ファイルシステム(VFS)
Linux はアプリケーションが具体的なファイルシステムの種類を意識せずに済むように仮想ファイルシステム VFS(Virtual File System)を利用している。

次に示す図は
[VFSとファイルシステムの基礎技術 (2/2)](http://www.atmarkit.co.jp/ait/articles/0305/20/news002_2.html)
からの引用。
> ![図1 ファイルシステムの位置](http://image.itmedia.co.jp/ait/articles/0305/20/r8g01.gif)

> ![図5 書き込み時の流れ](http://image.itmedia.co.jp/ait/articles/0305/20/r8g05.gif)

IBM Developper Works [Linux 仮想ファイルシステム・スイッチの徹底調査](https://www.ibm.com/developerworks/jp/linux/library/l-virtual-filesystem-switch/index.html) からの引用。

![図 1. さまざまなファイルシステムとストレージ・デバイスに対して抽象化層が提供する統一されたインターフェース](https://www.ibm.com/developerworks/jp/linux/library/l-virtual-filesystem-switch/figure1.gif)

# 参考URL
 * [ファイルシステム(wikipedia)](https://ja.wikipedia.org/wiki/%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E3%82%B7%E3%82%B9%E3%83%86%E3%83%A0)
 * [Apple ファイルシステムの詳細](https://developer.apple.com/jp/documentation/FileManagement/Conceptual/FileSystemProgrammingGuide/FileSystemDetails/FileSystemDetails.html)
 * [知っておきたいLinuxファイルシステムの概念](https://qiita.com/tutuz/items/539d429729d5819de0aa)
 * [【ざっくり概要】Linuxファイルシステムの種類や作成方法まとめ！](https://eng-entrance.com/linux-make-filesystem)
 * [第9回 Windowsのファイルシステムの概要とFATファイルシステム (1/2)](http://www.atmarkit.co.jp/ait/articles/1507/16/news034.html)
 * [File Allocation Table(wikipedia)](https://ja.wikipedia.org/wiki/File_Allocation_Table#VFAT)
 * [ファイルシステム(NTFS、exFAT、FAT32、FAT16)の違いについて](http://faq.buffalo.jp/app/answers/detail/a_id/1079)
 * [Design and Implementation of the Second Extended Filesystem](http://e2fsprogs.sourceforge.net/ext2intro.html)