<h1 align="center">Crust</h1>

<p align="center"><strong>一种可以检查规则的 Solana 程序语言。</strong></p>

<p align="center">
  <a href="https://studio.crust.trade/#program=agent_budget"><strong>在浏览器中试用</strong></a>
  · <a href="#quickstart"><strong>快速开始</strong></a>
  · <a href="../INDEX.md">文档</a>
  · <a href="#benchmarks">基准测试</a>
  · <a href="https://bounty.crust.trade/contribute"><strong>参与贡献</strong></a>
  · <a href="https://crust.trade">网站</a>
  · <a href="https://x.ai/bot/ndRfSS3Jj4l3F8qHm-5KO"><strong>在 Grok 上使用 Crust Bot</strong></a>
  · <a href="https://discord.gg/GHHR4vXNk">Discord</a>
  · <a href="https://x.com/crustlanguage">X</a>
</p>

<p align="center">
  <a href="https://bounty.crust.trade/contribute"><img src="https://bounty.crust.trade/api/board.svg" alt="Crust 赏金实时看板：开放、进行中、已接受和已支付的名额，以及正在处理它们的 GitHub 账户。相同的数据也在 BOUNTIES.md 中。" width="100%"></a>
</p>

<p align="center">
  <a href="https://github.com/Solizardking/Crust/actions/workflows/preview-check.yml"><img src="https://github.com/Solizardking/Crust/actions/workflows/preview-check.yml/badge.svg" alt="Preview checks"></a>
  <a href="https://github.com/Solizardking/Crust/actions/workflows/x402-settlement.yml"><img src="https://github.com/Solizardking/Crust/actions/workflows/x402-settlement.yml/badge.svg" alt="x402 settlement"></a>
  <a href="https://github.com/Solizardking/Crust/actions/workflows/ctc1-developer-preview.yml"><img src="https://github.com/Solizardking/Crust/actions/workflows/ctc1-developer-preview.yml/badge.svg" alt="CTC1 developer preview"></a>
</p>

把程序和它的规则写在同一个 `.crust` 文件里。Crust 将其编译为 sBPF v3，并用 Z3 求解器在编译后的字节上证明这些规则。每个结果都附带一份回执，说明检查了什么、没有检查什么。

> [!IMPORTANT]
> Crust 是开发者预览版。它以 [Apache 2.0](../../LICENSING.md)（英文）开源，也可用于商业用途。它尚未经过独立审计，所以暂时不要托付真实资金。

## 实际效果

一个 AI 代理的支出上限。[在 Studio 中打开](https://studio.crust.trade/#program=agent_budget)，证明它，然后试着破坏它：

```crust
account Budget {
    owner: key,
    agent: key,
    limit: u64,
    spent: u64,

    always spent <= limit;
    always owner == old(owner);
}

instruction spend(budget: mut Budget, agent: signer, amount: u64) {
    require agent == budget.agent;
    require amount > 0;
    require amount <= budget.limit - budget.spent;
    budget.spent = budget.spent + amount;
    ensure budget.spent == old(budget.spent) + amount;
}
```

`crust program` 会对所有可能的输入证明每一条 `always` 和 `ensure`，或者给出一个违反规则的输入。这段代码出自[入门程序](../../examples/programs/agent_budget.crust)。

<a id="crust-for-solanasvm-developers"></a>

<a id="quickstart"></a>

## 快速开始

Linux 或 macOS，Python 3.10 或更高版本。不需要钱包或 RPC 端点。

```bash
curl -fsSL https://crust.trade/install.sh | sh
crust new solana-program --out my_program.crust
crust program my_program.crust --out-dir build
```

你会得到程序、它的 IDL 和一份证明回执。[`install.sh`](../../install.sh) 只为当前用户安装，从不使用 sudo。加上 `-s -- --lean` 可安装 Lean 规范支持，加上 `-s -- --uninstall` 可卸载。

在检出的仓库中，使用 `./crust` 并自行安装求解器：

```bash
python3 -m pip install z3-solver==5.5.0
./crust new solana-program --out my_program.crust
./crust program my_program.crust --out-dir build
```

| 下一步 | 指南 |
| --- | --- |
| 刚接触 Solana | [从这里开始](https://crust.trade/start)、[新手指南](../beginners-guide.md)、[五分钟指南](../FIVE-MINUTES.md)、[简明英语快速开始](../../GETTING_STARTED.md) |
| 来自其他链 | [从你熟悉的链开始](../COMING-FROM.md) |
| 构建应用 | [Python 和 TypeScript SDK](../../sdk/README.md) |
| 与 AI 代理协作 | [运行手册](../../CRUST.md)、[技能文件](../../SKILL.md)，或位于 `https://crust.trade/mcp` 的 MCP 服务器 |

## 你可以做什么

| 我想要 | 命令 | 指南 |
| --- | --- | --- |
| 编写 Solana 程序并证明其规则 | `crust program` | [编写程序](../write-a-program.md) |
| 在编写之前用 Lean 4 证明设计 | `crust prove`、`crust verify` | [工具链](../crust-toolchain.md) |
| 发现或排除 C 函数中的缺陷 | `crust prove-c`、`crust verify-c` | [Crust-C 示例](../../fixtures/crust-c/swap_quote/README.md) |
| 构建 14 个原生 sBPF v3 目标之一 | `crust compile` | [语言与目标](../language.md) |
| 检查编译好的 `.so` | `crust verify-artifact` | [验证产物](../verify-artifact.md) |
| 查看计算单元花在哪里 | `crust cu-report`、`crust bench` | [CU 报告](../cu-report.md)、[bench](../crust-bench.md) |
| 转换 IDL 并生成客户端 | `crust idl-import`、`idl-export`、`client-gen` | [IDL](../anchor-idl.md)、[客户端](../client-gen.md) |
| 处理 Rootbit 程序 | `crust rootbit-compile`、`rootbit-audit` | [Rootbit 桥接](../rootbit-bridge.md) |

`crust program` 一步完成编译和证明。其他命令彼此独立：证明一份规范不会编译它，`crust compile` 也不会证明任何东西。

<details>
<summary><strong>各个独立流程如何配合</strong></summary>

<p align="center">
  <img src="../assets/readme-lanes.svg" alt="三个独立的流程。证明模型：规范、prove、回执、verify。构建并检查程序：内核、compile、verify-artifact、bench。生成客户端：ABI 或 IDL、idl-export、client-gen。" width="100%">
  <img src="../assets/readme-hero.svg" alt="usdc_checkout 规范的 3 项义务中有 3 项在模型层面得到证明。" width="100%">
</p>

第二张图是 [`usdc_checkout.crust`](../../chains/demos/usdc_checkout.crust)，一份背后没有程序、由 Lean 检查的规范。

</details>

## Crust Model Check

在每个拉取请求上运行 [Crust Model Check](https://github.com/marketplace/actions/crust-model-check)。将以下内容保存为 `.github/workflows/crust.yml`，并让 `spec` 指向你的文件：

```yaml
name: Crust Model Check
on: [pull_request]
permissions:
  contents: read
jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          persist-credentials: false
      - uses: actions/setup-python@v5
        with:
          python-version: '3.12'
      - uses: Solizardking/Crust@1ff00474c9c938ec1839e149b9ee8eb79171d806
        id: crust
        with:
          mode: check
          spec: specs/payment.crust
      - run: echo "Evidence = ${{ steps.crust.outputs.fidelity }}"
```

该示例把 action 固定在某个具体提交上。成功的 `check` 报告 `source-check-only`，不会运行 Lean。该 action 还可以编译规范并证明已构建的程序。要得到证明，请安装 `z3-solver` 并设置 `require-proved: 'true'`；两者缺一，通过就不算证明。参见 [action 指南](../github-action.md)。

**你的项目里没有 Crust 代码？** `mode: receipt` 适用于任何 Solana 仓库。它记录每次运行构建了什么，不需要钱包、密钥或 RPC。[一步添加](../build-receipt.md#add-it-to-your-repository)。

<a id="what-is-proved"></a>

## 证明了什么

一个证明只覆盖它所指明的对象。以下是本仓库中的各类证据，以及每一类的边界。

| 证据 | 覆盖什么 | 不覆盖什么 | 示例 |
| --- | --- | --- | --- |
| **程序证明** | Z3 表明编译后的字节与源代码一致，且你写的每条规则对所有输入都成立 | 你没写的规则、计算单元、运行时 | [编写程序](../write-a-program.md#what-is-proved) |
| **模型证明** | Lean 4 检查关于规范的命题 | 编译后的程序 | [x402 settlement](../x402-settlement.md)：19 项义务中 19 项 |
| **C 子集证明** | Lean 4 在 Crust 的 C11 模型中检查一个 C 函数 | C 编译器生成的机器码 | [`swap_quote`](../../fixtures/crust-c/swap_quote/README.md)：发现一个溢出缺陷并证明修复 |
| **字节码检查** | Z3 找不到使 ELF 与其规范不一致的输入 | 计算单元、系统调用、CPI、运行时 | Counter、[两项金融操作](../../verify/receipts/finance-proofs.json)以及未知操作码 |
| **精确 ELF 证明** | Lean 4 检查一个特定的 880 字节转账程序 | 加载器及其所依赖的 sBPF 规则 | [CTC1 转账](../crust-token-native.md) |
| **本地测量** | 在测试虚拟机中对所列输入的计算单元 | 其他任何输入、手续费、真实网络行为 | [基准测试](#benchmarks) |

编译器本身没有经过验证，以上任何一项都不是安全审计。

想看真实协议上的效果，请阅读 [Crust 中的 Solana 协议](../solana-protocols.md)：Percolator、Raydium、Token-2022 和 Metaplex，每个都与协议自身的代码并排重放。

<a id="native-solana-compute"></a>

<a id="benchmarks"></a>

## 基准测试

<p align="center">
  <img src="../assets/readme-bench.svg" alt="平均计算单元，越低越好。代币转账：Crust 95，Pinocchio 127。金融：Crust 110.4，Rootbit 139.9。50 万池规模的草案 AMM：Crust 73，Rootbit 121。" width="100%">
</p>

分别为已接受的代币转账、全部金融用例和 AMM 兑换的平均计算单元。每一行是不同的程序，有各自的测试集，因此不要在行与行之间比较。

| 程序 | Crust | 对比对象 | 结果 | 证据 |
| --- | ---: | ---: | --- | --- |
| 代币转账 | **95 CU**，880 B | Pinocchio 0.10.2：127 CU，1,688 B | 每次构建 147 个用例 | [方法](../../benchmarks/ctc1-pinocchio/README.md) |
| 14 项金融操作 | **110.4 CU**，9,952 B | Rootbit 3.5：139.9 CU，**8,392 B** | 平均值更低；70,267 次更低，30,401 次相同，39,332 次更高 | [回执](../../native/receipts/finance-full-14-op-rematch.json) |
| 草案 AMM，50 万到 5 万亿的池 | **73.0 到 174.0 CU**，4,744 B | Rootbit v3.5 候选版：121.0 到 180.2 CU | 771 次更低，29 次相同，0 次更高 | [回执](../../native/receipts/draft-amm-802.json) |
| 草案 AMM，相同的 800 次兑换 | **73.0 到 174.0 CU**，4,744 B | Rattle v0.4.0：202.5 到 293.0 CU，6,904 B | 800 次兑换全部更低 | [回执](../../native/receipts/draft-amm-same-vm.json) |

引用数字之前请注意：

- **这些是单个程序的本地测量，** 不是对整个语言或框架的比较。
- **金融结果是平均值，并非全面胜出。** Crust 在 14 项操作中有 8 项更低，1 项持平。Rootbit 3.5 在其余 5 项上低 0.2 到 1.5 CU，且二进制文件更小。参见 [`BENCHMARK.md`](../../BENCHMARK.md#all-14-finance-operations)。
- **AMM 测试只在一个客户端上运行，** 即 LiteSVM 0.13.1。[0sumTX](https://github.com/0sumTX/rootbit-amm-replay) 将 Rattle 和 Rootbit 的 AMM 适配到该客户端，我们的读数与其一致。Rootbit 的二进制文件更小：2,392 字节对 4,744 字节。

[按池规模的结果](../../benchmarks/draft-amm-802/README.md#results-by-pool-size) · [实时基准测试](https://benchmarks.crust.trade)

## 参与贡献

赏金用于支付独立重放、审查和离线研究。顶部的卡片是实时的。[贡献页面](https://bounty.crust.trade/contribute)显示开放的名额，用 GitHub 登录后还会显示你自己的名额。[BOUNTIES.md](../../BOUNTIES.md) 是本仓库中的副本，[贡献者目录](https://crust.trade/contributors.html)链接到每个人的公开工作。

1. **先询问。** 阅读赏金 issue 上的条款，然后评论说明名额和你的计划。有些名额还要求你为本仓库加星并 fork。等待维护者激活你。激活前开始的工作不计入付款。
2. **提交证据。** 维护者审查后在 issue 上发布接受结果。
3. **领取。** 被接受后，通过[领取页面](https://bounty.crust.trade/claim)或在 X 上私信 @crustlanguage 发送你的收款地址。切勿公开发布钱包地址、密钥或助记词。

被接受意味着获批，而非已付款。合并的 PR 本身并不等于付款，也没有托管。第 3 轮提交截止日期为 **2027-01-06**。

没有赏金也欢迎贡献代码：条款见 [CONTRIBUTING.md](../../CONTRIBUTING.md)。

<a id="crust-launchpad"></a>

## Launchpad

[`examples/launchpad/`](../../examples/launchpad/README.md) 是用 Crust 编写的实验性联合曲线。Z3 表明[已写的 103 条规则中有 103 条](../../examples/launchpad/results/proof.json)在其编译后的字节上成立。**它未经审计，严格禁止用于主网（NO-GO）。** 不要为它注资。[launch.crust.trade](https://launch.crust.trade) 仅限 devnet。

[Beat this curve](https://crust.trade/competition) 是一项基于相同 20,000 笔交易的计算单元公开竞赛（[规则和参赛作品](../../examples/launchpad/CHALLENGE.md)）。@0sumTX 赢得了第 1 轮和第 2 轮。Crust 在第 3 轮领先，其结果已冻结，任何人都可以复现。下一个目标是买入低于 100。

## 部署

prove、compile、check 和 bench 命令在本地运行，从不签名或发送交易。`crust solana` 是例外：它可以创建密钥对、申请测试 SOL，并部署到 EdgeNet、Devnet 或 Mainnet。部署到 Mainnet 需要 `--confirm-mainnet`。原生目标是实验性的且未经审计，不要在其背后投入真实资金。

<a id="ci-workflows"></a>

## 测试

```bash
python3 -m unittest -q
python3 -m unittest discover -s conformance/tests -p 'check_*.py' -q
```

目录结构和可选依赖见 [tests/README.md](../../tests/README.md)，各文件夹的内容见[仓库地图](../repository-map.md)（均为英文）。当相关文件变化时，CI 还会运行[金融回归](https://github.com/Solizardking/Crust/actions/workflows/finance-regression.yml)、[原生性能](https://github.com/Solizardking/Crust/actions/workflows/native-performance.yml)和 [Solana 就绪性](https://github.com/Solizardking/Crust/actions/workflows/solana-readiness.yml)检查。

## 安全与许可

请通过 [SECURITY.md](../../SECURITY.md) 私下报告安全问题。审查者可以从[审计指南](../audit-guide.md)开始（均为英文）。

Copyright © 2026 Solana Clawd。语言和工具以 [Apache 2.0](../../LICENSES/Apache-2.0.txt) 授权。Crust 名称、标志、网站和托管的 Studio 不在此列。[LICENSING.md](../../LICENSING.md) 解释了其中的区分。Crust 独立于 Solana Foundation 和 Solana Labs。

**其他语言：** [English](../../README.md) · [Deutsch](../i18n/README.de.md) · [Español](../i18n/README.es.md) · [Français](../i18n/README.fr.md) · [日本語](../i18n/README.ja.md) · [한국어](../i18n/README.ko.md)。本页为机器翻译，可能落后于英文版本。如有出入，以英文版本为准。
