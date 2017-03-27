## 介绍
RestonBluetooth.framework 包含:
* 数据module（AllSleepData.h）
* 蓝牙扫描连接的工具（RestonBleManager.h）
* 操作Reston的工具（RestonBleHelper）

![My Unicorn](https://raw.githubusercontent.com/sleepace/Doc/master/images/reston_sdk_ios_01.png)

## AllSleepData.h
SDK能提供的数据都在这个文件里，详细说明如下

| 字段  | 类型  | 说明 |
|---|---|---|
| breathRateArray | int数组  | 呼吸数据(一分钟一个数据) |
| heartRateArray  |  int数组 | 心率数据(一分钟一个数据) |
| sleepStateArray | int数组  |  睡眠等级数据<br>  0:清醒<br> 1:浅睡<br>  2:中睡<br>  3:深睡 |
| statusArray     | int数组 | 睡眠状态字段<br> 0:正常<br> 1:初始化状态<br> 2:呼吸暂停<br> 3:心跳暂停<br> 4:体动<br> 5:离床<br> 6:翻身<br>  |
| SleepCurveStr |  float数组 | 睡眠状态曲线<br>具体参考[如何画睡眠周期曲线](https://github.com/sleepace/Doc/wiki/%E5%A6%82%E4%BD%95%E7%94%BB%E7%9D%A1%E7%9C%A0%E5%91%A8%E6%9C%9F%E6%9B%B2%E7%BA%BF#sleepcycle_plot%E7%9D%A1%E7%9C%A0%E5%91%A8%E6%9C%9F%E6%9B%B2%E7%BA%BF) |
| sleepCureStatusStr |  float数组 | 睡眠曲线中的各类状态<br>具体参考[如何画睡眠周期曲线](https://github.com/sleepace/Doc/wiki/%E5%A6%82%E4%BD%95%E7%94%BB%E7%9D%A1%E7%9C%A0%E5%91%A8%E6%9C%9F%E6%9B%B2%E7%BA%BF#sleepflag_array%E6%9B%B2%E7%BA%BF%E7%8A%B6%E6%80%81%E6%A0%87%E8%AF%86) |
| sleepScore  | int  |  睡眠分数 |
| startTime  |  long | 开始睡的Unix时间戳(timeIntervalSince1970)  |
| timezone  |   |  时区([NSTimeZone systemTimeZone] secondsFromGMT]) |
| date  |   |  开始睡觉的日期 |
| duration  |   |  睡眠总时长(分钟) |
| recordCount  |   |  总记录数(分钟) |
| stopMode  |   |  结束方式<br>0: 正常结束<br>1: 自动结束<br>2: 强制结束(如:关机)<br>3: 错误结束(如:供电不足、系统异常) |
| MdDeepSleepPerc  |   |  深睡眠占总睡眠百分比(整数) |
| MdRemSleepPerc  |   |  中睡百分比 |
| MdLightSleepPerc  |   | 浅睡百分比  |
| MdWakeSleepPerc  |   | 清醒百分比 |
| MdAverHeartRate  |   | 平均心率  |
| MdAverBreathRate  |   | 平均呼吸率 |
| MdFallasleepTime  |   | 清醒-入睡所花时间  |
| MdWakeUpTime  |   | 起床前的那段清醒时间  |
| MdLeaveBedCnt  |   | 离床次数 |
| MdTurnOverCnt  |   | 翻身次数  |
| MdBodyMoveCnt |   | 体动次数 |
| MdHeartStopCnt |   | 心脏骤停次数 |
| MdBreathStopCnt |   | 呼吸暂停次数 |
| MdWakeAllTime |   | 清醒总时间 |
| MdLightAllTime |   | 浅睡眠总时间 |
| MdRemAllTime |   | 中睡眠总时间 |
| MdDeepAllTime |   | 深睡眠总时间 |
| MdWakeAllTimes |   | 清醒总次数（包含离床） |
| MdBreathStopAllTime |   | 呼吸暂停总时长(单位S) |
| MdHeartStopAllTime |   | 心跳暂停总时长(单位S) |
| MdLeaveBedAllTime |   | 离床时间总时长(单位S) |
| MdHeartRateMax |   | 最高心率 |
| MdBreathRateMax |   | 最高呼吸率 |
| MdHeartRateMin |   | 最低心率 |
| MdBreathRateMin |   | 最低呼吸率 |
| MdHeartRateHigthAllTime |   | 心率过速时长 |
| MdHeartRateLowAllTime |   | 心率过缓时长 |
| MdBreathRateHigthAllTime |   | 呼吸率过速时长 |
| MdBreathRateLowAllTime |   | 呼吸率过缓时长 |
