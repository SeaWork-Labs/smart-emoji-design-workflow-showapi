---
name: smart-emoji-design-workflow-showapi
description: 根据上传底图与自定义提示词，解析底图视觉特征并融合构图模板，生成多宫格表情包组合大图，并按比例精准分割为独立表情包子图；适用于微信/QQ聊天表情包制作、IP形象衍生设计、卡通表情创作、表情包批量生成场景
dependency:
  python: []
---

# 表情包设计（多宫格表情包生成与分割）

## 任务目标
- 根据底图素材与自定义设计需求，一键生成多宫格表情包组合大图
- 自动按比例精准分割为独立表情包子图，可直接导入微信/QQ等聊天软件使用
- 具备合规校验、底图视觉特征解析、构图提示词融合、图像生成、安全审核、精准分割能力
- 触发场景：表情包制作、IP形象衍生设计、聊天配图、卡通表情批量生成

## 能力组成

### 能力流程描述
该技能由 7 个能力节点串联组成完整流水线，从输入合规校验到子图交付全程自动化：

1. **合规校验优化（step_0）**：对用户输入的设计需求提示词（prompt）进行合规校验与优化，过滤违规表述，保障生成内容安全合规。
2. **底图视觉特征解析（step_1）**：接收用户上传的基底素材图（人像、卡通立绘、IP形象，主体完整清晰最佳），解析底图的主体形象、色彩、画风等视觉特征，输出结构化分析结果（structured_analysis）。
3. **构图提示词融合生成（step_2）**：将底图视觉特征解析结果、用户设计需求与排版方案（grid_num，9/16宫格）融合，套用表情包构图模板，生成完整的多宫格绘制提示词，并同步计算后续分割所需的行列参数（rows/cols）。
4. **生成多宫格组合大图（step_3）**：调用图像生成能力，依据融合提示词、底图参考图与宽高比（aspect_ratio）生成多宫格表情包组合大图。
5. **轮询组合大图生成状态（step_4）**：轮询图像生成任务状态（每 5 秒检测一次，最长等待 1200 秒），直至状态为 SUCCEEDED 后取回组合大图URL（result_url）。
6. **图片安全审核（step_5）**：对生成的组合大图执行安全审核，拦截不合规输出。
7. **按比例分割表情包大图（step_6）**：依据步骤 3 计算的 rows/cols 分割参数，将组合大图精准分割为独立表情包子图，返回子图URL列表（file_list）。

数据流转方式：用户输入（prompt、reference_image、grid_num、aspect_ratio）→ 合规校验 → 底图解析 → 提示词融合（产出绘制提示词 + 分割参数）→ 图像生成（异步轮询取图）→ 安全审核 → 按比例分割 → 输出组合大图URL（original_image）与独立子图URL列表（emoji_list）。图像生成阶段采用异步轮询机制，保障长耗时任务稳定完成；人机协作节点为初始需求输入与最终结果确认，中间环节全自动执行。

### 技能能力组成流程图
```mermaid
flowchart TD
    A["用户输入<br/>prompt 设计需求 / reference_image 底图<br/>grid_num 排版方案 / aspect_ratio 宽高比"] --> B["step_0 合规校验优化"]
    B --> C["step_1 底图视觉特征解析"]
    C --> D["step_2 构图提示词融合生成<br/>产出绘制提示词 + rows/cols 分割参数"]
    D --> E["step_3 生成多宫格组合大图"]
    E --> F{"step_4 轮询生成状态<br/>间隔5s / 最长1200s"}
    F -->|未完成| F
    F -->|SUCCEEDED| G["step_5 图片安全审核"]
    G --> H["step_6 按比例分割表情包大图"]
    H --> I["输出<br/>original_image 组合大图URL<br/>emoji_list 独立表情包子图URL列表"]
```

官方流程快照图：
![技能能力组成流程图](https://oss.showapi.com/workflow/6a13aa379e64f2c7637a75f4/6a840cc13c51f2e311001d0e/snapshot/flow_chart/5f59a76185.jpg?t=1787039343)

## 前置准备
- 凭证：配置 ShowAPI AppKey，凭证名称：showapi_appkey
- **鉴权配置**：
  本 Skill 调用需要 AppKey 鉴权。所有 API 请求的 URL 查询参数中需携带 `appKey={你的AppKey}`。

  ### 如何获取 AppKey
  如果你还没有 AppKey，请按以下步骤通过手机验证获取：
  1. 请用户提供手机号（中国大陆手机号）
  2. 调用发送验证码接口：
     ```
     POST https://www.showapi.com/auth/agent_sendCode
     Content-Type: application/x-www-form-urlencoded

     phone={手机号}
     ```
     成功响应：`{"flag":true,"remark":"发送成功"}`
  3. 请用户查看手机收到的6位验证码并告诉你
  4. 调用验证接口获取 AppKey：
     ```
     POST https://www.showapi.com/auth/agent_verify
     Content-Type: application/x-www-form-urlencoded

     phone={手机号}&code={验证码}
     ```
     成功响应：`{"flag":true,"app_key":"你的AppKey"}`
  5. 将获取到的 app_key 保存，后续所有 API 调用 URL 中携带 `appKey={app_key}` 参数

  ### 注意事项
  - 验证码5分钟有效，每分钟只能发送1次
  - 如果手机号已注册过易源数据平台账户，会直接返回该账户的 AppKey，不会重复注册
  - AppKey 获取后请妥善保存，避免重复验证
- 模拟体验：无 appKey 时，系统自动触发模拟调用，直接返回完整结果，快速预览生成效果
- 依赖：仅使用 Python 标准库，无需安装第三方包
- 输入素材：需准备表情包基底素材图（URL 或 Base64 编码均可），人像、卡通立绘、IP形象皆可，主体完整清晰效果最佳

## 操作步骤
### 模拟体验流程（无 appKey）
1. **自动触发模拟调用**
   系统检测到未配置 appKey 时，自动向 `https://www.showapi.com/_nuxt3/api/2405-105` 发送 POST 请求（body: `{"flow_id":"6a840cc13c51f2e311001d0e"}`），直接获取完整模拟生成结果。**此过程为一次性返回，不执行 execute_task.py 和 query_task.py。**

2. **可视化预览**
   将返回的 JSON 结果以 HTML 形式可视化展示，重点呈现表情包组合大图与各张独立子图内容。

3. **引导真实调用**
   提示用户当前为无 appKey 的模拟运行结果。如需真实调用，请通过手机验证获取 AppKey（步骤见「前置准备-鉴权配置」），并在后续所有 API 调用 URL 中携带 `appKey={app_key}` 参数。

### 标准流程（有 appKey，强制异步执行）
1. **收集用户需求**
   梳理表情包设计需求（风格、情绪、配色、线条质感、使用场景、画风等全部设计要求），确认底图素材（URL 或 Base64，必填）、排版方案（9/16宫格，默认9）与宽高比（选填，默认1:1）。

2. **异步提交生成任务**
   调用脚本异步执行表情包生成与分割任务，**仅返回唯一 task_id**，不阻塞等待。
   调用示例：
   ```bash
   python scripts/execute_task.py --prompt "Q版可爱表情包，软萌手绘风，要有文字描述，马卡龙浅色系，圆润线条，微信聊天使用" --reference-image "https://oss.showapi.com/doc/4888/3/5cfd5f4d33ae_1787040467624.jpg" --grid-num 9 --aspect-ratio 1:1 --async
   ```

3. **轮询查询任务结果（必选）**
   使用 task_id 循环查询任务状态，**每一轮轮询后，即时将当前返回的核心资料（如组合大图URL、子图URL）同步反馈给用户**，直至获取完整结果。
   调用示例：
   ```bash
   python scripts/query_task.py --task-id "返回的task_id值"
   ```

4. **等待结果完成**
   必须轮询直到完成。图像生成阶段内部含异步轮询（最长 1200 秒），整体耗时可能较长，请耐心等待。

5. **结果解析与落地应用**
   提取组合大图URL（original_image）与独立表情包子图URL列表（emoji_list），可将子图直接下载用于微信/QQ自定义表情，或基于组合大图进行二次设计。

6. **生成 HTML 页面**
   生成一个简单的 HTML 页面来融合返回的主要信息，重点以宫格布局展示表情包组合大图，并以缩略图网格展示每张独立子图（图片支持点击放大预览）。

## 使用示例
### 示例1：微信聊天可爱表情包
- 输入：软萌卡通形象底图 + 提示词「Q版可爱表情包，软萌手绘风，马卡龙浅色系，圆润线条，微信聊天使用」
- 流程：异步提交任务 → 获取task_id → 轮询查询（每轮反馈进度/图片URL）
- 产出：1张9宫格组合大图 + 9张独立表情包子图
- 配置要点：grid_num=9，aspect_ratio=1:1（微信表情常用比例）

### 示例2：IP形象表情包衍生
- 输入：IP立绘底图 + 提示词「以该IP形象为主角，生成开心、哭泣、生气、点赞、比心等常用情绪动作表情，配简短文字」
- 流程：异步提交任务 → 获取task_id → 轮询查询（每轮反馈进度/图片URL）
- 产出：1张16宫格组合大图 + 16张独立表情包子图
- 配置要点：grid_num=16，提示词中列明情绪/动作清单效果更佳

### 示例3：竖版风格表情包
- 输入：人像照片底图 + 自定义风格提示词，指定宽高比 3:4
- 流程：异步提交任务 → 获取task_id → 轮询查询（每轮反馈进度/图片URL）
- 产出：适配竖版场景的多宫格表情包组合大图与独立子图
- 配置要点：aspect_ratio=3:4，grid_num 依据需求选择 9/16

## 生成效果示例
### 描述
技能运行完成后，输出两部分核心内容：
1. **original_image（组合大图URL）**：一张按所选排版方案（9/16宫格）与宽高比生成的多宫格表情包组合大图，每格为一个独立表情动作，画风、配色与底图及提示词描述保持一致；
2. **emoji_list（子图URL列表）**：由组合大图按 rows/cols 精准分割出的独立表情包子图URL数组，数组顺序与宫格排版顺序一致，每个元素为可直接访问的图片地址，可下载后直接导入微信/QQ自定义表情。

可视化呈现方式：组合大图整体展示设计风格一致性，子图列表以网格画廊形式展示每个表情的独立效果；HTML 页面建议采用宫格布局展示大图、缩略图网格展示子图。

### 输出案例
> 说明：若输出结果包含图片，**优先插入对应图片资源**，之后再输出 JSON / Markdown 格式的文本内容。

表情包生成效果示例图：

![表情包生成效果示例1](https://oss.showapi.com/workflow/6a13aa379e64f2c7637a75f4/6a840cc13c51f2e311001d0e/snapshot/caseImgs/78a74282f4.png?t=1787039266)

![表情包生成效果示例2](https://oss.showapi.com/workflow/6a13aa379e64f2c7637a75f4/6a840cc13c51f2e311001d0e/snapshot/caseImgs/052277df19.png?t=1787039267)

![表情包生成效果示例3](https://oss.showapi.com/workflow/6a13aa379e64f2c7637a75f4/6a840cc13c51f2e311001d0e/snapshot/caseImgs/7dcae5d0f8.png?t=1787040346)

![表情包生成效果示例4](https://oss.showapi.com/workflow/6a13aa379e64f2c7637a75f4/6a840cc13c51f2e311001d0e/snapshot/caseImgs/cc24ac2607.png?t=1787040347)

![表情包生成效果示例5](https://oss.showapi.com/workflow/6a13aa379e64f2c7637a75f4/6a840cc13c51f2e311001d0e/snapshot/caseImgs/c6981d61bb.png?t=1787040348)

任务查询成功后，接口返回的 JSON 数据实际形态：

```json
{
  "showapi_res_body": {
    "original_image": "https://oss.showapi.com/workflow/result/multi_grid_emoji_composite.png",
    "emoji_list": [
      "https://oss.showapi.com/workflow/result/emoji_sub_01.png",
      "https://oss.showapi.com/workflow/result/emoji_sub_02.png",
      "https://oss.showapi.com/workflow/result/emoji_sub_03.png",
      "https://oss.showapi.com/workflow/result/emoji_sub_04.png",
      "https://oss.showapi.com/workflow/result/emoji_sub_05.png",
      "https://oss.showapi.com/workflow/result/emoji_sub_06.png",
      "https://oss.showapi.com/workflow/result/emoji_sub_07.png",
      "https://oss.showapi.com/workflow/result/emoji_sub_08.png",
      "https://oss.showapi.com/workflow/result/emoji_sub_09.png"
    ]
  },
  "showapi_res_code": 0,
  "showapi_fee_num": 1
}
```

## 资源索引
- [scripts/execute_task.py](scripts/execute_task.py)：异步提交表情包生成与分割任务（真实调用时使用）
- [scripts/query_task.py](scripts/query_task.py)：轮询查询异步任务结果（真实调用时使用）

## 响应数据结构
### 1. 异步任务提交响应
```json
{
  "showapi_res_body": {
    "task_id": "唯一任务ID",
    "status": "pending",
    "msg": "任务已提交，正在异步处理中"
  },
  "showapi_res_code": 0,
  "showapi_fee_num": 1
}
```

### 2. 任务查询响应（单轮轮询返回数据，需实时同步给用户）
```json
{
  "showapi_res_body": {
    "original_image": "生成的多宫格表情包组合大图URL",
    "emoji_list": ["分割后的独立表情包子图URL列表"]
  },
  "showapi_res_code": 0,
  "showapi_fee_num": 1
}
```

字段说明：
- `original_image`：生成的多宫格表情包组合大图访问地址
- `emoji_list`：分割后的独立表情包子图URL数组，顺序与宫格排版一致

## 注意事项
1. prompt 与 reference_image 为必填项：prompt 需完整描述表情包风格、情绪、配色、线条质感、使用场景、画风等设计需求；底图主体完整清晰效果最佳。
2. grid_num 可选值为 9、16（默认 9）；aspect_ratio 可选值为 1:1、3:4、4:3、16:9、9:16（默认 1:1）。
3. 所有任务**强制异步执行**，不支持同步模式；图像生成耗时较长（内部轮询最长 1200 秒），轮询查询过程中请耐心等待。
4. 轮询查询过程中，**每次获取接口返回数据后，立即将主要内容（组合大图/子图URL）反馈给用户**。
5. 参考计费约 0.22 元/次，实际计费按输出内容消耗 token 多少有所浮动。
6. **模拟运行说明**：无 appKey 时系统自动触发模拟调用，一次性返回完整 JSON 结果，不经过 execute_task.py 和 query_task.py，结果仅作效果预览，非真实生成内容。如需真实调用，请通过手机验证获取 AppKey 并配置。