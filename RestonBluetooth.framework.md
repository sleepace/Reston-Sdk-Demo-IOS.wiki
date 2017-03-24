## 介绍
RestonBluetooth.framework 包含:
* 数据module（AllSleepData.h）
* 蓝牙扫描连接的工具（RestonBleManager.h）
* 操作Reston的工具（RestonBleHelper）

![My Unicorn](https://raw.githubusercontent.com/sleepace/Doc/master/images/reston_sdk_ios_01.png)

## AllSleepData.h
| 字段  | 类型  | 说明 |
|---|---|---|
| breathRateArray  | int数组  | 呼吸数据(一分钟一个数据) |
| heartRateArray  |  int数组 | 心率数据(一分钟一个数据) |
| <del>sleepStateArray</del>  | int数组  |  睡眠等级数据<br>  0:清醒<br> 1:浅睡<br>  2:中睡<br>  3:深睡 |
| <del>statusArray</del>  | int数组 | 睡眠状态字段<br> 0:正常<br> 1:初始化状态<br> 2:呼吸暂停<br> 3:心跳暂停<br> 4:体动<br> 5:离床<br> 6:翻身<br>  |
|   |   |   |
|   |   |   |
|   |   |   |
|   |   |   |
|   |   |   |
|   |   |   |
|   |   |   |
|   |   |   |
|   |   |   |
|   |   |   |