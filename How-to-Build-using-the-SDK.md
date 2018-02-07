You don't have to build a complete image when developing applications.  You can build and deploy an SDK and use that.

* Create the SDK:

        bitbake -c populate_sdk obmc-phosphor-image
* Deploy the SDK:

        tmp/deploy/sdk/<installer>.sh
* Use the SDK:
The previous step will ask you where to install the SDK.  In the installation directory will contain an environment setup script.  Source it:

        . environment-setup-armv5e-openbmc-linux-gnueabi
        make
