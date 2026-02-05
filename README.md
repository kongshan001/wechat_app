# 微信小程序开发指南

## 一、开发环境准备

### 1. 注册小程序账号
1. 访问 [微信公众平台](https://mp.weixin.qq.com/)
2. 点击"立即注册"
3. 选择"小程序"类型
4. 填写相关信息完成注册
5. 获取 AppID（可在后台设置-开发设置中查看）

### 2. 下载开发工具
1. 访问 [微信开发者工具下载页](https://developers.weixin.qq.com/miniprogram/dev/devtools/download.html)
2. 下载对应系统的稳定版本
3. 安装后使用微信扫码登录

---

## 二、项目创建

### 方式一：使用开发者工具创建

1. 打开微信开发者工具
2. 点击"+"号创建新项目
3. 填写项目信息：
   - 项目名称：自定义
   - AppID：填写注册的小程序AppID（或使用测试号）
   - 开发模式：选择小程序
   - 语言：JavaScript/TypeScript
4. 点击"确定"创建项目

### 方式二：手动创建项目结构

创建以下目录和文件：

```
wechat_app/
├── app.js
├── app.json
├── app.wxss
└── pages/
    └── index/
        ├── index.js
        ├── index.json
        ├── index.wxml
        └── index.wxss
```

---

## 三、项目文件说明

### 1. app.json（全局配置）

```json
{
  "pages": [
    "pages/index/index"
  ],
  "window": {
    "navigationBarTitleText": "我的小程序",
    "navigationBarBackgroundColor": "#ffffff",
    "navigationBarTextStyle": "black"
  }
}
```

### 2. app.js（全局逻辑）

```javascript
App({
  onLaunch: function () {
    // 小程序启动时执行
    console.log('小程序启动')
  },
  onShow: function () {
    // 小程序显示时执行
  },
  onHide: function () {
    // 小程序隐藏时执行
  }
})
```

### 3. pages/index/index.wxml（页面结构）

```html
<view class="container">
  <view class="header">欢迎使用微信小程序</view>
  <view class="content">这是一个简单的静态页面</view>
</view>
```

### 4. pages/index/index.wxss（页面样式）

```css
.container {
  padding: 40rpx;
  display: flex;
  flex-direction: column;
  align-items: center;
}

.header {
  font-size: 48rpx;
  font-weight: bold;
  margin-bottom: 40rpx;
  color: #333;
}

.content {
  font-size: 32rpx;
  color: #666;
}
```

### 5. pages/index/index.js（页面逻辑）

```javascript
Page({
  data: {
    // 页面数据
  },
  onLoad: function () {
    // 页面加载时执行
    console.log('页面加载')
  },
  onShow: function () {
    // 页面显示时执行
  }
})
```

### 6. pages/index/index.json（页面配置）

```json
{
  "navigationBarTitleText": "首页"
}
```

---

## 四、常用组件

### 1. 视图容器

```html
<!-- 普通视图 -->
<view>内容</view>

<!-- 可滚动视图 -->
<scroll-view scroll-y="true">
  内容
</scroll-view>

<!-- 轮播图 -->
<swiper indicator-dots="true" autoplay="true">
  <swiper-item>
    <image src="banner.jpg"></image>
  </swiper-item>
</swiper>
```

### 2. 基础内容

```html
<!-- 文本 -->
<text>文本内容</text>

<!-- 图标 -->
<icon type="success" size="40"></icon>

<!-- 富文本 -->
<rich-text nodes="<h1>标题</h1>"></rich-text>
```

### 3. 表单组件

```html
<!-- 按钮 -->
<button type="primary">按钮</button>

<!-- 输入框 -->
<input placeholder="请输入内容" bindinput="onInput"></input>

<!-- 多行输入框 -->
<textarea placeholder="请输入内容"></textarea>

<!-- 单选框 -->
<radio-group bindchange="onRadioChange">
  <radio value="option1" checked="true">选项1</radio>
</radio-group>

<!-- 复选框 -->
<checkbox-group>
  <checkbox value="option1">选项1</checkbox>
</checkbox-group>

<!-- 选择器 -->
<picker mode="selector" range="{{options}}" bindchange="onPickerChange">
  <view>请选择</view>
</picker>
```

---

## 五、常用API

### 1. 路由跳转

```javascript
// 跳转新页面
wx.navigateTo({
  url: '/pages/detail/detail?id=1'
})

// 跳转tabBar页面
wx.switchTab({
  url: '/pages/home/home'
})

// 关闭当前页面跳转
wx.redirectTo({
  url: '/pages/detail/detail'
})

// 返回首页
wx.reLaunch({
  url: '/pages/home/home'
})
```

### 2. 数据缓存

```javascript
// 存储
wx.setStorageSync('key', 'value')
wx.setStorage({
  key: 'key',
  data: 'value'
})

// 读取
var value = wx.getStorageSync('key')
wx.getStorage({
  key: 'key',
  success: function(res) {
    console.log(res.data)
  }
})

// 清除
wx.clearStorageSync()
wx.removeStorageSync('key')
```

### 3. 网络请求

```javascript
wx.request({
  url: 'https://api.example.com/data',
  method: 'GET',
  data: {
    id: 1
  },
  success: function(res) {
    console.log(res.data)
  },
  fail: function(err) {
    console.error(err)
  }
})
```

### 4. 弹窗提示

```javascript
// 消息提示
wx.showToast({
  title: '成功',
  icon: 'success'
})

// 加载提示
wx.showLoading({
  title: '加载中...'
})

// 模态弹窗
wx.showModal({
  title: '提示',
  content: '确定删除吗？',
  success: function(res) {
    if (res.confirm) {
      console.log('用户点击确定')
    }
  }
})

// 操作菜单
wx.showActionSheet({
  itemList: ['选项1', '选项2'],
  success: function(res) {
    console.log('用户点击了选项' + (res.tapIndex + 1))
  }
})
```

---

## 六、调试与发布

### 1. 本地调试
1. 在微信开发者工具中点击"编译"按钮
2. 可使用真机调试：点击"真机调试"按钮扫码调试
3. 查看控制台日志排查问题

### 2. 预览
1. 点击"预览"按钮生成二维码
2. 使用微信扫码在手机中预览

### 3. 上传发布
1. 点击"上传"按钮
2. 填写版本号和备注
3. 在微信公众平台提交审核
4. 审核通过后发布

---

## 七、常见问题

### 1. 真机调试报错 "Cannot read 'image.png'"
- 这是开发者工具的缓存问题
- 解决方法：重启开发者工具，清除编译缓存

### 2. 页面样式不生效
- 检查 wxss 文件是否正确引入
- 确保样式类名与 wxml 中的一致
- 注意 rpx 单位的使用

### 3. 数据不更新
- 使用 this.setData() 方法更新数据
- 直接修改 data 不会触发页面重新渲染

### 4. 请求报 403 错误
- 检查是否配置了合法域名
- 在微信公众平台-开发设置中配置 request 合法域名

---

## 八、学习资源

- [微信小程序官方文档](https://developers.weixin.qq.com/miniprogram/dev/framework/)
- [微信小程序开发者社区](https://developers.weixin.qq.com/community/)
- [小程序示例源码](https://github.com/weixin-miniprogram/miniprogram-demo)
