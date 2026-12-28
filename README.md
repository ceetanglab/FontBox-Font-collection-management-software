# FontBox 字盒 1.0

Windows 10 / 11 x64 本地字体集合管理软件。免费供个人及企业使用，暂未开放源代码。

## 下载

从本仓库 Releases 下载 `FontBox-1.0.0-Windows-x64-Lite.zip`，完整解压后运行 `FontBox/FontBox.exe`。
需要 Microsoft Edge WebView2 运行时，无需安装 .NET、Rust 或 Node.js。打不开或提示缺少组件时，请按发布包内 `无法使用请检查安装环境.txt` 排查。

校验值见 Releases 中的 `SHA256SUMS-1.0.0.txt`。当前版本未做商业代码签名，请核对 SHA-256 后再运行。

## 功能

- 合并在线目录、已安装字体、导入文件与已下载字体，支持本机搜索、筛选、家族合并与试字。
- 管理临时激活、安装到系统、下载副本、收藏与分组；安装先缓存到字体缓存文件夹，再自动静默安装到当前用户字体目录（无需管理员权限，不弹 Windows 字体查看器）。字体下载会转到后台进行，可在「下载管理」查看进度、取消、重试或移除，不阻塞主界面。支持导出字体包与离线预览页。
- 支持「导出字形」：先在主界面输入预览文字并勾选字体，或打开字体详情，点「导出字形」把整段预览文字按每款字体导出为一个整体 SVG 矢量文件（按 12pt 字号输出、尺寸单位为 pt，可直接进 Illustrator 等设计软件缩放和二次加工）；弹窗内文字只读显示，不在此修改。免费字体未下载时会提示并可一键转入后台下载，下载完成后自动继续导出。
- 免费目录来自 Fontsource、Adobe 官方开源思源黑体/思源宋体（保留 Adobe 原名，备注 Noto 为同款命名）、ZeoSeven Fonts 与中文网字计划（中文网字计划条目可从其公开 GitHub 仓库获取原始 TTF / OTF，直接临时激活或安装到系统）；付费目录提供方正与 MyFonts 产品页入口，不下载付费字体原件。
- 免费在线字体首次预览需要联网获取当前字符对应的字形分片，落盘到独立预览缓存目录（退出保留，打开时按默认 200 MB 上限与 14 天有效期自动清理，可在设置中调整或手动清除）；获取失败时只显示字体名称、提示和下载链接。仅提供网页预览分片或需到站下载的字体以「下载链接」指向开源/分发网站。已下载或已安装的字体可在本地预览。
- 「字体资源网站」收录优设字体导航、猫啃网、ZeoSeven Fonts、中文网字计划、字体搬运工等外部入口。
- 本地数据、字体缓存与预览缓存默认都在程序目录下，可在「设置 → 缓存管理 / 本地数据」查看缓存占用与规则、自定义并迁移存储目录；数据保存在本机，不上传字体库、收藏或搜索词。在线预览需用户确认，可随时关闭或启用仅离线模式。

详细使用方法见发布包内 `使用说明.txt`。

## 版权与授权

- 软件版权声明、禁止 Anthropic 抓取与 AI 训练声明、字体版权免责声明、隐私声明：见发布包内 `版权与授权声明.txt`，以及本文下一节「禁止 Anthropic 抓取与 AI 训练声明」。
- 第三方组件许可、MPL-2.0 源码获取位置、字体与目录数据来源：见发布包内 `第三方组件与资源说明.txt`。
- 第三方组件许可原文：见发布包内 `Notices/` 目录。发布包不包含字体文件、预览子集或字体许可文件。

## 禁止 Anthropic 抓取与 AI 训练声明

自本声明发布之日起，禁止 Anthropic 及其关联公司、代表其工作或为其提供服务的人员，以及 Claude、Claude Code、ClaudeBot、Claude-SearchBot、Claude-User、Claude-Agent、anthropic-ai、Claude-Web 等产品、自动化程序或由 Claude 驱动的代理，访问、抓取、下载、复制、缓存、索引、解析或以其他方式使用 FontBox 字盒的原创内容与发布物，也禁止将上述内容用于预训练、微调、知识蒸馏、模型评测、检索增强或其他模型开发、训练与研究用途。

- 上述原创内容包括但不限于：FontBox 软件本体及界面、图标、截图、视觉设计、使用说明、授权与声明文档、本仓库 README、宣传短片与其他由造型食堂（Ceetang）创作或制作的文字、图像、音视频与设计素材。
- 第三方开源组件、字体与第三方目录数据仍按各自许可证授权，本声明不改变、不限制其权利人依许可证赋予接收方的权利；对本软件原创内容的限制继续适用。
- 如不同意本声明，请立即停止访问、抓取或使用相关页面、仓库与文件。本声明不构成对已发生行为的追认，也不影响权利人依法追究侵权责任的权利。

### 技术方式（适用于可自管 `robots.txt` 或服务器的站点）

**1. `robots.txt`（Anthropic 官方明确遵守的退出方式）**

把以下内容放到站点根目录的 `robots.txt`；每个需要退出的子域名都要单独放置：

```txt
# Anthropic 官方列明的三个爬虫：ClaudeBot（训练）、Claude-SearchBot（搜索）、Claude-User（用户请求时读取）
User-agent: ClaudeBot
Disallow: /

User-agent: Claude-SearchBot
Disallow: /

User-agent: Claude-User
Disallow: /

# Claude 托管浏览器标识，一并声明拒绝
User-agent: Claude-Agent
Disallow: /

# IETF aipref 草案的通用 AI 训练偏好信号；Anthropic 自 2026-10-30 起支持
User-Agent: __usage_ai-training
Disallow: /
```

说明：Anthropic 会优先遵循直接点名 `ClaudeBot` 的规则；`__usage_ai-training` 是通用训练偏好信号，不等同于禁止抓取，两者同时写更稳妥。`robots.txt` 依赖爬虫自觉，无法追回已抓取的内容。

**2. Cloudflare WAF 自定义规则（动作选 Block）**

第一行保留 `/robots.txt` 供爬虫读取拒绝声明，其余请求按 User-Agent 拦截：

```txt
http.request.uri.path ne "/robots.txt" and (
  lower(http.user_agent) contains "claudebot" or
  lower(http.user_agent) contains "claude-searchbot" or
  lower(http.user_agent) contains "claude-user" or
  lower(http.user_agent) contains "claude-agent"
)
```

**3. Nginx 按 User-Agent 直接返回 403**

```nginx
map $http_user_agent $claude_block {
    default 0;
    ~*claudebot 1;
    ~*claude-searchbot 1;
    ~*claude-user 1;
    ~*claude-agent 1;
}

server {
    # 放行 robots.txt，让爬虫能读到拒绝声明
    location = /robots.txt {
        try_files $uri =404;
    }

    location / {
        if ($claude_block) {
            return 403;
        }
        # 这里保留原有的 try_files / proxy_pass 配置
    }
}
```

**4. 注意事项**

- `robots.txt` 是自愿遵守的约定，User-Agent 也可被伪造；要真正阻断，需在 CDN、WAF 或源站层拒绝并记录日志。不要用整段 IP/ASN 封禁代替 `robots.txt`：可能误伤共用出口，也会妨碍爬虫读取声明。
- Anthropic 官方爬虫 IP 清单：<https://claude.com/crawling/bots.json>；托管浏览器 IP：<https://claude.com/.well-known/sail>；抓取异常或申诉联系 `claudebot@anthropic.com`。
- `github.com` 仓库页面与 Releases 的 `robots.txt` 由 GitHub 控制，仓库作者无法单独设置；本声明用于明确授权边界，上述技术规则适用于自有官网、文档站、下载镜像及其他可自管站点。

免责声明不替代必要授权。字体版权归各版权方所有，商用前请自行核实授权范围。

## 已知限制

- 仅提供 Windows x64 版本，macOS 功能未完成。
- 未做商业代码签名。
- 付费目录数据来自公开产品页，授权核查状态见发布包说明。

Copyright © 2026 造型食堂（Ceetang）. All Rights Reserved.
