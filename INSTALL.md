# GitHub 安全/依赖自动化 —— 安装清单

生成时间：2026-12-13
目标仓库：`q2515811855/-`（https://github.com/q2515811855/-）

> 注意：仓库名就是一个短横线 `-`。建议在 Settings 里改成有意义的名字（如 `repo-hardening`），
> GitHub 会自动做重定向，已推的内容不受影响。

---

## 一、文件类（改仓库文件即生效，无需装 App）

| 文件 | 落地路径 | 作用 |
|---|---|---|
| `dependabot.yml` | `.github/dependabot.yml` | 依赖自动升级 PR + 漏洞告警 |
| `codeql.yml` | `.github/workflows/codeql.yml` | 静态代码扫描（SQLi / XSS / 路径穿越等） |
| `ci.yml` | `.github/workflows/ci.yml` | 基础 CI + 依赖缓存 |
| `renovate.json` | `renovate.json`（仓库根） | Renovate 规则 |
| `renovate.yml` | `.github/workflows/renovate.yml` | 自托管跑 Renovate，**不装 App** |
| `snyk.yml` | `.github/workflows/snyk.yml` | Snyk 依赖漏洞扫描 + SARIF 上报 |

## 二、必须去网页点一下的

| 项 | 地址 | 说明 |
|---|---|---|
| CodeRabbit | https://github.com/apps/coderabbitai | 公开仓库免费。装完在 PR 里 `@coderabbitai review` 触发 |
| Snyk 账号 | https://app.snyk.io/signup | 拿 `SNYK_TOKEN` 后填进仓库 Secrets |

## 三、需要的 Secret

| Secret | 用在哪 | 怎么拿 |
|---|---|---|
| `RENOVATE_TOKEN` | renovate.yml | Settings → Developer settings → Personal access tokens (classic)，勾 `repo` + `workflow` |
| `SNYK_TOKEN` | snyk.yml | app.snyk.io → Account Settings → Auth Token |

## 四、执行顺序

```bash
# 1. 把文件放进你的仓库根目录
cp -r .github renovate.json /path/to/your-repo/

# 2. 提交
cd /path/to/your-repo
git add .github renovate.json
git commit -m "chore: add dependabot, codeql, renovate, snyk, ci"
git push

# 3. 建两个 secret（用 gh CLI 最快）
gh secret set RENOVATE_TOKEN
gh secret set SNYK_TOKEN
```

## 五、验证

1. 推完去仓库 **Actions** 标签，应看到 `CI`、`CodeQL`、`Renovate`、`Snyk` 四条
2. **Insights → Dependency graph → Dependabot** 应显示已启用
3. **Security → Code scanning** 在 CodeQL 首次跑完后出结果
4. 手动触发 Renovate：`gh workflow run renovate.yml`
5. Snyk 首次跑会建一个 Snyk 项目，之后每周二自动扫

## 六、注意事项

- **CodeQL 在私有仓库需要 GitHub Advanced Security（付费）**。公开仓库免费。私有仓库没 GHAS 的话，`codeql.yml` 会跑失败，删掉这个文件即可。
- **Dependabot 分组更新**（`groups`）需要 2024 年后的仓库设置，老仓库可能不认，报错就删掉 `groups` 段。
- **`ci.yml` 里 Node 和 Python 两个 job 并存**，按项目删掉不用的那个。
- **`renovate.yml` 和 Dependabot 功能重叠**。两个都开会有重复 PR。建议二选一：个人项目留 Dependabot（零配置），依赖多/多包仓库留 Renovate。
- Action 版本号已于 2026-12-13 通过 GitHub API 核验（checkout v7 / cache v6 / setup-node v7 / setup-python v7 / codeql-action v4 / renovatebot v48.0.2 / snyk v1）。
