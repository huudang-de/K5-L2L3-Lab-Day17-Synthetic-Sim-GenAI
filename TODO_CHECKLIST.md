# Checklist công việc chi tiết — Day 17: Dữ liệu mô phỏng và ảnh AI

**Thời gian:** Mở 08:00 ngày 01/12/2026 — Đóng 12:00 ngày 02/12/2026
**Hình thức:** Bài cá nhân (Fork repo, giữ **public**, nộp link repo lên LMS)

---

## Giai đoạn 0: Chuẩn bị môi trường & Git

- [X] Fork repo gốc lên GitHub cá nhân và đảm bảo repo ở chế độ **Public** (đã có repo fork `huudang-de/K5-L2L3-Lab-Day17-Synthetic-Sim-GenAI`, cần xác nhận lại trên GitHub là đang Public).
- [X] Kiểm tra local git remote (`git remote -v`) đã trỏ về repo fork của mình chưa.
- [X] Tạo & kích hoạt môi trường ảo Python (`python -m venv .venv`, `.\.venv\Scripts\Activate.ps1`).
- [X] Cài đặt thư viện: `pip install -r requirements.txt` (`numpy==2.2.6`, `Pillow==11.3.0`, `PyYAML==6.0.2`).
- [X] Đọc kỹ [SCENARIO.md](SCENARIO.md), [GUIDE.md](GUIDE.md) và [labels_carla/README.md](labels_carla/README.md).
- [X] Cấu hình email GitHub noreply cho git commit (`huudang-de@users.noreply.github.com` trong local config).

---

## Giai đoạn 1: Review 30 ảnh CARLA (50 điểm)

Mở [report/carla_review.md](report/carla_review.md) (nên bật Markdown Preview trong VS Code để xem song song ảnh gốc & ảnh overlay nhãn).

- [X] **Đánh giá từng ảnh (30 ảnh — 35 điểm):** Với mỗi ảnh từ `01` đến `30`, đã điền đầy đủ 3 mục cụ thể theo từng ảnh (không copy-paste chung chung).
- [X] **Tổng kết cả lô (15 điểm):** Đã viết phần **Tổng kết cả lô** (3 vấn đề lặp lại, tình huống còn thiếu, đề xuất lần chạy sau) ở cuối [report/carla_review.md](report/carla_review.md).
- [X] **Người làm kiểm tra & tinh chỉnh lại** nội dung trong [report/carla_review.md](report/carla_review.md) trước khi sang Giai đoạn 2.

---

## Giai đoạn 2: Sinh ảnh AI (15 điểm)

Sinh **20–30 ảnh** góc nhìn dashcam bối cảnh Việt Nam, chia đủ **5 nhóm** (mỗi nhóm **ít nhất 4 ảnh**):

- [ ] **Nhóm G1 (`g1_01.png`…):** Trẻ em xuất hiện từ sau xe buýt đang đỗ (hiện có 1/4: `g1_01.png`, cần thêm 3 ảnh).
- [ ] **Nhóm G2 (`g2_01.png`…):** Đêm mưa, người băng qua đường (hiện có 3/4: `g2_01.png`–`g2_03.png`, cần thêm 1 ảnh).
- [x] **Nhóm G3 (`g3_01.png`…):** Ngõ hẹp ban ngày, nhiều người và xe đỗ (đủ 4/4: `g3_01.png`–`g3_04.png`).
- [ ] **Nhóm G4 (`g4_01.png`…):** Sương mù hoặc ngược sáng (hiện có 3/4: `g4_01.png`–`g4_03.png`, cần thêm 1 ảnh).
- [ ] **Nhóm G5 (`g5_01.png`…):** Giờ tan tầm đông đúc (hiện có 1/4: `g5_01.png`, cần thêm 3 ảnh).
- [ ] Lọc bỏ các ảnh hỏng nặng (người/xe biến dạng, sai góc nhìn dashcam) và **ghi lại tổng số ảnh đã sinh / số ảnh giữ lại**.
- [ ] Chép toàn bộ ảnh hợp lệ vào thư mục `ai_images/` (tổng số lượng trong khoảng 20–30 ảnh).
- [ ] Chốt danh sách ảnh cuối cùng trong `ai_images/` **trước khi gán nhãn** (nếu đổi danh sách sau khi gán nhãn sẽ không resume được file XML).

---

## Giai đoạn 3: Gán nhãn ảnh AI (25 điểm)

- [ ] Chạy tool gán nhãn: `python scripts/label_ai.py`.
- [ ] Mở `out/label_ai.html` trên trình duyệt.
- [ ] Gán nhãn toàn bộ ảnh theo đúng quy ước:
  - [ ] `person`: người đi bộ, người đang lái xe hai bánh.
  - [ ] `car`: ô tô con, xe tải, xe van.
  - [ ] `bus`: xe buýt, xe khách.
  - [ ] **Không** gán xe máy, xe đạp (chỉ gán người lái nếu có).
  - [ ] Box ôm sát **phần nhìn thấy** của từng vật; mỗi vật một box riêng.
  - [ ] Bỏ qua vật quá nhỏ (dưới ~20×20 px).
  - [ ] Bật cờ `occluded` khi vật bị che khuất một phần.
- [ ] Bấm **Tải XML** và lưu đúng đường dẫn thành `ai_images/boxes.xml`.
- [ ] (Nếu cần sửa lại) Chạy `python scripts/label_ai.py --resume ai_images/boxes.xml` và xuất lại file.

---

## Giai đoạn 4: Viết báo cáo ảnh AI (10 điểm)

Điền đầy đủ thông tin vào [report/ai_images.md](report/ai_images.md):

- [ ] Ghi rõ **Model / công cụ** đã dùng (kèm lưu ý bản quyền nếu dùng Stable Diffusion — CreativeML OpenRAIL-M).
- [ ] Liệt kê đầy đủ **các prompt đã dùng** cho 5 nhóm (và chỉnh sửa nếu có).
- [ ] Ghi rõ **Số ảnh sinh ra** và **Số ảnh giữ lại** (số ảnh bị loại).
- [ ] Phân tích **Lỗi thường gặp ở ảnh AI**.
- [ ] So sánh **Ảnh AI hơn gì và kém gì so với ảnh CARLA**.

---

## Giai đoạn 5: Kiểm tra cuối & Nộp bài

- [ ] Đối chiếu lại với [CHECKLIST.md](CHECKLIST.md) gốc của đề bài:
  - [ ] `report/carla_review.md` đã điền đủ 30 ảnh + tổng kết.
  - [ ] `ai_images/` có 20–30 ảnh (đủ 5 nhóm, mỗi nhóm ≥ 4 ảnh) và file `ai_images/boxes.xml`.
  - [ ] `report/ai_images.md` đã điền đầy đủ.
- [ ] Kiểm tra không có token, API key, mật khẩu hay thông tin nhạy cảm trong repo.
- [ ] Chạy `git status`, `git add -A`, `git commit -m "Nop bai Day 17"`, `git push`.
- [ ] Mở repo fork trên GitHub bằng trình duyệt để xác nhận chế độ **Public** và thấy đủ các file đã nộp.
- [ ] Dán link repo lên LMS trước **12:00 ngày 02/12/2026**.
