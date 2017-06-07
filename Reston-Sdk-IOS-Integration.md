### Integration
1. download/clone Reston-Sdk-Demo-IOS project
2. Import the RestOnBluetooth.framework into your project
3. then add MobileCoreService.framework, SystemConfiguration.framework, libc++.tbd in the Link Binary with Libraries.

Like this：

![My Unicorn](https://raw.githubusercontent.com/sleepace/Doc/master/images/reston_sdk_ios_integrate_01.png)

4. Setting: Other Linker Flags = -all_load

Like this：

![My Unicorn](https://raw.githubusercontent.com/sleepace/Doc/master/images/reston_sdk_ios_integrate_02.png)