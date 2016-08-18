Welcome to the openbmc wiki!

[HOWTO - Build using SDK](Howto---Build-using-the-SDK)

[[Continuous-Integration]]


Building an image
========
obmc-phosphor-image is the image recipe we use. There are two build targets the team use, one for QEMU and the other for the OpenPower development machine, the Palmetto / Barreleye.

QEMU ARM
--------
The qemu target is ‘qemuarm’. This is the default:

```
cd openbmc
$ . openbmc-env
$ bitbake obmc-phosphor-image
```

OpenPower Palmetto
------------------
The Palmetto target is `palmetto`.

If you are starting from scratch without a `build/conf` directory you can just:
```
$ cd openbmc
$ TEMPLATECONF=meta-openbmc-machines/meta-openpower/meta-ibm/meta-palmetto/conf . oe-init-build-env
$ bitbake obmc-phosphor-image
```

OpenPower Barreleye
------------------
The Barreleye target is `barreleye`.

If you are starting from scratch without a `build/conf` directory you can just:
```
$ cd openbmc
$ TEMPLATECONF=meta-openbmc-machines/meta-openpower/meta-rackspace/meta-barreleye/conf . oe-init-build-env
$ bitbake obmc-phosphor-image
```

Once you are done with the build process, images can be found in following path: 
```
/openbmc/build/tmp/deploy/images
```

Rebuilds & Reconfiguration
========
You can reconfigure your build by removing the build/conf dir:
```
rm -rf build/conf
```
and running `oe-init-build-env` again (possibly with `TEMPLATE_CONF` set).