## 「Code scanning results」と「通常のGitHub Actionsジョブ」が重複して見える理由（方針：両方残す）

本リポジトリでは、一部のツールが **2つの経路**で実行されます。

1. **通常の GitHub Actions ジョブ（CI）**
2. **GitHub Advanced Security の Code Scanning（SARIF 集約）**

そのため、Checks 画面では同じツール名が **二重に見える**ことがあります。
ただしこれは「無意味な重複」ではなく、目的が異なるため現時点では両方を残しています。

---

### 1) 通常の GitHub Actions ジョブ（CI 側）

例：

* `Hadolint / Run hadolint scanning`
* `Semgrep / Scan`
* `Trivy / Build and scan`
* `Scorecard supply-chain security / Scorecard analysis`
* `CodeQL / Analyze (ruby|javascript-typescript|actions)`

**目的：PR時点での即時フィードバック（品質ゲート）**

* 実行ログが Actions に残り、失敗時に原因を追いやすい
* exit code により CI を fail させ、マージを止められる
* 「このPRの内容が今すぐ安全/健全か」を短いループで確認する

---

### 2) Code scanning results（Code Scanning 側）

例：

* `Code scanning results / Hadolint`
* `Code scanning results / semgrep`
* `Code scanning results / Trivy`
* `Code scanning results / Scorecard`
* `Code scanning results / CodeQL`

**目的：Security ダッシュボードへの集約・履歴管理（長期運用）**

* Security → Code scanning に結果が統合される（ツール横断で見やすい）
* アラートの履歴が残り、長期的な状態管理に向く
* PR差分に対して「新規アラートが出たか」を追跡できる

---

## なぜ両方残しているか（現時点の判断）

* **CI（通常ジョブ）**：即時に失敗させ、開発の手戻りを最小化するため
* **Code Scanning**：セキュリティ観点の可視化・履歴管理を残すため

特に Semgrep / Trivy / Hadolint / Scorecard / CodeQL は、
「CIのゲートとしての役割」と「Security上の集約・監査的役割」が分かれるため、
現段階（個人開発・小規模運用）では **可読性と安全性を優先して二重運用**しています。

---

## 将来の整理方針（必要になったら）

実行時間や運用負荷が問題になった場合は、以下のいずれかで整理します。

* **A案：Code Scanning に統一**
  CI側の同等ジョブを減らし、Security ダッシュボード中心で管理する。

* **B案：CI に統一**
  「PRで落ちればOK」に寄せ、Code Scanning 側の連携を最小化する。

どちらを採るかは、運用規模・実行時間・欲しい可視化（Securityでの履歴管理が必要か）で判断します。
