# セクション構成定義

> HARUTASの楽天LP構成モックHTMLの「17セクション」HTML構造テンプレ全集
> 依存ファイル：`01_colors.md`（背景・文字色）/ `02_typography.md`（級数・コンテナ幅）/ `03_cta.md`（CTAブロック）
> 用途：このテンプレを上から順に積めば、楽天LPの構成モックHTMLが完成する

---

## 0. 前提とゴール

- 画像は後工程でデザイナーが作成する。HTML内では**画像プレースホルダー（灰色枠）**で代替する
- このファイルが定義するのは「構成・順序・各セクションの中身・画像指示」
- コピー本文は仮テキストでよいが、構成と訴求の型は本ファイルの通りに守る
- PCは実効幅720px（コンテナ800px − 左右パディング40px）、SPは画像549px基準

---

## 1. 画像プレースホルダー標準記法（最重要・全セクション共通）

画像が入る箇所はすべてこの形式で書く。書き込む情報は **①推奨サイズ ②重ねるコピー** の2点。

```html
<!-- 画像プレースホルダー標準形（PC） -->
<div style="width:720px; height:400px; background:#E8E8E8;
            display:flex; flex-direction:column; align-items:center;
            justify-content:center; color:#888; font-size:14px;
            border:1px dashed #BBB; box-sizing:border-box; text-align:center;">
  <span>【画像】推奨サイズ 720×400px</span>
  <span style="margin-top:8px;">重ねるコピー：「最大60%OFF、その理由は中間コストゼロ」</span>
</div>
```

### 記法ルール
- 幅：PCは原則 `720px`（実効幅いっぱい）。SPは原則 `549px`
- 高さ：セクションごとに指定（下の各テンプレに記載）
- 重ねるコピーが無い装飾・商品単体写真は **`重ねるコピー：なし`** と明記する
- 枠の色（#E8E8E8）・破線（#BBB）・文字色（#888）は変えない（「ここは画像」と一目で分かる状態を保つ）
- **CTAボタンは画像化しない**（`03_cta.md` 準拠。HTMLテキストボタンで作る）

---

## 2. セクション全体構成（必須順序）

| # | セクション | 背景色（`01`準拠） | CTA |
|---|-----------|------------------|-----|
| ① | メインビジュアル＋キャッチコピー | #FFFFFF or 写真 | |
| ② | 信頼バッジ（受賞・レビュー・実績） | #FBF6EF | |
| ③ | **CTA①** | #FFFFFF | ● |
| ④ | POINT 1：商品品質＋他社比較表 | #FFFFFF | |
| ⑤ | **CTA②** | #FBF6EF | ● |
| ⑥ | POINT 2：価格訴求（最大60%OFF・中間コスト0） | #FBF6EF | |
| ⑦ | **CTA③** | #FFFFFF | ● |
| ⑧ | POINT 3：サポート訴求（LINE・CG図面・施工業者紹介） | #FFFFFF | |
| ⑨ | HARUTASの充実サービス一覧 | #F5F0E8 | |
| ⑩ | **CTA④** | #FBF6EF | ● |
| ⑪ | 受賞・ランキング・レビュー実績 | ゴールドグラデ | |
| ⑫ | お客様の声（施工事例写真＋レビュー文） | #2B2B2B（ダーク） | |
| ⑬ | 商品詳細（スペック・寸法図） | #FFFFFF | |
| ⑭ | カラー・取手・カウンター選択肢 | #FFFFFF | |
| ⑮ | 保証説明 | #FBF6EF | |
| ⑯ | ご注文の流れ・注意事項 | #FBF6EF | |
| ⑰ | **CTA⑤（最終）** | #FFFFFF | ● |

> 順序は固定。CTAは5回（③⑤⑦⑩⑰）で `03_cta.md` の必須数を満たす。
> 分離モデルの説明は⑯（注文の流れ・注意事項）で必ず行う（後述）。

---

## 3. 各セクションHTMLテンプレ（PC・実効幅720px）

> 全セクション共通の外枠：`<section style="padding:48px 40px; box-sizing:border-box;">`
> 背景色は上の表に従って `background:` を差し替える。

### ① メインビジュアル＋キャッチコピー

```html
<section style="padding:0; background:#FFFFFF;">
  <div style="width:720px; height:480px; background:#E8E8E8; margin:0 auto;
              display:flex; flex-direction:column; align-items:center;
              justify-content:center; color:#888; font-size:14px;
              border:1px dashed #BBB; box-sizing:border-box; text-align:center;">
    <span>【画像】推奨サイズ 720×480px</span>
    <span style="margin-top:8px;">重ねるコピー：「キッチンの主役を、納得の価格で。」（メインキャッチ）</span>
  </div>
</section>
```

### ② 信頼バッジ（受賞・レビュー・実績）

```html
<section style="padding:40px; background:#FBF6EF; text-align:center;">
  <p style="font-size:20px; font-weight:700; color:#1A1A1A;
            letter-spacing:0.04em; margin:0 0 24px;">
    多くのお客様に選ばれています
  </p>
  <div style="display:flex; justify-content:center; gap:24px;">
    <!-- バッジ3点：受賞 / レビュー / 販売実績 -->
    <div style="width:210px; height:180px; background:#E8E8E8;
                display:flex; flex-direction:column; align-items:center;
                justify-content:center; color:#888; font-size:13px;
                border:1px dashed #BBB; text-align:center;">
      <span>【画像】210×180px</span>
      <span style="margin-top:6px;">重ねるコピー：「楽天 Shop of the Year 2025」</span>
    </div>
    <div style="width:210px; height:180px; background:#E8E8E8;
                display:flex; flex-direction:column; align-items:center;
                justify-content:center; color:#888; font-size:13px;
                border:1px dashed #BBB; text-align:center;">
      <span>【画像】210×180px</span>
      <span style="margin-top:6px;">重ねるコピー：「レビュー平均 4.82」</span>
    </div>
    <div style="width:210px; height:180px; background:#E8E8E8;
                display:flex; flex-direction:column; align-items:center;
                justify-content:center; color:#888; font-size:13px;
                border:1px dashed #BBB; text-align:center;">
      <span>【画像】210×180px</span>
      <span style="margin-top:6px;">重ねるコピー：「累計30,000セット出荷」</span>
    </div>
  </div>
</section>
```

### ③ CTA①（`03_cta.md` 準拠）

```html
<section style="background:#FFFFFF;">
  <div style="text-align:center; padding:40px;">
    <p style="font-size:18px; font-weight:700; line-height:1.6; color:#333333; margin:0 0 20px;">
      まずは無料で、あなたのお家にぴったりの総額を確認しませんか？
    </p>
    <a href="#cta" style="display:inline-block; width:420px; padding:20px 0;
       font-size:20px; font-weight:700; color:#FFFFFF; background:#E8621A;
       border-radius:6px; text-decoration:none; box-sizing:border-box;">
      無料 お試し見積はこちら ▶
    </a>
  </div>
</section>
```

### ④ POINT 1：商品品質＋他社比較表

```html
<section style="padding:48px 40px; background:#FFFFFF;">
  <p style="font-size:16px; font-weight:700; color:#E8621A; letter-spacing:0.08em; margin:0 0 8px;">
    POINT 1
  </p>
  <h2 style="font-size:26px; font-weight:700; line-height:1.6;
             letter-spacing:0.04em; color:#1A1A1A; margin:0 0 24px;">
    確かな品質。だから、長く使える。
  </h2>
  <div style="width:720px; height:380px; background:#E8E8E8;
              display:flex; flex-direction:column; align-items:center;
              justify-content:center; color:#888; font-size:14px;
              border:1px dashed #BBB; box-sizing:border-box; text-align:center;">
    <span>【画像】720×380px</span>
    <span style="margin-top:8px;">重ねるコピー：「LIXIL最上級レール／1万回耐久テスト クリア」</span>
  </div>

  <!-- 他社比較表（表はHTMLで作る。画像化しない） -->
  <table style="width:100%; border-collapse:collapse; margin-top:32px; font-size:15px; color:#333;">
    <thead>
      <tr style="background:#FBF6EF;">
        <th style="border:1px solid #E0D8CE; padding:12px;">比較項目</th>
        <th style="border:2px solid #E8621A; padding:12px; color:#E8621A;">HARUTAS</th>
        <th style="border:1px solid #E0D8CE; padding:12px;">市販品</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td style="border:1px solid #E0D8CE; padding:12px;">レール</td>
        <td style="border:2px solid #E8621A; padding:12px; text-align:center;">LIXIL最上級</td>
        <td style="border:1px solid #E0D8CE; padding:12px; text-align:center;">標準品</td>
      </tr>
      <!-- 行を必要に応じて追加。競合の実名は出さず「市販品」と表記する -->
    </tbody>
  </table>
</section>
```

> ⚠️ 比較表で**競合の実名（IKEA・ニトリ等）は記載しない**。必ず「市販品」と表記する。
> 表はHTMLで作り、画像化しない（テキストとして正確性を担保するため）。

### ⑤ CTA②

```html
<section style="background:#FBF6EF;">
  <div style="text-align:center; padding:40px;">
    <p style="font-size:18px; font-weight:700; line-height:1.6; color:#333333; margin:0 0 20px;">
      この品質を、いくらで取り付けられるか。無料で見積もりできます。
    </p>
    <a href="#cta" style="display:inline-block; width:420px; padding:20px 0;
       font-size:20px; font-weight:700; color:#FFFFFF; background:#E8621A;
       border-radius:6px; text-decoration:none; box-sizing:border-box;">
      無料 お試し見積はこちら ▶
    </a>
  </div>
</section>
```

### ⑥ POINT 2：価格訴求

```html
<section style="padding:48px 40px; background:#FBF6EF;">
  <p style="font-size:16px; font-weight:700; color:#E8621A; letter-spacing:0.08em; margin:0 0 8px;">
    POINT 2
  </p>
  <h2 style="font-size:26px; font-weight:700; line-height:1.6;
             letter-spacing:0.04em; color:#1A1A1A; margin:0 0 24px;">
    最大<span style="color:#E8621A; font-size:32px;">60%</span>OFFを実現する理由。
  </h2>
  <p style="font-size:16px; line-height:1.9; color:#333; margin:0 0 24px;">
    メーカーから直接お届けすることで、中間コストをかけずにご提供します。
  </p>
  <div style="width:720px; height:360px; background:#E8E8E8;
              display:flex; flex-direction:column; align-items:center;
              justify-content:center; color:#888; font-size:14px;
              border:1px dashed #BBB; box-sizing:border-box; text-align:center;">
    <span>【画像】720×360px</span>
    <span style="margin-top:8px;">重ねるコピー：「中間コスト0 → 最大60%OFF」（コスト構造の図解）</span>
  </div>
</section>
```

### ⑦ CTA③

```html
<section style="background:#FFFFFF;">
  <div style="text-align:center; padding:40px;">
    <p style="font-size:18px; font-weight:700; line-height:1.6; color:#333333; margin:0 0 20px;">
      気になるお値段、まずは無料見積もりでご確認ください。
    </p>
    <a href="#cta" style="display:inline-block; width:420px; padding:20px 0;
       font-size:20px; font-weight:700; color:#FFFFFF; background:#E8621A;
       border-radius:6px; text-decoration:none; box-sizing:border-box;">
      無料 お試し見積はこちら ▶
    </a>
  </div>
</section>
```

### ⑧ POINT 3：サポート訴求

```html
<section style="padding:48px 40px; background:#FFFFFF;">
  <p style="font-size:16px; font-weight:700; color:#E8621A; letter-spacing:0.08em; margin:0 0 8px;">
    POINT 3
  </p>
  <h2 style="font-size:26px; font-weight:700; line-height:1.6;
             letter-spacing:0.04em; color:#1A1A1A; margin:0 0 24px;">
    はじめてでも、安心。手厚いサポート。
  </h2>
  <div style="display:flex; gap:20px;">
    <!-- LINE相談 / CG図面無料 / 施工業者無料紹介 の3点 -->
    <div style="width:226px; height:240px; background:#E8E8E8;
                display:flex; flex-direction:column; align-items:center;
                justify-content:center; color:#888; font-size:13px;
                border:1px dashed #BBB; text-align:center;">
      <span>【画像】226×240px</span>
      <span style="margin-top:6px;">重ねるコピー：「LINEで無料相談」</span>
    </div>
    <div style="width:226px; height:240px; background:#E8E8E8;
                display:flex; flex-direction:column; align-items:center;
                justify-content:center; color:#888; font-size:13px;
                border:1px dashed #BBB; text-align:center;">
      <span>【画像】226×240px</span>
      <span style="margin-top:6px;">重ねるコピー：「CG完成図面 無料作成」</span>
    </div>
    <div style="width:226px; height:240px; background:#E8E8E8;
                display:flex; flex-direction:column; align-items:center;
                justify-content:center; color:#888; font-size:13px;
                border:1px dashed #BBB; text-align:center;">
      <span>【画像】226×240px</span>
      <span style="margin-top:6px;">重ねるコピー：「施工業者を無料でご紹介」</span>
    </div>
  </div>
</section>
```

### ⑨ HARUTASの充実サービス一覧

```html
<section style="padding:48px 40px; background:#F5F0E8;">
  <h2 style="font-size:26px; font-weight:700; line-height:1.6; text-align:center;
             letter-spacing:0.04em; color:#1A1A1A; margin:0 0 24px;">
    HARUTASが選ばれる、充実のサービス
  </h2>
  <div style="width:720px; height:300px; background:#E8E8E8; margin:0 auto;
              display:flex; flex-direction:column; align-items:center;
              justify-content:center; color:#888; font-size:14px;
              border:1px dashed #BBB; box-sizing:border-box; text-align:center;">
    <span>【画像】720×300px</span>
    <span style="margin-top:8px;">重ねるコピー：なし（サービスアイコン一覧。文字はデザイナー側で配置）</span>
  </div>
</section>
```

### ⑩ CTA④

```html
<section style="background:#FBF6EF;">
  <div style="text-align:center; padding:40px;">
    <p style="font-size:18px; font-weight:700; line-height:1.6; color:#333333; margin:0 0 20px;">
      選び方に迷ったら、LINEでお気軽にご相談ください。
    </p>
    <a href="#cta-line" style="display:inline-block; width:420px; padding:20px 0;
       font-size:20px; font-weight:700; color:#FFFFFF; background:#E8621A;
       border-radius:6px; text-decoration:none; box-sizing:border-box;">
      LINEで気軽に相談する ▶
    </a>
  </div>
</section>
```

### ⑪ 受賞・ランキング・レビュー実績（ゴールドグラデ背景）

```html
<section style="padding:48px 40px;
         background:linear-gradient(135deg,#2B1A00,#8B6E1A); text-align:center;">
  <h2 style="font-size:26px; font-weight:700; line-height:1.6;
             letter-spacing:0.04em; color:#FFFFFF; margin:0 0 24px;">
    数字で見る、HARUTASの実績
  </h2>
  <div style="width:720px; height:320px; background:#E8E8E8; margin:0 auto;
              display:flex; flex-direction:column; align-items:center;
              justify-content:center; color:#888; font-size:14px;
              border:1px dashed #BBB; box-sizing:border-box; text-align:center;">
    <span>【画像】720×320px</span>
    <span style="margin-top:8px;">重ねるコピー：「楽天ランキング1位／受賞バッジ」（ゴールド基調）</span>
  </div>
</section>
```

### ⑫ お客様の声（ダーク背景・白文字）

```html
<section style="padding:48px 40px; background:#2B2B2B;">
  <h2 style="font-size:26px; font-weight:700; line-height:1.6; text-align:center;
             letter-spacing:0.04em; color:#FFFFFF; margin:0 0 24px;">
    お客様の声
  </h2>
  <!-- 施工事例写真＋レビュー文。写真は画像、レビュー文はHTMLテキスト -->
  <div style="width:720px; height:360px; background:#E8E8E8; margin:0 auto 20px;
              display:flex; flex-direction:column; align-items:center;
              justify-content:center; color:#888; font-size:14px;
              border:1px dashed #BBB; box-sizing:border-box; text-align:center;">
    <span>【画像】720×360px</span>
    <span style="margin-top:8px;">重ねるコピー：なし（施工事例 ビフォーアフター写真）</span>
  </div>
  <p style="font-size:16px; line-height:1.9; color:#CCCCCC; text-align:center; margin:0;">
    「想像以上の仕上がりで、価格も大満足でした」（30代・リフォーム）
  </p>
</section>
```

### ⑬ 商品詳細（スペック・寸法図）

```html
<section style="padding:48px 40px; background:#FFFFFF;">
  <h2 style="font-size:26px; font-weight:700; line-height:1.6;
             letter-spacing:0.04em; color:#1A1A1A; margin:0 0 24px;">
    商品詳細・サイズ
  </h2>
  <div style="width:720px; height:420px; background:#E8E8E8;
              display:flex; flex-direction:column; align-items:center;
              justify-content:center; color:#888; font-size:14px;
              border:1px dashed #BBB; box-sizing:border-box; text-align:center;">
    <span>【画像】720×420px</span>
    <span style="margin-top:8px;">重ねるコピー：なし（寸法図・スペック表。数値はカタログ準拠）</span>
  </div>
  <!-- スペック表はHTMLで作ることも可。数値はメーカーカタログに必ず準拠 -->
</section>
```

> ⚠️ スペック数値は**メーカー公式カタログに必ず準拠**。推測値を書かない。

### ⑭ カラー・取手・カウンター選択肢

```html
<section style="padding:48px 40px; background:#FFFFFF;">
  <h2 style="font-size:26px; font-weight:700; line-height:1.6;
             letter-spacing:0.04em; color:#1A1A1A; margin:0 0 24px;">
    豊富なカスタマイズ
  </h2>
  <div style="width:720px; height:400px; background:#E8E8E8;
              display:flex; flex-direction:column; align-items:center;
              justify-content:center; color:#888; font-size:14px;
              border:1px dashed #BBB; box-sizing:border-box; text-align:center;">
    <span>【画像】720×400px</span>
    <span style="margin-top:8px;">重ねるコピー：「40色／11取手／17カウンター／15cm単位設計」</span>
  </div>
</section>
```

### ⑮ 保証説明

```html
<section style="padding:48px 40px; background:#FBF6EF;">
  <h2 style="font-size:26px; font-weight:700; line-height:1.6;
             letter-spacing:0.04em; color:#1A1A1A; margin:0 0 24px;">
    安心の保証
  </h2>
  <div style="border:2px solid #B8952A; border-radius:8px; padding:32px; background:#FFFFFF;">
    <p style="font-size:18px; font-weight:700; color:#8B6E1A; margin:0 0 12px;">
      メーカー保証2年＋LIXIL登録で最大3年
    </p>
    <p style="font-size:16px; line-height:1.9; color:#333; margin:0;">
      ご購入後の登録手続きで、保証期間を延長いただけます。
    </p>
  </div>
</section>
```

### ⑯ ご注文の流れ・注意事項（分離モデルの説明はここで必ず行う）

```html
<section style="padding:48px 40px; background:#FBF6EF;">
  <h2 style="font-size:26px; font-weight:700; line-height:1.6;
             letter-spacing:0.04em; color:#1A1A1A; margin:0 0 24px;">
    ご注文の流れ
  </h2>
  <div style="width:720px; height:280px; background:#E8E8E8; margin:0 auto 28px;
              display:flex; flex-direction:column; align-items:center;
              justify-content:center; color:#888; font-size:14px;
              border:1px dashed #BBB; box-sizing:border-box; text-align:center;">
    <span>【画像】720×280px</span>
    <span style="margin-top:8px;">重ねるコピー：「見積 → ご注文 → お届け → 施工」（フロー図）</span>
  </div>

  <!-- 分離モデルの説明（必須・正確に） -->
  <div style="border:1px solid #E0D8CE; border-radius:8px; padding:24px; background:#FFFFFF;">
    <p style="font-size:17px; font-weight:700; color:#1A1A1A; margin:0 0 12px;">
      サービス範囲について
    </p>
    <p style="font-size:15px; line-height:1.9; color:#333; margin:0;">
      ・<strong>商品販売</strong>：当店が直接承ります（商品代＋送料）。<br>
      ・<strong>施工（取付・交換）</strong>：当店が施工業者を手配いたします（施工費は別途）。<br>
      ・<strong>建築・リフォーム工事（配管移設・壁面造作など）</strong>：当店では対応しておりません。お客様にて別途ご手配をお願いいたします。
    </p>
  </div>
</section>
```

> ⚠️ **最重要**：⑯では「商品販売／施工/建築・リフォーム工事」の3区分を必ず正確に記載する。
> この3つの混同は重大トラブルの原因。曖昧な表現にしない。

### ⑰ CTA⑤（最終）

```html
<section style="background:#FFFFFF;">
  <div style="text-align:center; padding:48px 40px;">
    <p style="font-size:18px; font-weight:700; line-height:1.6; color:#333333; margin:0 0 20px;">
      ご検討中の商品で、無料お見積もりを承ります。
    </p>
    <a href="#cta" style="display:inline-block; width:420px; padding:20px 0;
       font-size:20px; font-weight:700; color:#FFFFFF; background:#E8621A;
       border-radius:6px; text-decoration:none; box-sizing:border-box;">
      無料 お試し見積はこちら ▶
    </a>
  </div>
</section>
```

---

## 4. SP版の差分ルール

SPは同じ順序・同じ訴求で、以下だけ変える。

| 項目 | PC | SP |
|------|-----|-----|
| コンテナ幅 | 800px | 628px |
| 画像幅 | 720px | 549px |
| セクション左右padding | 40px | 40px（実効幅549px） |
| 横並び（バッジ・3カラム） | 横並び | **縦積み**にする |
| CTAボタン幅 | 420px | 100% |
| 文字級数 | `02`のPC列 | `02`のSP列 |

> SPで横並びの3カラム（②⑧など）は、`flex-direction:column` で縦積みに変える。
> 各画像プレースホルダーは `width:549px` に置き換える。

---

## 5. やること ✅ / やってはいけないこと ❌

### やること ✅
- 17セクションを必ずこの順序で積む
- CTAは③⑤⑦⑩⑰の5箇所に置く（`03_cta.md` 準拠）
- 画像は標準プレースホルダー記法（推奨サイズ＋重ねるコピー）で書く
- 比較表・スペック表・分離モデル説明はHTMLテキストで作る（画像化しない）
- 背景色は`01_colors.md`のセクション別指定に従い、白とクリームを交互にする
- ⑯で分離モデルの3区分を正確に記載する

### やってはいけないこと ❌
- セクションの順序を入れ替える／必須セクションを省く
- 比較表に競合の実名（IKEA・ニトリ等）を書く（必ず「市販品」）
- スペック数値を推測で書く（カタログ準拠を厳守）
- CTAを画像プレースホルダーにする（HTMLボタンで作る）
- 「施工」と「建築・リフォーム工事」を混同した表現を書く
- 価格の掛率・仕入価格・利益率に類する情報を記載する（出力禁止情報）

---

*次のファイル：`05_copy.md`（HARUTASトンマナ・キャッチコピー作法・禁止表現）*
