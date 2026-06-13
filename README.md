# CRMusic 🎵

一个简洁、轻量的单文件 HTML 音乐播放器，支持歌词实时同步与背景图展示。做到零依赖，开箱即用。

---

## 使用方式

所有配置通过 **URL 查询参数** 传入，无需后端渲染。
可以使用 `trynow.html` 自动生成对应的 URL 链接。

### 参数说明

| 参数 | 必填 | 说明 |
|------|------|------|
| music | 必填 | 音频文件 URL（支持 mp3 / ogg / wav 等） |
| lrc | 必填 | 歌词文件 URL（.lrc 格式） |
| bg | 可选 | 背景图片 URL |
| video | 可选 | 视频背景 URL |
| pos | 可选 | 歌词对齐方式：`left` / `center` / `right` / `none`（默认 `center`，`none` 不显示歌词） |
| color | 可选 | 歌词颜色模式：`light`（浅色，默认） / `dark`（深色） |

### 示例

```
crmusic.html?music=https%3A%2F%2Fkuaichuancloud.com%2Ff%2F4jUd%2FUmbrellaMatteRemix.mp3&lrc=https%3A%2F%2Fkuaichuancloud.com%2Ff%2FA8fA%2FUmbrellaMatteRemix.lrc&bg=https%3A%2F%2Fkuaichuancloud.com%2Ff%2FXLsG%2Fonedayinkivotos2.jpg&pos=center&color=light
```

---

## 功能特性

- **单文件** — 只有一个 HTML 文件，无需构建、无需安装任何依赖
- **歌词同步** — 自动解析标准 LRC 格式，实时滚动显示当前歌词行
- **背景图** — 支持自定义背景图，全屏覆盖
- **视频背景** — 支持自定义视频背景（mp4），自动循环静音播放
- **歌词样式** — 支持浅色/深色两种颜色模式，左/中/右三种对齐方式，可隐藏歌词
- **控制栏自动隐藏** — PC 端鼠标悬停显示，移动端触摸后 5 秒自动隐藏
- **单曲循环** — 内置 `loop` 属性确保单曲循环播放
- **响应式布局** — 适配桌面端与移动端

---

## 歌词格式

支持标准 LRC 格式，写法如下：

```
[00:00.00] 歌曲标题（将自动设为页面标题）
[00:12.34] 第一句歌词
[01:23.45] 第二句歌词
```

---

## 部署

将 `crmusic.html` 放到任何静态服务器即可使用，如果本地使用，则相关文件不能放在本地否则会导致 CROS 跨域错误。

---

## 开源许可

[MIT LICENSE](./LICENSE)

Copyright © 2026 LGCR837
Powered by LGCR837