# MD05_SS14_Ex02 — Vẽ biểu đồ sức khỏe VPS (PromQL & Grafana Units)

## 1. Câu truy vấn PromQL chuẩn cho 2 Panel

### Panel 1: Biểu đồ `Time series` — Phần trăm CPU sử dụng của máy chủ (%)
Metric `node_cpu_seconds_total` là kiểu **Counter** đếm tổng số giây CPU ở từng trạng thái (`idle`, `user`, `system`, `iowait`...). Để tính phần trăm CPU đang hoạt động:
```promql
100 - (avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)
```
- `rate(...{mode="idle"}[5m])`: tính tốc độ CPU đang rảnh trên mỗi core trong 5 phút.
- `avg by (instance)`: lấy trung bình qua tất cả các core CPU của từng máy chủ.
- `100 - (... * 100)`: suy ra phần trăm CPU bận (`0% – 100%`).
- **Visualization:** Chọn **Time series**, **Unit:** `Misc -> Percent (0-100)` (`percent`).

### Panel 2: Biểu đồ `Stat` — Tổng lượng RAM còn trống
```promql
node_memory_MemFree_bytes
```
*(Lưu ý thực tế Linux: nếu muốn đo tổng RAM khả dụng bao gồm cả page cache có thể thu hồi, dùng thêm `node_memory_MemAvailable_bytes`).*
- **Visualization:** Chọn **Stat**.

## 2. Trả lời câu hỏi bẫy: Hiển thị Bytes thành MB / GB mà không nhân chia thủ công trong PromQL
Không cần viết `/ 1024 / 1024` trong câu truy vấn PromQL (vì làm mất tính linh hoạt khi RAM lên hàng chục GB). Thay vào đó, chỉnh ngay trên **thanh cấu hình bên phải (Panel Options)** của Grafana:
1. Nhấn **Edit** vào Panel RAM (`Stat`).
2. Ở cột bên phải, cuộn tới mục **Standard options -> Unit**.
3. Chọn **Data -> `bytes(IEC)`** (chia theo `1024`: `KiB`, `MiB`, `GiB`) hoặc **`bytes(SI)`** (chia theo `1000`: `kB`, `MB`, `GB`).
4. Grafana tự động quy đổi số `Bytes` thô thành đơn vị đẹp nhất (`512 MB`, `4.25 GB`...) tùy độ lớn của giá trị, kèm chỉnh **Decimals** (ví dụ `2`) để làm tròn số.

## 3. File Dashboard JSON sẵn sàng Import
Xem file [`vps-health-dashboard.json`](./vps-health-dashboard.json) (đã kiểm tra JSON hợp lệ) — có thể vào **Dashboards -> Import** trên Grafana để nạp ngay 2 panel trên.
