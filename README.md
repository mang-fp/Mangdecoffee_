# MĂNG · Cafe Planner

Công cụ dựng mô hình 3D tương tác cho quán cafe, chạy thẳng trên trình duyệt (Three.js, không cần cài đặt).

**Chạy:** mở `index.html`, hoặc bật GitHub Pages (Settings → Pages → Deploy from branch → `main` / root). Cần internet để tải Three.js từ CDN.

## Tính năng
- Tầng 1 / Tầng 2 / Mái: ẩn-hiện và chọn tầng đang đặt vật
- Thư viện: khối hộp/tròn, sàn-mái, tường, kính, cửa kính, cửa sổ, cột, lan can; quầy thẳng/tròn/oval, máy pha, tủ mát, kệ; bàn vuông/tròn, ghế, ghế cao, ghế băng, sofa; ô dù lớn, thang thẳng/tròn, cây, chậu cây dài, đèn thả, thảm, bảng menu
- **Bảng hiệu LED dùng logo MĂNG thật**: *Biển hiệu treo* (treo bằng 2 dây từ trần, cao 2,1 m so với sàn tầng) và *Bảng LED ôm quầy tròn* (đặt tâm bảng vào giữa quầy tròn, đường kính bảng = quầy + 6 cm thì bảng tự gắn vào quầy và đi theo). Đổi màu đèn ở cột phải; có thể gõ chữ khác thay logo
- Gán ảnh lên bất kỳ vật nào, chỉnh rộng/sâu/cao (cm), màu, xoay, tầng
- Tự nâng lên mặt trên của vật bên dưới, và đi theo khi vật bên dưới di chuyển/xoay
- Dính lưới 10 cm, dính mép tường và mép vật khác, xoay bước 15°, hiện khoảng cách tới mép mặt bằng
- Nền: sàn gỗ ghép / xi măng / gạch, lưới 10 cm + 1 m, viền mặt bằng, đổ bóng
- Hoàn tác/làm lại, 3 phương án A/B/C, tự lưu trong trình duyệt, xuất/nhập file dự án (.json), xuất ảnh PNG, góc nhìn mặt bằng

## Phím tắt
`R` xoay 15° (Shift+R ngược lại) · `Del` xóa · `Ctrl+D` nhân đôi · `Ctrl+Z` / `Ctrl+Y` hoàn tác / làm lại · `Esc` bỏ chọn
