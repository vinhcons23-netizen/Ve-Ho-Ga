# VHG – vẽ hố ga từ Excel trong AutoCAD

Nhập thông số hố ga trong file Excel, nạp vào tool, tool vẽ ra kết cấu, shop thép từng thanh, bảng thống kê thép và bảng khối lượng.

| Tệp | Nội dung |
|---|---|
| `VHG-Setup-1.5.5.exe` | Bộ cài **mới nhất** |
| `VHG-Setup-1.5.2.exe` | Bộ cài bản trước |
| `HuongDan.html` | Hướng dẫn sử dụng (tải về rồi mở bằng trình duyệt) |
| `File mau Excel/` | File nhập liệu mẫu cho 6 loại hố ga |

## Cài đặt

1. Đóng AutoCAD, chạy `VHG-Setup-1.5.5.exe`.
2. Mở AutoCAD, gõ lệnh **VHG**.
3. Lần đầu, tool hiện **mã máy** và hỏi key. Gửi mã máy cho người cấp tool để nhận key, dán key vào rồi kích hoạt. Mỗi key chỉ dùng cho một máy; chưa có key thì tool không vẽ và không xuất file.
4. Bấm **Mở…**, chọn file Excel, chọn hố ga rồi bấm **Vẽ đã chọn (F5)**.

## Mới trong 1.5.5

- Mỗi số hiệu thép chỉ có một đường dẫn tới một thanh.
- Ghi chú vật liệu có mũi tên, đường dẫn gắn liền với chữ.
- Layer KC_CHU đổi sang màu 123.

## Mới trong 1.5.4

- Thông báo bản mới lấy từ kho Ve-Ho-Ga này.

## Mới trong 1.5.3

- Đường dẫn ký hiệu thép là leader gắn vào block ký hiệu.
- Mũi tên chỉ vào thép vẽ nét thẳng, vòng tròn bao quanh chấm thép.
- Số hiệu dài (ví dụ GC3B) nằm lọt trong bóng.
