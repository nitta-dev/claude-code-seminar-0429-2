# LPデザインシステム

LP生成時に適用するCSS設計の基盤。すべてのLPでこの変数とスタイルを使用する。

## CSS変数定義（HTMLの<style>冒頭に必ず配置）

```css
:root {
  /* === カラーパレット === */
  /* Primary: ブランドカラー（about_me.mdの企業カラーに変更可） */
  --color-primary-50:  #eff6ff;
  --color-primary-100: #dbeafe;
  --color-primary-200: #bfdbfe;
  --color-primary-300: #93c5fd;
  --color-primary-400: #60a5fa;
  --color-primary-500: #3b82f6;
  --color-primary-600: #2563eb;
  --color-primary-700: #1d4ed8;
  --color-primary-800: #1e40af;
  --color-primary-900: #1e3a5f;

  /* Accent: CTAボタン・強調（面積10%以下に限定） */
  --color-accent-50:  #fef3c7;
  --color-accent-500: #f59e0b;
  --color-accent-600: #d97706;
  --color-accent-rgb: 245, 158, 11;

  /* Neutral: テキスト・背景・ボーダー */
  --color-neutral-50:  #f9fafb;
  --color-neutral-100: #f3f4f6;
  --color-neutral-200: #e5e7eb;
  --color-neutral-300: #d1d5db;
  --color-neutral-400: #9ca3af;
  --color-neutral-500: #6b7280;
  --color-neutral-600: #4b5563;
  --color-neutral-700: #374151;
  --color-neutral-800: #1f2937;
  --color-neutral-900: #111827;

  /* === フォントサイズ（Fluid Typography） === */
  --font-size-hero:  clamp(2.5rem, 6vw, 4rem);
  --font-size-h1:    clamp(2rem, 4vw, 3rem);
  --font-size-h2:    clamp(1.5rem, 3vw, 2.25rem);
  --font-size-h3:    clamp(1.25rem, 2vw, 1.75rem);
  --font-size-h4:    clamp(1.125rem, 1.5vw, 1.375rem);
  --font-size-body:  clamp(1rem, 1.2vw, 1.125rem);
  --font-size-small: clamp(0.875rem, 1vw, 0.9375rem);

  /* === 余白（8pxグリッド） === */
  --space-1:  0.25rem;   /*  4px */
  --space-2:  0.5rem;    /*  8px */
  --space-3:  0.75rem;   /* 12px */
  --space-4:  1rem;      /* 16px */
  --space-6:  1.5rem;    /* 24px */
  --space-8:  2rem;      /* 32px */
  --space-12: 3rem;      /* 48px */
  --space-16: 4rem;      /* 64px */
  --space-24: 6rem;      /* 96px */

  /* === その他 === */
  --radius-sm:   8px;
  --radius-md:   12px;
  --radius-lg:   16px;
  --radius-xl:   24px;
  --radius-pill: 9999px;
  --shadow-sm:   0 1px 3px rgba(0,0,0,0.08), 0 4px 12px rgba(0,0,0,0.04);
  --shadow-md:   0 4px 6px -1px rgba(0,0,0,0.1), 0 2px 4px -2px rgba(0,0,0,0.1);
  --shadow-lg:   0 8px 24px rgba(0,0,0,0.12);
  --max-width:   1200px;
  --content-width: 780px;
}
```

## 基本スタイル

```css
*, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

html { scroll-behavior: smooth; }

body {
  font-family: "Hiragino Kaku Gothic ProN", "Hiragino Sans", "Noto Sans JP",
               "BIZ UDPGothic", "Yu Gothic Medium", "Yu Gothic",
               -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
  font-size: var(--font-size-body);
  line-height: 1.7;
  color: var(--color-neutral-800);
  background: #fff;
  -webkit-font-smoothing: antialiased;
  font-feature-settings: "palt";  /* 日本語プロポーショナル詰め */
}

/* 日本語見出しの調整 */
h1, h2, h3, h4 {
  font-feature-settings: "palt";
  letter-spacing: 0.02em;
  word-break: auto-phrase;  /* Chrome 119+: 日本語の自然な改行 */
}

img { max-width: 100%; height: auto; display: block; }

.container {
  max-width: var(--max-width);
  margin: 0 auto;
  padding: 0 var(--space-6);
}
```

## コンポーネントCSS

### セクション共通
```css
.section {
  padding: var(--space-16) var(--space-6);
}
.section--gray {
  background: var(--color-neutral-50);
}
.section__header {
  text-align: center;
  max-width: var(--content-width);
  margin: 0 auto var(--space-12);
}
.section__title {
  font-size: var(--font-size-h2);
  font-weight: 800;
  margin-bottom: var(--space-4);
  color: var(--color-neutral-900);
}
.section__subtitle {
  font-size: var(--font-size-body);
  color: var(--color-neutral-500);
}
```

### ヒーロー
```css
.hero {
  min-height: 80vh;
  display: flex;
  align-items: center;
  justify-content: center;
  text-align: center;
  padding: var(--space-16) var(--space-6);
  background: linear-gradient(135deg, var(--color-primary-600) 0%, var(--color-primary-800) 100%);
  color: #fff;
  position: relative;
  overflow: hidden;
}
.hero::before {
  content: '';
  position: absolute;
  inset: 0;
  background: radial-gradient(circle at 30% 50%, rgba(255,255,255,0.1) 0%, transparent 60%);
  pointer-events: none;
}
.hero__content {
  max-width: var(--content-width);
  margin: 0 auto;
  position: relative;
  z-index: 1;
}
.hero__title {
  font-size: var(--font-size-hero);
  font-weight: 800;
  line-height: 1.15;
  margin-bottom: var(--space-6);
  text-wrap: balance;
  color: #fff;  /* ヒーローの見出しは必ず白。背景が濃色のため */
}
.hero__subtitle {
  font-size: var(--font-size-h4);
  opacity: 0.9;
  line-height: 1.7;
  margin-bottom: var(--space-8);
}
.hero__trust {
  margin-top: var(--space-8);
  font-size: var(--font-size-small);
  opacity: 0.7;
}
```

### カードグリッド
```css
.card-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: var(--space-8);
}
.card {
  background: #fff;
  border-radius: var(--radius-lg);
  padding: var(--space-8);
  box-shadow: var(--shadow-sm);
  transition: transform 0.3s ease, box-shadow 0.3s ease;
}
.card:hover {
  transform: translateY(-4px);
  box-shadow: var(--shadow-lg);
}
/* アイコン: BtoB向けにはCSS図形アイコンを使う。絵文字はカジュアルすぎるため非推奨 */
.card__icon {
  width: 56px;
  height: 56px;
  border-radius: var(--radius-md);
  background: var(--color-primary-50);
  display: flex;
  align-items: center;
  justify-content: center;
  margin-bottom: var(--space-4);
  font-size: 1.5rem;
  color: var(--color-primary-600);
}
.card__title {
  font-size: var(--font-size-h4);
  font-weight: 700;
  margin-bottom: var(--space-3);
}
.card__text {
  color: var(--color-neutral-600);
  line-height: 1.7;
}
```

### ボタン
```css
.btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: var(--space-2);
  font-size: 1rem;
  font-weight: 600;
  padding: 14px 28px;
  border-radius: var(--radius-sm);
  border: none;
  cursor: pointer;
  text-decoration: none;
  transition: all 0.3s ease;
  min-height: 44px;
}
.btn--primary {
  background: var(--color-accent-500);
  color: #fff;
  box-shadow: 0 2px 8px rgba(var(--color-accent-rgb), 0.3);
}
.btn--primary:hover {
  background: var(--color-accent-600);
  transform: translateY(-2px);
  box-shadow: 0 4px 16px rgba(var(--color-accent-rgb), 0.4);
}
.btn--large {
  font-size: 1.125rem;
  padding: 18px 36px;
  border-radius: var(--radius-md);
}
.btn--outline {
  background: transparent;
  border: 2px solid #fff;
  color: #fff;
}
.btn--outline:hover {
  background: rgba(255,255,255,0.15);
}
.btn-microcopy {
  display: block;
  margin-top: var(--space-2);
  font-size: var(--font-size-small);
  color: var(--color-neutral-500);
}
```

### 2カラム（テキスト＋ビジュアル）
```css
.two-col {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(min(100%, 480px), 1fr));
  gap: var(--space-12);
  align-items: center;
}
.two-col__image {
  border-radius: var(--radius-lg);
  background: var(--color-neutral-100);
  aspect-ratio: 4/3;
  display: flex;
  align-items: center;
  justify-content: center;
  color: var(--color-neutral-400);
  font-size: var(--font-size-small);
}
```

### お客様の声
```css
.testimonial-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: var(--space-8);
}
.testimonial {
  background: #fff;
  border-radius: var(--radius-lg);
  padding: var(--space-8);
  box-shadow: var(--shadow-sm);
  position: relative;
}
.testimonial__quote {
  font-size: var(--font-size-body);
  line-height: 1.8;
  color: var(--color-neutral-700);
  margin-bottom: var(--space-6);
  /* 日本語では italic は不自然なので使わない */
}
.testimonial__author {
  display: flex;
  align-items: center;
  gap: var(--space-3);
}
.testimonial__avatar {
  width: 48px;
  height: 48px;
  border-radius: 50%;
  background: var(--color-primary-100);
  display: flex;
  align-items: center;
  justify-content: center;
  font-weight: 700;
  color: var(--color-primary-600);
}
.testimonial__name {
  font-weight: 600;
  font-size: var(--font-size-body);
}
.testimonial__role {
  font-size: var(--font-size-small);
  color: var(--color-neutral-500);
}
```

### FAQ（アコーディオン — JSなし）
```css
.faq-list {
  max-width: 720px;
  margin: 0 auto;
}
details {
  border-bottom: 1px solid var(--color-neutral-200);
}
details summary {
  font-size: var(--font-size-h4);
  font-weight: 600;
  cursor: pointer;
  padding: var(--space-6) var(--space-8) var(--space-6) 0;
  position: relative;
  list-style: none;
}
details summary::-webkit-details-marker { display: none; }
details summary::after {
  content: '+';
  position: absolute;
  right: 0;
  top: 50%;
  transform: translateY(-50%);
  font-size: 1.5rem;
  font-weight: 300;
  color: var(--color-neutral-400);
  transition: transform 0.3s ease;
}
details[open] summary::after {
  content: '−';
}
details p {
  padding: 0 0 var(--space-6) 0;
  color: var(--color-neutral-600);
  line-height: 1.8;
}
```

### CTAセクション
```css
.cta-section {
  text-align: center;
  padding: var(--space-24) var(--space-6);
  background: linear-gradient(135deg, var(--color-primary-50) 0%, var(--color-accent-50) 100%);
  border-radius: var(--radius-xl);
  margin: var(--space-16) var(--space-6);
}
.cta-section__title {
  font-size: var(--font-size-h1);
  font-weight: 800;
  margin-bottom: var(--space-4);
}
.cta-section__text {
  font-size: var(--font-size-body);
  color: var(--color-neutral-600);
  margin-bottom: var(--space-8);
  max-width: 600px;
  margin-inline: auto;
}
```

### フッター
```css
.footer {
  background: var(--color-neutral-900);
  color: var(--color-neutral-400);
  padding: var(--space-12) var(--space-6);
  text-align: center;
  font-size: var(--font-size-small);
}
.footer a {
  color: var(--color-neutral-300);
  text-decoration: none;
}
.footer a:hover {
  color: #fff;
}
```

### レスポンシブ
```css
@media (max-width: 640px) {
  .section { padding: var(--space-12) var(--space-4); }
  .hero { min-height: 70vh; padding: var(--space-12) var(--space-4); }
}
```

## カラーパレットのカスタマイズ方法

about_me.mdに企業カラーがある場合は、`:root` の `--color-primary-*` を差し替える。
例えば赤系のブランドなら:
```css
--color-primary-500: #ef4444;
--color-primary-600: #dc2626;
--color-primary-700: #b91c1c;
--color-primary-800: #991b1b;
```
他の変数はそのまま使える。
