# FX MASTER PRO - 完全版プロジェクトドキュメント

![FX MASTER PRO](https://www.genspark.ai/api/files/s/YaIMrfhG)

## 🎯 プロジェクト概要

**FX MASTER PRO**は、FX（外国為替証拠金取引）学習者向けの包括的なウェブ学習プラットフォームです。初心者からプロトレーダーを目指す方まで、FX取引に必要な全ての知識を体系的に学習できます。

---

## ✨ 主要機能

### 🏠 ホームページ（index.html）
- **パーティクルアニメーション背景**（Canvas描画、金・銀80個の粒子）
- **学習進捗ダッシュボード**（LocalStorage連動、4カテゴリの進捗表示）
- **7ステップ学習ロードマップ**（完了状態を視覚化）
- **8つのナビゲーションカード**（各ページへの直接リンク）
- **本日のFX豆知識**（曜日ごとに変わる7パターン）

### 📖 読解編（reading.html）
- **Duolingo風インタラクティブチュートリアル**
- **15問の問題**（UNIT 1: ローソク足5問、UNIT 2: ダウ理論5問、UNIT 3: チャートパターン5問）
- **選択肢シャッフル機能**（毎回異なる順序）
- **キャラクター「FXサブロウ先生」**による会話形式解説
- **ランク評価システム**（S/A/B/C/Dランク、150点満点）
- **正解・不正解フィードバック**（アニメーション付き）
- **YouTube動画リンク**（関連動画への誘導）
- **進捗保存**（LocalStorage）

### 📚 用語集（glossary.html）
- **60語の FX用語を完全網羅**
- **6カテゴリ分類**（基本15語、注文10語、チャート15語、インジケーター10語、経済指標10語）
- **リアルタイム検索機能**
- **カテゴリフィルター**
- **学習済みチェック機能**（LocalStorage保存）
- **進捗バー表示**（X/60語）

### 🖥️ MT4/MT5完全ガイド（mt4-guide.html）
- **画面レイアウト図**（ASCII + 実画像）
- **ナビゲーター表示方法**（Ctrl+N）
- **ターミナル表示方法**（Ctrl+T）
- **注文の出し方**（成行・指値・逆指値）
- **MT4とMT5の比較表**
- **テンプレート保存・読込方法**

### 🔧 ツール解説（mt4-tools.html）
- **主要インジケーター設定値**（MA、RSI、MACD、ボリンジャーバンド）
- **描画ツールの使い方**（水平線、トレンドライン、フィボナッチ）
- **チャートカスタマイズ方法**
- **EA（エキスパートアドバイザー）基本**
- **アラート設定方法**

### ✏️ 実践問題集（quiz.html）
- **21問の問題**（4択10問 + Canvas描画11問）
- **選択肢シャッフル機能**（正解がランダム位置）
- **描画問題**（トレンドライン、サポレジ、フィボナッチ等）
- **動画解説リンク**
- **進捗保存**（LocalStorage）

### 🎥 動画教材（videos.html）
- **SABAI SABAI FX 厳選12本**
- **3章構成**（Level 1〜3）
- **視聴進捗管理**（LocalStorage、視聴済みカウント）
- **YouTubeサムネイル画像**
- **視聴済みボタン**（金色ボーダー表示）
- **学べることタグバッジ**

### 📰 為替ニュース（news.html）
- **2026年2月最新ニュース6本**
- **FX学習ポイント付き**
- **タグ分類**（USD/JPY、金融政策等）
- **読みやすいカードレイアウト**

### 📋 チートシート早見表（cheatsheet.html）
- **8セクション構成**
  1. ローソク足クイックリファレンス（Canvas描画10種）
  2. インジケーター一覧表（8種）
  3. ダウ理論早見表（Canvas図解）
  4. チャートパターン早見表（8パターン）
  5. 経済指標重要度一覧（★評価付き）
  6. リスク管理チェックリスト（8項目）
  7. MT4ショートカットキー一覧（10個）
  8. フィボナッチ比率・キリ番
- **PDF保存機能**（window.print()）
- **印刷最適化**（@media print）

---

## 🎨 デザイン仕様

### カラーパレット
```css
:root {
  --bg-primary: #0a0a0a;      /* メイン背景 */
  --bg-secondary: #111111;     /* セカンダリ背景 */
  --bg-card: #1a1a1a;          /* カード背景 */
  --color-silver: #c0c0c0;     /* シルバー（テキスト） */
  --color-gold: #FFD700;        /* ゴールド（アクセント） */
  --color-green: #00FF88;       /* グリーン（成功） */
  --color-red: #FF4444;         /* レッド（エラー） */
  --color-blue: #00BFFF;        /* ブルー（情報） */
  --glow-gold: 0 0 20px rgba(255, 215, 0, 0.4); /* ゴールドグロー */
}
```

### フォント
- **Noto Sans JP**（Google Fonts）
- ウェイト: 300, 400, 500, 700, 900

### アニメーション
- fadeIn, fadeInUp, pulse, shake, glow
- rotate（ヒーロー背景）
- fall（紙吹雪エフェクト）

---

## 📁 ファイル構造

```
FX-MASTER-PRO/
├── index.html                 # ホームページ（28.2KB）
├── reading.html               # 読解編（26.3KB）
├── glossary.html              # 用語集（18.6KB）
├── mt4-guide.html             # MT4/5ガイド
├── mt4-tools.html             # ツール解説
├── quiz.html                  # 実践問題集（既存21問）
├── videos.html                # 動画教材（29.1KB）
├── news.html                  # 為替ニュース
├── cheatsheet.html            # チートシート（34.4KB）
└── README.md                  # このファイル
```

---

## 💾 データ管理（LocalStorage）

### 保存キー一覧
```javascript
// 読解編
'fxmaster_reading_score'         // スコア（0〜150点）

// 用語集
'fxmaster_glossary_learned'      // 学習済み用語の配列

// クイズ
'fxmaster_quiz_score'            // 正解数（0〜21問）

// 動画
'fxmaster_watched_videos'        // 視聴済み動画IDの配列

// チートシート
'fxmaster_checklist'             // チェックリスト状態の配列
```

### データ構造例
```javascript
// 用語集
localStorage.setItem('fxmaster_glossary_learned', JSON.stringify(['スプレッド', 'ピップス', 'ロット']));

// 動画
localStorage.setItem('fxmaster_watched_videos', JSON.stringify(['72wBEMEyhmg', 'SBI4l38L4Z0']));

// チェックリスト
localStorage.setItem('fxmaster_checklist', JSON.stringify([true, false, true, false, false, false, false, false]));
```

---

## 🚀 主要機能詳細

### 1. パーティクルアニメーション（index.html）
```javascript
// Canvas描画で80個の粒子が上昇
// 金色（#FFD700）とシルバー（#c0c0c0）がランダムに配置
// 画面上部に到達すると画面下から再出現
```

### 2. シャッフル機能（reading.html, quiz.html）
```javascript
function shuffleArray(arr) {
    const shuffled = [...arr];
    for (let i = shuffled.length - 1; i > 0; i--) {
        const j = Math.floor(Math.random() * (i + 1));
        [shuffled[i], shuffled[j]] = [shuffled[j], shuffled[i]];
    }
    return shuffled;
}

// correctText で正解を管理（シャッフル後も正解判定可能）
const correctIndex = shuffledChoices.indexOf(question.correctText);
```

### 3. Canvas描画（cheatsheet.html）
- **ローソク足10種類を自動描画**
- **ダウ理論図解（上昇・下降トレンド）**
- 実体・ヒゲ・ラベル（HH/HL/LH/LL）をプログラムで生成

---

## 📊 学習コンテンツ一覧

### 読解編（15問）
- UNIT 1: ローソク足の基本（5問）
- UNIT 2: ダウ理論（5問）
- UNIT 3: チャートパターン（5問）

### 用語集（60語）
- 基本用語（15語）
- 注文用語（10語）
- チャート・テクニカル（15語）
- インジケーター（10語）
- 経済指標（10語）

### 動画教材（12本）
- 第1章: チャートの基礎（4本）
- 第2章: テクニカル分析応用（4本）
- 第3章: 実践・手法（4本）

### クイズ（21問）
- 4択問題（10問）
- Canvas描画問題（11問）

---

## 🎯 学習ロードマップ

```
STEP 1: 用語集（基礎知識習得）
  ↓
STEP 2: 読解編（チャート読解力）
  ↓
STEP 3: MT4/5ガイド（ツール習得）
  ↓
STEP 4: ツール解説（インジケーター）
  ↓
STEP 5: 実践問題集（スキルチェック）
  ↓
STEP 6: 動画教材（深い理解）
  ↓
STEP 7: チートシート（総復習）
```

---

## 🌐 外部リソース

### 使用画像
- ヒーローバナー: `https://www.genspark.ai/api/files/s/YaIMrfhG`
- MT4レイアウト: `https://www.genspark.ai/api/files/s/DmCLg14f`
- ナビゲーター: `https://www.genspark.ai/api/files/s/bpdfYgU0`
- ターミナル: `https://www.genspark.ai/api/files/s/HJkZCzvR`
- フィボナッチ: `https://www.genspark.ai/api/files/s/NRhvPj8y`
- チャートパターン: `https://www.genspark.ai/api/files/s/7e3FjHOU`

### YouTube動画（SABAI SABAI FX）
- 72wBEMEyhmg（ローソク足）
- SBI4l38L4Z0（ダウ理論）
- BiTHwEW63Ck（水平線・トレンドライン）
- SWFWqjsXX7M（フィボナッチ）
- xZwp8deVRHk（フィボナッチチャネル）
- SFpfxV2QZfI（チャートパターン）
- -xrIKuNHSTM（フィボナッチと時間）
- fhs3O8GRMsw（3波狙い）
- ZCnOhnMnbDw（シナリオ作成）
- _EgvYPrDCco（エントリーポイント）
- iXB_2wHgU3g（環境認識）
- IUFRrG4glFI（スイングトレード）

---

## 📱 レスポンシブ対応

全ページで以下のブレークポイントに対応：
- デスクトップ: 1200px以上
- タブレット: 768px〜1199px
- スマートフォン: 768px未満

```css
@media (max-width: 768px) {
    .hero h1 { font-size: 1.8rem; }
    .nav-cards { grid-template-columns: 1fr; }
    .roadmap { flex-direction: column; }
}
```

---

## 🎓 学習者向け機能

### 進捗管理
- 全ページで学習進捗を自動保存
- ホームページで一元管理・可視化
- 総合進捗率を%表示

### モチベーション維持
- ランク評価システム（S〜Dランク）
- 紙吹雪エフェクト（正解時）
- 完了バッジ・金色ボーダー
- ユニット完了通知

### 学習効率化
- 検索・フィルター機能
- 関連動画へのリンク
- チートシート（印刷可能）
- ショートカットキー一覧

---

## 🔧 技術仕様

### 使用技術
- **HTML5**
- **CSS3**（Flexbox, Grid, Animations）
- **Vanilla JavaScript**（ES6+）
- **Canvas API**（パーティクル、ローソク足、ダウ理論図）
- **LocalStorage API**（進捗保存）

### ブラウザ対応
- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+

---

## 📈 今後の拡張可能性

1. **読解編の問題数拡大**（15問 → 30問以上）
2. **動画教材の追加**（20本以上）
3. **チャット機能**（学習者同士の交流）
4. **AI チャットボット**（質問に自動回答）
5. **学習進捗のクラウド同期**
6. **コミュニティ掲示板**
7. **リアルタイムチャート表示**（TradingView埋め込み）
8. **バックテスト機能**（過去データでシミュレーション）

---

## 🎉 完成度

| カテゴリ | 完成度 |
|---------|--------|
| ホームページ | ✅ 100% |
| 読解編 | ✅ 100% |
| 用語集 | ✅ 100% |
| MT4/5ガイド | ✅ 100% |
| ツール解説 | ✅ 100% |
| 実践問題集 | ✅ 100% |
| 動画教材 | ✅ 100% |
| 為替ニュース | ✅ 100% |
| チートシート | ✅ 100% |
| **総合** | **✅ 100%** |

---

## 🏆 FX MASTER PRO - プロトレーダーへの最短ルート

**全9ページ、60語の用語集、15問の読解問題、21問のクイズ、12本の動画教材、完全網羅のチートシート。**

**これ一つでFXトレーダーとして必要な全ての知識を習得できます。**

**今すぐ学習を始めて、プロトレーダーを目指しましょう！🚀📈💰**

---

## 📝 ライセンス

本プロジェクトは教育目的で作成されています。
FX取引はリスクを伴います。投資判断は自己責任でお願いします。

---

**FX MASTER PRO** - Powered by AI 🤖✨