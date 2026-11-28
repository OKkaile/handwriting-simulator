# 手写模拟器（handwriting-simulator）

上传电子版内容，生成逼真的手写样式图片。手写风格可由 AI 学习：先内置多种风格供用户选择，进阶支持用户上传自己的手写样本进行学习，目标是尽量接近真人笔迹。

## 项目状态

🚧 目前处于 **研究 / 规划阶段**，尚未开始正式开发。

## 初步规划

- **目标语言**：中文
- **核心能力**
  1. 电子文本 → 手写图片
  2. AI 学习手写风格（内置风格 + 用户上传样本学习）
- **样本采集方式**：上传图片
- **第一版场景**：提供几种纸样供选择（后续支持用户上传自定义纸样）
- **产品形态**：Web 端（成本低，优先）

## 技术可行性（已调研）

核心技术在学术界已成熟（手写合成 handwriting synthesis），可参考路线：

- **字体 + 扰动**（工程路线）：如 [bamboostrip/Handwriting-simulator](https://github.com/bamboostrip/Handwriting-simulator)
- **AI 风格学习**（核心需求）：
  - 经典：Graves RNN（[calligrapher.ai](https://github.com/GirkovArpa/calligrapher-ai)）
  - [Handwriting Transformers（ICCV 2021）](https://github.com/ankanbhunia/Handwriting-Transformers)
  - 扩散模型（当前质量最高）
- **中文手写**：MetaScript、few-shot 手写汉字生成（GAN）等

## 免责声明

本项目仅供学习、娱乐与个人用途，请勿用于伪造签名、笔记等非法用途。

## License

暂未选定开源协议（待定）。
