# repo-hardening

GitHub 依赖与安全自动化配置集合。放进任何仓库的根目录即可生效。

| 文件 | 作用 | 需要 Secret |
|---|---|---|
| `.github/dependabot.yml` | 依赖自动升级 PR + 漏洞告警 | 无 |
| `.github/workflows/codeql.yml` | 静态代码扫描（SQLi / XSS / 路径穿越 / SSRF 等） | 无 |
| `.github/workflows/ci.yml` | 基础 CI，带依赖缓存 | 无 |
| `.github/workflows/renovate.yml` | 自托管 Renovate，不装 App | `RENOVATE_TOKEN` |
| `.github/workflows/snyk.yml` | 依赖漏洞扫描 + SARIF 上报 | `SNYK_TOKEN` |
| `renovate.json` | Renovate 规则 | — |
| `templates/dependabot.full.yml` | 完整版 Dependabot 模板（npm / pip / gomod / docker） | 无 |

> 本仓库自身的 `.github/dependabot.yml` 只启用 `github-actions`，因为这里没有
> `package.json` / `requirements.txt` / `Dockerfile`，留着其它 ecosystem 会空跑报错。
> 目标仓库要全量配置，就把 `templates/dependabot.full.yml` 复制过去。

## 用法

```bash
cp -r .github renovate.json /path/to/your-repo/
cd /path/to/your-repo
git add .github renovate.json
git commit -m "chore: add dependabot, codeql, renovate, snyk, ci"
git push
```

没配 Secret 的 workflow 会自动跳过，不会把 CI 跑红。

## 前置条件

- **CodeQL**：公开仓库免费；私有仓库需要 GitHub Advanced Security（付费）
- **Renovate**：需要 `RENOVATE_TOKEN`（classic PAT，勾 `repo` + `workflow`）
- **Snyk**：需要 `SNYK_TOKEN`（snyk.io 免费账号可拿）
- **CodeRabbit**：GitHub App，只能网页安装 → https://github.com/apps/coderabbitai

详细步骤见 [INSTALL.md](INSTALL.md)。
