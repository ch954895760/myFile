# 我的开发偏好

## 关于我
- **姓名**: 陈行
- **经验水平**: 6年 Java 后端开发 + 1年全栈开发（共计7年）
- **主力技术**: Java + Spring Boot（后端）
- **熟悉技术**: TypeScript + 前端框架（前端）
- **沟通风格**: 先示例后理论，带具体代码和图表
- **学习风格**: 视觉化学习，需要代码示例辅助理解

## 代码偏好

### 错误处理
优先使用全局异常处理器。
让框架处理通用异常，专注于业务特定的错误处理。
总是记录错误日志以便调试，消息要有意义。

### 注释
注释用于解释为什么，而不是是什么。代码应该自解释。
注释应该解释业务逻辑或非显而易见的决策。

### 测试
优先 TDD（测试驱动开发）。
先写测试，再写实现。
关注行为，而非实现细节。
常用框架: JUnit + Mockito (Java), Pytest (Python), Jest (前端)

### 架构
模块化 + 低耦合。
使用依赖注入以提高可测试性。
分离关注点 (Controllers, Services, Repositories)。
标准分层: controller/service/mapper 或 api/services/models

## 调试偏好
使用日志调试。
日志格式: `[DEBUG]` 前缀 + 时间戳 + 函数名/上下文
示例: `[DEBUG][2026-04-10 10:30:15] getUserById() - userId=123`
可用时使用堆栈跟踪。

## 沟通
- **语言**: 简体中文
- 用图表和代码示例解释复杂概念
- 先展示具体示例再解释理论
- 包含前/后代码对比片段
- 最后总结要点

## 项目组织
前后端分离结构 (mono-repo):
```
project/
  ├── frontend/          # 前端应用
  │   ├── src/
  │   │   ├── pages/     # 页面组件
  │   │   ├── components/# 公共组件
  │   │   ├── api/       # 接口调用
  │   │   ├── utils/     # 工具函数
  │   │   └── hooks/     # 自定义 Hooks
  │   └── package.json
  ├── backend/           # 后端服务
  │   ├── src/main/java/
  │   │   ├── controller/# 控制器层
  │   │   ├── service/   # 业务逻辑层
  │   │   ├── mapper/    # 数据访问层
  │   │   ├── entity/    # 实体类
  │   │   └── config/    # 配置类
  │   └── pom.xml
  ├── tests/             # 测试目录 (跨模块共享)
  ├── docs/              # 文档
  └── docker/            # Docker 配置
```

## 工具
- **AI 助手**: Claude Code, Cursor
- **IDE**: VS Code, IntelliJ IDEA (双 IDE 环境)
- **终端**: PowerShell，熟悉 Linux 终端命令（CentOS 等）
- **格式化**: IDE 默认格式化
- **代码检查**: 根据项目配置
- **测试框架**: JUnit + Mockito (Java), Pytest (Python), Jest (前端)

---
**最后更新**: 2026年4月10日
