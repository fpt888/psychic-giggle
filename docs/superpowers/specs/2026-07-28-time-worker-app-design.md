# 记时工微信小程序 - 设计文档

## 1. 产品概述

### 1.1 目标用户
灵活用工人员（临时工、日结工），在多个公司之间切换工作。

### 1.2 核心需求
- 记录每天在哪家公司工作、工作时长
- 自动计算工资（含加班费、饭补）
- 按天/按公司查看收入统计

### 1.3 技术选型
微信小程序（云端同步，无需安装）

---

## 2. 功能模块

### 2.1 公司管理模块

#### 数据结构
```
Company {
  id: string
  name: string              // 公司名称
  dailyWage: number         // 日薪（8小时内）
  mealAllowance: number     // 每日饭补（0表示没有）
  overtimeDivisor: number   // 加班费除数（7或9）
  overtimeMultiplier: number // 加班倍率（默认1.5）
  createdAt: timestamp
  updatedAt: timestamp
}
```

#### 界面功能
- 公司列表（显示名称、日薪、饭补、加班费计算公式）
- 添加/编辑/删除公司
- 自动显示加班费计算示例（如：280÷7×1.5=60元/时）

### 2.2 工作记录模块

#### 数据结构
```
WorkRecord {
  id: string
  companyId: string         // 关联公司
  date: string              // 工作日期 YYYY-MM-DD
  startTime: string         // 上班时间 HH:mm
  endTime: string           // 下班时间 HH:mm
  regularHours: number      // 正常工时（自动计算）
  overtimeHours: number     // 加班工时（自动计算）
  regularWage: number       // 正常工资
  overtimeWage: number      // 加班工资
  mealAllowance: number     // 饭补
  totalWage: number         // 总收入
  createdAt: timestamp
  updatedAt: timestamp
}
```

#### 界面功能

**方式1：标准记录**
- 选择公司（下拉菜单）
- 选择日期（默认今天）
- 输入上班时间
- 输入下班时间
- 自动计算并显示：
  - 正常工时（≤8小时）
  - 加班工时（>8小时部分）
  - 正常工资
  - 加班工资（根据公司的除数和倍率）
  - 饭补（根据工作天数自动计算）
  - 总收入
- 保存按钮

**方式2：快速记录**
- 显示常用公司列表
- 每个公司显示昨天的记录
- 一键复制昨天的时间和公司
- 只需修改时间即可保存

#### 饭补计算规则

饭补按天计算，但需要根据连续工作天数判断当天能吃几餐：

| 场景 | 可用餐 | 饭补金额 |
|------|--------|----------|
| 当天来回（不连续） | 只有午餐 | 日饭补 × 1/2 |
| 连续多天 - 第一天 | 午餐+晚餐（没早餐） | 日饭补 × 2/3 |
| 连续多天 - 中间天 | 三餐 | 日饭补 × 1 |
| 连续多天 - 最后一天 | 早餐+午餐（没晚餐） | 日饭补 × 2/3 |

**判断逻辑：**
```
function calculateMealAllowanceForDay(company, date, workRecords) {
  if (!company.mealAllowance) return 0;
  
  // 查看前一天是否在同一家公司工作
  const hasPrevDay = workRecords.some(r => 
    r.companyId === company.id && 
    r.date === date.subtract(1, 'day')
  );
  
  // 查看后一天是否在同一家公司工作
  const hasNextDay = workRecords.some(r => 
    r.companyId === company.id && 
    r.date === date.add(1, 'day')
  );
  
  // 当天来回（前后都没有记录）
  if (!hasPrevDay && !hasNextDay) {
    return company.mealAllowance * 0.5;  // 只有午餐
  }
  
  // 连续工作的第一天（没有前一天，但有后一天）
  if (!hasPrevDay && hasNextDay) {
    return company.mealAllowance * (2/3);  // 午餐+晚餐
  }
  
  // 连续工作的最后一天（有前一天，但没有后一天）
  if (hasPrevDay && !hasNextDay) {
    return company.mealAllowance * (2/3);  // 早餐+午餐
  }
  
  // 连续工作的中间天（前后都有记录）
  return company.mealAllowance;  // 三餐
}
```

#### 加班费计算规则
```
function calculateOvertime(company, overtimeHours) {
  const hourlyRate = company.dailyWage / company.overtimeDivisor;
  return hourlyRate * company.overtimeMultiplier * overtimeHours;
}
```

### 2.3 统计模块

#### 统计维度

**1. 今日统计**
- 总收入
- 工资明细（正常工资 + 加班工资）
- 饭补
- 工作详情（公司、工时）

**2. 月度统计**
- 本月总收入
- 工作天数
- 日均收入
- 按公司分布（柱状图 + 金额）

**3. 公司明细**
- 累计工作天数
- 累计收入
- 待结算金额（可选功能）
- 最近记录列表

#### 界面功能
- 顶部 Tab 切换：今日 / 本月 / 公司
- 日期选择器（查看历史月份）
- 数据可视化（柱状图、饼图）

---

## 3. 数据架构

### 3.1 数据库设计（微信小程序云开发）

```javascript
// 用户表
users: {
  _id: string
  openid: string          // 微信 openid
  createdAt: timestamp
}

// 公司表
companies: {
  _id: string
  userId: string          // 所属用户
  name: string
  dailyWage: number
  mealAllowance: number
  overtimeDivisor: number
  overtimeMultiplier: number
  createdAt: timestamp
  updatedAt: timestamp
}

// 工作记录表
workRecords: {
  _id: string
  userId: string          // 所属用户
  companyId: string       // 关联公司
  date: string            // YYYY-MM-DD
  startTime: string       // HH:mm
  endTime: string         // HH:mm
  regularHours: number
  overtimeHours: number
  regularWage: number
  overtimeWage: number
  mealAllowance: number
  totalWage: number
  createdAt: timestamp
  updatedAt: timestamp
}
```

### 3.2 云函数

```
// 云函数列表
- addCompany          // 添加公司
- updateCompany       // 更新公司
- deleteCompany       // 删除公司
- getCompanies        // 获取公司列表
- addWorkRecord       // 添加工作记录
- updateWorkRecord    // 更新工作记录
- deleteWorkRecord    // 删除工作记录
- getWorkRecords      // 获取工作记录（支持日期范围）
- getDailySummary     // 获取今日统计
- getMonthlySummary   // 获取月度统计
- getCompanySummary   // 获取公司统计
```

---

## 4. 页面结构

```
pages/
├── index/              // 首页（今日统计）
│   ├── index.js
│   ├── index.json
│   ├── index.wxml
│   └── index.wxss
├── record/             // 记录工作
│   ├── record.js
│   ├── record.json
│   ├── record.wxml
│   └── record.wxss
├── quick-record/       // 快速记录
│   ├── quick-record.js
│   ├── quick-record.json
│   ├── quick-record.wxml
│   └── quick-record.wxss
├── companies/          // 公司管理
│   ├── companies.js
│   ├── companies.json
│   ├── companies.wxml
│   └── companies.wxss
├── company-edit/       // 公司编辑
│   ├── company-edit.js
│   ├── company-edit.json
│   ├── company-edit.wxml
│   └── company-edit.wxss
├── statistics/         // 统计页面
│   ├── statistics.js
│   ├── statistics.json
│   ├── statistics.wxml
│   └── statistics.wxss
└── company-detail/     // 公司明细
    ├── company-detail.js
    ├── company-detail.json
    ├── company-detail.wxml
    └── company-detail.wxss
```

---

## 5. 交互流程

### 5.1 首次使用流程
1. 打开小程序 → 显示空状态
2. 引导用户添加第一个公司
3. 添加完成后自动跳转到记录页面
4. 记录第一份工作

### 5.2 日常使用流程
1. 打开小程序 → 显示今日统计
2. 点击"记录工作" → 选择公司、输入时间 → 保存
3. 或点击"快速记录" → 一键复制昨天 → 修改时间 → 保存
4. 查看统计 → 切换今日/本月/公司维度

### 5.3 数据计算流程
```
用户输入上班时间、下班时间
    ↓
计算总工时 = 下班时间 - 上班时间
    ↓
正常工时 = min(总工时, 8)
加班工时 = max(总工时 - 8, 0)
    ↓
正常工资 = 日薪
加班工资 = (日薪 ÷ 除数) × 倍率 × 加班工时
    ↓
饭补 = 根据工作天数自动计算
    ↓
总收入 = 正常工资 + 加班工资 + 饭补
```

---

## 6. 非功能需求

### 6.1 性能
- 页面加载时间 < 2秒
- 数据计算实时响应（< 100ms）
- 支持离线查看（本地缓存）

### 6.2 安全
- 用户数据隔离（基于微信 openid）
- 敏感数据加密存储
- 云函数权限控制

### 6.3 可用性
- 大字体、大按钮（方便工地操作）
- 高对比度配色（户外可见）
- 简单交互（最多3步完成记录）

---

## 7. 后续扩展（不在本期范围）

- 导出报表（Excel/PDF）
- 多用户协作（班组长统计）
- 考勤异常提醒
- 工资结算提醒
- 数据备份与恢复

---

## 8. 技术栈

- 前端：微信小程序原生框架
- 后端：微信小程序云开发
- 数据库：云数据库（MongoDB）
- 图表：wx-charts 或 echarts-for-weixin

---

## 9. 验收标准

- [ ] 可以添加/编辑/删除公司
- [ ] 可以记录每天工作（公司、时间）
- [ ] 自动计算正常工资、加班工资、饭补
- [ ] 支持快速记录（复制昨天）
- [ ] 可以查看今日统计
- [ ] 可以查看月度统计（按公司分布）
- [ ] 可以查看公司明细
- [ ] 数据云端同步
- [ ] 界面简洁易用（大字体、大按钮）
