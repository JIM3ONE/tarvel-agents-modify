\# 智能旅行规划助手



基于 LLM Agent 与高德地图开放平台构建的智能旅行规划系统，支持根据目的地、出行日期、旅行天数、交通方式、住宿偏好和兴趣标签，自动生成多日旅行计划，并展示景点、酒店、餐饮、天气、预算和地图信息。



\## 项目特点



\- 多 Agent 协作：拆分景点搜索、天气查询、酒店推荐和行程规划等任务。

\- 多源数据融合：接入高德地图 POI、天气和周边搜索能力，提升行程真实性。

\- 位置感知餐饮推荐：根据酒店和景点坐标推荐 1-2km 内餐厅。

\- 结构化行程生成：使用 Pydantic 定义行程、景点、酒店、餐饮等数据模型。

\- 前后端分离：后端基于 FastAPI，前端基于 Vue3 + TypeScript + Vite。



\## 技术栈



后端：Python、FastAPI、Pydantic、Uvicorn、HelloAgents、高德地图 API、LLM API



前端：Vue3、TypeScript、Vite、Ant Design Vue、高德地图 JS API



\## 项目结构



```text

helloagents-trip-planner/

├── backend/

│   ├── app/

│   │   ├── agents/

│   │   ├── api/

│   │   ├── models/

│   │   ├── services/

│   │   └── config.py

│   ├── requirements.txt

│   └── run.py

├── frontend/

│   ├── src/

│   ├── package.json

│   └── vite.config.ts

└── README.md

## 快速开始



\### 启动后端



```bash

cd backend

python -m venv venv

venv\\Scripts\\activate

pip install -r requirements.txt

copy .env.example .env

python run.py

```



后端地址：



```text

http://localhost:8000

```



API 文档：



```text

http://localhost:8000/docs

```



\### 启动前端



```bash

cd frontend

npm install

copy .env.example .env

npm run dev

```



前端地址：



```text

http://localhost:5173

```

