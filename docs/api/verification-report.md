# 上海公交实时到站 API 验证报告

> 验证日期：2026-06-06
> 关联 Issue：[chenluLee/bus-widget#1](https://github.com/chenluLee/bus-widget/issues/1)

## 结论：NO-GO

所有测试方案均未能成功获取到实时到站数据。data.sh.gov.cn 接口可达但后端异常；两个 GitHub 开源方案的后端服务已完全下线；随申行需要商务申请尚未开通。

---

## 验证详情

### data.sh.gov.cn（首选）

- **状态**：⚠️ 未确认（接口可达，但数据获取失败）
- **接口 ID**：O1518422872025001
- **API URL**：`https://data.sh.gov.cn/interface/O1518422872025001`
- **HTTP 方法**：POST
- **认证方式**：Header `token`（实名认证后从个人中心获取）
- **测试结果**：
  - HTTP 200 ✅（接口可达）
  - Token 认证通过 ✅（未返回认证错误）
  - 数据获取失败 ❌：`{"code":"999999","message":"获取数据资源异常","data":null}`
  - 不同参数值（cityCode "021"/"310000"、空 body）均返回相同错误
- **到站时间字段**：API 文档中定义了 `currentBusArriveTime`（分钟）、`currentBusStopCount`（站数）、`currentBusDistance`（米），但无法获取实际数据
- **可能原因**：
  1. 后端数据源服务故障或维护中
  2. 需要先在平台上提交接口使用申请（页面存在申请表单，但未找到申请入口）
  3. 接口仅对已审核通过的申请开放
- **详见**：[test-results/data-sh-gov-cn.txt](test-results/data-sh-gov-cn.txt)

### shbus 库（备选 A）

- **来源**：[hebingchang/shanghai-realtime-bus](https://github.com/hebingchang/shanghai-realtime-bus)
- **状态**：❌ 失败
- **后端域名**：`lbs.jt.sh.cn:8082`
- **测试结果**：DNS 解析失败（NXDOMAIN），域名已不存在
- **结论**：该库（2019 年）依赖的上海公交 APP 后端已完全下线
- **详见**：[test-results/github-shbus.txt](test-results/github-shbus.txt)

### 上海发布 API（备选 B）

- **来源**：[JerryChin/shanghai-bus-api](https://github.com/JerryChin/shanghai-bus-api)（已 Archived）
- **状态**：❌ 失败
- **后端域名**：`shanghaicity.openservice.kankanews.com`
- **测试结果**：DNS 解析失败（NXDOMAIN），域名已不存在
- **结论**：项目作者已确认 API 失效并归档项目
- **详见**：[test-results/github-shanghaicity.txt](test-results/github-shanghaicity.txt)

### 随申行开放平台（备选 C）

- **域名**：`open-web.shmaas.cn`
- **状态**：🔑 需商务申请
- **测试结果**：平台可达（HTTP 200），但 API 需要 SHA1 签名 + IP 白名单
- **可用接口**：
  - `/api/v1/bst/findNearBusInfo` — 查询附近公交
  - `/api/v1/bst/queryBusLine` — 查询公交路线
  - `/api/v1/bst/getBusStopArriveDetails` — 公交到站详情
- **申请方式**：DataBD@shmaas.cn
- **详见**：[随申行开放平台文档](https://open-web.shmaas.cn/docs/category/%E5%85%AC%E5%85%B1%E4%BA%A4%E9%80%9A%E6%9C%8D%E5%8A%A1/)

---

## 局限性

### data.sh.gov.cn（如后续可用）

- **基于位置查询**：传入经纬度 + 搜索半径，返回附近所有站点到站信息（非按线路ID/站点ID查询）
- **到站时间单位**：分钟（`currentBusArriveTime`），同时提供站数和距离
- **频率限制**：API 文档未列出，需实际测试确认
- **认证依赖**：需要 token（实名认证），可能需要定期更新

### 随申行（如申请通过）

- 需要 SHA1 签名 + IP 白名单
- 需要商务申请流程
- 个人开发者申请可能较困难

---

## 对后续开发的影响

### 数据模型调整

设计文档中 `ArrivalInfo` struct 的字段可以保持不变：

```swift
struct ArrivalInfo: Codable {
    let lineName: String            // ✅ API 返回 lineName
    let stopsAway: Int              // ✅ API 返回 currentBusStopCount
    let etaMinutes: Int             // ✅ API 返回 currentBusArriveTime
    let timestamp: Date             // ✅ 可用当前时间
}
```

### 配置流程调整

data.sh.gov.cn 的 API 是**基于位置**的（非按线路/站点 ID），意味着：
- `Station` 的 `id` 字段不再需要（改用经纬度）
- 查询时传入用户当前/配置的经纬度 + 搜索半径
- 返回结果中包含附近所有线路的到站信息，需要按 `watchedLines` 过滤
- 这与设计文档中「先搜线路→选站点」的流程不同，可能需要简化为「设出发站经纬度 → 获取附近线路到站」

### 其他调整

- 认证方式从 apiKey 改为 token（Header 传递）
- cityCode 和 coordinateType 的正确值需要确认
- 频率限制未知，Timeline 刷新策略可能需要调整

---

## 下一步行动

按优先级排序：

### 1. 跟进 data.sh.gov.cn（最高优先级）

- 在平台个人中心查找「已申请接口」或「我的接口」
- 在接口详情页查找是否有申请入口（可能被隐藏或需要特定操作触发）
- 联系平台支持：sjkf@shanghai.gov.cn，说明接口返回 `999999 获取数据资源异常`
- 如确认需要申请，完成申请流程后重新测试

### 2. 申请随申行开放平台（备选）

- 发邮件至 DataBD@shmaas.cn 申请公交实时到站 API
- 说明个人使用场景（公交到站小组件）
- 申请通过后重新测试

### 3. 探索其他方案（如以上均失败）

- 检查 App Store 上的「上海实时公交」类 App 使用的数据源
- 考虑使用高德/百度地图的公交到站功能（如已开放实时数据）
- 关注 data.sh.gov.cn 平台是否有新的公交数据接口上线

---

## 交付物清单

| 文件 | 状态 |
|------|------|
| `docs/api/endpoint-reference.md` | ✅ 已创建（data.sh.gov.cn 接口文档，含完整参数和返回字段） |
| `docs/api/test-results/data-sh-gov-cn.txt` | ✅ 已创建（5 组 curl 测试记录） |
| `docs/api/test-results/github-shbus.txt` | ✅ 已创建（shbus 后端不可达） |
| `docs/api/test-results/github-shanghaicity.txt` | ✅ 已创建（上海发布 API 已失效） |
| `docs/api/verification-report.md` | ✅ 本文件 |
