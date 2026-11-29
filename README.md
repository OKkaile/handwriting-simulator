# 手写模拟器（handwriting-simulator）

上传电子版内容，生成逼真的手写样式图片。手写风格可由 AI 学习：先内置多种风格供用户选择，进阶支持用户上传自己的手写样本进行学习。

> 🚧 当前处于 **雏形（MVP）阶段**，采用「手写字体 + 随机扰动」路线验证产品形态。AI 风格学习（路线 B）规划中，尚未实现。

## 功能（当前 Demo）

- ✍️ 多行文本输入 → 生成手写图片
- 手写字体切换（小赖 / 悠哉 / 霞鹜文楷 等）
- 手写感参数：字距、行距、位置错落、倾斜、大小变化、墨色深浅
- 墨色渐变 + 整行倾斜（模拟真实笔迹）
- 纸样：空白纸 / 横线本 / 方格本 / 作文格（米字格）
- 导出 PNG / PDF
- ## 效果预览

![手写模拟效果](handwriting.png)

## 快速开始

1. 下载本项目
2. 按下方「字体说明」下载字体到 `fonts/` 目录
3. 双击打开 `handwriting-demo.html` 即可使用

## 字体说明

本项目字体遵循 OFL 等免费可商用协议，但体积较大（约 113MB），**未随仓库分发**。请自行下载以下字体放入 `fonts/` 目录：

| 字体文件 | 用途 | 下载地址 |
| --- | --- | --- |
| Xiaolai-Regular.ttf | 手写 | https://github.com/lxgw/kose-font |
| Yozai-Regular.ttf | 手写 | https://github.com/lxgw/yozai-font |
| LXGWWenKai-Regular.ttf | 楷体手写 | https://github.com/lxgw/LxgwWenKai |
| LXGWWenKai-Light.ttf | 楷体手写（细） | https://github.com/lxgw/LxgwWenKai |
| LXGWWenKai-Medium.ttf | 楷体手写（粗） | https://github.com/lxgw/LxgwWenKai |

## 项目结构

```
project/
├── handwriting-demo.html   # 核心 Demo
├── fonts/                  # 字体（git 忽略，需自行下载）
├── lib/                    # 第三方库（jsPDF）
├── README.md
└── .gitignore
```

## 路线图

- [x] Phase 1 MVP：字体 + 扰动路线（当前）
- [ ] Phase 2：AI 内置风格库
- [ ] Phase 3：用户上传样本 → AI 学习个性化手写
- [ ] 自定义纸样、更多语言

## 免责声明

本项目仅供学习、娱乐与个人用途。请勿用于伪造签名、笔记等非法用途，由此产生的法律后果自负。

## License

[MIT](LICENSE)
