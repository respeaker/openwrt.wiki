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
======================================================================================================================
must install swig 3.0.5+
https://sourceforge.net/projects/swig/?source=typ_redirect 

maybe you need "sudo rm /usr/bin/swig2.0 "
```
```sh
make[4]: Entering directory `/home/pillar/MTK/openwrt/build_dir/target-mipsel_24kec+dsp_uClibc-0.9.33.2/hidapi-0.8.0-rc1/libusb'
make[4]: `libhidapi-libusb.so' is up to date.
make[4]: Leaving directory `/home/pillar/MTK/openwrt/build_dir/target-mipsel_24kec+dsp_uClibc-0.9.33.2/hidapi-0.8.0-rc1/libusb'
mv /home/pillar/MTK/openwrt/build_dir/target-mipsel_24kec+dsp_uClibc-0.9.33.2/hidapi-0.8.0-rc1/libusb/libhidapi-libusb.so /home/pillar/MTK/openwrt/build_dir/target-mipsel_24kec+dsp_uClibc-0.9.33.2/hidapi-0.8.0-rc1/libusb/libhidapi-libusb.so.0
mv: '/home/pillar/MTK/openwrt/build_dir/target-mipsel_24kec+dsp_uClibc-0.9.33.2/hidapi-0.8.0-rc1/libusb/libhidapi-libusb.so' and '/home/pillar/MTK/openwrt/build_dir/target-mipsel_24kec+dsp_uClibc-0.9.33.2/hidapi-0.8.0-rc1/libusb/libhidapi-libusb.so.0' are the same file
make[3]: *** [/home/pillar/MTK/openwrt/build_dir/target-mipsel_24kec+dsp_uClibc-0.9.33.2/hidapi-0.8.0-rc1/.built] Error 1
make[3]: Leaving directory `/home/pillar/MTK/openwrt/feeds/packages/libs/hidapi'
make[2]: *** [package/feeds/packages/hidapi/compile] Error 2
make[2]: Leaving directory `/home/pillar/MTK/openwrt'
make[1]: *** [/home/pillar/MTK/openwrt/staging_dir/target-mipsel_24kec+dsp_uClibc-0.9.33.2/stamp/.package_compile] Error 2
make[1]: Leaving directory `/home/pillar/MTK/openwrt'
make: *** [world] Error 2
===================================================================================================================
pillar@server:~/MTK/openwrt$ rm /home/pillar/MTK/openwrt/build_dir/target-mipsel_24kec+dsp_uClibc-0.9.33.2/hidapi-0.8.0-rc1/libusb/libhidapi-libusb.so 
pillar@server:~/MTK/openwrt$ 
```