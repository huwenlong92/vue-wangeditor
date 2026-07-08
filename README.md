# @zixinit/vue-wangeditor-plus

Vue 3 的 WangEditor 增强封装，面向后台内容管理、文章编辑、产品说明、富文本表单等场景。

这个 GitHub 仓库只放 npm 包介绍和 demo 场景图，不同步源码。源码仓库和发布流程在内部维护，业务项目直接通过 npm 消费。

## 安装

```bash
pnpm add @zixinit/vue-wangeditor-plus @wangeditor/editor@5.1.23 @wangeditor/editor-for-vue@5.1.12
```

`@wangeditor/editor-for-vue` 的 npm `latest` tag 可能指向 Vue2 版本，Vue3 项目请显式使用 `5.1.12`。

## 能力

- 源码编辑，使用 CodeMirror 高亮。
- 图片自定义宽高编辑面板。
- 一键排版。
- 上传图片、上传视频、上传附件。
- 图片/视频/附件共用上传进度浮层。
- 粘贴图片上传。
- 底部状态栏和字数统计。
- 手机最小宽度约束，避免富文本工具栏挤压变形。

## Demo 场景

### 后台内容编辑

![后台内容编辑](docs/images/editor-desktop.png)

### 手机宽度预览

![手机宽度预览](docs/images/editor-mobile.png)

### HTML 输出联调

![HTML 输出联调](docs/images/editor-output.png)

## 使用

```vue
<template>
  <WangEditorPlus
    v-model="content"
    height="620px"
    min-width="375px"
    scroll
    show-character-count
    :upload="upload"
  />
</template>

<script setup lang="ts">
import { ref } from "vue";
import WangEditorPlus from "@zixinit/vue-wangeditor-plus";
import "@zixinit/vue-wangeditor-plus/style.css";
import type { UploadKind } from "@zixinit/vue-wangeditor-plus";

const content = ref("");

async function upload(file: File, context: { kind: UploadKind; path: string }) {
  const formData = new FormData();
  formData.append("file", file);
  formData.append("path", context.path);

  const response = await fetch("/api/upload", {
    method: "POST",
    body: formData,
  });
  const data = await response.json();
  return data.url;
}
</script>
```

## 发布

npm 包名：

```bash
@zixinit/vue-wangeditor-plus
```

安装最新正式版：

```bash
pnpm add @zixinit/vue-wangeditor-plus@latest
```
