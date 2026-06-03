# AI智能客服与知识库系统

基于RAG架构的企业级智能客服系统，支持上传企业文档自动构建专属知识库。

## 核心功能

- 📚 **知识库管理**：支持PDF/Word/Excel等多种文档格式解析
- 💬 **智能问答**：自然语言提问，精准匹配知识内容
- 🔍 **向量检索**：文档切分向量化后存入向量数据库
- 🧠 **大模型集成**：结合大语言模型实现带来源引用的精准问答
- 📊 **后台管理**：知识库增量更新、用户权限管控、问答热点监控

## 技术栈

- **后端**：Python + FastAPI
- **AI框架**：LangChain
- **向量数据库**：ChromaDB
- **数据库**：MongoDB
- **前端**：Vue3 + Element Plus

## 快速开始

```bash
# 克隆项目
git clone https://github.com/SoulTreasure/ai-customer-service.git
cd ai-customer-service

# 安装依赖
pip install -r requirements.txt

# 启动服务
python main.py
```

## 适用场景

广泛应用于电商、教育、金融、医疗、政务等行业的智能客服场景，显著降低人工客服成本，提升响应速度与用户满意度。

## 项目截图

![Dashboard](screenshots/dashboard.png)
![Chat](screenshots/chat.png)

## License

MIT License
