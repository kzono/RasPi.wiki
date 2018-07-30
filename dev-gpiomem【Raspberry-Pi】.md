# RaspberryPi固有の特殊ファイル /dev/gpiomem

/dev/mem は読み書きするのに root権限が必要。それだと使いにくいので、root権限なしで使えるようにしたのが /dev/gpiomem 。

# 参考URL
 * [ARM Assembly Language Using the Raspberry Pi](https://bob.cs.sonoma.edu/IntroCompOrg-RPi/intro-co-rpi.html)
 * elinux.org [RPi GPIO Code Samples](https://elinux.org/RPi_GPIO_Code_Samples)
 * [RPi3で物理アドレスを叩いてLEDを点灯](http://d.hatena.ne.jp/seinzumtode/20171019/1508403581)
 * [Raspberry pi で AP のレジスタをC言語で直接変更して GPIO を操作する](http://katogiso-tech.hatenablog.com/entry/2017/11/05/221613)
 * [Raspberry pi で AP のレジスタを操作する前に](http://katogiso-tech.hatenablog.com/entry/2017/11/05/164432)
 * [mmapでのGPIO設定](http://d.hatena.ne.jp/kwata8459/20150307/1425699984)
 * [[Lチカ] Raspberry PiでC言語からSoCのレジスタを操作してGPIOを制御する](https://qiita.com/moutend/items/534d597cf5c867273319)
 * [Raspberry PiでLチカ](http://kivantium.hateblo.jp/entry/2015/02/24/233026)