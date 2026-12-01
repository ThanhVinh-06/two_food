# Two Food — Apple Liquid Glass Design System

## 1. Visual Direction & Material Philosophy
- **Aesthetic:** Apple Liquid Glass (WWDC 2025 / iOS 26 / macOS Tahoe) applied to a fast, clean online food delivery experience (`Two Food`).
- **Core Rule (Apple HIG):** Liquid Glass is reserved for **floating control layers above content** (floating top navbar, Spotlight search modal, category pill bar, floating bottom cart bar, sticky dish action bar, driver floating card). Dish cards and body copy remain clean, solid, high-contrast surfaces so food photography and prices stay effortlessly legible.
- **Glass Material Recipe:**
  - Light glass: `rgba(250, 250, 250, 0.68)` + `backdrop-filter: blur(32px) saturate(1.8)` + `inset 0 1px 0 rgba(255, 255, 255, 0.95)` + `0 0 0 1px rgba(0, 0, 0, 0.08)` + `0 24px 60px -20px rgba(0, 0, 0, 0.28)`
  - Dark glass: `rgba(32, 32, 34, 0.62)` + `backdrop-filter: blur(32px) saturate(1.8)` + `inset 0 1px 0 rgba(255, 255, 255, 0.16)` + `0 0 0 1px rgba(255, 255, 255, 0.12)`

## 2. Color Palette
- **Background Canvas:** `#F4F4F4` (Light) / `#0A0A0A` (Dark)
- **Content Card Surface:** `#FFFFFF` (Light) / `#151515` (Dark)
- **Muted Surface:** `#E8E8E8` (Light) / `#1E1E1E` (Dark)
- **Primary Text:** `#161616` (Light) / `#F2F2F2` (Dark)
- **Secondary / Muted Text:** `#6B6B6B` (Light) / `#8C8C8C` (Dark)
- **Primary Brand Accent (Appetizing Coral):** `#FF5A36`
- **Primary Text on Accent:** `#FFFFFF`
- **Success / Delivery Active:** `#10B981`
- **Rating Star Gold:** `#F59E0B`
- **Hairline Border:** `#E2E2E2` (Light) / `#262626` (Dark)

## 3. Typography (Vietnamese-First)
- **Font Family:** `Be Vietnam Pro`, system-ui, sans-serif
- **Scale:**
  - Hero Display: `36px–44px`, Bold (`700`), letter-spacing `-0.02em`
  - Page Title: `24px–28px`, SemiBold (`600`), letter-spacing `-0.015em`
  - Card Title: `16px–17px`, SemiBold (`600`)
  - Body: `14px–15px`, Regular (`400`), line-height `1.5`
  - Price & ETA: `15px–18px`, SemiBold (`600`), `font-variant-numeric: tabular-nums`

## 4. Shape, Spacing & Layout
- **Radii:** `999px` (pills, search bar, primary CTA buttons, icon buttons), `24px` (modals, sheets, hero banner), `20px` (food cards, summary cards), `14px` (inner option rows).
- **Spacing:** `8px` base unit; generous breathing room (`20px–24px` grid gaps, `16px–20px` card padding).
- **Language:** Vietnamese UI labels (`Trang chủ`, `Chi tiết món ăn`, `Giỏ hàng`, `Theo dõi đơn hàng`).
