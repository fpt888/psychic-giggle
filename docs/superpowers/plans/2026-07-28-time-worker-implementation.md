# 记时工微信小程序 Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a WeChat Mini Program for temporary workers to track work hours, wages, and meal allowances across multiple companies.

**Architecture:** WeChat Mini Program with cloud development (云开发). Frontend uses native WXML/WXSS/JS. Backend uses cloud functions for data access. Cloud database (MongoDB-like) stores companies and work records. Wage/meal calculations run client-side for instant feedback.

**Tech Stack:** WeChat Mini Program SDK, Cloud Development (云函数 + 云数据库), WXML, WXSS, JavaScript

---

## File Structure

```
miniprogram/
├── app.js                    // App entry, cloud init
├── app.json                  // Global config, pages, tabBar
├── app.wxss                  // Global styles
├── utils/
│   ├── db.js                 // Cloud database helper functions
│   ├── calculator.js         // Wage & meal allowance calculator
│   └── util.js               // Date/time helpers
├── pages/
│   ├── index/                // Home - today's summary
│   │   ├── index.js
│   │   ├── index.json
│   │   ├── index.wxml
│   │   └── index.wxss
│   ├── record/               // Record work (standard + quick)
│   │   ├── record.js
│   │   ├── record.json
│   │   ├── record.wxml
│   │   └── record.wxss
│   ├── companies/            // Company list management
│   │   ├── companies.js
│   │   ├── companies.json
│   │   ├── companies.wxml
│   │   └── companies.wxss
│   ├── company-edit/         // Add/edit company
│   │   ├── company-edit.js
│   │   ├── company-edit.json
│   │   ├── company-edit.wxml
│   │   └── company-edit.wxss
│   └── stats/                // Statistics (today/month/company)
│       ├── stats.js
│       ├── stats.json
│       ├── stats.wxml
│       └── stats.wxss
├── components/
│   ├── wage-display/         // Reusable wage breakdown display
│   │   ├── wage-display.js
│   │   ├── wage-display.json
│   │   ├── wage-display.wxml
│   │   └── wage-display.wxss
│   └── empty-state/          // Empty state placeholder
│       ├── empty-state.js
│       ├── empty-state.json
│       ├── empty-state.wxml
│       └── empty-state.wxss
cloudfunctions/
├── company/                  // CRUD for companies
│   ├── index.js
│   └── package.json
└── workRecord/               // CRUD for work records
    ├── index.js
    └── package.json
```

---

### Task 1: Project Scaffolding & App Config

**Files:**
- Create: `project.config.json`
- Create: `miniprogram/app.js`
- Create: `miniprogram/app.json`
- Create: `miniprogram/app.wxss`

- [ ] **Step 1: Create project.config.json**

```json
{
  "appid": "wx0000000000000000",
  "compileType": "miniprogram",
  "miniprogramRoot": "miniprogram/",
  "cloudfunctionRoot": "cloudfunctions/",
  "setting": {
    "urlCheck": true,
    "es6": true,
    "enhance": true,
    "postcss": true,
    "preloadBackgroundData": false,
    "minified": true,
    "newFeature": false,
    "coverView": true,
    "nodeModules": false,
    "autoAudits": false,
    "showShadowRootInWxmlPanel": true,
    "scopeDataCheck": false,
    "uglifyFileName": false,
    "checkInvalidKey": true,
    "checkSiteMap": true,
    "uploadWithSourceMap": true,
    "compileHotReLoad": false,
    "babelSetting": {
      "ignore": [],
      "disablePlugins": [],
      "outputPath": ""
    }
  },
  "condition": {}
}
```

- [ ] **Step 2: Create miniprogram/app.js**

```javascript
App({
  onLaunch() {
    if (!wx.cloud) {
      console.error('请使用 2.2.3 或以上的基础库以使用云能力')
    } else {
      wx.cloud.init({
        traceUser: true
      })
    }
  },
  globalData: {
    openid: ''
  }
})
```

- [ ] **Step 3: Create miniprogram/app.json**

```json
{
  "pages": [
    "pages/index/index",
    "pages/record/record",
    "pages/companies/companies",
    "pages/company-edit/company-edit",
    "pages/stats/stats"
  ],
  "window": {
    "backgroundColor": "#f5f5f5",
    "backgroundTextStyle": "light",
    "navigationBarBackgroundColor": "#1890ff",
    "navigationBarTitleText": "记时工",
    "navigationBarTextStyle": "white"
  },
  "tabBar": {
    "color": "#999",
    "selectedColor": "#1890ff",
    "list": [
      {
        "pagePath": "pages/index/index",
        "text": "首页"
      },
      {
        "pagePath": "pages/record/record",
        "text": "记录"
      },
      {
        "pagePath": "pages/stats/stats",
        "text": "统计"
      },
      {
        "pagePath": "pages/companies/companies",
        "text": "公司"
      }
    ]
  },
  "sitemapLocation": "sitemap.json",
  "style": "v2"
}
```

- [ ] **Step 4: Create miniprogram/app.wxss**

```css
page {
  background-color: #f5f5f5;
  font-size: 32rpx;
  color: #333;
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
}

.container {
  padding: 20rpx 30rpx;
}

.card {
  background: #fff;
  border-radius: 16rpx;
  padding: 30rpx;
  margin-bottom: 20rpx;
  box-shadow: 0 2rpx 12rpx rgba(0, 0, 0, 0.06);
}

.btn-primary {
  background: #1890ff;
  color: #fff;
  border: none;
  border-radius: 12rpx;
  font-size: 34rpx;
  padding: 24rpx 0;
  text-align: center;
  width: 100%;
}

.btn-primary:active {
  background: #096dd9;
}

.section-title {
  font-size: 30rpx;
  color: #999;
  margin-bottom: 16rpx;
}

.amount {
  font-size: 56rpx;
  font-weight: bold;
  color: #1890ff;
}

.amount-small {
  font-size: 36rpx;
  font-weight: bold;
  color: #1890ff;
}
```

- [ ] **Step 5: Create miniprogram/sitemap.json**

```json
{
  "rules": [{
    "action": "allow",
    "page": "*"
  }]
}
```

- [ ] **Step 6: Commit**

```bash
git add project.config.json miniprogram/app.js miniprogram/app.json miniprogram/app.wxss miniprogram/sitemap.json
git commit -m "chore: scaffold mini program project with app config and tabBar"
```

---

### Task 2: Utility Functions (calculator + date helpers)

**Files:**
- Create: `miniprogram/utils/util.js`
- Create: `miniprogram/utils/calculator.js`

- [ ] **Step 1: Create miniprogram/utils/util.js**

```javascript
/**
 * Format date to YYYY-MM-DD
 */
function formatDate(date) {
  const y = date.getFullYear()
  const m = String(date.getMonth() + 1).padStart(2, '0')
  const d = String(date.getDate()).padStart(2, '0')
  return `${y}-${m}-${d}`
}

/**
 * Get today's date string
 */
function today() {
  return formatDate(new Date())
}

/**
 * Get yesterday's date string
 */
function yesterday() {
  const d = new Date()
  d.setDate(d.getDate() - 1)
  return formatDate(d)
}

/**
 * Calculate hours between two HH:mm strings
 */
function calcHours(startTime, endTime) {
  if (!startTime || !endTime) return 0
  const [sh, sm] = startTime.split(':').map(Number)
  const [eh, em] = endTime.split(':').map(Number)
  const startMin = sh * 60 + sm
  let endMin = eh * 60 + em
  // Handle overnight shifts
  if (endMin <= startMin) {
    endMin += 24 * 60
  }
  return (endMin - startMin) / 60
}

/**
 * Get first day of month as YYYY-MM-DD
 */
function firstDayOfMonth(year, month) {
  return `${year}-${String(month).padStart(2, '0')}-01`
}

/**
 * Get last day of month as YYYY-MM-DD
 */
function lastDayOfMonth(year, month) {
  const lastDay = new Date(year, month, 0).getDate()
  return `${year}-${String(month).padStart(2, '0')}-${String(lastDay).padStart(2, '0')}`
}

module.exports = {
  formatDate,
  today,
  yesterday,
  calcHours,
  firstDayOfMonth,
  lastDayOfMonth
}
```

- [ ] **Step 2: Create miniprogram/utils/calculator.js**

```javascript
const { calcHours } = require('./util')

/**
 * Calculate wage breakdown for a single day
 * @param {Object} company - company config object
 * @param {string} startTime - HH:mm
 * @param {string} endTime - HH:mm
 * @param {boolean} hasPrevDay - worked at same company yesterday
 * @param {boolean} hasNextDay - will work at same company tomorrow
 * @returns {Object} wage breakdown
 */
function calcWage(company, startTime, endTime, hasPrevDay, hasNextDay) {
  const totalHours = calcHours(startTime, endTime)
  const regularHours = Math.min(totalHours, 8)
  const overtimeHours = Math.max(totalHours - 8, 0)

  const regularWage = company.dailyWage
  const hourlyRate = company.dailyWage / company.overtimeDivisor
  const overtimeWage = Math.round(hourlyRate * company.overtimeMultiplier * overtimeHours * 100) / 100

  const mealAllowance = calcMealAllowance(company, hasPrevDay, hasNextDay)
  const totalWage = Math.round((regularWage + overtimeWage + mealAllowance) * 100) / 100

  return {
    totalHours: Math.round(totalHours * 100) / 100,
    regularHours,
    overtimeHours: Math.round(overtimeHours * 100) / 100,
    regularWage,
    overtimeWage,
    mealAllowance,
    totalWage
  }
}

/**
 * Calculate meal allowance for a single day
 * Rules:
 * - No prev/next day (single day): lunch only = 50%
 * - First day of multi-day (no prev, has next): lunch+dinner = 2/3
 * - Last day of multi-day (has prev, no next): breakfast+lunch = 2/3
 * - Middle day (has prev, has next): all meals = 100%
 */
function calcMealAllowance(company, hasPrevDay, hasNextDay) {
  if (!company.mealAllowance || company.mealAllowance <= 0) return 0

  if (!hasPrevDay && !hasNextDay) {
    // Single day, lunch only
    return company.mealAllowance * 0.5
  }
  if (!hasPrevDay && hasNextDay) {
    // First day, lunch + dinner
    return company.mealAllowance * (2 / 3)
  }
  if (hasPrevDay && !hasNextDay) {
    // Last day, breakfast + lunch
    return company.mealAllowance * (2 / 3)
  }
  // Middle day, all meals
  return company.mealAllowance
}

module.exports = {
  calcWage,
  calcMealAllowance
}
```

- [ ] **Step 3: Commit**

```bash
git add miniprogram/utils/util.js miniprogram/utils/calculator.js
git commit -m "feat: add utility functions for date handling and wage calculation"
```

---

### Task 3: Database Helper Layer

**Files:**
- Create: `miniprogram/utils/db.js`

- [ ] **Step 1: Create miniprogram/utils/db.js**

```javascript
const db = wx.cloud.database()
const _ = db.command

// ===== Companies =====

function addCompany(company) {
  return db.collection('companies').add({
    data: {
      ...company,
      createdAt: db.serverDate(),
      updatedAt: db.serverDate()
    }
  })
}

function updateCompany(id, company) {
  return db.collection('companies').doc(id).update({
    data: {
      ...company,
      updatedAt: db.serverDate()
    }
  })
}

function deleteCompany(id) {
  return db.collection('companies').doc(id).remove()
}

function getCompanies() {
  return db.collection('companies')
    .orderBy('createdAt', 'desc')
    .get()
}

function getCompany(id) {
  return db.collection('companies').doc(id).get()
}

// ===== Work Records =====

function addWorkRecord(record) {
  return db.collection('workRecords').add({
    data: {
      ...record,
      createdAt: db.serverDate(),
      updatedAt: db.serverDate()
    }
  })
}

function updateWorkRecord(id, record) {
  return db.collection('workRecords').doc(id).update({
    data: {
      ...record,
      updatedAt: db.serverDate()
    }
  })
}

function deleteWorkRecord(id) {
  return db.collection('workRecords').doc(id).remove()
}

function getWorkRecordsByDate(date) {
  return db.collection('workRecords')
    .where({ date })
    .get()
}

function getWorkRecordsByRange(startDate, endDate) {
  return db.collection('workRecords')
    .where({
      date: _.gte(startDate).and(_.lte(endDate))
    })
    .orderBy('date', 'desc')
    .get()
}

function getWorkRecordsByCompany(companyId) {
  return db.collection('workRecords')
    .where({ companyId })
    .orderBy('date', 'desc')
    .limit(100)
    .get()
}

/**
 * Check if user worked at a company on a specific date
 */
function hasRecordOnDate(companyId, date) {
  return db.collection('workRecords')
    .where({ companyId, date })
    .count()
    .then(res => res.total > 0)
}

module.exports = {
  addCompany,
  updateCompany,
  deleteCompany,
  getCompanies,
  getCompany,
  addWorkRecord,
  updateWorkRecord,
  deleteWorkRecord,
  getWorkRecordsByDate,
  getWorkRecordsByRange,
  getWorkRecordsByCompany,
  hasRecordOnDate
}
```

- [ ] **Step 2: Commit**

```bash
git add miniprogram/utils/db.js
git commit -m "feat: add cloud database helper layer"
```

---

### Task 4: Company Edit Page (Add/Edit Company)

**Files:**
- Create: `miniprogram/pages/company-edit/company-edit.js`
- Create: `miniprogram/pages/company-edit/company-edit.json`
- Create: `miniprogram/pages/company-edit/company-edit.wxml`
- Create: `miniprogram/pages/company-edit/company-edit.wxss`

- [ ] **Step 1: Create company-edit.json**

```json
{
  "navigationBarTitleText": "编辑公司"
}
```

- [ ] **Step 2: Create company-edit.wxml**

```html
<view class="container">
  <view class="card">
    <view class="form-item">
      <text class="label">公司名称</text>
      <input class="input" placeholder="输入公司名称" value="{{name}}" bindinput="onNameInput" />
    </view>

    <view class="form-item">
      <text class="label">日薪（元/8小时）</text>
      <input class="input" type="digit" placeholder="输入日薪" value="{{dailyWage}}" bindinput="onDailyWageInput" />
    </view>

    <view class="form-item">
      <text class="label">每日饭补（元）</text>
      <input class="input" type="digit" placeholder="没有饭补填0" value="{{mealAllowance}}" bindinput="onMealInput" />
    </view>

    <view class="form-item">
      <text class="label">加班费除数（小时）</text>
      <view class="radio-group">
        <view class="radio-item {{overtimeDivisor === 7 ? 'active' : ''}}" bindtap="onDivisorTap" data-value="7">
          <text>7小时</text>
        </view>
        <view class="radio-item {{overtimeDivisor === 9 ? 'active' : ''}}" bindtap="onDivisorTap" data-value="9">
          <text>9小时</text>
        </view>
      </view>
    </view>

    <view class="form-item">
      <text class="label">加班倍率</text>
      <input class="input" type="digit" placeholder="默认1.5" value="{{overtimeMultiplier}}" bindinput="onMultiplierInput" />
    </view>

    <view class="preview" wx:if="{{dailyWage > 0}}">
      <text class="preview-title">加班费预览</text>
      <text class="preview-text">时薪 = {{dailyWage}} ÷ {{overtimeDivisor}} = {{hourlyRate}}元</text>
      <text class="preview-text">加班费 = {{hourlyRate}} × {{overtimeMultiplier}} = {{overtimeRate}}元/时</text>
    </view>
  </view>

  <button class="btn-primary" bindtap="onSave">保存</button>
</view>
```

- [ ] **Step 3: Create company-edit.wxss**

```css
.form-item {
  margin-bottom: 30rpx;
}

.label {
  display: block;
  font-size: 28rpx;
  color: #666;
  margin-bottom: 12rpx;
}

.input {
  background: #f5f5f5;
  border-radius: 12rpx;
  padding: 20rpx 24rpx;
  font-size: 32rpx;
}

.radio-group {
  display: flex;
  gap: 20rpx;
}

.radio-item {
  flex: 1;
  text-align: center;
  padding: 20rpx 0;
  background: #f5f5f5;
  border-radius: 12rpx;
  font-size: 30rpx;
  border: 2rpx solid transparent;
}

.radio-item.active {
  background: #e6f7ff;
  border-color: #1890ff;
  color: #1890ff;
}

.preview {
  background: #f0f9ff;
  border-radius: 12rpx;
  padding: 24rpx;
  margin-top: 10rpx;
}

.preview-title {
  display: block;
  font-size: 28rpx;
  color: #1890ff;
  font-weight: bold;
  margin-bottom: 12rpx;
}

.preview-text {
  display: block;
  font-size: 26rpx;
  color: #666;
  margin-bottom: 8rpx;
}
```

- [ ] **Step 4: Create company-edit.js**

```javascript
const db = require('../../utils/db')

Page({
  data: {
    companyId: '',
    name: '',
    dailyWage: '',
    mealAllowance: '',
    overtimeDivisor: 7,
    overtimeMultiplier: '1.5',
    hourlyRate: '0',
    overtimeRate: '0'
  },

  onLoad(options) {
    if (options.id) {
      this.setData({ companyId: options.id })
      wx.showNavigationBarLoading()
      db.getCompany(options.id).then(res => {
        const c = res.data
        this.setData({
          name: c.name,
          dailyWage: String(c.dailyWage),
          mealAllowance: String(c.mealAllowance),
          overtimeDivisor: c.overtimeDivisor,
          overtimeMultiplier: String(c.overtimeMultiplier)
        })
        this.updatePreview()
        wx.setNavigationBarTitle({ title: '编辑公司' })
        wx.hideNavigationBarLoading()
      })
    } else {
      wx.setNavigationBarTitle({ title: '添加公司' })
    }
  },

  onNameInput(e) {
    this.setData({ name: e.detail.value })
  },

  onDailyWageInput(e) {
    this.setData({ dailyWage: e.detail.value })
    this.updatePreview()
  },

  onMealInput(e) {
    this.setData({ mealAllowance: e.detail.value })
  },

  onDivisorTap(e) {
    this.setData({ overtimeDivisor: Number(e.currentTarget.dataset.value) })
    this.updatePreview()
  },

  onMultiplierInput(e) {
    this.setData({ overtimeMultiplier: e.detail.value })
    this.updatePreview()
  },

  updatePreview() {
    const wage = parseFloat(this.data.dailyWage) || 0
    const divisor = this.data.overtimeDivisor
    const multiplier = parseFloat(this.data.overtimeMultiplier) || 1.5
    const hourlyRate = divisor > 0 ? (wage / divisor).toFixed(2) : '0'
    const overtimeRate = (parseFloat(hourlyRate) * multiplier).toFixed(2)
    this.setData({ hourlyRate, overtimeRate })
  },

  async onSave() {
    const { name, dailyWage, mealAllowance, overtimeDivisor, overtimeMultiplier, companyId } = this.data

    if (!name.trim()) {
      wx.showToast({ title: '请输入公司名称', icon: 'none' })
      return
    }
    if (!dailyWage || parseFloat(dailyWage) <= 0) {
      wx.showToast({ title: '请输入日薪', icon: 'none' })
      return
    }

    const data = {
      name: name.trim(),
      dailyWage: parseFloat(dailyWage),
      mealAllowance: parseFloat(mealAllowance) || 0,
      overtimeDivisor,
      overtimeMultiplier: parseFloat(overtimeMultiplier) || 1.5
    }

    try {
      wx.showLoading({ title: '保存中' })
      if (companyId) {
        await db.updateCompany(companyId, data)
      } else {
        await db.addCompany(data)
      }
      wx.hideLoading()
      wx.showToast({ title: '保存成功' })
      setTimeout(() => wx.navigateBack(), 500)
    } catch (err) {
      wx.hideLoading()
      wx.showToast({ title: '保存失败', icon: 'none' })
      console.error(err)
    }
  }
})
```

- [ ] **Step 5: Commit**

```bash
git add miniprogram/pages/company-edit/
git commit -m "feat: add company edit page with wage preview"
```

---

### Task 5: Company List Page

**Files:**
- Create: `miniprogram/pages/companies/companies.js`
- Create: `miniprogram/pages/companies/companies.json`
- Create: `miniprogram/pages/companies/companies.wxml`
- Create: `miniprogram/pages/companies/companies.wxss`

- [ ] **Step 1: Create companies.json**

```json
{
  "navigationBarTitleText": "公司管理"
}
```

- [ ] **Step 2: Create companies.wxml**

```html
<view class="container">
  <view wx:if="{{companies.length === 0}}" class="empty">
    <text class="empty-text">还没有添加公司</text>
    <text class="empty-hint">点击下方按钮添加第一个公司</text>
  </view>

  <view wx:for="{{companies}}" wx:key="_id" class="card company-card">
    <view class="company-header" bindtap="onEdit" data-id="{{item._id}}">
      <text class="company-name">{{item.name}}</text>
      <text class="edit-btn">编辑</text>
    </view>
    <view class="company-info">
      <view class="info-row">
        <text class="info-label">日薪</text>
        <text class="info-value">¥{{item.dailyWage}}</text>
      </view>
      <view class="info-row">
        <text class="info-label">饭补</text>
        <text class="info-value">{{item.mealAllowance > 0 ? '¥' + item.mealAllowance + '/天' : '无'}}</text>
      </view>
      <view class="info-row">
        <text class="info-label">加班费</text>
        <text class="info-value highlight">{{item.dailyWage}}÷{{item.overtimeDivisor}}×{{item.overtimeMultiplier}}={{item.overtimeRate}}元/时</text>
      </view>
    </view>
    <view class="company-actions">
      <text class="delete-btn" bindtap="onDelete" data-id="{{item._id}}" data-name="{{item.name}}">删除</text>
    </view>
  </view>

  <button class="btn-primary add-btn" bindtap="onAdd">+ 添加公司</button>
</view>
```

- [ ] **Step 3: Create companies.wxss**

```css
.empty {
  text-align: center;
  padding: 120rpx 0;
}

.empty-text {
  display: block;
  font-size: 34rpx;
  color: #999;
  margin-bottom: 16rpx;
}

.empty-hint {
  display: block;
  font-size: 26rpx;
  color: #ccc;
}

.company-card {
  position: relative;
}

.company-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 20rpx;
}

.company-name {
  font-size: 36rpx;
  font-weight: bold;
  color: #333;
}

.edit-btn {
  font-size: 26rpx;
  color: #1890ff;
  padding: 8rpx 20rpx;
  border: 1rpx solid #1890ff;
  border-radius: 8rpx;
}

.company-info {
  margin-bottom: 16rpx;
}

.info-row {
  display: flex;
  justify-content: space-between;
  padding: 8rpx 0;
}

.info-label {
  font-size: 28rpx;
  color: #999;
}

.info-value {
  font-size: 28rpx;
  color: #333;
}

.info-value.highlight {
  color: #1890ff;
  font-weight: bold;
}

.company-actions {
  display: flex;
  justify-content: flex-end;
  border-top: 1rpx solid #f0f0f0;
  padding-top: 16rpx;
}

.delete-btn {
  font-size: 26rpx;
  color: #ff4d4f;
}

.add-btn {
  margin-top: 30rpx;
}
```

- [ ] **Step 4: Create companies.js**

```javascript
const db = require('../../utils/db')

Page({
  data: {
    companies: []
  },

  onShow() {
    this.loadCompanies()
  },

  async loadCompanies() {
    try {
      const res = await db.getCompanies()
      const companies = res.data.map(c => ({
        ...c,
        overtimeRate: (c.dailyWage / c.overtimeDivisor * c.overtimeMultiplier).toFixed(2)
      }))
      this.setData({ companies })
    } catch (err) {
      console.error(err)
    }
  },

  onAdd() {
    wx.navigateTo({ url: '/pages/company-edit/company-edit' })
  },

  onEdit(e) {
    const id = e.currentTarget.dataset.id
    wx.navigateTo({ url: `/pages/company-edit/company-edit?id=${id}` })
  },

  onDelete(e) {
    const { id, name } = e.currentTarget.dataset
    wx.showModal({
      title: '确认删除',
      content: `确定删除"${name}"吗？已有的工作记录不会被删除。`,
      success: async (res) => {
        if (res.confirm) {
          try {
            await db.deleteCompany(id)
            wx.showToast({ title: '已删除' })
            this.loadCompanies()
          } catch (err) {
            wx.showToast({ title: '删除失败', icon: 'none' })
          }
        }
      }
    })
  }
})
```

- [ ] **Step 5: Commit**

```bash
git add miniprogram/pages/companies/
git commit -m "feat: add company list page with CRUD operations"
```

---

### Task 6: Wage Display Component

**Files:**
- Create: `miniprogram/components/wage-display/wage-display.js`
- Create: `miniprogram/components/wage-display/wage-display.json`
- Create: `miniprogram/components/wage-display/wage-display.wxml`
- Create: `miniprogram/components/wage-display/wage-display.wxss`

- [ ] **Step 1: Create wage-display.json**

```json
{
  "component": true
}
```

- [ ] **Step 2: Create wage-display.wxml**

```html
<view class="wage-display">
  <view class="wage-row">
    <text class="wage-label">总工时</text>
    <text class="wage-value">{{data.totalHours}}小时</text>
  </view>
  <view class="wage-row">
    <text class="wage-label">正常工时</text>
    <text class="wage-value">{{data.regularHours}}小时</text>
  </view>
  <view class="wage-row" wx:if="{{data.overtimeHours > 0}}">
    <text class="wage-label">加班工时</text>
    <text class="wage-value overtime">{{data.overtimeHours}}小时</text>
  </view>
  <view class="wage-divider"></view>
  <view class="wage-row">
    <text class="wage-label">正常工资</text>
    <text class="wage-value">¥{{data.regularWage}}</text>
  </view>
  <view class="wage-row" wx:if="{{data.overtimeWage > 0}}">
    <text class="wage-label">加班工资</text>
    <text class="wage-value overtime">¥{{data.overtimeWage}}</text>
  </view>
  <view class="wage-row" wx:if="{{data.mealAllowance > 0}}">
    <text class="wage-label">饭补</text>
    <text class="wage-value meal">¥{{data.mealAllowance}}</text>
  </view>
  <view class="wage-divider"></view>
  <view class="wage-row total">
    <text class="wage-label">合计</text>
    <text class="wage-value total-amount">¥{{data.totalWage}}</text>
  </view>
</view>
```

- [ ] **Step 3: Create wage-display.wxss**

```css
.wage-display {
  padding: 10rpx 0;
}

.wage-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 10rpx 0;
}

.wage-label {
  font-size: 28rpx;
  color: #999;
}

.wage-value {
  font-size: 28rpx;
  color: #333;
}

.wage-value.overtime {
  color: #fa8c16;
}

.wage-value.meal {
  color: #52c41a;
}

.wage-divider {
  height: 1rpx;
  background: #f0f0f0;
  margin: 12rpx 0;
}

.wage-row.total .wage-label {
  font-size: 32rpx;
  color: #333;
  font-weight: bold;
}

.wage-value.total-amount {
  font-size: 40rpx;
  font-weight: bold;
  color: #1890ff;
}
```

- [ ] **Step 4: Create wage-display.js**

```javascript
Component({
  properties: {
    data: {
      type: Object,
      value: {}
    }
  }
})
```

- [ ] **Step 5: Commit**

```bash
git add miniprogram/components/wage-display/
git commit -m "feat: add reusable wage display component"
```

---

### Task 7: Record Work Page

**Files:**
- Create: `miniprogram/pages/record/record.js`
- Create: `miniprogram/pages/record/record.json`
- Create: `miniprogram/pages/record/record.wxml`
- Create: `miniprogram/pages/record/record.wxss`

- [ ] **Step 1: Create record.json**

```json
{
  "navigationBarTitleText": "记录工作",
  "usingComponents": {
    "wage-display": "/components/wage-display/wage-display"
  }
}
```

- [ ] **Step 2: Create record.wxml**

```html
<view class="container">
  <!-- Quick record section -->
  <view class="section-title">快速记录</view>
  <view wx:if="{{companies.length === 0}}" class="card empty-hint">
    <text>请先添加公司</text>
  </view>
  <view wx:for="{{companies}}" wx:key="_id" class="card quick-card" bindtap="onQuickSelect" data-index="{{index}}">
    <view class="quick-header">
      <text class="quick-name">{{item.name}}</text>
      <text class="quick-wage" wx:if="{{item.lastRecord}}">昨日 ¥{{item.lastRecord.totalWage}}</text>
    </view>
    <view class="quick-info" wx:if="{{item.lastRecord}}">
      <text>{{item.lastRecord.startTime}} - {{item.lastRecord.endTime}}</text>
      <text class="quick-copy">复制</text>
    </view>
    <view class="quick-info" wx:else>
      <text class="no-record">暂无记录</text>
    </view>
  </view>

  <!-- Standard record form -->
  <view class="section-title" style="margin-top: 30rpx;">手动记录</view>
  <view class="card">
    <view class="form-item">
      <text class="label">公司</text>
      <picker mode="selector" range="{{companyNames}}" value="{{selectedCompanyIndex}}" bindchange="onCompanyChange">
        <view class="picker-value">
          {{companyNames[selectedCompanyIndex] || '请选择公司'}}
          <text class="arrow">▼</text>
        </view>
      </picker>
    </view>

    <view class="form-item">
      <text class="label">日期</text>
      <picker mode="date" value="{{date}}" bindchange="onDateChange">
        <view class="picker-value">{{date}}</view>
      </picker>
    </view>

    <view class="time-row">
      <view class="form-item half">
        <text class="label">上班时间</text>
        <picker mode="time" value="{{startTime}}" bindchange="onStartChange">
          <view class="picker-value">{{startTime || '选择时间'}}</view>
        </picker>
      </view>
      <view class="form-item half">
        <text class="label">下班时间</text>
        <picker mode="time" value="{{endTime}}" bindchange="onEndChange">
          <view class="picker-value">{{endTime || '选择时间'}}</view>
        </picker>
      </view>
    </view>

    <wage-display wx:if="{{wageData.totalWage > 0}}" data="{{wageData}}" />

    <button class="btn-primary" bindtap="onSave">保存记录</button>
  </view>
</view>
```

- [ ] **Step 3: Create record.wxss**

```css
.quick-card {
  padding: 24rpx 30rpx;
}

.quick-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.quick-name {
  font-size: 32rpx;
  font-weight: bold;
}

.quick-wage {
  font-size: 28rpx;
  color: #1890ff;
  font-weight: bold;
}

.quick-info {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-top: 12rpx;
  font-size: 26rpx;
  color: #999;
}

.quick-copy {
  color: #1890ff;
  font-size: 26rpx;
  padding: 6rpx 16rpx;
  border: 1rpx solid #1890ff;
  border-radius: 6rpx;
}

.no-record {
  color: #ccc;
}

.form-item {
  margin-bottom: 24rpx;
}

.label {
  display: block;
  font-size: 28rpx;
  color: #666;
  margin-bottom: 12rpx;
}

.picker-value {
  background: #f5f5f5;
  border-radius: 12rpx;
  padding: 20rpx 24rpx;
  font-size: 32rpx;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.arrow {
  font-size: 20rpx;
  color: #999;
}

.time-row {
  display: flex;
  gap: 20rpx;
}

.half {
  flex: 1;
}
```

- [ ] **Step 4: Create record.js**

```javascript
const db = require('../../utils/db')
const { calcWage } = require('../../utils/calculator')
const { today, yesterday, formatDate } = require('../../utils/util')

Page({
  data: {
    companies: [],
    companyNames: [],
    selectedCompanyIndex: 0,
    date: today(),
    startTime: '08:00',
    endTime: '17:00',
    wageData: {},
    hasPrevDay: false,
    hasNextDay: false
  },

  onShow() {
    this.loadCompanies()
  },

  async loadCompanies() {
    try {
      const res = await db.getCompanies()
      const companies = res.data

      // Load yesterday's record for each company (for quick record)
      const yesterdayStr = yesterday()
      for (let i = 0; i < companies.length; i++) {
        const records = await db.getWorkRecordsByDate(yesterdayStr)
        const lastRecord = records.data.find(r => r.companyId === companies[i]._id)
        companies[i].lastRecord = lastRecord || null
      }

      const companyNames = companies.map(c => c.name)
      this.setData({ companies, companyNames })
    } catch (err) {
      console.error(err)
    }
  },

  onCompanyChange(e) {
    this.setData({ selectedCompanyIndex: Number(e.detail.value) })
    this.recalcWage()
  },

  onDateChange(e) {
    this.setData({ date: e.detail.value })
    this.recalcWage()
  },

  onStartChange(e) {
    this.setData({ startTime: e.detail.value })
    this.recalcWage()
  },

  onEndChange(e) {
    this.setData({ endTime: e.detail.value })
    this.recalcWage()
  },

  async recalcWage() {
    const { companies, selectedCompanyIndex, startTime, endTime, date } = this.data
    if (companies.length === 0) return

    const company = companies[selectedCompanyIndex]

    // Check adjacent days for meal allowance
    const d = new Date(date)
    const prevDate = formatDate(new Date(d.getTime() - 86400000))
    const nextDate = formatDate(new Date(d.getTime() + 86400000))

    const [hasPrev, hasNext] = await Promise.all([
      db.hasRecordOnDate(company._id, prevDate),
      db.hasRecordOnDate(company._id, nextDate)
    ])

    const wageData = calcWage(company, startTime, endTime, hasPrev, hasNext)
    this.setData({ wageData, hasPrevDay: hasPrev, hasNextDay: hasNext })
  },

  onQuickSelect(e) {
    const index = e.currentTarget.dataset.index
    const company = this.data.companies[index]
    this.setData({ selectedCompanyIndex: index })

    if (company.lastRecord) {
      this.setData({
        startTime: company.lastRecord.startTime,
        endTime: company.lastRecord.endTime
      })
    }
    this.recalcWage()
    // Scroll to form
    wx.pageScrollTo({ selector: '.form-item', duration: 300 })
  },

  async onSave() {
    const { companies, selectedCompanyIndex, date, startTime, endTime, wageData } = this.data

    if (!startTime || !endTime) {
      wx.showToast({ title: '请选择上下班时间', icon: 'none' })
      return
    }

    const company = companies[selectedCompanyIndex]
    const record = {
      companyId: company._id,
      companyName: company.name,
      date,
      startTime,
      endTime,
      ...wageData
    }

    try {
      wx.showLoading({ title: '保存中' })
      await db.addWorkRecord(record)
      wx.hideLoading()
      wx.showToast({ title: '保存成功' })

      // Reset form
      this.setData({
        startTime: '08:00',
        endTime: '17:00',
        wageData: {}
      })
      this.loadCompanies()
    } catch (err) {
      wx.hideLoading()
      wx.showToast({ title: '保存失败', icon: 'none' })
      console.error(err)
    }
  }
})
```

- [ ] **Step 5: Commit**

```bash
git add miniprogram/pages/record/
git commit -m "feat: add work record page with quick record and wage calculation"
```

---

### Task 8: Home Page (Today's Summary)

**Files:**
- Create: `miniprogram/pages/index/index.js`
- Create: `miniprogram/pages/index/index.json`
- Create: `miniprogram/pages/index/index.wxml`
- Create: `miniprogram/pages/index/index.wxss`

- [ ] **Step 1: Create index.json**

```json
{
  "navigationBarTitleText": "记时工"
}
```

- [ ] **Step 2: Create index.wxml**

```html
<view class="container">
  <view class="card today-card">
    <text class="today-date">{{date}}</text>
    <view class="today-total">
      <text class="total-label">今日收入</text>
      <text class="total-amount">¥{{totalWage}}</text>
    </view>
    <view class="today-breakdown" wx:if="{{records.length > 0}}">
      <view class="breakdown-row">
        <text>工资</text>
        <text>¥{{totalRegularWage}} + ¥{{totalOvertimeWage}}加班</text>
      </view>
      <view class="breakdown-row">
        <text>饭补</text>
        <text>¥{{totalMeal}}</text>
      </view>
    </view>
  </view>

  <view wx:if="{{records.length === 0}}" class="card empty-card">
    <text class="empty-text">今天还没有记录</text>
    <navigator url="/pages/record/record" open-type="switchTab" class="empty-link">去记录</navigator>
  </view>

  <view wx:for="{{records}}" wx:key="_id" class="card record-card">
    <view class="record-header">
      <text class="record-company">{{item.companyName}}</text>
      <text class="record-total">¥{{item.totalWage}}</text>
    </view>
    <view class="record-detail">
      <text>{{item.startTime}} - {{item.endTime}}</text>
      <text>{{item.totalHours}}小时</text>
      <text wx:if="{{item.overtimeHours > 0}}" class="overtime-tag">加班{{item.overtimeHours}}h</text>
    </view>
  </view>
</view>
```

- [ ] **Step 3: Create index.wxss**

```css
.today-card {
  background: linear-gradient(135deg, #1890ff, #36cfc9);
  color: #fff;
}

.today-date {
  font-size: 26rpx;
  opacity: 0.8;
}

.today-total {
  margin-top: 20rpx;
  display: flex;
  align-items: baseline;
  gap: 12rpx;
}

.total-label {
  font-size: 28rpx;
}

.total-amount {
  font-size: 64rpx;
  font-weight: bold;
}

.today-breakdown {
  margin-top: 20rpx;
  border-top: 1rpx solid rgba(255, 255, 255, 0.3);
  padding-top: 16rpx;
}

.breakdown-row {
  display: flex;
  justify-content: space-between;
  font-size: 26rpx;
  opacity: 0.9;
  padding: 4rpx 0;
}

.empty-card {
  text-align: center;
  padding: 60rpx 30rpx;
}

.empty-text {
  display: block;
  font-size: 30rpx;
  color: #999;
  margin-bottom: 20rpx;
}

.empty-link {
  color: #1890ff;
  font-size: 30rpx;
}

.record-card {
  padding: 24rpx 30rpx;
}

.record-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 12rpx;
}

.record-company {
  font-size: 32rpx;
  font-weight: bold;
}

.record-total {
  font-size: 36rpx;
  font-weight: bold;
  color: #1890ff;
}

.record-detail {
  display: flex;
  gap: 20rpx;
  font-size: 26rpx;
  color: #999;
}

.overtime-tag {
  color: #fa8c16;
  background: #fff7e6;
  padding: 2rpx 12rpx;
  border-radius: 6rpx;
  font-size: 24rpx;
}
```

- [ ] **Step 4: Create index.js**

```javascript
const db = require('../../utils/db')
const { today } = require('../../utils/util')

Page({
  data: {
    date: '',
    records: [],
    totalWage: 0,
    totalRegularWage: 0,
    totalOvertimeWage: 0,
    totalMeal: 0
  },

  onShow() {
    this.loadToday()
  },

  async loadToday() {
    const date = today()
    try {
      const res = await db.getWorkRecordsByDate(date)
      const records = res.data
      let totalWage = 0, totalRegularWage = 0, totalOvertimeWage = 0, totalMeal = 0
      records.forEach(r => {
        totalWage += r.totalWage
        totalRegularWage += r.regularWage
        totalOvertimeWage += r.overtimeWage
        totalMeal += r.mealAllowance
      })
      this.setData({
        date,
        records,
        totalWage: totalWage.toFixed(2),
        totalRegularWage: totalRegularWage.toFixed(2),
        totalOvertimeWage: totalOvertimeWage.toFixed(2),
        totalMeal: totalMeal.toFixed(2)
      })
    } catch (err) {
      console.error(err)
    }
  }
})
```

- [ ] **Step 5: Commit**

```bash
git add miniprogram/pages/index/
git commit -m "feat: add home page with today's summary"
```

---

### Task 9: Statistics Page

**Files:**
- Create: `miniprogram/pages/stats/stats.js`
- Create: `miniprogram/pages/stats/stats.json`
- Create: `miniprogram/pages/stats/stats.wxml`
- Create: `miniprogram/pages/stats/stats.wxss`

- [ ] **Step 1: Create stats.json**

```json
{
  "navigationBarTitleText": "统计"
}
```

- [ ] **Step 2: Create stats.wxml**

```html
<view class="container">
  <!-- Tab bar -->
  <view class="tab-bar">
    <view class="tab-item {{activeTab === 'month' ? 'active' : ''}}" bindtap="onTabChange" data-tab="month">月度</view>
    <view class="tab-item {{activeTab === 'company' ? 'active' : ''}}" bindtap="onTabChange" data-tab="company">公司</view>
  </view>

  <!-- Month view -->
  <view wx:if="{{activeTab === 'month'}}">
    <view class="month-picker">
      <text bindtap="onPrevMonth">◀</text>
      <text class="month-label">{{year}}年{{month}}月</text>
      <text bindtap="onNextMonth">▶</text>
    </view>

    <view class="card summary-card">
      <view class="summary-row">
        <text class="summary-label">总收入</text>
        <text class="summary-amount">¥{{monthTotal}}</text>
      </view>
      <view class="summary-row">
        <text class="summary-label">工作天数</text>
        <text class="summary-value">{{workDays}}天</text>
      </view>
      <view class="summary-row">
        <text class="summary-label">日均收入</text>
        <text class="summary-value">¥{{dailyAvg}}</text>
      </view>
    </view>

    <view class="section-title">按公司分布</view>
    <view wx:for="{{companyStats}}" wx:key="companyId" class="card stat-card">
      <view class="stat-header">
        <text class="stat-name">{{item.companyName}}</text>
        <text class="stat-amount">¥{{item.total}}</text>
      </view>
      <view class="stat-bar-bg">
        <view class="stat-bar" style="width: {{item.percent}}%"></view>
      </view>
      <view class="stat-detail">
        <text>{{item.days}}天</text>
        <text>{{item.percent}}%</text>
      </view>
    </view>

    <view wx:if="{{companyStats.length === 0}}" class="card empty-card">
      <text>本月暂无记录</text>
    </view>
  </view>

  <!-- Company view -->
  <view wx:if="{{activeTab === 'company'}}">
    <view wx:for="{{companyList}}" wx:key="_id" class="card company-stat-card" bindtap="onCompanyTap" data-id="{{item._id}}">
      <view class="stat-header">
        <text class="stat-name">{{item.name}}</text>
        <text class="stat-amount">¥{{item.totalWage}}</text>
      </view>
      <view class="stat-detail">
        <text>累计{{item.totalDays}}天</text>
      </view>
    </view>

    <view wx:if="{{companyList.length === 0}}" class="card empty-card">
      <text>暂无记录</text>
    </view>
  </view>
</view>
```

- [ ] **Step 3: Create stats.wxss**

```css
.tab-bar {
  display: flex;
  background: #fff;
  border-radius: 16rpx;
  margin-bottom: 20rpx;
  overflow: hidden;
}

.tab-item {
  flex: 1;
  text-align: center;
  padding: 24rpx 0;
  font-size: 30rpx;
  color: #666;
  position: relative;
}

.tab-item.active {
  color: #1890ff;
  font-weight: bold;
}

.tab-item.active::after {
  content: '';
  position: absolute;
  bottom: 0;
  left: 30%;
  right: 30%;
  height: 4rpx;
  background: #1890ff;
  border-radius: 2rpx;
}

.month-picker {
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 40rpx;
  padding: 20rpx 0;
  font-size: 32rpx;
}

.month-label {
  font-weight: bold;
}

.summary-card {
  background: linear-gradient(135deg, #1890ff, #36cfc9);
  color: #fff;
}

.summary-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 10rpx 0;
}

.summary-label {
  font-size: 28rpx;
  opacity: 0.9;
}

.summary-amount {
  font-size: 48rpx;
  font-weight: bold;
}

.summary-value {
  font-size: 30rpx;
}

.stat-card, .company-stat-card {
  padding: 24rpx 30rpx;
}

.stat-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 12rpx;
}

.stat-name {
  font-size: 32rpx;
  font-weight: bold;
}

.stat-amount {
  font-size: 34rpx;
  font-weight: bold;
  color: #1890ff;
}

.stat-bar-bg {
  height: 16rpx;
  background: #f0f0f0;
  border-radius: 8rpx;
  overflow: hidden;
  margin-bottom: 10rpx;
}

.stat-bar {
  height: 100%;
  background: linear-gradient(90deg, #1890ff, #36cfc9);
  border-radius: 8rpx;
  transition: width 0.3s;
}

.stat-detail {
  display: flex;
  justify-content: space-between;
  font-size: 24rpx;
  color: #999;
}

.empty-card {
  text-align: center;
  padding: 60rpx;
  color: #999;
  font-size: 30rpx;
}
```

- [ ] **Step 4: Create stats.js**

```javascript
const db = require('../../utils/db')
const { firstDayOfMonth, lastDayOfMonth } = require('../../utils/util')

Page({
  data: {
    activeTab: 'month',
    year: 0,
    month: 0,
    monthTotal: '0.00',
    workDays: 0,
    dailyAvg: '0.00',
    companyStats: [],
    companyList: []
  },

  onLoad() {
    const now = new Date()
    this.setData({
      year: now.getFullYear(),
      month: now.getMonth() + 1
    })
  },

  onShow() {
    this.loadData()
  },

  onTabChange(e) {
    this.setData({ activeTab: e.currentTarget.dataset.tab })
    this.loadData()
  },

  onPrevMonth() {
    let { year, month } = this.data
    month--
    if (month < 1) { month = 12; year-- }
    this.setData({ year, month })
    this.loadData()
  },

  onNextMonth() {
    let { year, month } = this.data
    month++
    if (month > 12) { month = 1; year++ }
    this.setData({ year, month })
    this.loadData()
  },

  async loadData() {
    if (this.data.activeTab === 'month') {
      await this.loadMonthStats()
    } else {
      await this.loadCompanyStats()
    }
  },

  async loadMonthStats() {
    const { year, month } = this.data
    const startDate = firstDayOfMonth(year, month)
    const endDate = lastDayOfMonth(year, month)

    try {
      const res = await db.getWorkRecordsByRange(startDate, endDate)
      const records = res.data

      // Aggregate by company
      const companyMap = {}
      const dateSet = new Set()
      let monthTotal = 0

      records.forEach(r => {
        dateSet.add(r.date)
        monthTotal += r.totalWage
        if (!companyMap[r.companyId]) {
          companyMap[r.companyId] = {
            companyId: r.companyId,
            companyName: r.companyName,
            total: 0,
            days: 0
          }
        }
        companyMap[r.companyId].total += r.totalWage
        companyMap[r.companyId].days++
      })

      const companyStats = Object.values(companyMap)
        .map(c => ({
          ...c,
          total: c.total.toFixed(2),
          percent: monthTotal > 0 ? Math.round(c.total / monthTotal * 100) : 0
        }))
        .sort((a, b) => b.total - a.total)

      const workDays = dateSet.size
      const dailyAvg = workDays > 0 ? (monthTotal / workDays).toFixed(2) : '0.00'

      this.setData({
        monthTotal: monthTotal.toFixed(2),
        workDays,
        dailyAvg,
        companyStats
      })
    } catch (err) {
      console.error(err)
    }
  },

  async loadCompanyStats() {
    try {
      const [companiesRes, recordsRes] = await Promise.all([
        db.getCompanies(),
        db.getWorkRecordsByRange('2000-01-01', '2099-12-31')
      ])

      const companies = companiesRes.data
      const records = recordsRes.data

      const companyList = companies.map(c => {
        const companyRecords = records.filter(r => r.companyId === c._id)
        const totalWage = companyRecords.reduce((sum, r) => sum + r.totalWage, 0)
        const totalDays = new Set(companyRecords.map(r => r.date)).size
        return { ...c, totalWage: totalWage.toFixed(2), totalDays }
      }).sort((a, b) => b.totalWage - a.totalWage)

      this.setData({ companyList })
    } catch (err) {
      console.error(err)
    }
  },

  onCompanyTap(e) {
    // Future: navigate to company detail page
    const id = e.currentTarget.dataset.id
    wx.showToast({ title: '公司明细（待开发）', icon: 'none' })
  }
})
```

- [ ] **Step 5: Commit**

```bash
git add miniprogram/pages/stats/
git commit -m "feat: add statistics page with monthly and company views"
```

---

### Task 10: Empty State Component

**Files:**
- Create: `miniprogram/components/empty-state/empty-state.js`
- Create: `miniprogram/components/empty-state/empty-state.json`
- Create: `miniprogram/components/empty-state/empty-state.wxml`
- Create: `miniprogram/components/empty-state/empty-state.wxss`

- [ ] **Step 1: Create empty-state.json**

```json
{
  "component": true
}
```

- [ ] **Step 2: Create empty-state.wxml**

```html
<view class="empty-state">
  <text class="empty-icon">📋</text>
  <text class="empty-title">{{title}}</text>
  <text class="empty-desc" wx:if="{{desc}}">{{desc}}</text>
</view>
```

- [ ] **Step 3: Create empty-state.wxss**

```css
.empty-state {
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 80rpx 40rpx;
}

.empty-icon {
  font-size: 80rpx;
  margin-bottom: 24rpx;
}

.empty-title {
  font-size: 32rpx;
  color: #999;
  margin-bottom: 12rpx;
}

.empty-desc {
  font-size: 26rpx;
  color: #ccc;
  text-align: center;
}
```

- [ ] **Step 4: Create empty-state.js**

```javascript
Component({
  properties: {
    title: { type: String, value: '暂无数据' },
    desc: { type: String, value: '' }
  }
})
```

- [ ] **Step 5: Commit**

```bash
git add miniprogram/components/empty-state/
git commit -m "feat: add empty state component"
```

---

### Task 11: Final Integration & Polish

**Files:**
- Modify: `miniprogram/app.json` (if needed)

- [ ] **Step 1: Verify all pages are registered in app.json**

Ensure `miniprogram/app.json` contains all pages:
```json
{
  "pages": [
    "pages/index/index",
    "pages/record/record",
    "pages/companies/companies",
    "pages/company-edit/company-edit",
    "pages/stats/stats"
  ]
}
```

- [ ] **Step 2: Test the full flow**

1. Open the mini program → should see empty home page
2. Go to "公司" tab → add a company with daily wage, meal allowance, overtime divisor
3. Go to "记录" tab → select company, set times, verify wage calculation
4. Go to "首页" → see today's summary
5. Go to "统计" → see monthly breakdown

- [ ] **Step 3: Final commit**

```bash
git add -A
git commit -m "feat: complete time-worker mini program v1"
```
