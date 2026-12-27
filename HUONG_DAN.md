# Doc ECG Pro — Bản Thử Nghiệm Độc Lập (Offline)

> **⚠️ CẢNH BÁO QUAN TRỌNG:**
> Đây là **bản học tập / thử nghiệm độc lập**, **CHƯA kiểm định lâm sàng** và **CHƯA kiểm toán bảo mật độc lập**.
> - **KHÔNG** dùng để chẩn đoán, quyết định xử trí lâm sàng hay dán vào hồ sơ bệnh án.
> - **KHÔNG** tải lên hoặc nhập ảnh/dữ liệu bệnh nhân thật. Chỉ dùng dữ liệu và ảnh ECG tổng hợp để học tập và thử nghiệm.

---

## 1. Đặc điểm của gói độc lập này
- **Không phụ thuộc Claude extension, tài khoản hay API key.**
- **Chạy hoàn toàn cục bộ trên trình duyệt:** không tải thư viện/CDN từ Internet, không kết nối HIS, không tự chụp màn hình và theo thiết kế mã nguồn hiện tại không gửi ảnh hay dữ liệu ra dịch vụ bên ngoài.
- Tích hợp 6 tab học tập & đối chiếu:
  1. **Đọc ECG:** nạp mẫu tổng hợp, tải ảnh ECG cục bộ + thước Caliper, nhập chỉ số & bảng 12 chuyển đạo (gồm cả ST tại J+60 ms, biến thiên RR, số CĐ delta, cổng LBBB 3 tiêu chí khi V5–V6 thấp và cờ phân tích nhĩ–thất), xem cờ khẩn, mục chưa đánh giá và bản tóm tắt 12 bước phục vụ học tập.
  2. **Mô Phỏng & Học Sóng:** 10 dạng sóng tổng hợp + thước đo ô nhỏ (ms/mm).
  3. **Ca Học Tập (DSA):** 8 ca ẩn danh thực hành.
  4. **Quy Trình & Rà Bẫy:** quy trình 9 bước, 3 khung sách (Podrid, Goldberger, Marriott) và checklist rà bẫy.
  5. **Tra Cứu A–J & Nhi:** tìm nhanh tiêu chuẩn và bảng nhi khoa Park 7e.
  6. **Toàn văn Skill:** đọc và tìm kiếm toàn văn `SKILL.md` ngay trong trình duyệt mà không cần Internet.

---

## 2. Cấu trúc gói tệp
```text
doc-ecg-pro-standalone/
├── index.html                  # Ứng dụng chính — mở trực tiếp bằng trình duyệt
├── assets/
│   ├── standalone.css          # Giao diện nội bộ (không dùng CDN ngoài)
│   ├── ecg_header_banner.jpg   # Ảnh minh họa ECG cho phần tiêu đề
│   └── skill_doc.js            # Toàn văn SKILL.md đóng gói cục bộ (tra cứu offline)
└── HUONG_DAN.md                # Tài liệu hướng dẫn & giới hạn này
```

---

## 3. Cách mở trên máy tính cá nhân (Windows / macOS / Linux)

### Cách 1 — Mở trực tiếp (nhanh nhất, không cần cài gì)
1. Nếu nhận dạng tệp nén `doc-ecg-pro-standalone.zip`, hãy **giải nén toàn bộ thư mục** `doc-ecg-pro-standalone` ra máy (giữ nguyên thư mục `assets/` đi kèm `index.html`).
2. Nhấp đúp vào tệp **`index.html`** để mở bằng Chrome, Edge, Firefox hoặc Safari.
3. Không cần kết nối Internet sau khi giải nén.

### Cách 2 — Chạy qua máy chủ cục bộ (tùy chọn, nếu trình duyệt hạn chế `file://`)
Mở Terminal / Command Prompt bên trong thư mục `doc-ecg-pro-standalone` và chạy:
```bash
python3 -m http.server 8080 --bind 127.0.0.1
```
Sau đó mở trình duyệt tại địa chỉ `http://127.0.0.1:8080/index.html`.

---

## 4. Cách hoạt động của cơ chế chống trộn ca cũ & nguồn số đo
- **Thanh Trạng thái ca & nguồn dữ liệu** luôn hiển thị ngay đầu khung kết quả bên phải: cho biết kết quả đang xem thuộc *Mẫu tổng hợp*, *Nhập tay*, *Ảnh mới đang chờ duyệt*, *Ảnh mới không dùng được*, hay *Ảnh đã duyệt*.
- **Mặc định khi mở ảnh mới:** phần mềm **tự động xóa trắng dữ liệu ca trước** để tránh trường hợp ảnh mới mờ/không dùng được nhưng kết quả ca cũ vẫn còn hiển thị như của ca mới.
- **Nếu ảnh mới không đủ chất lượng** (mờ, thiếu lưới chuẩn 5 mm, hoặc tệp hỏng): phần mềm báo rõ **`⚠️ ẢNH KHÔNG DÙNG ĐƯỢC`**, khóa nút áp dụng, **không suy đoán dữ liệu thiếu** và **không giữ kết quả ca cũ**.
- Chỉ khi bác sĩ **chủ động tích chọn** ô *"Giữ các số nhập tay hiện có (cùng ca)"* trước khi mở ảnh thì số nhập tay mới được giữ lại, và thanh trạng thái sẽ ghi rõ kết quả đang dựa trên số nhập tay của ca đó.
- **Phân biệt ô trống (`—`, viền nét đứt = chưa đánh giá) với số `0` hoặc `Không` do bác sĩ xác nhận:** phần mềm không tự kết luận "Bình thường"; khi không có cờ đạt ngưỡng chỉ ghi *"Chưa phát hiện cờ trong các dữ liệu đã nhập"* kèm danh sách các mục chưa đánh giá.

---

## 5. Phím tắt hỗ trợ bàn phím
- **`Alt + 1` đến `Alt + 5`**: chuyển nhanh giữa 5 tab.
- **`←` / `→` / `Home` / `End`**: di chuyển giữa các tab khi đang đặt tiêu điểm trên thanh tab.
- **`Tab` / `Shift + Tab`**: di chuyển giữa các ô nhập liệu và nút bấm.

---

## 6. Giới hạn & Lưu ý an toàn
1. **Chưa kiểm định lâm sàng:** Các ngưỡng tham khảo (AHA, Park 7e, Doc ECG Pro v1.41) chỉ phục vụ học tập và thử nghiệm thuật toán; không thay thế nhận định lâm sàng của bác sĩ.
2. **Chưa kiểm toán bảo mật độc lập:** Dù mã nguồn được thiết kế chạy cục bộ trong RAM trình duyệt và không gửi dữ liệu ra ngoài, bản thử nghiệm này chưa qua kiểm toán bảo mật độc lập nên **không khẳng định bảo mật tuyệt đối** và **không dùng cho ảnh/dữ liệu bệnh nhân thật**.
3. **Phạm vi đo ảnh tự động còn hạn chế:** Thuật toán đo ảnh chỉ hỗ trợ ước lượng một số chỉ số cơ bản trên ảnh có lưới rõ; khi điểm J khó hoặc ảnh kém, phần mềm cố ý không tự nạp ST và yêu cầu bác sĩ tự đếm ô/đo tay. Các mục như đảo dây, tốc độ–chuẩn thực tế, sóng U/delta/epsilon/Osborn và đối chiếu ECG cũ luôn đòi hỏi bác sĩ tự kiểm tra.
