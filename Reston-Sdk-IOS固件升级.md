* [前置条件](#前置条件)
* [接口](#接口)
* [参数解释](#参数解释)
* [Demo部分代码供参考](#demo部分代码供参考)

***

Demo的示例

![My Unicorn](https://raw.githubusercontent.com/sleepace/Doc/master/images/reston_sdk_ios_04.png)

***

### 前置条件
* 连接设备
* 登录设备

### 接口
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

### 参数解释
| 参数 | 说明 |
| --- | --- |
| softwareVersion   |  当前设备软件版本  需要调用SLPRestonBleHelper.getDeviceVersionWithSuccess获取  |
| hardwareVersion   |  当前设备固件版本  需要调用SLPRestonBleHelper.getDeviceVersionWithSuccess获取  |
|  crcDes         |  由Sleepace提供，升级相关信息          |
|  crcBin         |  由Sleepace提供，升级相关信息          |
|  package         |  由Sleepace提供，升级包，Demo内置了一个V1.11的升级包   |

### Demo部分代码供参考
ShowFuctionViewController.m
```objc
///start upgrade device
- (IBAction)startUpgradeDevice:(id)sender
{
    NSString *filepath=[[NSBundle mainBundle] pathForResource:@"Z200_20160624.1.11_Org_Beta" ofType:@"des"];
    NSData *package=[NSData dataWithContentsOfFile:filepath];
    
    long crcDes=2978179265;
    long crcBin=558318951;
    
    [SLPRestonBleHelper getDeviceVersionWithSuccess:^(NSString *softwareVersion, NSString *hardwareVersion) {
        
        [SLPRestonBleHelper upgradeDeviceWithsoftwareVersion:softwareVersion hardwareVerison:hardwareVersion crcDes:crcDes crcBin:crcBin upgradePackage:[NSMutableData dataWithData:package] Progress:^(NSInteger currentCount, NSInteger total) {
            // 显示升级进度
            self.upgrdeProgressLabel.text=[NSString stringWithFormat:@"%.2f%%",100.0*currentCount/(CGFloat)total];
        } completion:^(BOOL fishish) {
            self.upgrdeProgressLabel.text=@"Upgrade Done";
        }];
        
    } failure:^{
        self.getDeviceVersionResultLabel.text = @"获取固件版本失败";
    }];
    
}
```