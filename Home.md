#FAQ:
###compile error:
```sh
install -m0755 /home/pillar/MTK/openwrt/build_dir/target-mipsel_24kec+dsp_uClibc-0.9.33.2/libmraa-0.8.0/ipkg-install/usr/lib/libmraa.so* /home/pillar/MTK/openwrt/build_dir/target-mipsel_24kec+dsp_uClibc-0.9.33.2/libmraa-0.8.0/ipkg-ramips_24kec/libmraa/usr/lib/
install -m0755 /home/pillar/MTK/openwrt/build_dir/target-mipsel_24kec+dsp_uClibc-0.9.33.2/libmraa-0.8.0/ipkg-install/usr/lib/node_modules/mraa/* /home/pillar/MTK/openwrt/build_dir/target-mipsel_24kec+dsp_uClibc-0.9.33.2/libmraa-0.8.0/ipkg-ramips_24kec/libmraa/usr/lib/node/mraa/
install: cannot stat '/home/pillar/MTK/openwrt/build_dir/target-mipsel_24kec+dsp_uClibc-0.9.33.2/libmraa-0.8.0/ipkg-install/usr/lib/node_modules/mraa/*': No such file or directory
make[2]: *** [/home/pillar/MTK/openwrt/bin/ramips/packages/packages/libmraa_0.8.0-70600dece4138b0c0dbaff42f57828f1559cd840_ramips_24kec.ipk] Error 1
make[2]: Leaving directory `/home/pillar/MTK/openwrt/feeds/packages/libs/libmraa'
make[1]: *** [package/feeds/packages/libmraa/compile] Error 2
make[1]: Leaving directory `/home/pillar/MTK/openwrt'
make: *** [package/libmraa/compile] Error 2
==============================================================================================================
must install swig 3.0.5+
https://sourceforge.net/projects/swig/?source=typ_redirect 

maybe you need "sudo rm /usr/bin/swig2.0 "
```
