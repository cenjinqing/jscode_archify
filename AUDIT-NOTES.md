# 备份备注（archify）

> 本文件由备份流程自动添加，记录来源、审计结论与风险点，不代表安全背书。
> 视频来源：https://weixin.qq.com/sph/Am7P45IdFy（微信视频号「GitHub 近期最火的 10 个 skill」）

## 基本信息

| 项目 | 内容 |
|---|---|
| 上游仓库 | https://github.com/tt-a1i/archify |
| 备份仓库 | https://github.com/cenjinqing/jscode_archify |
| 关系 | fork，默认分支 main |
| 许可证 | Apache-2.0 |
| 星标 | 106,380（2026-12-09 查询） |
| 体积 | 2,051.9 MB |
| 语言 | JavaScript |
| 分支 / tag 页数 | 上游 4 / 1，备份 4 / 1（每页 100 条） |

## 用途

把想法/代码库转成交互式图解

## 审计结论

根目录无 install 脚本、无 npm 钩子；体积主要来自 assets/、benchmarks/、archify.zip；6 个 workflow 常规。**未发现后门**。

## 风险与注意事项

仓库 2 GB，**未做全量静态扫描**，仅核对了安装路径与 CI；首次 clone 较慢。

## 与上游同步

本仓库是 fork，可在 GitHub 页面点击 **Sync fork**；本地同步：

```bash
git remote add upstream https://github.com/tt-a1i/archify.git
git fetch upstream && git merge upstream/main
```
