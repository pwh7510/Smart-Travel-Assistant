# 贡献指南

感谢你对 **Smart Travel Assistant（智能旅行助手）** 的关注！

## 本地开发

1. Fork 本仓库并克隆到本地
2. 按 [README.md](./README.md) 中的「快速启动」配置环境变量并启动前后端
3. 创建功能分支：`git checkout -b feature/your-feature`
4. 提交改动并发起 Pull Request

## 代码规范

- 后端：遵循现有 FastAPI + Pydantic 分层结构，新增接口请补充 pytest 测试
- 前端：遵循 Vue 3 + TypeScript 现有风格，保持组件职责单一
- 不要提交 `.env`、`node_modules/`、`backend/db/` 等已被 `.gitignore` 忽略的文件

## 提交信息

建议使用清晰的中文或英文提交说明，例如：

- `feat: 支持行程分享链接`
- `fix: 修复地图路线不显示的问题`
- `docs: 更新 Docker 部署说明`

## 问题反馈

如有 Bug 或功能建议，欢迎在 [Issues](https://github.com/pwh7510/Smart-Travel-Assistant/issues) 中提交，并尽量附上复现步骤与环境信息。
