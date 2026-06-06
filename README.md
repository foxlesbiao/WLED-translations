# WLED Translations

社区维护的 WLED Web UI 翻译文件仓库。

## 目录结构

```
<locale>/
├── static.json       # Layer 1: 静态 HTML 文本翻译
├── js.json           # Layer 2: JavaScript 字符串翻译
├── effects.json      # Layer 3: 效果名翻译（PROGMEM 替换）
├── palettes.json     # Layer 4: 调色板名翻译（PROGMEM 替换）
└── metadata.json     # 翻译元数据（版本、覆盖率、维护者）
```

## 支持的语言

| 语言 | 代码 | 状态 | 维护者 |
|------|------|------|--------|
| 简体中文 | zh_CN | ✅ 完成 | foxlesbiao |

## 使用方法

### 1. 克隆仓库

```bash
git clone https://github.com/wled/WLED-translations.git
```

### 2. 配置 PlatformIO

在 `platformio.ini` 中添加：

```ini
[env:esp32dev_zh_CN]
extends = env:esp32dev
build_flags = ${env:esp32dev.build_flags} -D WLED_LOCALE=zh_CN
extra_scripts = 
    ${env:esp32dev.extra_scripts}
    pre:tools/i18n/build.py
```

### 3. 构建

```bash
# 构建翻译后的 Web UI
python3 tools/i18n/build.py --locale zh_CN --output-dir build/i18n/zh_CN

# 生成 C++ 头文件（效果名 + 调色板名）
python3 tools/i18n/build.py --locale zh_CN --cpp-headers --output-dir build/i18n/zh_CN
```

## 翻译覆盖率

### zh_CN（简体中文）

| 层 | 内容 | 覆盖率 |
|---|---|---|
| Layer 1 | 静态 HTML 文本 | 429 条 |
| Layer 2 | JavaScript 字符串 | 40 条 |
| Layer 3 | 效果名 | 216/216 (100%) |
| Layer 4 | 调色板名 | 72/72 (100%) |

## 贡献翻译

1. Fork 本仓库
2. 创建你的语言目录（如 `de_DE/`）
3. 复制 `en_template/` 作为起点
4. 翻译 JSON 文件中的字符串
5. 提交 Pull Request

### 翻译规范

- 保持 JSON 格式正确
- 不翻译技术术语（GPIO、JSON、CSS、RGB 等）
- 按钮用动词（Back→返回、Save→保存）
- 标题用名词短语（WiFi Settings→WiFi 设置）
- 标点用中文全角（：，。）

## 自动化

### CI 检查

- JSON 语法验证
- 翻译覆盖率报告
- 与英文模板同步检查

### 覆盖率看板

访问 [wled.github.io/WLED-translations](https://wled.github.io/WLED-translations) 查看各语言翻译覆盖率。

## 许可证

与 WLED 主项目相同：EUPL-1.2
