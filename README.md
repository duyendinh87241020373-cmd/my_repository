# Lab 04: CSS Cơ Bản — Portfolio Thực Hành

## 1. Thông tin sinh viên

- **Họ và tên:** Đinh Phạm Mỹ Duyên
- **Mã số sinh viên (MSSV):** 87241020373
- **Lớp học phần:** Phát triển ứng dụng TMĐT — `26C3INF50902701`
- **GitHub cá nhân:** https://github.com/duyendinh87241020373-cmd
- **GitHub Repository:** https://github.com/duyendinh87241020373-cmd/CSS_coban
- **GitHub Pages:** https://duyendinh87241020373-cmd.github.io/CSS_coban/

## 2. Mục tiêu thực hiện Lab 04

- Nắm vững 3 cách áp dụng CSS vào tài liệu HTML: Inline, Embedded và External Style Sheets.
- Sử dụng thành thạo các loại CSS Selectors (Element, Class, ID, Attribute, Combinator) và Pseudo-classes.
- Hiểu rõ cơ chế Cascade, Specificity và Inheritance khi xử lý xung đột quy tắc CSS.
- Thực hành CSS Box Model (`margin`, `border`, `padding`, `box-sizing`), định dạng `background`, `font`, màu sắc và đoạn văn bản.
- Xây dựng trang chủ portfolio `index.html` có giao diện trực quan, responsive và triển khai lên GitHub Pages.

## 3. Cấu trúc thư mục

```text
CSS-CoBan/
├── index.html                  # Trang chủ portfolio cá nhân (bắt buộc)
├── style.css                   # CSS cho trang chủ portfolio
├── README.md                   # Tài liệu giới thiệu và hướng dẫn truy cập
├── lab04-exercise01.html       # Exercise 4.1 - Inline Style Sheets
├── lab04-exercise02.html       # Exercise 4.2 - Embedded Style Sheets
├── lab04-exercise03.html       # Exercise 4.3 - External Style Sheets
├── lab04-exercise04.html       # Exercise 4.4 - CSS Selectors
├── lab04-exercise05.html       # Exercise 4.5 - Contextual & Combinator Selectors
├── lab04-exercise06.html       # Exercise 4.6 - Pseudo Selectors and Lists
├── lab04-exercise07.html       # Exercise 4.7 - The Cascade and Specificity
├── lab04-exercise08.html       # Exercise 4.8 - CSS Inheritance
├── lab04-exercise09.html       # Exercise 4.9 - Borders, Margins, and Padding
├── lab04-exercise10.html       # Exercise 4.10 - Background and Background-Position
├── lab04-exercise11.html       # Exercise 4.11 - Font Properties
├── lab04-exercise12.html       # Exercise 4.12 - Text Styling & Colors
├── lab04-exercise13.html       # Exercise 4.13 - CSS Paragraphs
├── css/                        # Thư mục chứa các file CSS riêng cho Lab 04
│   ├── lab04-common.css
│   └── lab04-exercise03.css ... lab04-exercise13.css
└── images/                     # Hình ảnh đại diện và họa tiết nền
    ├── avatar.png
    ├── pattern-bg.svg
    └── badge-star.svg
```

## 4. Mô tả nội dung các nhóm Exercise

- **Nhóm 1 — Cách nhúng CSS (Exercise 4.1 – 4.3):** So sánh trực tiếp việc định dạng bằng thuộc tính `style` (Inline), thẻ `<style>` trong `<head>` (Embedded) và file `.css` độc lập (External).
- **Nhóm 2 — Selectors & Pseudo-classes (Exercise 4.4 – 4.6):** Áp dụng bộ chọn thẻ, `.class`, `#id`, thuộc tính `[attr]`, bộ chọn ngữ cảnh (`A B`, `A > B`, `A + B`, `A ~ B`), trạng thái liên kết (`:link`, `:visited`, `:hover`, `:active`) và định dạng danh sách (`:first-child`, `:nth-child`).
- **Nhóm 3 — Cascade, Specificity & Inheritance (Exercise 4.7 – 4.8):** Kiểm chứng thứ tự nguồn, trọng số ưu tiên (Inline > ID > Class > Element) và cơ chế kế thừa thuộc tính (`inherit`).
- **Nhóm 4 — Box Model, Background & Typography (Exercise 4.9 – 4.13):** Thực hành `margin`, `border`, `padding`, `box-sizing`, `background-image`/`background-position`, họ font, kích thước chữ, hệ màu (HEX/RGB/HSL) và định dạng đoạn văn (`line-height`, `text-align`, `text-indent`, `::first-letter`).

## 5. Đường dẫn GitHub Pages

- Trang chủ Portfolio: https://duyendinh87241020373-cmd.github.io/CSS_coban/
- Bài thực hành cụ thể: `https://duyendinh87241020373-cmd.github.io/CSS_coban/lab04-exercise01.html` (thay `01` bằng `02` đến `13`).

## 6. Hướng dẫn truy cập các bài thực hành

1. Mở trực tiếp liên kết GitHub Pages ở trên (hoặc mở file `CSS-CoBan/index.html` trên trình duyệt).
2. Chọn bất kỳ thẻ **Exercise 4.1 – 4.13** trên trang chủ để xem kết quả hiển thị thực tế.
3. Trên mỗi trang Exercise đều có thanh điều hướng ở đầu trang để chuyển nhanh giữa bài trước, bài tiếp theo hoặc quay lại trang chủ Portfolio.
