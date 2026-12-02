# xfgil 的 DSH 插件索引

一份 [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) 插件市场索引（format 1），列出 xfgil 自己写的几个插件。自用为主，别人想加也行。

## 加进 DSH

**插件 → 发现 → 添加索引源**，填：

```
https://xfgil.github.io/dsh-plugin-index/index.json
```

加进去以后就能在这个源里搜索、安装、更新。

## 里面有什么

| 包名 | 版本 | 做什么 |
| --- | --- | --- |
| `dsh-proxy-on-demand` | 0.2.0 | 按需拉起 mihomo 内核，空闲自动关；本机有代理时借道，永不改系统代理 |
| `dsh-loop-guard` | 0.2.3 | 单轮工具调用上限、重复动作识别、长回合沉默播报 |
| `dsh-session-clock` | 0.1.1 | 按会话授时 + 跨轮/跨会话空闲间隔 |
| `dsh-second-opinion` | 0.1.0 | 卡住时把问题交给独立顾问会话，方案作为工具结果返回 |
| `dsh-hot-reloader` | 0.1.0 | 改插件源码即刻生效，不用重启 |
| `dsh-link-parse` | 0.1.0 | 分享链接解析成标题/作者/正文/封面/视频直链 |

全部是 `source.type = git`，装的时候按 commit 固定，不会因为上游 `main` 动了而装到别的版本。

## 怎么维护

索引里每一条的 `source.commit` 是**写死**的。上游推了新提交，索引不会自己跟——要么手动改，要么重新生成。

重新生成的步骤（本机）：

1. 对有改动的仓库取 `git rev-parse HEAD` 和 `package.json` 的 `version`
2. 更新 `index.json` 里对应条目的 `commit` / `version` / `publishTimestamp`
3. 用官方的 format 1 校验器过一遍再提交——DSH 自己就是用它校验的，不通过的话前端只会显示「读取失败」，看不出哪条错了
4. 提交后 GitHub Pages 大概一分钟生效

## 格式

`format: 1`。字段定义见 DSH 源码里的 `@deepseek-ai/dsh-plugin-market-index`。几条硬规矩：

- `version` 必须是精确 SemVer
- `source.commit` 必须是完整的 40 位小写十六进制
- `source.url` 必须是 https、不带 query 和 fragment、至少两段路径
- `publishTimestamp` 是 Unix **秒**（不是毫秒），整数
- `title` / `description` 是本地化对象时必须带 `en`
- `metadata.category` 只能是 `metadata.categories` 里声明过的 id

## 许可

各插件各自按自己仓库里的 LICENSE。索引文件本身随便用。
