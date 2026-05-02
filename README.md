# tsinghua-cas

清华网关 CAS 统一身份认证登录模块。

## 用途

提供清华大学 CAS 统一身份认证的自动化登录模块。可被其他脚本调用以获取认证后的 Session，进而访问需要 CAS 认证的校内服务。

## 适用场景

此模块仅提供登录能力。开发者可基于此：

- 开发知网（CNKI）校内访问脚本（需自行逆向搜索 API）
- 开发图书馆数据库搜索脚本（EBSCO、Web of Science 等，需自行逆向 API）
- 访问其他需要 CAS 认证的清华校内 Web 服务

> 注意：本仓库仅包含登录模块，不包含任何数据库搜索实现。搜索功能需要开发者根据目标网站的 API 另行实现。

## 使用

```bash
pip install requests playwright
python scripts/install_playwright.py
python scripts/login_manager.py --init --learn-account=账号 --password=密码 --username=学号 --name=姓名
python scripts/login_manager.py --verify
```

登录成功后 Session 保存在 `sessions/learn_session.json`，其他脚本可通过 `login_manager.ensure_session()` 获取。

## 架构

```
login_manager.ensure_session()
  → session 有效 → 返回
  → session 失效 → login_auto.py (headless, 无 2FA)
       → 成功 → 返回
       → 失败 → login_supervised.py (弹出浏览器, 需要人工 2FA)
```

## 依赖

- Python 3.10+
- requests, playwright

## 许可

MIT
