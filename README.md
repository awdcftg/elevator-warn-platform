# 电梯运行安全智能预警平台

基于若依（RuoYi-Vue 3.9.3 + Spring Boot 4.1.2 + Vue 3.5.46）二次开发的非侵入式电梯运行安全监测预警系统。

---

## 一、项目解决什么问题

传统电梯安全管理依赖"人工巡检 + 困人后乘客按紧急按钮求救"，存在三个痛点：

1. **隐患发现晚**：钢丝绳磨损、门机卡阻等前兆靠人眼看、靠乘客报修发现，往往拖到故障甚至困人后才处理；
2. **困人响应慢**：乘客被困后只能被动呼救，物业值班室无法第一时间获知，常出现"人被困了但没人知道"的空窗期；
3. **维保无据可查**：维保是否按时、是否真修好，靠纸质工单和口头汇报，物业与监管部门难以量化考核。

本项目**不改动电梯控制柜、线路与机械部件**，直接复用物业已部署的**厅门外、轿厢内、井道三路带录音摄像头**作为感知入口，以画面分析为主、录音为辅，叠加厅门开合次数、运行时长等统计作为第三维，实现：

- **隐患提前预警**：在故障发生前识别钢丝绳磨损、门机卡阻、部件松动等前兆；
- **困人主动告警**：不等乘客呼救，通过轿厢画面 + 厅门状态 + 呼救声音综合判断，秒级弹窗值班室；
- **维保闭环留痕**：工单从生成、派单、到场、处置到验收全程留痕，按响应及时率、重复故障率、工单完成率量化评分。

---

## 二、主要功能

系统按使用角色分为六大子系统：

| 子系统 | 主要功能 |
|---|---|
| **感知接入与数据汇聚** | 接入厅门/轿厢/井道三路摄像头 RTSP 视频流，边缘盒子本地推理，仅上报异常结论 |
| **音视频融合研判** | 画面与录音按同一动作对齐，两类异常同时出现才输出正式隐患预警；只听到异响画面正常则记为待观察 |
| **困人预警与应急处置** | 综合轿厢画面、厅门开合状态、拍打呼救声判困人，附带梯号、楼层、事件前后三路音视频片段 |
| **电梯健康档案** | 每台电梯可查健康档案：运行统计、历史告警、维保记录、部件寿命 |
| **维保工单与质量评价** | 工单自动生成、派单、到场计时、复测验收、电子签字；按响应及时率/重复故障率/工单完成率评分 |
| **系统管理与权限配置** | 沿用若依 RBAC：用户、角色、菜单、字典、操作日志、定时任务 |

**三路摄像头各自监测要点**：

| 机位 | 画面识别 | 录音识别 |
|---|---|---|
| 厅门外 | 门关不严、反复开关、门体卡顿晃动 | 关门撞击异响、门机摩擦噪音 |
| 轿厢内 | 困人（门关死+轿厢静止+有人）、乘客拍打挥手躁动、轿厢晃动倾斜 | 运行异响、乘客呼救拍打声 |
| 井道内 | 钢丝绳跳丝/磨损/锈蚀、导轨异物、部件松动抖动 | 钢缆摩擦、部件碰撞异响 |

---

## 三、安装方法

### 3.1 环境要求

| 软件 | 版本 |
|---|---|
| JDK | 17+ |
| Maven | 3.8+ |
| Node.js | 18+ |
| MySQL | 8.x |
| Redis | 6.x+ |

### 3.2 拉取代码

```bash
# 后端
git clone <your-gitee-backend-url> ruoyi-elevator-backend

# 前端
git clone <your-gitee-ui-url> elevator-ui
```

### 3.3 初始化数据库

```bash
mysql -u root -p < ruoyi-elevator-backend/sql/ry_20261117.sql
mysql -u root -p < ruoyi-elevator-backend/sql/quartz.sql
```

### 3.4 修改配置（每位同学 fork 后必做）

仓库里的 `application-druid.yml` **已经把真实密码替换为占位符**，你 fork 到自己电脑后，必须改成你自己的本地数据库信息：

编辑 `ruoyi-elevator-backend/ruoyi-admin/src/main/resources/application-druid.yml` 第 9~11 行：

```yaml
master:
    url: jdbc:mysql://localhost:3306/ruoyi?useUnicode=true&characterEncoding=utf8&zeroDateTimeBehavior=convertToNull&useSSL=true&serverTimezone=GMT%2B8
    username: root            # ← 改成你自己的 MySQL 用户名
    password: your_password_here   # ← 改成你自己的 MySQL 密码
```

**注意**：
- 数据库名默认是 `ruoyi`（你本地建库时用这个名字，或把 url 里的 `ruoyi` 改成你自己的库名）；
- Redis 配置在同目录 `application.yml`，默认 `localhost:6379`，无密码，如有密码请填 `spring.data.redis.password`；
- **永远不要把你本地的真实密码提交回仓库**——`.gitignore` 已配置忽略 `application-druid-local.yml` 等本地配置文件，但 `application-druid.yml` 本身在版本控制里，改完自己跑即可，不要 commit。

### 3.5 启动后端

```bash
cd ruoyi-elevator-backend
mvn clean install -DskipTests
cd ruoyi-admin
mvn spring-boot:run
# 默认端口 8080
```

### 3.6 启动前端

```bash
cd elevator-ui
npm install
npm run dev
# 默认端口 80，浏览器访问 http://localhost
```

---

## 四、使用方法

### 4.1 登录

浏览器打开 `http://localhost`，默认账号：

- 用户名：`admin`
- 密码：`admin123`

### 4.2 配置电梯与摄像头（管理员）

1. 进入 **系统管理 → 菜单管理**，确认"电梯监测"菜单已挂载；
2. 进入 **电梯健康档案 → 电梯列表**，新增电梯（填写梯号、楼栋、品牌、注册代码）；
3. 进入 **感知接入 → 摄像头配置**，为每台电梯绑定三路摄像头 RTSP 地址（厅门/轿厢/井道）。

### 4.3 值班监控（物业值班室）

1. 登录后进入 **监测大屏**，查看所有电梯实时状态（正常/预警/困人/离线）；
2. 发生困人时大屏自动弹窗，显示梯号、楼层、轿厢画面、对讲入口；
3. 点击弹窗可查看事件前后三路音视频片段，作为处置与责任划分凭证。

### 4.4 维保处置（维保工程师小程序端 / PC端）

1. 收到工单推送（按距离与空闲自动派单）；
2. 点击 **到场** 按钮扫码确认到场（系统记录接单、出发、到场时间）；
3. 现场处置后填写 **换件登记 + 复测结果**，上传现场照片；
4. 提交后由物业 **电子签字验收**，工单完成，计入维保质量评分。

### 4.5 质量考核（物业经理 / 监管部门）

进入 **维保质量评价**：

- 按维保公司/维保员查看响应及时率、重复故障率、工单完成率；
- 按楼栋、按品牌导出月报与台账报表。

---

## 五、输入输出示例

### 5.1 摄像头数据接入（边缘盒子 → 后端）

**输入**（边缘盒子本地推理后，通过 MQTT 上报的异常结论，非原始视频）：

```json
{
  "elevatorId": "B1-03",
  "cameraPosition": "hall_door",
  "timestamp": "2026-12-30T14:23:11+08:00",
  "videoAnomaly": "反复开关门",
  "audioAnomaly": "门机摩擦噪音",
  "sameActionAligned": true,
  "confidence": 0.87
}
```

**输出**（后端融合研判结果，写入 Redis 并推送大屏）：

```json
{
  "eventId": "EVT-20261230-0001",
  "elevatorId": "B1-03",
  "level": "orange",
  "type": "门系统异常",
  "message": "厅门反复开关 + 门机摩擦噪音，建议15日内安排检查",
  "workOrderCreated": true,
  "workOrderId": "WO-20261230-0001"
}
```

### 5.2 困人告警（后端 → 值班室大屏）

**输入**（边缘盒子综合判断）：

```json
{
  "elevatorId": "B1-03",
  "carVideo": { "hasPassenger": true, "carMoving": false, "doorClosed": true },
  "hallDoor": { "state": "closed", "unchangedSeconds": 320 },
  "audio": { "slappingDetected": true, "cryingForHelp": true }
}
```

**输出**（WebSocket 秒级推送值班室）：

```json
{
  "alertType": "ENTRAPMENT",
  "elevatorId": "B1-03",
  "floor": 8,
  "message": "疑似困人：轿厢静止、门已关、检测到拍打呼救声",
  "attachments": {
    "carClip": "/events/EVT-20261230-0002/car.mp4",
    "hallClip": "/events/EVT-20261230-0002/hall.mp4",
    "audioClip": "/events/EVT-20261230-0002/audio.wav"
  },
  "generatedAt": "2026-12-30T14:31:05+08:00"
}
```

### 5.3 维保工单完成（工程师提交 → 后端）

**输入**：

```json
{
  "workOrderId": "WO-20261230-0001",
  "handler": "zhang.wei",
  "onsiteAt": "2026-12-30T15:10:00+08:00",
  "partsReplaced": ["门滑轮"],
  "retestResult": "开关门恢复正常，耗时3.2s",
  "photos": ["/uploads/wo-0001/1.jpg", "/uploads/wo-0001/2.jpg"]
}
```

**输出**：

```json
{
  "workOrderId": "WO-20261230-0001",
  "status": "PENDING_ACCEPTANCE",
  "responseMinutes": 47,
  "message": "已提交，等待物业电子签字验收"
}
```

---

## 六、技术栈

- **后端**：RuoYi-Vue 3.9.3 / Spring Boot 4.1.2 / JDK 17 / MyBatis / Spring Security + JWT / Redis / Druid / Quartz
- **前端**：RuoYi-Vue3 / Vue 3.5.46 / Element Plus 2.14.4 / Vite 6.4.6 / Pinia 3.0.4 / Axios 1.21.1
- **边缘推理**：边缘盒子拉取 RTSP 视频流，本地跑 YOLO 目标检测 + 声纹分类模型（ONNX），仅上报异常结论
- **实时推送**：WebSocket 秒级推送困人告警至值班室大屏

## 七、团队

32 组：周教磊（项目经理）、王昕宇、王璐、仇平坪
