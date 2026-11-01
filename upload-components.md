# 文件上传组件

面向在 SandAdmin / Sand Core 管理端开发插件表单的 Vue 3 开发者。组件由前端自动注册，在已配置上传存储、已登录且具有相应权限的宿主环境中使用。普通附件用 `sa-file-upload`；需要分片进度和手动开始上传时用 `sa-chunk-upload`。以下是源码对应的接入参考，不代表本次已运行真实 HTTP 上传。

## sa-chunk-upload 切片上传组件

基于 Element Plus `el-upload` 封装，用于大文件分片上传。组件自动计算整文件 MD5 作为标识并按顺序上传分片，显示当前分片、总分片数和速度，支持取消、拖拽、类型与大小校验，多个文件串行上传。

失败重试从首个分片重新开始，不提供断点续传或刷新后续传。

### Props 参数

| 参数 | 说明 | 类型 | 默认值 |
|------|------|------|--------|
| modelValue | v-model 绑定值，文件 URL | `string \| string[]` | `[]`（源码默认空数组。`multiple` 默认为 `false`，单选场景应显式绑定一个字符串 ref） |
| multiple | 是否支持多选文件 | `boolean` | `false` |
| limit | 最大上传文件数量 | `number` | `1` |
| maxSize | 单个文件最大大小（MB） | `number` | `1024` |
| chunkSize | 分片大小（MB） | `number` | `5` |
| accept | 接受的文件类型 | `string` | `'*'` |
| acceptHint | 文件类型提示文本 | `string` | `''` |
| disabled | 是否禁用 | `boolean` | `false` |
| drag | 是否启用拖拽上传 | `boolean` | `true` |
| buttonText | 按钮文本 | `string` | `'选择文件'` |
| autoUpload | 是否自动上传 | `boolean` | `false` |

### Events 事件

| 事件名 | 说明 | 回调参数 |
|--------|------|----------|
| update:modelValue | 文件 URL 更新 | `(value: string \| string[])`；`multiple` 为 `false` 时传单个字符串，为 `true` 时传地址数组 |
| success | 单个文件全部分片上传完成 | `(result: { url: string; hash: string })`，`hash` 为整文件 MD5 |
| error | 上传失败 | `(error: Error)`，组件读取 `error.message` 展示提示 |
| progress | 上传进度更新 | `(progress: number)`，0–100 的百分比 |

### 基本用法

```vue
<template>
  <sa-chunk-upload v-model="fileUrl" />
</template>

<script setup>
import { ref } from 'vue'

const fileUrl = ref('')
</script>
```

### 高级用法

#### 1. 大视频文件上传

```vue
<template>
  <sa-chunk-upload
    v-model="videoUrl"
    accept="video/*"
    accept-hint="MP4、AVI、MOV"
    :max-size="2048"
    :chunk-size="10"
    :drag="true"
    @success="handleSuccess"
    @progress="handleProgress"
  />
</template>

<script setup>
import { ref } from 'vue'

const videoUrl = ref('')

const handleSuccess = (response) => {
  console.log('上传成功:', response)
}

const handleProgress = (progress) => {
  console.log('上传进度:', progress + '%')
}
</script>
```

#### 2. 多文件上传

```vue
<template>
  <sa-chunk-upload
    v-model="fileUrls"
    :multiple="true"
    :limit="5"
    :chunk-size="5"
  />
</template>

<script setup>
import { ref } from 'vue'

const fileUrls = ref([])
</script>
```

#### 3. 限制文件类型

```vue
<template>
  <!-- 只允许上传压缩文件 -->
  <sa-chunk-upload
    v-model="zipUrl"
    accept=".zip,.rar,.7z"
    accept-hint="ZIP、RAR、7Z"
    :max-size="500"
  />

  <!-- 只允许上传 PDF -->
  <sa-chunk-upload
    v-model="pdfUrl"
    accept=".pdf"
    accept-hint="PDF"
  />
</template>
```

#### 4. 自动上传模式

```vue
<template>
  <sa-chunk-upload
    v-model="fileUrl"
    :auto-upload="true"
  />
</template>
```

#### 5. 手动控制上传

```vue
<template>
  <sa-chunk-upload
    v-model="fileUrl"
    :auto-upload="false"
  />
  <!-- 组件会自动显示"开始上传"按钮 -->
</template>
```

### 后端接口要求

组件会调用 `chunkUpload` API，每个分片上传时会发送以下参数：

```typescript
{
  file: Blob,           // 当前分片
  ext: string,          // 文件扩展名
  size: string,         // 整个文件字节数
  type: string,         // MIME 类型
  hash: string,         // 整个文件的 MD5
  index: string,        // 当前分片索引，从 0 开始
  total: string,        // 分片总数
  name: string          // 原文件名
}
```

当前 API 是 `/core/system/chunkUpload`，以 `FormData` 发送以上字段；数字字段通过 `toString()` 发送。宿主已有 `ChunkUploadService` 负责接收、合并和记录附件，插件接入者无需重复实现服务。组件从 API 解包后的结果读取 `url`；最终成功后更新 `v-model`，并触发 `success({ url, hash })`。

#### 后端实现建议

1. **接收分片**: 根据 `hash` 和 `index` 保存分片
2. **合并文件**: 当接收到所有分片后（`index === total - 1`），合并所有分片
3. **返回 URL**: 合并完成后返回文件访问 URL
4. **失败重试**: 当前组件从首个分片重新开始；已有后端分片检查能力不代表当前组件实现了断点续传

#### 示例后端响应

```json
{
  "code": 200,
  "data": {
    "url": "/uploads/abc123def456/example.mp4",
    "hash": "abc123def456"
  },
  "message": "上传成功"
}
```

### 工作原理

1. **文件选择**: 用户选择文件后，组件计算文件需要分成多少片
2. **MD5 计算**: 计算整个文件的 MD5 哈希值，作为分片文件标识
3. **分片上传**: 按顺序上传每个分片，实时更新进度
4. **进度显示**: 显示当前分片、总分片数、上传速度
5. **完成处理**: 所有分片上传完成后，更新 v-model 值

### 注意事项

1. 当前前端清单已有 `spark-md5` 和 `@types/spark-md5`；按宿主安装流程安装依赖即可。
2. 服务端上传配置须允许目标扩展名，上传目录须可写；使用已登录且有上传权限的宿主环境。
3. MD5 用于标识文件；本说明不承诺后端会重新校验分片内容。
4. 大文件上传时注意服务器及代理的请求体和超时限制。
5. 成功应看到文件地址写入 `v-model`；若收到格式拒绝，核对服务端允许的扩展名；若返回“上传完成但未返回文件地址”，应查看上传 API 响应和宿主日志，再重试。

### 单独接入时的依赖

```bash
pnpm add spark-md5
pnpm add -D @types/spark-md5
```

## sa-file-upload 普通文件上传

使用 `/core/system/uploadFile`。默认单选、最多一个文件、大小上限 10 MB，不启用拖拽；选中文件后立即上传。多选需要同时设置 `multiple` 和 `limit`。`accept` 是客户端筛选，服务端允许的扩展名仍由宿主配置决定。

成功后 `v-model` 获得地址（多文件为地址数组）；上传失败时组件显示错误，确认格式、大小和权限后重新选择上传。

单文件：

```vue
<template>
  <sa-file-upload v-model="fileUrl" />
</template>

<script lang="ts" setup>
  import { ref } from 'vue'

  const fileUrl = ref('')
</script>
```

多文件并限制类型：

```vue
<template>
  <sa-file-upload
    v-model="docFiles"
    :multiple="true"
    :limit="5"
    :max-size="20"
    accept=".pdf,.doc,.docx"
    accept-hint="PDF、Word"
    :drag="true"
  />
</template>

<script lang="ts" setup>
  import { ref } from 'vue'

  const docFiles = ref<string[]>([])
</script>
```

其他组合（拖拽、压缩文件等）只是上述 props 的不同取值，不需要额外示例。

返回[插件开发与发布](plugin-development)。
