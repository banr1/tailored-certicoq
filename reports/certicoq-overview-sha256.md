# CertiCoq概要：SHA256実装を例として

## 1. エグゼクティブサマリー

**CertiCoqとは**: Coqで形式検証されたプログラムを、検証済みの変換によって実行可能なCコードに変換するコンパイラ。

**解決する問題**: 「仕様は証明したが、実装にバグがある」という検証ギャップを解消する。

**本質**: 証明と実装の一致を数学的に保証する。

---

## 2. 背景：検証ギャップ問題

### 従来のアプローチとその限界

```
【従来】
  数学的仕様 ──(人間が実装)──> Cコード
      │                          │
   「正しさを証明」          「バグが入る可能性」
```

形式検証では仕様レベルで正しさを証明できるが、実際のコードへの変換は人間が行うため、この段階でバグが混入する可能性がある。これが**検証ギャップ（Verification Gap）**である。

### CertiCoqのアプローチ

```
【CertiCoq】
  Coqプログラム ──(検証済み変換)──> Cコード ──(CompCert)──> アセンブリ
       │                │                         │
   「正しさを証明」  「変換の正しさも証明」    「コンパイルも検証済み」
```

CertiCoqは変換自体をCoqで定義し、その正しさを証明している。CompCertと組み合わせることで、仕様からアセンブリまで検証済みの変換チェーンが実現する。

---

## 3. CertiCoqのアーキテクチャ

### コンパイルパイプライン

```
┌─────────────────┐
│   Gallina       │  Coqの仕様言語
│   (Coq AST)     │
└────────┬────────┘
         │ MetaCoq Reification
         ▼
┌─────────────────┐
│  Template-Coq   │  構文木の内部表現
│      AST        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  LambdaBoxMut   │  相互帰納的表現
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ LambdaBoxLocal  │  De Bruijnインデックス化
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│   LambdaANF     │  管理型正規形（60+ファイル）
│                 │  ・クロージャ変換
│                 │  ・ラムダリフティング
│                 │  ・デッドコード削除
│                 │  ・インライン展開
└────────┬────────┘
         │
         ▼
┌─────────────────┐     ┌─────────────────┐
│    Clight       │     │   WebAssembly   │
│   (C subset)    │     │                 │
└─────────────────┘     └─────────────────┘
```

### 各段階での検証

| 段階 | 検証内容 |
|------|----------|
| LambdaBoxMut → LambdaBoxLocal | 名前解決の正しさ |
| LambdaBoxLocal → LambdaANF | CPS変換のセマンティクス保存 |
| LambdaANF最適化 | 各最適化がプログラムの意味を保存 |
| LambdaANF → Clight | コード生成の正しさ |

**検証の規模**（LambdaANFのみ）:
- 仕様: 約14,500行
- 証明: 約30,500行

---

## 4. SHA256による具体例

### なぜSHA256が良い例か

1. **実用的**: 暗号ハッシュ関数として広く使用
2. **適度な複雑さ**: ビット演算、ループ、定数テーブルを含む
3. **正確性が重要**: 1ビットの誤りも許されない
4. **仕様が明確**: NIST FIPS 180-4で厳密に定義

### 4.1 型安全性の実現

```coq
(* CompCertの32ビット整数型を使用 *)
Require Import compcert.lib.Integers.

(* レジスタ = 8個の32ビット整数のリスト *)
Definition registers := list int.
```

**意義**: CompCertの`Int.int`型は32ビット演算のセマンティクス（オーバーフロー、ビット演算など）が形式的に定義されている。これにより「Cでの動作」がCoqレベルで正確にモデル化される。

### 4.2 仕様の忠実な表現

```coq
(* 初期ハッシュ値: 最初の8つの素数の平方根の小数部分 *)
Definition init_registers : registers :=
  map Int.repr [1779033703; 3144134277; 1013904242; 2773480762;
                1359893119; 2600822924; 528734635; 1541459225].

(* 64個の定数K: 最初の64個の素数の立方根の小数部分 *)
Definition K256 := map Int.repr
  [1116352408; 1899447441; 3049323471; 3921009573; ...].
```

**意義**: NIST仕様の定数がそのままコードになっている。仕様とコードの乖離がない。

### 4.3 基本演算の明確な定義

```coq
(* 選択関数 Ch: if x then y else z（ビット単位） *)
Definition Ch (x y z : int) : int :=
  Int.xor (Int.and x y) (Int.and (Int.not x) z).

(* 多数決関数 Maj: 3つのうち2つ以上が1なら1 *)
Definition Maj (x y z : int) : int :=
  Int.xor (Int.xor (Int.and x z) (Int.and y z)) (Int.and x y).

(* ローテーションとシフト *)
Definition Rotr b x := Int.ror x (Int.repr b).
Definition Shr b x := Int.shru x (Int.repr b).

(* Σ関数（圧縮関数用） *)
Definition Sigma_0 (x : int) : int :=
  Int.xor (Int.xor (Rotr 2 x) (Rotr 13 x)) (Rotr 22 x).

Definition Sigma_1 (x : int) : int :=
  Int.xor (Int.xor (Rotr 6 x) (Rotr 11 x)) (Rotr 25 x).

(* σ関数（メッセージスケジュール用） *)
Definition sigma_0 (x : int) : int :=
  Int.xor (Int.xor (Rotr 7 x) (Rotr 18 x)) (Shr 3 x).

Definition sigma_1 (x : int) : int :=
  Int.xor (Int.xor (Rotr 17 x) (Rotr 19 x)) (Shr 10 x).
```

**意義**: 各演算が独立した定義として明示されており、個別に検証可能。

### 4.4 停止性の証明

```coq
(* メッセージスケジュール: 16ワードから64ワードを生成 *)
Function W (M: Z -> int) (t: Z) {measure Z.to_nat t} : int :=
  if zlt t 16
  then M t
  else Int.add (Int.add (sigma_1 (W M (t-2))) (W M (t-7)))
               (Int.add (sigma_0 (W M (t-15))) (W M (t-16))).
Proof.
  (* 再帰呼び出しの引数が常に減少することを証明 *)
  intros; apply Z2Nat.inj_lt; lia.
  intros; apply Z2Nat.inj_lt; lia.
  intros; apply Z2Nat.inj_lt; lia.
  intros; apply Z2Nat.inj_lt; lia.
Qed.
```

**意義**: Coqでは全ての関数が停止することを保証する必要がある。`Function`コマンドと`{measure ...}`により、再帰関数が必ず停止することを数学的に証明している。

### 4.5 ラウンド関数（SHA256の心臓部）

```coq
Definition rnd_function (x : registers) (k : int) (w : int) : registers :=
  match x with
  | [a; b; c; d; e; f; g; h] =>
      let T1 := Int.add (Int.add (Int.add (Int.add h (Sigma_1 e))
                                          (Ch e f g)) k) w in
      let T2 := Int.add (Sigma_0 a) (Maj a b c) in
      [Int.add T1 T2; a; b; c; Int.add d T1; e; f; g]
  | _ => nil
  end.
```

**データフロー図**:
```
入力:  a    b    c    d    e    f    g    h    (+ 定数k, メッセージw)
       │    │    │    │    │    │    │    │
       │    │    │    │    ▼    ▼    ▼    │
       │    │    │    │   Ch(e,f,g)       │
       │    │    │    │    │              │
       │    │    │    │    ▼              │
       │    │    │    │  Σ₁(e)            │
       │    │    │    │    │              ▼
       │    │    │    │    └──────► + ◄── h
       │    │    │    │            │
       │    │    │    │            ▼
       │    │    │    │      + k + w = T1
       │    │    │    │            │
       ▼    ▼    ▼    │            │
     Σ₀(a)           │            │
       │             │            │
       ▼             │            │
    Maj(a,b,c)       │            │
       │             │            │
       ▼             ▼            │
      T2 ──────────► + ◄─────────┘
                     │
出力: T1+T2  a    b    c   d+T1   e    f    g
        ↓    ↓    ↓    ↓    ↓     ↓    ↓    ↓
        a'   b'   c'   d'   e'    f'   g'   h'
```

### 4.6 全体の構成

```coq
(* 512ビットブロックを64ラウンド処理 *)
Definition hash_block (r: registers) (block: list int) : registers :=
  map2 Int.add r (Round r (nthi block) 63).

(* 全ブロックを順次処理 *)
Function hash_blocks (r: registers) (msg: list int)
         {measure length msg} : registers :=
  match msg with
  | nil => r
  | _ => hash_blocks (hash_block r (firstn 16 msg)) (skipn 16 msg)
  end.
Proof. (* 停止性の証明 *) ... Qed.

(* SHA256メイン関数 *)
Definition SHA_256 (str : list byte) : list byte :=
  intlist_to_bytelist (hash_blocks init_registers (generate_and_pad str)).
```

### 4.7 CertiCoqによるコンパイル

```coq
From CertiCoq.Plugin Require Import CertiCoq.

(* CoqのSHA256をCコードに変換 *)
CertiCoq Compile SHA_256.
```

**出力**: `SHA_256.c` - gccまたはCompCertでコンパイル可能なCコード

---

## 5. 検証の意味

### 何が保証されるのか

| 保証内容 | 説明 |
|----------|------|
| **セマンティクス保存** | CoqプログラムとCコードが同じ結果を返す |
| **型安全性** | 不正なメモリアクセスや型エラーがない |
| **停止性** | 無限ループが発生しない |
| **仕様との一致** | コードが仕様を正確に実装している |

### 何が保証されないのか

| 非保証項目 | 説明 |
|------------|------|
| **仕様自体の正しさ** | SHA256の数学的安全性はCertiCoqの範囲外 |
| **サイドチャネル攻撃** | タイミング攻撃等への耐性は保証しない |
| **ハードウェアの正しさ** | CPUが正しく動作することは仮定 |
| **外部コードとの連携** | FFI経由の外部関数は未検証 |

### 信頼基盤（Trusted Computing Base）

以下の要素は正しいと仮定される：
1. Coqの型理論とカーネル
2. CompCertのCコンパイラ
3. ハードウェア（CPU、メモリ）
4. OSとランタイム

---

## 6. 応用分野と今後

### 適用が期待される分野

| 分野 | 具体例 |
|------|--------|
| **暗号** | ハッシュ関数、暗号プリミティブ |
| **コンパイラ** | 検証済みコンパイラの構築 |
| **OS** | マイクロカーネル、デバイスドライバ |
| **航空宇宙** | フライトコントローラ |
| **医療機器** | ペースメーカー、インスリンポンプ |
| **金融** | 決済システム、スマートコントラクト |

### CertiCoqの現在の状況

- **開発チーム**: Andrew Appel, Matthieu Sozeau他
- **対応Coq**: 8.20
- **バックエンド**: C (Clight), WebAssembly
- **成熟度**: 研究プロジェクトから実用段階へ移行中

### 今後の展望

1. **検証範囲の拡大**: より多くの最適化段階の検証
2. **性能向上**: 生成コードの実行効率改善
3. **ツールチェーン統合**: IDEサポート、デバッグ支援
4. **産業応用**: クリティカルシステムへの実適用

---

## 参考情報

- **リポジトリ**: https://github.com/CertiCoq/certicoq
- **論文**: "CertiCoq: A verified compiler for Coq" (CPP 2017)
- **関連プロジェクト**: CompCert, MetaCoq, VST

---

*本レポートは CertiCoq プロジェクト（/Users/banriyanahama/workspace/tailored-certicoq）の調査に基づく*
