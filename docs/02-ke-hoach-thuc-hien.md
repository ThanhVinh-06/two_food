# 02. Danh sách & Kế hoạch Thực hiện Chi tiết (`Two Food`)

Danh sách công việc cụ thể từ thiết kế trên Stitch AI đến triển khai Frontend hoàn chỉnh và push lên repo [`ThanhVinh-06/two_food`](https://github.com/ThanhVinh-06/two_food.git).

---

## Giai đoạn 1: Khởi tạo Repo & Thiết lập Design System trên Stitch AI MCP
- [x] **1.1. Phân tích đề bài & Tham chiếu phong cách:** Chốt yêu cầu 4 màn hình (`Trang chủ`, `Chi tiết món ăn`, `Giỏ hàng`, `Theo dõi đơn hàng`), trích xuất thông số Liquid Glass từ `liquidglassdesign.com` và nguyên lý motion từ `animations.dev`.
- [x] **1.2. Kết nối & kiểm tra GitHub Repo:** Liên kết `d:\CNPM` với `https://github.com/ThanhVinh-06/two_food.git` và đẩy tài liệu phân tích nền tảng lên nhánh `main`.
- [ ] **1.3. Tạo Stitch Project & Design System (`stitch` MCP):**
  - Tạo project mới trên Stitch: `Two Food - Apple Liquid Glass Food Delivery`.
  - Khởi tạo/Upload `DESIGN.md` & Design System cho Stitch: bảng màu Light/Dark trung tính sạch + điểm nhấn cam/san hô ẩm thực tinh tế (`#FF5A36` / `#FF6B4A`), font `Plus Jakarta Sans` / `Be Vietnam Pro` hiển thị tiếng Việt sắc nét, bo góc mềm Apple (`16px–28px`), bề mặt kính nổi Liquid Glass.
- [ ] **1.4. Sinh & Tinh chỉnh 4 Màn hình trên Stitch AI MCP:**
  - Màn hình 1: **Trang chủ (Desktop & Mobile)** — Header kính nổi, Spotlight search, Category pills, Bento/Grid món ăn, Floating cart bar.
  - Màn hình 2: **Chi tiết món ăn** — Ảnh hero món, thông số, tùy chọn Size/Topping, sticky glass action bar.
  - Màn hình 3: **Giỏ hàng & Thanh toán** — Danh sách món tùy biến, voucher, địa chỉ, phương thức thanh toán, bảng tổng kết kính.
  - Màn hình 4: **Theo dõi đơn hàng** — Live status timeline 4 bước, bản đồ lộ trình tối giản, thẻ thông tin tài xế nổi dạng kính.
  - Lưu ảnh tham chiếu & mã HTML/CSS từ Stitch để đối chiếu chính xác khi code.

---

## Giai đoạn 2: Khởi tạo Dự án Frontend & Hệ thống Liquid Glass + Motion Core
- [ ] **2.1. Khởi tạo Next.js + TypeScript + Tailwind CSS v4:**
  - Cài đặt các thư viện hiện đại: `motion`, `vaul`, `sonner`, `@number-flow/react`, `lucide-react`, `zustand`.
- [ ] **2.2. Xây dựng Liquid Glass Design Tokens (`globals.css` & `GlassPrimitives`):**
  - Token Light/Dark mode (`--glass-bg`, `--glass-edge`, `--glass-shine`, `--glass-shadow`).
  - Thành phần dùng lại: `GlassPanel`, `GlassPill`, `GlassButton`, `GlassHeader`, `GlassModal`, kết hợp **SVG `feDisplacementMap` Liquid Lens** tùy chọn cho thanh điều hướng nổi và **Specular Hover Highlight** theo con trỏ chuột.
  - Hỗ trợ `prefers-reduced-transparency` và `prefers-reduced-motion`.
- [ ] **2.3. Xây dựng Bộ Motion Presets chuẩn `animations.dev` (`src/lib/motion.ts`):**
  - Định nghĩa các spring & cubic-bezier chuẩn Apple (`APPLE_EASE`, `SPRING_SNAPPY`, `SPRING_GENTLE`, `SPRING_SHEET`).
  - Tích hợp `Sonner` toast styling dạng Liquid Glass và `Vaul` drawer có `shouldScaleBackground`.

---

## Giai đoạn 3: Dữ liệu Mẫu & Quản lý Trạng thái (Data & Store)
- [ ] **3.1. Mô hình hóa TypeScript Types (`src/types/food.ts`):**
  - `Dish`, `Category`, `Restaurant`, `DishOptionGroup`, `CartItem`, `Voucher`, `Address`, `Order`, `OrderStatus`.
- [ ] **3.2. Bộ dữ liệu tiếng Việt chuẩn thực tế (`src/data/mockData.ts`):**
  - 14–18 món ăn đa dạng (Cơm tấm, Phở bò, Bún chả, Pizza, Burger, Poke Bowl, Trà sữa, Matcha Latte, Tiramisu...), đầy đủ ảnh chất lượng cao, tùy chọn Size/Topping, thông tin quán và mã giảm giá.
- [ ] **3.3. Zustand Store + `localStorage` Persist (`src/store/useFoodStore.ts`):**
  - Các action: thêm món (gộp item trùng tùy chọn), tăng/giảm/xóa món, áp/gỡ mã giảm giá, đổi địa chỉ, đặt hàng (tạo mã đơn `#TF-...`), tiến tới trạng thái giao hàng tiếp theo, đổi Light/Dark theme.

---

## Giai đoạn 4: Triển khai 4 Màn hình Cốt lõi & Tương tác Mượt mà
- [ ] **4.1. Màn hình 1 — Trang chủ (`/`):**
  - Floating Liquid Glass Navbar + nút mở **Spotlight Search (`⌘K`)** lọc món tức thì.
  - Hero món nổi bật + Category Filter Bar dùng `layoutId` trượt mượt.
  - Grid thẻ món ăn với hiệu ứng hover tinh tế, nút Quick Add và Floating Cart Pill cuối trang.
- [ ] **4.2. Màn hình 2 — Chi tiết món ăn (`/dish/[id]` + hỗ trợ mở nhanh):**
  - Trình bày ảnh món sắc nét, thông tin quán, chọn Size & Topping với animation tick mượt, ô ghi chú, gợi ý món ăn kèm và Sticky Glass Footer tính giá cuộn số (`NumberFlow`).
- [ ] **4.3. Màn hình 3 — Giỏ hàng (`/cart` + Quick Cart Drawer dùng `Vaul`):**
  - Chỉnh sửa số lượng, xóa món mượt (`AnimatePresence` layout), chọn/nhập Voucher, chọn địa chỉ & phương thức thanh toán, tóm tắt đơn hàng và CTA **"Đặt hàng ngay"** chuyển thẳng sang Theo dõi đơn.
- [ ] **4.4. Màn hình 4 — Theo dõi đơn hàng (`/orders/[id]` & `/orders`):**
  - Thẻ trạng thái Liquid Glass, ETA đếm ngược, Timeline 4 bước có tiến trình chuyển động mượt, bản đồ SVG lộ trình tài xế di chuyển mượt từ Quán đến Nhà, bảng điều khiển **"Mô phỏng bước tiếp theo"** để demo đồ án.

---

## Giai đoạn 5: Kiểm thử, Tối ưu & Push GitHub / Deploy
- [ ] **5.1. Kiểm tra Build & TypeScript (`npm run build`, `npx tsc --noEmit`, `npm run lint`):** Đảm bảo 0 lỗi biên dịch/type.
- [ ] **5.2. Kiểm thử giao diện & tương tác thực tế bằng Playwright MCP:**
  - Chụp & kiểm tra cả Light Mode + Dark Mode trên Desktop (`1440px`) và Mobile (`390px`).
  - Test trọn vẹn luồng: Trang chủ → Spotlight Search → Chi tiết món (chọn topping) → Thêm vào giỏ → Giỏ hàng (áp voucher) → Đặt hàng → Theo dõi đơn (mô phỏng các trạng thái).
- [ ] **5.3. Hoàn thiện README & Push code hoàn chỉnh lên `https://github.com/ThanhVinh-06/two_food.git`.**
- [ ] **5.4. (Tùy chọn) Hướng dẫn / Deploy live link demo** (Vercel) để nộp và trình bày đồ án.
