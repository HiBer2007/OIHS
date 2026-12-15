# OH IT'S HiBer'S SHIT (OIHS) — 私有许可证

OIHS 现在是一份**私有的、源码可用的许可证框架**，不是开源许可证。仓库默认
状态为 **ALL RIGHTS RESERVED**；除 OIHS 文件明确许可（包括书面 OIHS-UAL 及
OIHS-DUMFC 的二进制使用例外）外，不向公众授予任何使用许可。

## 文件

- [`LICENSE`](LICENSE)：ALL RIGHTS RESERVED 总声明
- [`OH IT'S HiBer'S SHIT.TXT`](<OH IT'S HiBer'S SHIT.TXT>)：OIHS v1.0 英文正式文本
- [`OH IT'S HiBer'S SHIT.CN.TXT`](<OH IT'S HiBer'S SHIT.CN.TXT>)：OIHS v1.0 中文参考译本
- [`OH IT'S HiBer'S SHIT - DON'T USE MY FUCKING CODE.TXT`](<OH IT'S HiBer'S SHIT - DON'T USE MY FUCKING CODE.TXT>)：OIHS-DUMFC v1.0 英文正式文本
- [`OH IT'S HiBer'S SHIT - DON'T USE MY FUCKING CODE.CN.TXT`](<OH IT'S HiBer'S SHIT - DON'T USE MY FUCKING CODE.CN.TXT>)：OIHS-DUMFC v1.0 中文参考译本
- [`OH IT'S HiBer'S SHIT - USING ALLOWED LICENSE.TXT`](<OH IT'S HiBer'S SHIT - USING ALLOWED LICENSE.TXT>)：OIHS-UAL v1.0 英文模板
- [`OH IT'S HiBer'S SHIT - USING ALLOWED LICENSE.CN.TXT`](<OH IT'S HiBer'S SHIT - USING ALLOWED LICENSE.CN.TXT>)：OIHS-UAL v1.0 中文模板

英文与中文冲突时，以英文文本为准。

## 核心规则

1. **私有许可，禁止公众使用**：OIHS 不向公众授予使用许可。任何使用都需要
   所有者另行签发书面 **OIHS-UAL**。
2. **查看即视为接受**：对作品进行访问、查看、审阅、参考、借鉴、修改或
   使用，即视为接受 OIHS 条款。
3. **修改的所有权归修改者**：修改者新增的原创部分归修改者所有；原作品及
   未修改部分仍归所有者所有，并继续受 OIHS 管辖。
4. **贡献规则**：发起合并/拉取请求即视为接受 OIHS；贡献的所有权仍归贡献者，
   仓库所有者取得管理权。
5. **人工审阅义务**：任何修改（包括 AI 生成内容）提交、合并、发布或使用前，
   必须由修改者审阅并确认合格。
6. **OIHS-DUMFC**：代码仅可用于审阅、参考，禁止任何引用、摘录或使用；
   但对所有者正式发布的**二进制发行文件**的使用不受限制（包括商业使用），
   不需要 UAL。源代码本身不得被使用。
7. **OIHS-UAL**：UAL 必须写明适用的衍生协议（如 OIHS、OIHS-DUMFC），以及
   是否允许被许可方生产衍生许可证。
8. **Fork**：原托管平台上的 Fork 允许，前提是保留上游链接和署名；Fork 本身
   不授予修改权。

完整定义、限制和例外以英文正式文本为准。

## SPDX 标识

OIHS 和 OIHS-DUMFC 都不是 SPDX 标准许可证，建议使用：

```text
SPDX-License-Identifier: LicenseRef-OIHS-1.0
SPDX-License-Identifier: LicenseRef-OIHS-DUMFC-1.0
```

GitHub 会把它们识别为 “Other”。

## 与 LGPLv3 / CC BY-NC-ND 3.0 的关系

OIHS 的条款结构借鉴 LGPLv3 和 CC BY-NC-ND 3.0，但 OIHS 是独立的自定义
许可证，不是上述许可证的修改版。LGPLv3 和 CC BY-NC-ND 3.0 都允许一定条件下
的再分发；OIHS v1.0 则采用私有许可 + UAL 模式。仓库中的第三方组件仍适用
其各自许可证。

## 在 GitHub 上作为默认许可证

GitHub 个人账户没有“账户级默认 LICENSE”设置，`.github` 仓库的默认社区健康
文件也不包括 `LICENSE`。可用的替代方案是把本仓库设为 **Template repository**，
之后用 `gh repo create <repo> --template <owner>/<this-repo>` 创建新仓库。

## 法律提示

这些条款包含若干非常规内容，例如“查看即接受”“私有许可但在公开仓库展示”
“禁止任何代码引用”等。它们在不同司法辖区可能无法执行或需要调整。本仓库
仅提供许可证文本，不构成法律意见；正式使用前建议咨询执业律师。
