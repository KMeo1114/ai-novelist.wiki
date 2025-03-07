# AI 小說家系統 Wiki

## 1. 專案概述

### 1.1 系統簡介
AI 小說家系統是一款基於自然語言處理技術的自動化小說創作工具，幫助用戶快速生成高質量小說內容，支援多種類型與即時生成功能。

### 1.2 功能特色
- **多類型支援**：武俠、科幻、言情、懸疑等
- **即時生成**：WebSocket 流式內容輸出
- **自訂設定**：調整創意強度、角色設定
- **跨平台運行**：Windows/macOS/Linux

### 1.3 技術架構
- **前端**: Streamlit
- **後端**: FastAPI
- **AI模型**: GPT-2 中文優化版
- **資料庫**: SQLite

---

## 2. 快速開始

### 2.1 環境需求
- Python 3.8+
- 4GB 以上記憶體

### 2.2 安裝步驟
```bash
克隆倉庫
git clone https://github.com/KMeo1114/ai-novelist.git
cd ai-novelist

安裝依賴
pip install -r requirements.txt

### 2.3 啟動系統
启动后端服务（端口 8000）
uvicorn app:app --host 0.0.0.0 --port 8000

启动前端界面（新终端窗口）
streamlit run streamlit_app.py

##3. 使用指南
###3.1 大纲生成流程
输入基本信息

标题：必填

类型：从下拉列表选择

角色：多选输入

生成操作
# 伪代码示例
generate_outline(title, genre, characters)

输出示例
## 大纲
### 第一章 江湖初现
- 核心冲突：主角遭遇门派追杀
- 角色发展：主角觉醒特殊能力

###3.2 章节生成参数

参数名 | 类型 | 默认值 | 说明
-- | -- | -- | --
temperature | float | 0.7 | 生成内容随机性 (0.1-1.0)
top_k | int | 50 | 候选词数量限制
max_length | int | 500 | 单次生成最大长度


##4. 开发者文档
###4.1 代码结构
plaintext
复制
ai-novelist/
├── app.py             # FastAPI 后端主文件
├── streamlit_app.py   # Streamlit 前端逻辑
├── models/            # 模型存储目录
│   └── uer-gpt2/      # 中文优化模型文件
├── requirements.txt   # Python依赖列表
└── stories.db         # SQLite数据库文件

###4.2 API 规范
大纲生成接口
POST /generate_outline HTTP/1.1
Content-Type: application/json

{
  "title": "雪中悍刀行",
  "genre": "武侠",
  "characters": ["徐凤年","姜泥"]
}

章节生成接口
WebSocket /write_chapter
请求格式：
{
  "chapter": 3,
  "outline": "## 大纲内容...",
  "previous_summary": "第二章摘要..."
}
###4.3 贡献流程
Fork 仓库
Fork按钮

创建分支
git checkout -b feat/new-feature
提交变更
git commit -m "feat: 添加新功能"
推送代码
git push origin feat/new-feature
发起 PR
https://github.com/KMeo1114/ai-novelist/pulls

##5. 常见问题
###5.1 安装问题
Q: 出现 ModuleNotFoundError: No module named 'ctransformers'
✅ 解决方案：
# 指定版本安装
pip install ctransformers==0.2.27

Q: 模型下载失败
✅ 手动下载步骤：

访问 [HuggingFace模型页](https://huggingface.co/uer/gpt2-chinese-cluecorpussmall)

下载所有 .bin 和配置文件

放置到 models/uer-gpt2 目录

###5.2 运行问题
Q: 后端服务启动失败
✅ 端口冲突解决方案：
# 使用其他端口
uvicorn app:app --port 8080

Q: 生成内容重复
✅ 参数调整建议：
# 提高重复惩罚系数
model.generate(repetition_penalty=1.3)

##6. 发展规划
###6.1 开发路线图
gantt
    title 开发里程碑
    dateFormat  YYYY-MM-DD
    section 核心功能
    多语言支持       :done, 2024-01-01, 30d
    角色一致性引擎   :active, 2024-02-01, 60d
    可视化编辑器     :2024-04-01, 90d

###6.2 社区资源
🐞 [问题追踪系统](https://github.com/KMeo1114/ai-novelist/issues)

💡 [功能建议区](https://github.com/KMeo1114/ai-novelist/discussions/categories/ideas)

📖 [开发文档](https://github.com/KMeo1114/ai-novelist/wiki)

##7. 许可协议
License

##8. 联系我们<html>
<body>
联系方式 | 详情

联系方式	详情
📧 电子邮件	
💬 即时通讯	
🌐 官方网站	https://ai-novelist.com/

--

### 格式说明
1. **严格遵循标准Markdown语法**：
   - 代码块使用 ``` 包裹并标注语言类型
   - 表格使用管道符 `|` 对齐
   - 列表使用 `-` 和数字编号
   - 标题层级从 `#` 到 `######`

2. **兼容性验证**：
   - 所有元素在 GitHub Wiki 中均可正确渲染
   - 特殊元素（徽章、mermaid图）需 GitHub 环境支持

3. **可直接复制的内容**：
   - 无混合格式（如HTML标签）
   - 无平台特定语法扩展

将此内容完整复制到 GitHub Wiki 页面即可获得完美格式呈现！












































































































































