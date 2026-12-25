<h1 align="center">Crust</h1>

<p align="center"><strong>규칙을 검사할 수 있는 Solana 프로그램을 위한 언어.</strong></p>

<p align="center">
  <a href="https://studio.crust.trade/#program=agent_budget"><strong>브라우저에서 해 보기</strong></a>
  · <a href="#quickstart"><strong>빠른 시작</strong></a>
  · <a href="../INDEX.md">문서</a>
  · <a href="#benchmarks">벤치마크</a>
  · <a href="https://bounty.crust.trade/contribute"><strong>기여하기</strong></a>
  · <a href="https://crust.trade">웹사이트</a>
  · <a href="https://x.ai/bot/ndRfSS3Jj4l3F8qHm-5KO"><strong>Grok에서 Crust Bot 사용하기</strong></a>
  · <a href="https://discord.gg/GHHR4vXNk">Discord</a>
  · <a href="https://x.com/crustlanguage">X</a>
</p>

<p align="center">
  <a href="https://bounty.crust.trade/contribute"><img src="https://bounty.crust.trade/api/board.svg" alt="Crust 바운티 실시간 현황: 모집 중, 진행 중, 승인됨, 지급됨 슬롯과 이를 맡은 GitHub 계정. 같은 데이터가 BOUNTIES.md에도 있습니다." width="100%"></a>
</p>

<p align="center">
  <a href="https://github.com/Solizardking/Crust/actions/workflows/preview-check.yml"><img src="https://github.com/Solizardking/Crust/actions/workflows/preview-check.yml/badge.svg" alt="Preview checks"></a>
  <a href="https://github.com/Solizardking/Crust/actions/workflows/x402-settlement.yml"><img src="https://github.com/Solizardking/Crust/actions/workflows/x402-settlement.yml/badge.svg" alt="x402 settlement"></a>
  <a href="https://github.com/Solizardking/Crust/actions/workflows/ctc1-developer-preview.yml"><img src="https://github.com/Solizardking/Crust/actions/workflows/ctc1-developer-preview.yml/badge.svg" alt="CTC1 developer preview"></a>
</p>

프로그램과 그 규칙을 하나의 `.crust` 파일에 작성합니다. Crust는 이를 sBPF v3로 컴파일하고, 컴파일된 바이트에 대해 Z3 솔버로 규칙을 증명합니다. 모든 결과에는 무엇을 검사했고 무엇을 검사하지 않았는지 적힌 영수증이 함께 나옵니다.

> [!IMPORTANT]
> Crust는 개발자 프리뷰입니다. [Apache 2.0](../../LICENSING.md)(영어) 오픈 소스이며 상업적 이용도 가능합니다. 독립적인 감사를 받지 않았으므로 아직 실제 자금을 맡기지 마십시오.

## 동작 확인

AI 에이전트를 위한 지출 한도입니다. [Studio에서 열고](https://studio.crust.trade/#program=agent_budget), 증명한 다음, 깨뜨려 보십시오:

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

`crust program`은 모든 `always`와 `ensure`를 가능한 모든 입력에 대해 증명하거나, 이를 깨뜨리는 입력을 보여 줍니다. 이 코드는 [스타터 프로그램](../../examples/programs/agent_budget.crust)의 일부입니다.

<a id="crust-for-solanasvm-developers"></a>

<a id="quickstart"></a>

## 빠른 시작

Linux 또는 macOS, Python 3.10 이상. 지갑이나 RPC 엔드포인트는 필요 없습니다.

```bash
curl -fsSL https://crust.trade/install.sh | sh
crust new solana-program --out my_program.crust
crust program my_program.crust --out-dir build
```

프로그램, IDL, 증명 영수증을 얻습니다. [`install.sh`](../../install.sh)는 현재 사용자에게만 설치하며 sudo를 사용하지 않습니다. Lean 스펙을 쓰려면 `-s -- --lean`을, 제거하려면 `-s -- --uninstall`을 추가하십시오.

체크아웃에서는 `./crust`를 사용하고 솔버를 직접 설치합니다:

```bash
python3 -m pip install z3-solver==5.5.0
./crust new solana-program --out my_program.crust
./crust program my_program.crust --out-dir build
```

| 다음 단계 | 가이드 |
| --- | --- |
| Solana가 처음인 경우 | [여기서 시작](https://crust.trade/start), [초보자 가이드](../beginners-guide.md), [5분 가이드](../FIVE-MINUTES.md), [쉬운 영어 빠른 시작](../../GETTING_STARTED.md) |
| 다른 체인에서 온 경우 | [알고 있는 체인에서 시작하기](../COMING-FROM.md) |
| 앱을 만드는 경우 | [Python 및 TypeScript SDK](../../sdk/README.md) |
| AI 에이전트와 작업하는 경우 | [런북](../../CRUST.md), [스킬 파일](../../SKILL.md), 또는 `https://crust.trade/mcp`의 MCP 서버 |

## 할 수 있는 일

| 하고 싶은 일 | 명령 | 가이드 |
| --- | --- | --- |
| Solana 프로그램을 작성하고 규칙을 증명 | `crust program` | [프로그램 작성](../write-a-program.md) |
| 작성하기 전에 Lean 4로 설계를 증명 | `crust prove`, `crust verify` | [툴체인](../crust-toolchain.md) |
| C 함수의 버그를 찾거나 배제 | `crust prove-c`, `crust verify-c` | [Crust-C 예제](../../fixtures/crust-c/swap_quote/README.md) |
| 14개의 네이티브 sBPF v3 타깃 중 하나를 빌드 | `crust compile` | [언어와 타깃](../language.md) |
| 컴파일된 `.so`를 검사 | `crust verify-artifact` | [아티팩트 검증](../verify-artifact.md) |
| 컴퓨트 유닛이 어디에 쓰이는지 확인 | `crust cu-report`, `crust bench` | [CU 보고서](../cu-report.md), [bench](../crust-bench.md) |
| IDL 변환 및 클라이언트 생성 | `crust idl-import`, `idl-export`, `client-gen` | [IDL](../anchor-idl.md), [클라이언트](../client-gen.md) |
| Rootbit 프로그램 다루기 | `crust rootbit-compile`, `rootbit-audit` | [Rootbit 브리지](../rootbit-bridge.md) |

`crust program`은 컴파일과 증명을 한 번에 합니다. 다른 명령은 서로 분리되어 있습니다. 스펙을 증명해도 컴파일되지 않으며, `crust compile`은 아무것도 증명하지 않습니다.

<details>
<summary><strong>분리된 워크플로가 서로 맞물리는 방식</strong></summary>

<p align="center">
  <img src="../assets/readme-lanes.svg" alt="세 개의 분리된 워크플로. 모델 증명: 스펙, prove, 영수증, verify. 프로그램 빌드와 검사: 커널, compile, verify-artifact, bench. 클라이언트 생성: ABI 또는 IDL, idl-export, client-gen." width="100%">
  <img src="../assets/readme-hero.svg" alt="usdc_checkout 스펙은 3개 중 3개의 의무가 모델 수준에서 증명되었습니다." width="100%">
</p>

두 번째 그림은 [`usdc_checkout.crust`](../../chains/demos/usdc_checkout.crust)로, 뒤에 프로그램이 없는 스펙이며 Lean이 검사합니다.

</details>

## Crust Model Check

모든 풀 리퀘스트에서 [Crust Model Check](https://github.com/marketplace/actions/crust-model-check)를 실행하십시오. 다음을 `.github/workflows/crust.yml`로 저장하고 `spec`이 여러분의 파일을 가리키게 하십시오:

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

예제는 액션을 특정 커밋에 고정합니다. 성공한 `check`는 `source-check-only`를 보고하며 Lean을 실행하지 않습니다. 액션은 스펙을 컴파일하고 빌드된 프로그램을 증명할 수도 있습니다. 증명을 하려면 `z3-solver`를 설치하고 `require-proved: 'true'`를 설정하십시오. 둘 다 없으면 통과해도 증명이 아닙니다. [액션 가이드](../github-action.md)를 참고하십시오.

**프로젝트에 Crust 코드가 없나요?** `mode: receipt`는 어떤 Solana 저장소에서도 동작합니다. 각 실행이 무엇을 빌드했는지 기록하며 지갑, 키, RPC가 필요 없습니다. [한 단계로 추가하기](../build-receipt.md#add-it-to-your-repository).

<a id="what-is-proved"></a>

## 증명된 것

증명은 그것이 명시한 대상만 다룹니다. 다음은 이 저장소에 있는 증거의 종류와 각각의 한계입니다.

| 증거 | 다루는 것 | 다루지 않는 것 | 예 |
| --- | --- | --- | --- |
| **프로그램 증명** | Z3가 컴파일된 바이트가 소스와 일치하고 작성한 모든 규칙이 모든 입력에 대해 성립함을 보입니다 | 작성하지 않은 규칙, 컴퓨트 유닛, 런타임 | [프로그램 작성](../write-a-program.md#what-is-proved) |
| **모델 증명** | Lean 4가 스펙에 대한 명제를 검사합니다 | 컴파일된 프로그램 | [x402 settlement](../x402-settlement.md): 19개 중 19개 의무 |
| **C 부분집합 증명** | Lean 4가 Crust의 C11 모델에서 C 함수를 검사합니다 | C 컴파일러가 만든 기계어 | [`swap_quote`](../../fixtures/crust-c/swap_quote/README.md): 오버플로 버그를 찾고 수정을 증명 |
| **바이트코드 검사** | Z3가 ELF와 그 스펙이 어긋나는 입력을 찾지 못합니다 | 컴퓨트 유닛, syscall, CPI, 런타임 | Counter, [두 가지 금융 연산](../../verify/receipts/finance-proofs.json), 알 수 없는 opcode |
| **정확한 ELF 증명** | Lean 4가 특정 880바이트 전송 프로그램 하나를 검사합니다 | 로더와 그것이 전제하는 sBPF 규칙 | [CTC1 전송](../crust-token-native.md) |
| **로컬 측정** | 테스트 VM에서 나열된 입력에 대한 컴퓨트 유닛 | 그 밖의 입력, 수수료, 실제 네트워크 동작 | [벤치마크](#benchmarks) |

컴파일러 자체는 검증되지 않았으며, 이 중 어느 것도 보안 감사가 아닙니다.

실제 프로토콜에서 어떻게 보이는지는 [Crust로 본 Solana 프로토콜](../solana-protocols.md)을 읽어 보십시오. Percolator, Raydium, Token-2022, Metaplex를 각 프로토콜의 코드와 나란히 재현합니다.

<a id="native-solana-compute"></a>

<a id="benchmarks"></a>

## 벤치마크

<p align="center">
  <img src="../assets/readme-bench.svg" alt="평균 컴퓨트 유닛, 낮을수록 좋음. 토큰 전송: Crust 95, Pinocchio 127. 금융: Crust 110.4, Rootbit 139.9. 500K 풀 크기의 초안 AMM: Crust 73, Rootbit 121." width="100%">
</p>

승인된 토큰 전송, 모든 금융 케이스, AMM 스왑에 대한 평균 컴퓨트 유닛입니다. 각 행은 자체 테스트 세트를 가진 서로 다른 프로그램이므로 행끼리 비교하지 마십시오.

| 프로그램 | Crust | 비교 대상 | 결과 | 증거 |
| --- | ---: | ---: | --- | --- |
| 토큰 전송 | **95 CU**, 880 B | Pinocchio 0.10.2: 127 CU, 1,688 B | 빌드당 147개 케이스 | [방법](../../benchmarks/ctc1-pinocchio/README.md) |
| 14개 금융 연산 | **110.4 CU**, 9,952 B | Rootbit 3.5: 139.9 CU, **8,392 B** | 평균이 더 낮음. 70,267 낮음, 30,401 같음, 39,332 높음 | [영수증](../../native/receipts/finance-full-14-op-rematch.json) |
| 초안 AMM, 500K~5T 풀 | **73.0~174.0 CU**, 4,744 B | Rootbit v3.5 후보: 121.0~180.2 CU | 771 낮음, 29 같음, 0 높음 | [영수증](../../native/receipts/draft-amm-802.json) |
| 초안 AMM, 동일한 800개 스왑 | **73.0~174.0 CU**, 4,744 B | Rattle v0.4.0: 202.5~293.0 CU, 6,904 B | 800개 스왑 모두에서 더 낮음 | [영수증](../../native/receipts/draft-amm-same-vm.json) |

숫자를 인용하기 전에:

- **이것은 개별 프로그램의 로컬 측정값이며,** 언어나 프레임워크 전체를 비교한 것이 아닙니다.
- **금융 결과는 평균이며 완승이 아닙니다.** Crust는 14개 연산 중 8개에서 더 낮고 1개에서 같습니다. Rootbit 3.5는 나머지 5개에서 0.2~1.5 CU 더 낮고 바이너리도 더 작습니다. [`BENCHMARK.md`](../../BENCHMARK.md#all-14-finance-operations)를 참고하십시오.
- **AMM 테스트는 하나의 클라이언트에서 실행되었습니다,** LiteSVM 0.13.1. [0sumTX](https://github.com/0sumTX/rootbit-amm-replay)가 Rattle과 Rootbit의 AMM을 여기에 맞게 옮겼고, 우리 측정값은 그의 값과 일치합니다. Rootbit의 바이너리가 더 작습니다: 4,744바이트 대비 2,392바이트.

[풀 크기별 결과](../../benchmarks/draft-amm-802/README.md#results-by-pool-size) · [실시간 벤치마크](https://benchmarks.crust.trade)

## 기여하기

바운티는 독립적인 재현, 리뷰, 오프라인 연구에 대가를 지급합니다. 위의 카드는 실시간입니다. [기여 페이지](https://bounty.crust.trade/contribute)는 열린 슬롯과, GitHub로 로그인하면 여러분의 슬롯을 보여 줍니다. [BOUNTIES.md](../../BOUNTIES.md)는 이 저장소의 사본이며, [기여자 디렉터리](https://crust.trade/contributors.html)는 모두의 공개 작업으로 연결됩니다.

1. **먼저 문의하십시오.** 바운티 이슈의 조건을 읽은 뒤 슬롯과 계획을 댓글로 남기십시오. 일부 슬롯은 이 저장소에 별을 주고 포크하도록 요구합니다. 메인테이너가 활성화해 줄 때까지 기다리십시오. 활성화 전에 시작한 작업은 지급 대상이 아닙니다.
2. **증거를 제출하십시오.** 메인테이너가 검토하고 이슈에 승인을 게시합니다.
3. **청구하십시오.** 승인 후 [청구 페이지](https://bounty.crust.trade/claim) 또는 X의 @crustlanguage에 DM으로 지급 주소를 보내십시오. 지갑 주소, 키, 시드 문구를 공개적으로 게시하지 마십시오.

승인은 지급이 아니라 승인을 뜻합니다. 병합된 PR 자체는 지급이 아니며, 에스크로도 없습니다. 3라운드 제출 마감은 **2027-01-06**입니다.

바운티 없이도 코드 기여를 환영합니다. 조건은 [CONTRIBUTING.md](../../CONTRIBUTING.md)에 있습니다.

<a id="crust-launchpad"></a>

## 런치패드

[`examples/launchpad/`](../../examples/launchpad/README.md)는 Crust로 작성한 실험적인 본딩 커브입니다. Z3는 [작성된 규칙 103개 중 103개](../../examples/launchpad/results/proof.json)가 컴파일된 바이트에서 성립함을 보입니다. **감사를 받지 않았으며 메인넷에는 절대 NO-GO입니다.** 자금을 넣지 마십시오. [launch.crust.trade](https://launch.crust.trade)는 devnet 전용입니다.

[Beat this curve](https://crust.trade/competition)는 동일한 20,000건의 거래로 컴퓨트 유닛을 겨루는 공개 대회입니다([규칙과 참가작](../../examples/launchpad/CHALLENGE.md)). @0sumTX가 1, 2라운드에서 우승했습니다. 3라운드는 Crust가 선두이며, 누구나 재현할 수 있도록 결과를 고정해 두었습니다. 다음 목표는 100 미만의 매수입니다.

## 배포

prove, compile, check, bench 명령은 로컬에서 실행되며 트랜잭션에 서명하거나 전송하지 않습니다. `crust solana`는 예외입니다. 키페어를 만들고, 테스트 SOL을 요청하고, EdgeNet, Devnet 또는 Mainnet에 배포할 수 있습니다. Mainnet 배포에는 `--confirm-mainnet`이 필요합니다. 네이티브 타깃은 실험적이고 감사를 받지 않았으므로 실제 자금을 걸지 마십시오.

<a id="ci-workflows"></a>

## 테스트

```bash
python3 -m unittest -q
python3 -m unittest discover -s conformance/tests -p 'check_*.py' -q
```

구성과 선택적 의존성은 [tests/README.md](../../tests/README.md)를, 각 폴더의 내용은 [저장소 지도](../repository-map.md)를 참고하십시오(모두 영어). CI는 관련 파일이 바뀌면 [금융 회귀](https://github.com/Solizardking/Crust/actions/workflows/finance-regression.yml), [네이티브 성능](https://github.com/Solizardking/Crust/actions/workflows/native-performance.yml), [Solana 준비 상태](https://github.com/Solizardking/Crust/actions/workflows/solana-readiness.yml) 검사도 실행합니다.

## 보안과 라이선스

보안 문제는 [SECURITY.md](../../SECURITY.md)를 통해 비공개로 보고하십시오. 리뷰어는 [감사 가이드](../audit-guide.md)부터 시작할 수 있습니다(모두 영어).

Copyright © 2026 Solana Clawd. 언어와 도구는 [Apache 2.0](../../LICENSES/Apache-2.0.txt) 라이선스로 제공됩니다. Crust 이름, 로고, 웹사이트, 호스팅된 Studio는 해당하지 않습니다. [LICENSING.md](../../LICENSING.md)에서 구분을 설명합니다. Crust는 Solana Foundation 및 Solana Labs와 무관합니다.

**다른 언어:** [English](../../README.md) · [Deutsch](../i18n/README.de.md) · [Español](../i18n/README.es.md) · [Français](../i18n/README.fr.md) · [中文](../i18n/README.zh-CN.md) · [日本語](../i18n/README.ja.md). 이 페이지는 기계 번역이며 영어판보다 뒤처질 수 있습니다. 내용이 다르면 영어판이 우선합니다.
