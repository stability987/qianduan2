# 农产品全链路管理系统

这是一个基于Python Flask的后端系统，从管理者的角度提供农产品全链路的数据分析功能，包括农户数据分析、运输数据分析和综合分析报告。

## 功能特性

- **农户分析**: 分析农户的地区分布、作物类型、种植面积、产量和质量评分
- **运输分析**: 分析运输路线的成本、效率、运输方式等
- **综合分析**: 提供全链路的综合分析报告，包括热力图、效率对比等
- **数据可视化**: 自动生成高质量的分析图表

## 示例图片预览

克隆仓库后，您可以直接在 `image/examples/` 文件夹中查看预生成的分析图片：

### 农户数据分析报告
![农户分析](image/examples/farmer_analysis.png)

### 运输数据分析报告
![运输分析](image/examples/transport_analysis.png)

### 综合分析报告
![综合分析](image/examples/comprehensive_analysis.png)

## 快速开始

### 环境要求
- Python 3.7+
- pip

### 安装依赖
```bash
pip install -r requirements.txt
```

### 运行后端服务
```bash
python backend.py
```

服务将在 http://localhost:5000 启动

### 查看分析图片
在浏览器中访问以下URL来获取实时生成的分析图片：
- 农户分析: http://localhost:5000/api/analysis/farmers
- 运输分析: http://localhost:5000/api/analysis/transport
- 综合分析: http://localhost:5000/api/analysis/comprehensive

## 项目结构

```
全链路/
├── backend.py              # Flask后端服务
├── generate_examples.py    # 示例图片生成脚本
├── requirements.txt        # Python依赖
├── README.md              # 项目说明
├── README-backend.md      # 后端详细文档
├── index.html             # 前端页面
├── 3.html                 # 其他页面
├── image/                 # 图片资源
│   └── examples/          # 示例分析图片
└── scripts/               # 工具脚本
    └── replace_bg.py      # 背景替换脚本
```

## API 文档

详细的API文档请查看 [README-backend.md](README-backend.md)

## 数据说明

系统使用模拟数据进行演示，包括：
- 50个农户的数据（地区、作物类型、种植面积、产量、质量评分等）
- 100条运输记录（路线、距离、重量、成本、时间、运输方式等）

## 技术栈

- **后端**: Flask
- **数据处理**: Pandas, NumPy
- **可视化**: Matplotlib, Seaborn
- **前端**: HTML, CSS, JavaScript

## 许可证

MIT License

## 贡献

欢迎提交Issue和Pull Request来改进这个项目！