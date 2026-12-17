# radio-am-fm-data

Danh sách đài cho ứng dụng **Radio AM/FM** (mã nguồn ở kho riêng `radio-am-fm`).

Ứng dụng đọc tệp `stations.json` tại đây khi bấm menu ⋮ → *Cập nhật danh sách đài*. Kho cần để chế độ **Public** để ứng dụng tải được.

## Cách sửa
1. Sửa đường link (`urls`) của đài trong `stations.json`. Có thể ghi nhiều link, link đầu là đường chính, các link sau là dự phòng.
2. **Tăng số `version`** lên 1 (ví dụ 2 → 3). Ứng dụng chỉ nhận bản có số lớn hơn bản đang dùng.
3. Lưu (commit) lên nhánh `main`.
