# OH IT'S HiBer'S SHIT (OIHS)

> **English abstract** — OIHS is a private, source-available licensing
> framework by HiBer2007. It is **not** an open-source license and is not
> offered to the public: the default state of every OIHS repository is
> **ALL RIGHTS RESERVED**. Subject to the terms of the OIHS documents,
> (a) the Work may be viewed and reviewed, and forked through the hosting
> platform's fork function, but not used; (b) Code designated under
> **OIHS-DUMFC** is review-only and must never be quoted, excerpted, copied,
> modified, or used as source; (c) officially distributed **binary files**
> under OIHS-DUMFC may be used without restriction, including commercially;
> and (d) every other use requires a separate written **OIHS-UAL** issued by
> the Owner. The English texts are official and prevail over the Chinese
> translations.

## 这是什么

OIHS（OH IT'S HiBer'S SHIT）是一套**私有许可协议框架**，由 HiBer2007 制定，
用于其名下仓库中的代码、文档与数据。它具有以下性质：

- **私有许可**：不向公众授予使用许可；默认状态为 ALL RIGHTS RESERVED。
- **源码可见，但不可用**：任何人都可以查看、审阅代码以理解它，但这不是
  使用许可；实际使用需要单独的书面授权（OIHS-UAL）。
- **不是开源许可证**：未经 OSI 认可，不满足开源定义；请勿将其标记为
  "open source"。
- **强制接受**：对仓库内容进行访问、查看、审阅、参考、借鉴、修改或使用
  等任何实际操作，即视为接受 OIHS 及适用衍生协议的条款。
- **双语文本**：英文为正式文本，中文为参考译本；两者冲突时以英文为准。

## 文档清单

| 文件 | 角色 | 语言/效力 |
| --- | --- | --- |
| [`LICENSE`](LICENSE) | 总声明：ALL RIGHTS RESERVED、效力层级 | 英文 |
| [`OH IT'S HiBer'S SHIT.TXT`](<OH IT'S HiBer'S SHIT.TXT>) | **OIHS 1.0 主协议** | 英文·正式 |
| [`OH IT'S HiBer'S SHIT.CN.TXT`](<OH IT'S HiBer'S SHIT.CN.TXT>) | OIHS 1.0 主协议 | 中文·参考 |
| [`OH IT'S HiBer'S SHIT - DON'T USE MY FUCKING CODE.TXT`](<OH IT'S HiBer'S SHIT - DON'T USE MY FUCKING CODE.TXT>) | **OIHS-DUMFC 1.0 衍生协议** | 英文·正式 |
| [`OH IT'S HiBer'S SHIT - DON'T USE MY FUCKING CODE.CN.TXT`](<OH IT'S HiBer'S SHIT - DON'T USE MY FUCKING CODE.CN.TXT>) | OIHS-DUMFC 1.0 衍生协议 | 中文·参考 |
| [`OH IT'S HiBer'S SHIT - USING ALLOWED LICENSE.TXT`](<OH IT'S HiBer'S SHIT - USING ALLOWED LICENSE.TXT>) | **OIHS-UAL 1.0 授权模板** | 英文·模板 |
| [`OH IT'S HiBer'S SHIT - USING ALLOWED LICENSE.CN.TXT`](<OH IT'S HiBer'S SHIT - USING ALLOWED LICENSE.CN.TXT>) | OIHS-UAL 1.0 授权模板 | 中文·模板 |

## 效力层级

就同一材料发生冲突时，按以下顺序适用（OIHS 6.7）：

1. 已签署的 **OIHS-UAL**（仅在其明确授予的权利范围内优先）；
2. 适用的**衍生协议**（仅在其管辖的材料范围内优先）；
3. **OIHS** 主协议；
4. `LICENSE` 总声明。

任何情形下，英文文本优先于中文译本。

## OIHS 核心规则

1. **禁止公众使用**：不向公众授予任何许可；使用须取得书面 OIHS-UAL，
   或由适用衍生协议明确允许（OIHS 2.1、2.4）。
2. **查看即接受**：对作品的访问、查看、审阅、参考、借鉴、修改或使用，
   即构成接受 OIHS 及适用衍生协议，无论是否签署或点击同意（OIHS 2.2）。
3. **有限审阅访问**：可查看、审阅、参考作品以理解它、评估是否申请 UAL
   或评估衍生协议允许的事项；不构成使用许可（OIHS 2.3）。
4. **禁止直接再分发**：禁止直接公开分发源码压缩包、编译产物或其他文件，
   或分发来自内部副本的文件；原托管平台上的**获准 Fork** 除外，但 Fork
   须保留上游链接与署名（OIHS 1.15、3.2、4.2）。
5. **商用须单独许可**：商业使用仅在 UAL 明确允许时方可进行（OIHS 3.4、
   4.5）。
6. **修改的所有权归修改者**：修改者拥有其新增的原创表达，可自行许可该
   部分但不得许可既有内容；原作品及未修改部分仍归所有者并受 OIHS 管辖
   （OIHS 5.2）。
7. **贡献即接受**：发起拉取/合并请求即视为接受 OIHS；贡献所有权保留于
   贡献者，仓库所有者取得许可与管理权（OIHS 5.3）。
8. **强制人工审阅**：一切修改（含 AI 生成内容）在提交、合并、发布或使用
   前，必须由修改者本人审阅确认合格；仓库所有者可拒绝未审阅的修改
   （OIHS 5.4）。
9. **UAL 强制记载事项**：每份 UAL 必须写明各部分材料适用的协议（OIHS 或
   某衍生协议、是否允许使用），以及是否允许被许可方生产衍生许可证；缺少
   任一项的 UAL 无效（OIHS 2.5）。

## OIHS-DUMFC：审阅可以，引用即禁

对指定为 **OIHS-DUMFC** 的代码（DUMFC 代码）：

- **仅限审阅与参考**：可以阅读、查看、审阅、参考该代码，以理解它或评估
  是否使用其发行文件（DUMFC 2.1）。
- **严禁引用**：不得在任何作品（文档、文章、演示、评论、数据集、软件，
  公开或内部）中引用、摘录、援引、重现该代码，或以文件名、代码行、函数
  名标识它；此规则取代 OIHS 的署名与引用条款（DUMFC 2.2）。
- **禁止修改与演绎**：不得修改、改编、翻译或创作其演绎作品；复制仅限
  审阅所必需（DUMFC 2.3）。
- **禁止再分发**：不得再分发该代码（DUMFC 2.4）。
- **二进制发行文件不受限**：由所有者正式分发（或经授权渠道分发）的编译
  产物——可执行文件、库、软件包、容器镜像、安装程序等——可以不受限制地
  使用、运行、安装和部署，**包括商业使用，无需 UAL**；但不得再分发、修改
  或反编译提取代码（DUMFC 2.5）。
- **配套专利许可**：按分发状态使用二进制发行文件的行为，附带有限的专利
  许可（DUMFC 2.6）。
- **任何 UAL 都不授予源码使用权**：DUMFC 代码的源码形式对所有人（包括
  UAL 持有人）均不可使用（DUMFC 1.4）。

代码是否适用 OIHS-DUMFC 由所有者以显著声明指定（文件头、范围清单或仓库
根目录说明）；指定不明确时，**按更严格的协议处理**（OIHS 7 / DUMFC 1.2）。

## 如何取得使用许可（OIHS-UAL）

1. 通过 https://github.com/HiBer2007 联系所有者，说明拟使用的材料、用途、
   是否商业使用、期限与地域。
2. 所有者使用仓库中的 **OIHS-UAL 模板**签发书面许可，其中必须载明：
   - 各部分材料适用的协议（OIHS / OIHS-DUMFC / 其他衍生协议）及是否允许
     使用；
   - 是否允许生产衍生许可证及其条件。
3. 双方签署后，被许可方仅可在 UAL 明确授予的范围内使用。

未签署的模板不构成任何许可。

## Fork、贡献与 AI 生成内容

- **Fork**：允许在原托管平台（如 GitHub）上 Fork 本框架所辖仓库，前提是
  保留原仓库为上游或显著链接至原仓库，并保留署名声明；Fork 本身不授予
  修改或使用权利。
- **贡献**：发起拉取请求或合并请求即视为接受 OIHS 及适用衍生协议；贡献
  的所有权保留于贡献者，仓库所有者取得许可与管理权。
- **AI 生成内容**：任何修改（含全部或部分由 AI 生成的代码/文档/数据）在
  提交、合并、发布或使用前，必须由提交者本人审阅并确认合格；部署 AI 工具
  并提交其产出的人即为"修改者"，承担全部审阅责任。

## 用作新仓库的默认许可

GitHub 个人账户没有"账户级默认 LICENSE"设置，`.github` 仓库的默认社区健康
文件亦不包含 LICENSE。本仓库已设为 **Template repository**，可按下列方式让
新仓库默认携带本许可框架：

```bash
# 由本模板创建公开新仓库
gh repo create <new-repo> --template HiBer2007/OIHS --public

# 由本模板创建私有新仓库
gh repo create <new-repo> --template HiBer2007/OIHS --private
```

创建后请按 [`OH IT'S HiBer'S SHIT.TXT`](<OH IT'S HiBer'S SHIT.TXT>) 第 7 条
在源文件中加入文件头声明，并明确指定哪些代码适用 OIHS-DUMFC。

## SPDX 标识

OIHS 与 OIHS-DUMFC 均非 SPDX 标准许可证，建议在源文件中使用自定义标识：

```text
SPDX-License-Identifier: LicenseRef-OIHS-1.0
SPDX-License-Identifier: LicenseRef-OIHS-DUMFC-1.0
```

GitHub 会将自定义许可证识别为 "Other"。

## 与 LGPLv3 / CC BY-NC-ND 3.0 的关系

OIHS 的部分条款结构借鉴了 LGPLv3（代码）与 CC BY-NC-ND 3.0（文档），但
OIHS 是**独立协议**，不是上述任何许可证的修改版本：

- LGPLv3 允许再分发与商业使用；CC BY-NC-ND 3.0 允许非商业性原样再分发；
- OIHS 采用"私有许可 + UAL 授权"模式，与上述许可证不兼容；
- 本仓库不授予、也不声称授予上述任何许可证项下的权利；
- 仓库中的第三方组件仍适用其各自许可证，OIHS 不对其作任何变更。

## 重要法律提示

本框架包含若干非常规条款，例如"查看即接受"、"私有许可但公开可见"、
"禁止一切代码引用"、"访问视为接受而无论有无点击行为"等。此类条款在
不同司法辖区的可执行性存在不确定性；部分条款可能与适用法律中的合理使用、
学术引用或消费者保护制度相冲突，并在冲突时以法律为准。

本仓库仅提供许可证文本，**不构成法律意见**。正式使用前，建议咨询执业
律师，并根据目标司法辖区调整条款。
