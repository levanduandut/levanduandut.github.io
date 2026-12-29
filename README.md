# Portfolio Lê Văn Duẩn

Trang portfolio cá nhân một file, song ngữ Việt/Anh, giới thiệu một developer đa năng; mục đầu là chuyển đổi số cho Active Fox.
Giao diện theo hệ thống của trang dttech (menu nổi dạng viên thuốc, hero dính với chữ khổng lồ, tờ giấy trượt đè lên hero, nền lưới theo con trỏ, thẻ bento, thẻ app có quầng màu theo icon).
Không build: mở `index.html` hoặc chạy `python3 -m http.server 8000`.

- `index.html`: toàn bộ trang (CSS ở đầu, HTML ở giữa, JS ở cuối). Hiệu ứng hiện dần chạy bằng IntersectionObserver, không có `addEventListener('scroll')`, có nhánh `prefers-reduced-motion`.
- `favicon.svg`: logo chữ D.
- `assets/`: ảnh app (ảnh store của ActiveFox), ảnh website (`assets/sites/`), icon app (`assets/icons/`). Mỗi ảnh phải được dùng trong `index.html`.
- `le-van-duan-cv.pdf`: bản sao CV. Khi CV đổi, chép lại file mới vào đây.
- Script ngoài (ghim phiên bản): Phosphor Icons và Lenis từ unpkg, logo công nghệ từ cdn.simpleicons.org. Chặn các script này thì trang vẫn đọc được, chỉ mất icon hoặc cuộn mượt.
- Đường dẫn file đều tương đối, nên chạy được dưới đường dẫn con của GitHub Pages. `.nojekyll` bắt buộc.

Không có link GitHub trong trang và CV vì phần lớn code dự án là private. Có mục chuyển đổi số (`#transform`, gồm thẻ ActiveFox liệt kê toàn bộ chức năng), phần DevOps (`#devops`); nút Xem CV nằm ở menu trên cùng.

Quy tắc giữ: nền sáng, một màu nhấn `#0B7A53` (riêng thẻ app giữ màu icon), không dấu gạch dài, mọi chữ có cặp `vi`/`en`, không ghim cuộn, không `backdrop-filter` ngoài thanh menu, mobile 390px không tràn ngang.
Đây là repo công khai: không ghi tên khách bị NDA, giá, hợp đồng, thông tin cá nhân.
