# .shadow-tooltip 组件文档

## 概述

`.shadow-tooltip` 是一个 CSS 提示框组件，使用 `filter: drop-shadow()` 实现**贴合不规则形状轮廓**的阴影效果。与传统的 `box-shadow` 不同，它的阴影会沿元素的视觉轮廓（包括伪元素箭头、SVG 图形等）自然投射。

---

## 快速开始

### HTML 结构

```html
<div class="shadow-tooltip">
  提示内容
</div>
```

### 核心 CSS 原理

```css
.shadow-tooltip {
  filter: drop-shadow(0 4px 12px rgba(0, 0, 0, 0.15));
}
```

仅需一行 `filter` 声明，阴影即自动贴合元素及其伪元素的轮廓。

---

## API：可用类名

| 类名 | 说明 |
|------|------|
| `.shadow-tooltip` | 基础样式，箭头朝下 |
| `.shadow-tooltip--top` | 箭头朝上 |
| `.shadow-tooltip--left` | 箭头朝左 |
| `.shadow-tooltip--right` | 箭头朝右 |
| `.shadow-tooltip--primary` | 蓝色主题 + 同色系阴影 |
| `.shadow-tooltip--success` | 绿色主题 + 同色系阴影 |
| `.shadow-tooltip--warning` | 橙色主题 + 同色系阴影 |
| `.shadow-tooltip--danger` | 红色主题 + 同色系阴影 |
| `.shadow-tooltip--layered` | 多层阴影叠加效果 |

---

## 核心原理：drop-shadow vs box-shadow

### box-shadow 的工作方式

```css
box-shadow: offset-x offset-y blur-radius spread-radius color;
```

- 阴影基于元素的 **border-box 矩形**生成
- 伪元素（如箭头三角形）的形状**不参与**阴影计算
- 支持 `inset` 内阴影和 `spread` 扩展半径

### filter: drop-shadow() 的工作方式

```css
filter: drop-shadow(offset-x offset-y blur-radius color);
```

- 阴影基于元素的 **alpha 通道轮廓**生成（即所有不透明像素的边界）
- 伪元素、子元素、SVG 图形的形状**都参与**阴影计算
- 不支持 `inset` 和 `spread`，但可链式叠加多层

### 视觉对比

```
┌─────────────────────┐
│    box-shadow       │        ┌─────────────────────┐
│  ┌───────────────┐  │        │  ┌───────────────┐  │
│  │   tooltip     │  │  vs    │  │   tooltip     │  │
│  └───────────────┘  │        │  └───────────────┘  │
│                     │        │          ▼          │
│  ▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓  │        │    ▓▓▓▓▓▓▓▓▓▓▓    │
│  （矩形阴影）         │        │  （贴合箭头轮廓）     │
└─────────────────────┘        └─────────────────────┘
```

在 `box-shadow` 中，箭头三角形下方**没有阴影**；
在 `drop-shadow` 中，箭头三角形**同样投射阴影**，整体效果更自然。

---

## 详细对比表

| 特性 | `box-shadow` | `filter: drop-shadow()` |
|------|-------------|------------------------|
| 阴影形状 | 矩形（border-box） | 贴合 alpha 通道轮廓 |
| 伪元素跟随 | 否 | 是 |
| SVG 支持 | 否 | 是 |
| `inset` 内阴影 | 支持 | 不支持 |
| `spread` 扩展 | 支持 | 不支持 |
| 多层叠加 | 逗号分隔 | 链式调用 |
| GPU 加速 | 部分支持 | 通常由 GPU 处理 |
| 动画性能 | 可能触发重绘 | GPU 合成层，更流畅 |

---

## 用法示例

### 1. 基础提示框

```html
<div class="shadow-tooltip">默认提示，箭头朝下</div>
```

### 2. 不同箭头方向

```html
<div class="shadow-tooltip shadow-tooltip--top">箭头朝上</div>
<div class="shadow-tooltip shadow-tooltip--left">箭头朝左</div>
<div class="shadow-tooltip shadow-tooltip--right">箭头朝右</div>
```

### 3. 彩色变体

```html
<div class="shadow-tooltip shadow-tooltip--primary">主要操作</div>
<div class="shadow-tooltip shadow-tooltip--success">操作成功</div>
<div class="shadow-tooltip shadow-tooltip--warning">请注意</div>
<div class="shadow-tooltip shadow-tooltip--danger">危险操作</div>
```

### 4. 多层阴影叠加

```css
.shadow-tooltip--layered {
  filter:
    drop-shadow(0 2px 4px rgba(0, 0, 0, 0.1))
    drop-shadow(0 8px 16px rgba(0, 0, 0, 0.08))
    drop-shadow(0 16px 32px rgba(0, 0, 0, 0.05));
}
```

### 5. 自定义阴影颜色

```css
.my-tooltip {
  filter: drop-shadow(0 4px 12px rgba(67, 97, 238, 0.4));
}
```

### 6. 悬停动画

```css
.shadow-tooltip {
  transition: filter 0.3s ease;
}
.shadow-tooltip:hover {
  filter: drop-shadow(0 8px 24px rgba(0, 0, 0, 0.25));
}
```

---

## SVG 不规则形状场景

`drop-shadow` 对 SVG 图形同样生效，阴影完美贴合图形轮廓：

```html
<div class="shadow-shape">
  <svg width="100" height="100" viewBox="0 0 100 100">
    <polygon points="50,5 95,27.5 95,72.5 50,95 5,72.5 5,27.5"
             fill="#4361ee" />
  </svg>
</div>
```

```css
.shadow-shape {
  filter: drop-shadow(0 4px 12px rgba(0, 0, 0, 0.2));
}
```

---

## 最佳实践

### 选择 drop-shadow 当：

- 元素带有箭头、三角指示器或 clip-path 裁剪
- 需要为 SVG 图形添加阴影
- 阴影需要贴合非矩形轮廓
- 需要流畅的阴影动画（GPU 加速）

### 选择 box-shadow 当：

- 元素为标准矩形卡片或按钮
- 需要 `inset` 内阴影效果
- 需要 `spread` 扩展阴影范围
- 需要精确控制矩形四边的阴影偏移

---

## 浏览器兼容性

| 浏览器 | 最低版本 |
|--------|---------|
| Chrome | 18+ |
| Firefox | 35+ |
| Safari | 6+ |
| Edge | 13+ |
| IE | 不支持（需 polyfill） |

---

## 文件结构

```
src/
├── index.html          # 完整交互式文档页面
├── shadow-tooltip.css  # 组件样式文件
└── shadow-tooltip.md   # 本文档
```

用浏览器直接打开 `src/index.html` 即可查看所有示例和对比效果。
