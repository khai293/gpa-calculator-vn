# 🎓 Tính điểm GPA — Hệ thống Việt Nam

Web app tính điểm trung bình tích lũy (GPA) theo hệ thống đại học Việt Nam. Chạy hoàn toàn trên trình duyệt, không cần cài đặt.

👉 **Dùng ngay (link vĩnh viễn):** https://khai293.github.io/gpa-calculator-vn/

## Tính năng

- Thêm/xóa môn học với **tên môn**, **số tín chỉ** và **điểm hệ 10**.
- Tự động quy đổi: **điểm hệ 10 → điểm chữ → điểm hệ 4**.
- Tính **GPA theo tín chỉ** (cả hệ 4 và hệ 10) và **xếp loại học lực**.
- Hỗ trợ 2 thang quy đổi:
  - **Hệ chi tiết 8 mức**: A, B+, B, C+, C, D+, D, F.
  - **Hệ 4 mức** (theo quy chế): A, B, C, D, F.
- Dữ liệu lưu tự động trên trình duyệt (localStorage).
- Giao diện responsive, dùng được trên điện thoại.

## Bảng quy đổi (thang 8 mức)

| Điểm hệ 10 | Điểm chữ | Hệ 4 |
|------------|----------|------|
| 8.5 – 10   | A        | 4.0  |
| 8.0 – 8.4  | B+       | 3.5  |
| 7.0 – 7.9  | B        | 3.0  |
| 6.5 – 6.9  | C+       | 2.5  |
| 5.5 – 6.4  | C        | 2.0  |
| 5.0 – 5.4  | D+       | 1.5  |
| 4.0 – 4.9  | D        | 1.0  |
| < 4.0      | F        | 0.0  |

## Xếp loại học lực (GPA hệ 4)

| GPA hệ 4    | Xếp loại    |
|-------------|-------------|
| 3.60 – 4.00 | Xuất sắc    |
| 3.20 – 3.59 | Giỏi        |
| 2.50 – 3.19 | Khá         |
| 2.00 – 2.49 | Trung bình  |
| 1.00 – 1.99 | Yếu         |
| < 1.00      | Kém         |

## Công thức

```
GPA = Σ (điểm hệ 4 của môn × số tín chỉ) / Σ (số tín chỉ)
```

## Chạy cục bộ

Chỉ cần mở file `index.html` bằng trình duyệt — không cần server hay build.

## Giấy phép

MIT License.

---

> Lưu ý: Thang quy đổi và cách xếp loại có thể khác nhau giữa các trường. Hãy đối chiếu với quy chế đào tạo của trường bạn.
