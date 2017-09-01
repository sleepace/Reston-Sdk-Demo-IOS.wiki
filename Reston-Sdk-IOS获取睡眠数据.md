* [前置条件](#前置条件)
* [接口](#接口)
* [参数解释](#参数解释)
* [睡眠数据说明](#睡眠数据说明)
* [Demo部分代码供参考](#demo部分代码供参考)


***


### 前置条件
* 连接设备

***

### 接口
RestonBleHelper.h
```objc
/*
 *  获取某一段时间内的所有历史数据
 *
 *  @param startTime     开始时间
 *  @param endTime       结束时间
 *  @param sumBlock      数据条数
 *  @param EachDataBlock 每下载一条数据都会回调一次,每次返回一条睡眠数据
 *  @param completion    所有数据已下载完毕时回调.
 */
-(void)getHistoryDataWithStartTime:(uint)startTime
                        andEndTime:(uint)endTime
                          sumBlock:(void (^)(NSInteger sum))sumBlock
                     EachDataBlock:(void (^)(AllSleepData *sleepData))EachDataBlock
                        completion:(void (^)(void))completion;
```

***

### 参数解释
| 参数 | 说明 |
| --- | --- |
| startTime   |  查询范围 - 开始时间（时间戳）  |
| endTime   |  查询范围 - 结束时间（时间戳）  |
| sumBlock   |  数据数量Callback  |
| EachDataBlock   |  每下载一条数据都会回调一次,每次返回一条睡眠数据  |
| completion   |  所有数据已下载完毕时回调  |

***

### 睡眠数据说明
Sleepace对睡眠报告有两种定义

| 报告类型 | 检测时间 | 睡眠报告区别 |
| --- | --- | --- | 
| 短报告 | >= 10分钟 && < 3小时 | 无分数，无睡眠周期，无扣分项  |
| 长报告 | >= 3小时 | |

返回值[AllSleepData请查看文档](https://github.com/sleepace/Reston-Sdk-Demo-IOS/wiki/RestonBluetooth.framework#allsleepdatah)

***

### Demo部分代码供参考
ShowFuctionViewController.m
```objc
- (IBAction)getHistoryDataBtnPress:(id)sender
{
    __weak typeof(self) weakSelf = self;
    long startTime = 0  ;
    long endTime = [[NSDate date] timeIntervalSince1970];
    __block NSInteger historySum = 0;
    __block NSInteger downLoadedDataCount = 0;
    [SLPRestonBleHelper getHistoryDataWithStartTime:startTime andEndTime:endTime sumBlock:^(NSInteger sum) {
        //返回数据总数
        historySum = sum;
        if (0 == sum)
        {
            weakSelf.getHistoryDataResultLabel.text = NSLocalizedString(@"No data", nil);
        }
    } EachDataBlock:^(AllSleepData *sleepData) {
        //在此处处理下载的数据...
        downLoadedDataCount++;
        weakSelf.getHistoryDataResultLabel.text = [NSString localizedStringWithFormat:NSLocalizedString(@"download %d/%d", nil),downLoadedDataCount,historySum];
    } completion:^{
        //数据下载完毕
        weakSelf.getHistoryDataResultLabel.text = NSLocalizedString(@"download finish", nil);
    }]; 
}
```