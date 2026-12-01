# 01. Phân tích Yêu cầu — Ứng dụng Đặt Đồ Ăn Trực Tuyến (`Two Food`)

## 1. Tổng quan đề bài & Mục tiêu
- **Đề bài:** Thiết kế giao diện người dùng cho một **ứng dụng đặt đồ ăn trực tuyến**, hướng đến sự **đơn giản, dễ sử dụng** và mang lại **trải nghiệm nhanh chóng** trong 3 tác vụ cốt lõi: **tìm kiếm món ăn → đặt hàng → theo dõi đơn hàng**.
- **Phạm vi thực hiện:** Phân tích yêu cầu, thiết kế UI/UX bằng **Stitch AI (MCP)** và triển khai hoàn chỉnh **Frontend** (dữ liệu mẫu phong phú + lưu trạng thái phiên làm việc trên trình duyệt bằng `localStorage` để demo trọn vẹn luồng đặt và theo dõi đơn hàng).
- **Phong cách thẩm mỹ & trải nghiệm:**
  - **Apple Liquid Glass** (tham chiếu trực tiếp từ [liquidglassdesign.com](https://liquidglassdesign.com/)): Kính trong mờ có chiều sâu vật lý (`backdrop-filter: blur(...) saturate(1.8)`), viền phản chiếu ánh sáng (specular top highlight), bóng đổ mềm đa tầng, kết hợp hiệu ứng khúc xạ nhẹ ở các thanh điều khiển nổi.
  - **Apple-style Smooth Motion** (tham chiếu từ [animations.dev](https://animations.dev/)): Chuyển động dựa trên vật lý lò xo (spring) và đường cong exponential ease-out (`cubic-bezier(0.2, 0.7, 0.2, 1)`, `cubic-bezier(0.16, 1, 0.3, 1)`), chỉ animate trên GPU (`transform`, `opacity`, `clip-path`) để đạt độ mượt 60–120fps.

---

## 2. Tác nhân & Luồng người dùng chính (User Flow)

### 2.1. Tác nhân (Actors)
- **Khách hàng (Customer):** Tìm kiếm món ăn, lọc theo danh mục, xem chi tiết & tùy chỉnh món, quản lý giỏ hàng, đặt đơn và theo dõi tiến trình giao hàng.

### 2.2. Sơ đồ luồng trải nghiệm tổng thể (Core Flow)
```text
[Trang chủ] ──(Tìm kiếm Spotlight / Chọn danh mục / Click món)──> [Chi tiết món ăn]
     │                                                                   │
     │ (Click nút Giỏ hàng nổi / Quick Add)                              │ (Chọn Size, Topping, SL -> Thêm vào giỏ)
     ▼                                                                   ▼
[Giỏ hàng (Cart Drawer / Page)] <────────────────────────────────────────┘
     │
     │ (Kiểm tra món, áp mã giảm giá, chọn địa chỉ & PTTT -> Xác nhận đặt hàng)
     ▼
[Theo dõi đơn hàng (Order Tracking)]
     └──> Timeline trạng thái live (Đã xác nhận -> Đang chuẩn bị -> Đang giao -> Hoàn tất)
```

---

## 3. Phân tích Yêu cầu Chức năng theo 4 Màn hình Bắt buộc

### Màn hình 1: Trang chủ (`Home / Explore`)
**Mục tiêu UX:** Giúp người dùng tìm thấy món ngon và thao tác đặt trong vòng dưới 10 giây, tối giản thao tác thừa.
- **Header & Thanh điều hướng Liquid Glass nổi:**
  - Logo `Two Food`, vị trí giao hàng hiện tại (có thể chuyển nhanh địa chỉ mẫu), nút **Spotlight Search** (`⌘K` / click mở bảng tìm kiếm kính mờ tương tự `liquidglassdesign.com`), nút chuyển **Light / Dark mode**, và nút **Đơn đang giao** (nếu có đơn hoạt động).
- **Hero / Featured Highlight:**
  - Banner món nổi bật / combo nhanh trong ngày với ảnh thực phẩm độ phân giải cao, badge thời gian giao dự kiến và nút CTA **"Đặt ngay"**.
- **Tìm kiếm & Lọc thông minh:**
  - **Spotlight Search Panel:** Tìm tức thì theo tên món, tên quán, hoặc tag (`Cơm`, `Phở`, `Trà sữa`, `Healthy`, `Ăn vặt`...); hiển thị gợi ý phổ biến và kết quả live với highlight.
  - **Category Pills:** Thanh pill lọc danh mục (`Tất cả`, `Cơm & Bún`, `Đồ ăn nhanh`, `Healthy`, `Tráng miệng`, `Đồ uống`) với shared-element indicator trượt mượt (`layoutId`).
  - **Sắp xếp nhanh (Glass Dropdown Menu):** `Phổ biến`, `Giao nhanh nhất`, `Đánh giá cao`, `Giá thấp → cao`.
- **Danh sách món ăn / Quán ăn (Menu Grid):**
  - Thẻ món ăn sạch, tương phản cao (ảnh món sắc nét, tên món, tên quán, rating, thời gian giao, giá).
  - Nút **"+" (Quick Add)** phản hồi tức thì hoặc mở nhanh tùy chọn, kèm toast thông báo dạng kính (**Sonner**).
- **Floating Bottom Cart Pill (khi giỏ có món):**
  - Thanh pill Liquid Glass lơ lửng cuối màn hình hiển thị tổng số món + tổng tiền cuộn số mượt (**NumberFlow**), bấm vào để mở ngay Giỏ hàng.

### Màn hình 2: Chi tiết món ăn (`Dish Detail`)
**Mục tiêu UX:** Cung cấp đầy đủ thông tin món ăn và cá nhân hóa khẩu vị (size, topping, ghi chú) nhanh gọn, rõ ràng.
- **Điều hướng & Hình ảnh món:**
  - Nút quay lại nổi dạng kính tròn, ảnh món kích thước lớn, badge đánh giá (`4.9 ★`), thời gian chuẩn bị (`15–20 phút`), lượng calo/khẩu phần tham khảo.
- **Thông tin chi tiết:**
  - Tên món, tên quán, giá gốc / giá ưu đãi, mô tả hương vị & nguyên liệu chính, tag dị ứng / nổi bật (`Bán chạy`, `Ít cay`, `Chay`).
- **Tùy chỉnh món ăn (Customization):**
  - **Chọn kích cỡ (Radio single-select):** VD: Nhỏ / Vừa / Lớn (+0đ / +10.000đ / +20.000đ).
  - **Chọn Topping thêm (Multi-select checkboxes):** VD: Thêm trứng lòng đào, phô mai, trân châu trắng...
  - **Ghi chú cho bếp (Optional note):** Input ngắn (VD: *"Không hành, ít đá, để sốt riêng"*).
- **Thanh hành động dính (Sticky Liquid Glass Action Bar):**
  - Bộ chọn số lượng `[-  1  +]` với hiệu ứng cuộn số.
  - Nút chính **"Thêm vào giỏ · [Tổng tiền]"** tự động tính lại theo size + topping × số lượng.
- **Món gợi ý đi kèm (Pairs Well With):** 3–4 món phụ/đồ uống dễ bấm thêm nhanh.

### Màn hình 3: Giỏ hàng (`Cart & Checkout`)
**Mục tiêu UX:** Kiểm soát đơn hàng minh bạch, chỉnh sửa nhanh không cần quay lại trang trước, hoàn tất đặt hàng trong 1 màn hình.
- **Hỗ trợ cả 2 chế độ tiện lợi:** **Cart Drawer (Vaul Bottom/Side Sheet)** xem nhanh ở mọi nơi + **Trang `/cart` đầy đủ** để kiểm tra & thanh toán chuẩn theo 4 màn hình đề bài.
- **Danh sách món trong giỏ:**
  - Hiển thị từng item kèm biến thể đã chọn (Size, Topping, Ghi chú).
  - Tăng/giảm số lượng, nút xóa món (kèm animation trượt/thu gọn mượt mà khi xóa hoặc undo nhanh qua Toast), trạng thái **Empty State** thân thiện kèm nút *"Khám phá thực đơn"*.
- **Khuyến mãi / Mã giảm giá (Voucher):**
  - Ô nhập mã + danh sách mã có sẵn dễ bấm chọn (`TWOFOOD20`, `FREESHIP`, `LUNCH15`) kèm hiệu ứng xác thực và trừ tiền trực quan.
- **Thông tin giao hàng & Thanh toán:**
  - Chọn địa chỉ giao hàng (danh sách địa chỉ mẫu hoặc nhập nhanh), số điện thoại người nhận, ghi chú cho tài xế.
  - Chọn phương thức thanh toán: `Tiền mặt (COD)`, `Ví MoMo`, `ZaloPay`, `Thẻ / Apple Pay` (mô phỏng UI chọn phương thức).
- **Bảng tổng kết chi phí (Summary Glass Card):**
  - Tạm tính, Phí giao hàng, Giảm giá, **Tổng thanh toán** (số cuộn mượt).
  - Nút **"Đặt hàng ngay"** → Tạo đơn mới, lưu lịch sử đơn vào `localStorage`, xóa giỏ hiện tại và chuyển thẳng sang **Màn hình Theo dõi đơn hàng**.

### Màn hình 4: Theo dõi đơn hàng (`Order Tracking`)
**Mục tiêu UX:** Tạo sự an tâm tức thì cho người dùng sau khi đặt, theo dõi trực quan từng mốc xử lý đến lúc nhận món.
- **Thẻ trạng thái tổng quan (Hero Glass Card):**
  - Mã đơn hàng (`#TF-2026-0842`), trạng thái hiện tại nổi bật, **Thời gian giao dự kiến (ETA)** đếm ngược/cập nhật mượt.
- **Timeline tiến trình 4 bước (Live Order Progress):**
  1. `Đã tiếp nhận đơn` (Order Confirmed)
  2. `Nhà hàng đang chuẩn bị` (Preparing Food)
  3. `Tài xế đang giao tới bạn` (Out for Delivery)
  4. `Giao hàng thành công` (Delivered)
  - Có nút **"Mô phỏng bước tiếp theo"** (hoặc auto-advance theo timer có thể bật/tắt) để phục vụ demo đồ án trực tiếp trước giảng viên!
- **Bản đồ lộ trình trực quan (Interactive Vector Route Map):**
  - Bản đồ tối giản phong cách Apple Maps (SVG/Canvas vector sáng/tối) mô tả tuyến đường từ Quán ăn → Vị trí khách hàng với marker tài xế chuyển động mượt trên tuyến đường.
- **Thông tin tài xế & Chi tiết đơn:**
  - Avatar, tên tài xế, biển số xe, đánh giá sao, nút gọi/nhắn nhanh (mô phỏng modal/toast).
  - Bảng tóm tắt các món đã đặt, địa chỉ giao, phương thức thanh toán và tổng tiền.
  - Nút **"Đặt lại đơn này"** hoặc **"Quay về trang chủ"**.

---

## 4. Phân tích Yêu cầu Phi chức năng (Non-Functional Requirements)

1. **Nguyên tắc Liquid Glass chuẩn Apple HIG (tránh lỗi phổ biến):**
   - Chỉ áp dụng kính mờ (`backdrop-filter: blur(28px–40px) saturate(1.8)`) lên các **lớp điều khiển nổi** (Header, Navigation Pill, Spotlight Modal, Bottom Action Bar, Floating Cart Pill, Toast, Drawer).
   - **Nội dung văn bản và thẻ món ăn giữ độ tương phản cao (WCAG AA ≥ 4.5:1)**, không xếp chồng kính lên kính quá 2 lớp để tránh rối mắt.
   - Hỗ trợ đầy đủ **Light Mode & Dark Mode** với bộ token CSS riêng cho kính sáng (`rgba(250, 250, 250, 0.68)`) và kính tối (`rgba(28, 28, 32, 0.62)`).
   - Hỗ trợ `@media (prefers-reduced-transparency: reduce)` và `@media (prefers-reduced-motion: reduce)`.
2. **Hiệu năng Animation (chuẩn `animations.dev`):**
   - Mọi animation chạy mượt 60fps+, ưu tiên `transform`, `opacity`, `clip-path`; tuyệt đối không animate `width`, `height`, `top`, `left`, `margin` gây layout thrashing.
   - Sử dụng spring physics cho tương tác kéo/thả và chuyển tab; duration nhanh gọn (150ms–320ms cho micro-interaction, không làm người dùng phải chờ).
3. **Responsive Design:**
   - Tối ưu hiển thị mượt từ **Mobile (`375px`)**, **Tablet (`768px`)** đến **Desktop (`1280px+`)**.
4. **Chất lượng mã nguồn & Tài liệu CNPM:**
   - Code TypeScript strict, tách bạch `types/`, `data/`, `store/`, `components/ui/` (Glass primitives), `components/features/`, `app/` (routes).
   - Kiểm thử luồng tương tác và giao diện bằng trình duyệt tự động (Playwright) trước khi bàn giao.

---

## 5. Đề xuất Kiến trúc & Tech Stack Hiện đại

| Thành phần | Công nghệ đề xuất | Lý do lựa chọn |
| :--- | :--- | :--- |
| **Framework** | **Next.js (App Router) + React 19 + TypeScript** | Chuẩn hiện đại, chính là stack của `liquidglassdesign.com` và `animations.dev`, hỗ trợ routing sạch (`/`, `/dish/[id]`, `/cart`, `/orders/[id]`), tối ưu ảnh & deploy 1 click lên Vercel. |
| **Styling** | **Tailwind CSS v4 + CSS Custom Properties** | Dễ xây dựng hệ thống Design Token Liquid Glass (Light/Dark, specular highlights, SVG refraction filters). |
| **Animation** | **Motion (`motion/react`)** | Hỗ trợ spring physics, `layoutId` shared element transitions, `AnimatePresence` mượt mà chuẩn Apple. |
| **Drawer / Sheet** | **Vaul (`vaul`)** | Thư viện Drawer do chính Emil Kowalski (`animations.dev`) tạo ra — kéo thả mượt như iOS bottom sheet kèm background scaling. |
| **Toast Notifications** | **Sonner (`sonner`)** | Toast xếp chồng tinh tế của `animations.dev`, tùy biến nền Liquid Glass cực đẹp. |
| **Animated Numbers** | **NumberFlow (`@number-flow/react`)** | Hiệu ứng số tiền / số lượng cuộn mượt mà khi thay đổi giỏ hàng. |
| **Icons** | **Lucide React (`lucide-react`)** | Bộ icon nét mảnh đồng bộ, thanh thoát theo tinh thần SF Symbols. |
| **State Management** | **Zustand (`zustand` + `persist`)** | Quản lý trạng thái Giỏ hàng, Đơn hàng, Danh sách yêu thích & Địa chỉ cực gọn nhẹ, lưu bền vững vào `localStorage`. |
