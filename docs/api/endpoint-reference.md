# data.sh.gov.cn 公交实时信息 — 接口文档

> 来源：data.sh.gov.cn 接口详情页（接口编号 O1518422872025001）
> 获取日期：2026-06-06

## 接口信息

- **接口名称**：公交实时信息（API-1 JSON）
- **接口 URL**：`[待填写 — 需从接口详情页获取完整 URL]`
- **HTTP 方法**：`[待填写]`
- **Content-Type**：`application/json`

## 认证方式

- **类型**：token（实名认证后获取）
- **传递方式**：请求头（Header）
- **参数名**：`token`
- **获取方式**：登录 data.sh.gov.cn → 个人中心 → 查看 token 值
- **示例**：`token: <your-token-value>`

## 请求参数

| 参数名 | 类型 | 必填 | 含义 |
|--------|------|------|------|
| `cityCode` | string | 是 | 城市编码 |
| `isGetStopArrive` | string | 是 | 是否获取到站信息（传 "1" 获取） |
| `lon` | string | 是 | 经度 |
| `lat` | string | 是 | 纬度 |
| `nearRadiusDistance` | string | 是 | 搜索半径（单位：米） |
| `coordinateType` | string | 是 | 坐标类型 |

## 返回字段

### 顶层对象

| 字段名 | 类型 | 含义 |
|--------|------|------|
| `nearByTrafficLineStop` | array | 公交地铁线路的站点信息列表 |

### nearByTrafficLineStop 元素

| 字段名 | 类型 | 含义 |
|--------|------|------|
| `indexId` | string | 数据唯一标识 |
| `lineId` | string | 线路编号 |
| `lineName` | string | 线路名称 |
| `stopId` | string | 站点编号 |
| `stopName` | string | 站点名称 |
| `startStopName` | string | 线路起点站名称 |
| `endStopName` | string | 线路终点站名称 |
| `startEarlyLateTime` | string | 最早始发时间-最晚始发时间 |
| `endEarlyLateTime` | string | 最早到站时间-最晚到站时间 |
| `upDown` | string | 上下行 |
| `type` | string | 公共交通类型 |
| `point` | string | 当前站点经纬度 |
| `lon` | string | 经度 |
| `lat` | string | 纬度 |
| `sai` | object | 车辆到站信息 |
| `dispatchCarSchedule` | object | 车辆发车时刻表 |

### sai（车辆到站信息）

| 字段名 | 类型 | 含义 |
|--------|------|------|
| `currentBusDistance` | string | 最近一辆车距离本站距离（单位：米） |
| `currentBusArriveTime` | string | 最近一辆车预计多久后到达（单位：分钟） |
| `currentBusComfort` | string | 最近一辆车拥挤程度 |
| `upDown` | string | 上下行 |
| `currentBusStopCount` | string | 最近一辆车距离当前还有几站 |
| `currentLicensePlate` | string | 最近一辆车车牌 |
| `currentBarrierFree` | string | 最近一辆车是否无障碍 |
| `nextBusDistance` | string | 下一辆车距离本站距离（单位：米） |
| `nextBusArriveTime` | string | 下一辆车预计多久后到达（单位：分钟） |
| `nextBusStopCount` | string | 下一辆车距离当前还有几站 |
| `nextLicensePlate` | string | 下一辆车车牌 |
| `nextBarrierFree` | string | 下一辆车是否无障碍 |

### dispatchCarSchedule（车辆发车时刻表）

| 字段名 | 类型 | 含义 |
|--------|------|------|
| `lineId` | string | 线路编号 |
| `lineName` | string | 线路名称 |
| `direction` | string | 上下行 |
| `scheduleCode` | string | 调度编码 |
| `scheduleMsgDefault` | string | 调度提示 |
| `scheduleMsgShort` | string | 调度提示（短） |
| `dispatchCars` | array | 发车明细 |

### dispatchCars 元素

| 字段名 | 类型 | 含义 |
|--------|------|------|
| `vehicle` | string | 车牌号 |
| `time` | string | 发车时间 |
| `countdown` | string | 倒计时 |

## 错误码

[待填写 — 接口文档中未列出，需从实际测试中观察]

## 调用频率限制

[待填写 — 接口文档中未列出，需从实际测试中观察]

## 示例请求

### 查询科技园站附近公交到站信息

```bash
[待填写 — 需要接口 URL 和 token 后构建]
```

## 示例响应

```json
[待填写 — 需要 curl 测试后填入]
```

## 备注

- 此 API 为**基于位置的查询**：传入经纬度 + 搜索半径，返回附近所有公交站的到站信息
- 到站时间字段：`currentBusArriveTime`（分钟）、`currentBusStopCount`（站数）、`currentBusDistance`（米）
- 认证方式为 token（非 apiKey），需实名认证后从个人中心获取
- 上海城市编码（cityCode）：`[待填写 — 需确认，可能是 "021" 或其他]`
- 科技园站经纬度：`[待填写]`
