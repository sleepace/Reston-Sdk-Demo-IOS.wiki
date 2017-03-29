Demo的示例

![My Unicorn](https://raw.githubusercontent.com/sleepace/Doc/master/images/reston_sdk_ios_04.png)

### 前置条件
* 连接设备
* 登录设备

### 代码
RestonBleHelper.h
```objc
/**
 *  固件升级
 *
 *  @param softwareVersion 当前设备软件版本
 *  @param hardwareVersion 当前设备固件版本
 *  @param crcDes  升级信息crcdes值
 *  @param crcBin  升级信息crcBin值
 *  @param package 升级包
 *  @param progress 升级进度
 *  @param completion 升级完成与否回调
 */
- (void)upgradeDeviceWithsoftwareVersion:(NSString *)softwareVersion
                         hardwareVerison:(NSString *)hardwareVersion
                                  crcDes:(long)crcDes
                                  crcBin:(long)crcBin
                          upgradePackage:(NSMutableData *)package
                                Progress:(void (^)(NSInteger currentCount, NSInteger total))progress
                              completion:(void (^)(BOOL fishish))completion;
```