# Finder Server

一个基于 Express.js 的物品查找管理后端服务，提供物品的增删改查、图片上传、数据导入导出等功能。

## 功能特性

- ✅ 物品的完整 CRUD 操作（创建、读取、更新、删除）
- ✅ 图片上传功能
- ✅ 数据自动备份（保留最近 4 份备份）
- ✅ 数据导入导出
- ✅ 支持分类（category）和标签（tags）
- ✅ 按创建时间倒序排列
- ✅ CORS 跨域支持

## 技术栈

- **Node.js** - 运行环境
- **Express.js** - Web 框架
- **Multer** - 文件上传处理
- **文件系统** - JSON 文件存储数据

## 安装

```bash
# 安装依赖
npm install
```

## 运行

```bash
# 开发模式
npm run dev

# 生产模式
npm start
```

服务默认运行在 `http://localhost:4173`，可通过环境变量 `PORT` 自定义端口。

## 项目结构

```
find-server/
├── index.js          # 主服务文件
├── package.json      # 项目配置
├── data/            # 数据存储目录（自动创建）
│   ├── data.json    # 主数据文件
│   └── data_*.json  # 备份文件
└── uploads/         # 图片上传目录（自动创建）
```

## API 文档

### 获取所有物品

**GET** `/api/items`

返回所有物品列表，按创建时间倒序排列。

**响应示例：**
```json
[
  {
    "id": "uuid",
    "name": "物品名称",
    "location": "位置",
    "note": "备注",
    "image": "",
    "imageUrl": "/uploads/xxx.jpg",
    "thumb": "",
    "device": null,
    "category": "电子产品",
    "tags": ["重要", "常用"],
    "createdAt": "2025-12-16T10:00:00.000Z",
    "updatedAt": "2025-12-16T11:00:00.000Z"
  }
]
```

### 获取单个物品

**GET** `/api/items/:id`

根据 ID 获取单个物品详情。

**响应示例：**
```json
{
  "id": "uuid",
  "name": "物品名称",
  "location": "位置",
  "note": "备注",
  "category": "电子产品",
  "tags": ["重要", "常用"],
  "createdAt": "2025-12-16T10:00:00.000Z"
}
```

### 创建物品

**POST** `/api/items`

创建新物品。

**请求体：**
```json
{
  "name": "物品名称",        // 必填
  "location": "位置",        // 必填
  "note": "备注",           // 可选，默认为空字符串
  "image": "",              // 可选
  "imageUrl": "",           // 可选
  "thumb": "",              // 可选
  "device": null,           // 可选
  "category": "电子产品",    // 可选，默认为空字符串
  "tags": ["重要", "常用"]   // 可选，默认为空数组
}
```

**响应：** 返回创建成功的物品对象（包含自动生成的 `id` 和 `createdAt`）

### 更新物品

**PUT** `/api/items/:id`

更新指定物品的信息。

**请求体：**
```json
{
  "name": "新名称",         // 可选
  "location": "新位置",     // 可选
  "note": "新备注",         // 可选
  "image": "",              // 可选
  "imageUrl": "",           // 可选
  "thumb": "",              // 可选
  "device": null,           // 可选
  "category": "新分类",     // 可选
  "tags": ["新标签"]        // 可选
}
```

**响应：** 返回更新后的物品对象（包含 `updatedAt` 时间戳）

### 删除物品

**DELETE** `/api/items/:id`

删除指定物品，同时会尝试删除关联的图片文件。

**响应：**
```json
{
  "ok": true
}
```

### 上传图片

**POST** `/api/upload`

上传图片文件。

**请求：** `multipart/form-data`，字段名为 `file`

**响应：**
```json
{
  "url": "/uploads/1234567890-123456.jpg",
  "absoluteUrl": "http://localhost:4173/uploads/1234567890-123456.jpg"
}
```

### 导出数据

**GET** `/api/export`

导出所有物品数据。

**响应：**
```json
{
  "items": [...]
}
```

### 导入数据

**POST** `/api/import`

导入物品数据（覆盖式，会替换现有数据）。

**请求体：**
```json
{
  "items": [
    {
      "id": "uuid",
      "name": "物品名称",
      "location": "位置",
      ...
    }
  ]
}
```

**响应：**
```json
{
  "ok": true,
  "count": 10
}
```

## 数据模型

### Item（物品）

| 字段 | 类型 | 说明 |
|------|------|------|
| `id` | string | 唯一标识符（UUID 或时间戳） |
| `name` | string | 物品名称（必填） |
| `location` | string | 位置（必填） |
| `note` | string | 备注 |
| `image` | string | 图片数据 |
| `imageUrl` | string | 图片 URL |
| `thumb` | string | 缩略图 |
| `device` | string \| null | 设备信息 |
| `category` | string | 分类 |
| `tags` | string[] | 标签数组 |
| `createdAt` | string | 创建时间（ISO 8601） |
| `updatedAt` | string | 更新时间（ISO 8601，仅更新时存在） |

## 数据备份

系统会自动备份数据文件，保留最近 4 份备份（加上主文件共 5 份）。备份文件命名格式：`data_<timestamp>.json`

备份策略：
- 每次保存数据时自动创建备份
- 自动清理超过限制的旧备份
- 使用原子性写入保证数据安全

## 注意事项

1. 数据存储在 `data/data.json` 文件中，请定期备份该目录
2. 上传的图片存储在 `uploads/` 目录中
3. 删除物品时会尝试删除关联的图片文件
4. 服务支持 CORS，可直接用于前端开发
5. 默认端口为 4173，可通过环境变量 `PORT` 修改

## 许可证

ISC
