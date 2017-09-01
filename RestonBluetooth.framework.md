* [介绍](#介绍)
* [AllSleepData.h](#allsleepdatah)
* [需要计算得出的数据](#需要计算得出的数据)
  * [睡着时间](#睡着时间)
  * [清醒时间](#清醒时间)

## 介绍
RestonBluetooth.framework 包含:
* 数据module（AllSleepData.h）
* 蓝牙扫描连接的工具（RestonBleManager.h）
* 操作Reston的工具（RestonBleHelper）

![My Unicorn](https://raw.githubusercontent.com/sleepace/Doc/master/images/reston_sdk_ios_01.png)

## AllSleepData.h
SDK能提供的数据都在这个文件里，详细说明如下

| 字段  | 类型  | 说明 | 备注 |
|---|---|---|---|
| breathRateArray | int数组  | 呼吸数据(一分钟一个数据) | |
| heartRateArray  |  int数组 | 心率数据(一分钟一个数据) | |
| sleepStateArray | int数组  | 睡眠等级数据<br>  0:清醒<br> 1:浅睡<br>  2:中睡<br>  3:深睡 | 用于绘制图表|
| statusArray     | int数组 | 睡眠状态字段<br> 0:正常<br> 1:初始化状态<br> 2:呼吸暂停<br> 3:心跳暂停<br> 4:体动<br> 5:离床<br> 6:翻身<br>  |用于绘制图表 |
| SleepCurve |  float数组 | 睡眠状态曲线<br>具体参考[如何画睡眠周期曲线](https://github.com/sleepace/Doc/wiki/%E5%A6%82%E4%BD%95%E7%94%BB%E7%9D%A1%E7%9C%A0%E5%91%A8%E6%9C%9F%E6%9B%B2%E7%BA%BF#sleepcycle_plot%E7%9D%A1%E7%9C%A0%E5%91%A8%E6%9C%9F%E6%9B%B2%E7%BA%BF) | 用于绘制图表 |
| sleepCureStatus |  float数组 | 睡眠曲线中的各类状态<br>具体参考[如何画曲线状态标识](https://github.com/sleepace/Doc/wiki/%E5%A6%82%E4%BD%95%E7%94%BB%E7%9D%A1%E7%9C%A0%E5%91%A8%E6%9C%9F%E6%9B%B2%E7%BA%BF#sleepflag_array%E6%9B%B2%E7%BA%BF%E7%8A%B6%E6%80%81%E6%A0%87%E8%AF%86) | 用于绘制图表|
| sleepScore  | int  |  睡眠分数 | |
| startTime  |  long | 开始睡的Unix时间戳(timeIntervalSince1970)  | |
| timezone  | int  |  时区([NSTimeZone systemTimeZone] secondsFromGMT]) | |
| date  | String  |  开始睡觉的日期 <br> Sleepace定义：<br> 睡眠时间的小时（根据startTime）< 4am，此段睡眠数据属于昨天<br>例如：<br>2017-07-03 01:00:00, date="2017-07-02" <br> 2017-07-03 05:00:00, date="2017-07-03" | |
| duration  |  int |  睡眠总时长(分钟) | |
| recordCount  |  int |  总记录数(分钟) | |
| stopMode  |  int |  结束方式<br>0: 正常结束<br>1: 自动结束<br>2: 强制结束(如:关机)<br>3: 错误结束(如:供电不足、系统异常) | |
| MdDeepSleepPerc  |  int |  深睡眠占总睡眠百分比(整数) | |
| MdRemSleepPerc  | int  |  中睡百分比 | |
| MdLightSleepPerc  | int  | 浅睡百分比  | |
| MdWakeSleepPerc  | int  | 清醒百分比 | |
| MdAverHeartRate  | int  | 平均心率  | |
| MdAverBreathRate  | int  | 平均呼吸率 | |
| MdFallasleepTime  |  int | 清醒到入睡所花时间  | |
| MdWakeUpTime  | int  | 起床前的那段清醒时间  | |
| MdLeaveBedCnt  | int  | 离床次数 | |
| MdTurnOverCnt  | int  | 翻身次数  | |
| MdBodyMoveCnt | int | 体动次数 | |
| MdHeartStopCnt | int  | 心脏骤停次数 | |
| MdBreathStopCnt | int  | 呼吸暂停次数 | |
| MdWakeAllTime | int  | 清醒总时间 | |
| MdLightAllTime |  int | 浅睡眠总时间 | |
| MdRemAllTime | int  | 中睡眠总时间 | |
| MdDeepAllTime | int  | 深睡眠总时间 | |
| MdWakeAllTimes | int  | 清醒总次数（包含离床） | |
| MdBreathStopAllTime | int  | 呼吸暂停总时长(单位S) | |
| MdHeartStopAllTime | int  | 心跳暂停总时长(单位S) | |
| MdLeaveBedAllTime | int  | 离床时间总时长(单位S) | |
| MdHeartRateMax | int  | 最高心率 | |
| MdBreathRateMax |  int | 最高呼吸率 | |
| MdHeartRateMin | int  | 最低心率 | |
| MdBreathRateMin | int  | 最低呼吸率 | |
| MdHeartRateHigthAllTime | int  | 心率过速时长 | |
| MdHeartRateLowAllTime |  int | 心率过缓时长 | |
| MdBreathRateHigthAllTime | int  | 呼吸率过速时长 | |
| MdBreathRateLowAllTime |  int | 呼吸率过缓时长 | |

## 需要计算得出的数据

### 睡着时间
![My Unicorn](https://raw.githubusercontent.com/sleepace/Doc/master/images/reston_sdk_ios_02.png)

睡着时间 = 开始时间 + 入睡时长

以IOS为例：
```objc
NSTimeInterval startTime = allSleepData.startTime.integerValue;//上床时间
NSTimeInterval fellAsleepTime = startTime + allSleepData.MdFallasleepTime.integerValue * 60;//入睡时间
//fellAsleepTime是标准时间戳，再根据用户时区就可以换算成具体时间
```

### 清醒时间
![My Unicorn](https://raw.githubusercontent.com/sleepace/Doc/master/images/reston_sdk_ios_03.png)

清醒时间 = （开始时间 + 总记录数(分钟)）- 起床前的那段清醒时间

以IOS为例：
```objc
NSTimeInterval startTime = allSleepData.startTime.integerValue;//上床时间
NSTimeInterval endTime = startTime + allSleepData.recordCount.integerValue * 60;//起床时间
NSTimeInterval awakeTime = endTime - allSleepData.MdWakeUpTime.integerValue * 60;//醒来时间
//awakeTime是标准时间戳，再根据用户时区就可以换算成具体时间
```