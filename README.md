# 🏘️ 儿童社区识字探索

一个专为5-9岁儿童设计的互动式识字学习系统，通过探索社区不同场景，学习相关词汇，并生成精美的识字小报。

## ✨ 功能特色

- 🗺️ **互动式社区地图** - 8个社区场景供选择
- 📚 **智能词汇展示** - 每个场景包含15-20个精选词汇
- 🔊 **语音朗读功能** - 点击词汇即可听发音
- 🎨 **AI生成小报** - 使用Nano Banana Pro生成高质量识字小报
- 💾 **本地存储** - API密钥安全保存在本地

## 🎯 适合场景

- 家庭早教
- 幼儿园教学
- 小学低年级识字教育
- 亲子互动学习

## 🚀 快速开始

### 1. 安装服务器依赖

```bash
cd server
npm install
```

### 2. 启动服务器

```bash
npm start
```

服务器将在 `http://localhost:3002` 启动

### 3. 打开网页

直接在浏览器中打开 `index.html` 文件

### 4. 设置API密钥

1. 访问 [Nano Banana Pro API Key页面](https://kie.ai/api-key)
2. 获取您的API密钥
3. 在页面顶部输入并保存密钥

### 5. 开始探索

1. 选择一个社区地点（如超市、医院等）
2. 浏览和学习相关词汇
3. 点击词汇可听发音
4. 输入小报标题或选择建议
5. 点击"生成识字小报"开始创作

## 📁 项目结构

```
children-literacy-newspaper/
├── index.html              # 主页面
├── css/
│   └── style.css          # 样式文件
├── js/
│   ├── app.js             # 主应用逻辑
│   ├── themeVocabulary.js # 主题词汇库
│   ├── promptGenerator.js # 提示词生成器
│   ├── nanoBananaAPI.js   # API调用模块
│   └── pinyinHelper.js    # 拼音处理工具
├── server/
│   ├── server.js          # Node.js代理服务器
│   └── package.json       # 服务器依赖配置
└── README.md              # 项目说明
```

## 🏛️ 社区场景

目前支持8个社区场景，每个包含：

- **超市** - 收银员、货架、购物车、苹果、牛奶等
- **医院** - 医生、护士、听诊器、药片、病床等
- **公园** - 花、树、滑梯、秋千、长椅等
- **学校** - 老师、学生、课本、铅笔、课桌等
- **家庭** - 爸爸、妈妈、沙发、电视、床等
- **动物园** - 猴子、大象、老虎、熊猫、狮子等
- **消防站** - 消防员、消防车、灭火器、消防服等
- **图书馆** - 图书、书架、故事书、管理员等

## 💡 使用提示

1. **生成参数**：
   - 使用3:4比例生成A4竖版小报
   - 4K分辨率确保打印质量
   - PNG格式支持透明背景

2. **词汇分类**：
   - 🎯 核心词汇 - 场景主要元素
   - 📦 常见物品 - 相关工具物品
   - 🏞️ 环境设施 - 场景环境特征

3. **语音功能**：
   - 需要现代浏览器支持
   - 首次使用可能需要授权

## 🔧 技术栈

- **前端**：HTML5 + CSS3 + JavaScript (ES6+)
- **后端**：Node.js + Express
- **AI服务**：Nano Banana Pro API
- **语音合成**：Web Speech API

## 📝 开发说明

### 添加新主题

1. 在 `js/themeVocabulary.js` 中添加新主题数据：
```javascript
"新主题": {
    titles: ["标题1", "标题2", "标题3"],
    vocabulary: {
        core: [
            { chinese: "词汇1", pinyin: "pinyin1" },
            // ...
        ],
        items: [
            // ...
        ],
        environment: [
            // ...
        ]
    }
}
```

2. 在 `index.html` 中添加地点卡片：
```html
<div class="place-card" data-place="新主题">
    <div class="place-icon">🎯</div>
    <span class="place-name">新主题</span>
</div>
```

### 自定义样式

修改 `css/style.css` 中的相关样式：

- `.place-card` - 地点卡片样式
- `.word-card` - 词汇卡片样式
- `.community-map` - 社区地图布局

## 📞 支持

如有问题或建议，请联系开发者。

## 📄 许可证

MIT License

---

让学习变成有趣的社区探索之旅！ 🎉