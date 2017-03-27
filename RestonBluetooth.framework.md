## 介绍
RestonBluetooth.framework 包含:
* 数据module（AllSleepData.h）
* 蓝牙扫描连接的工具（RestonBleManager.h）
* 操作Reston的工具（RestonBleHelper）

![My Unicorn](https://raw.githubusercontent.com/sleepace/Doc/master/images/reston_sdk_ios_01.png)

## AllSleepData.h
| 字段  | 类型  | 说明 |
|---|---|---|
| breathRateArray | int数组  | 呼吸数据(一分钟一个数据) |
| heartRateArray  |  int数组 | 心率数据(一分钟一个数据) |
| sleepStateArray | int数组  |  睡眠等级数据<br>  0:清醒<br> 1:浅睡<br>  2:中睡<br>  3:深睡 |
| statusArray     | int数组 | 睡眠状态字段<br> 0:正常<br> 1:初始化状态<br> 2:呼吸暂停<br> 3:心跳暂停<br> 4:体动<br> 5:离床<br> 6:翻身<br>  |
| sleepScore  | int  |  睡眠分数 |
| startTime  |   | 开始睡的Unix时间戳(timeIntervalSince1970)  |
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
|  |   |  |
|  |   |  |
|  |   |  |