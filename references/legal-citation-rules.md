# Quy tắc trích dẫn pháp luật (bắt buộc)

Đọc file này TRƯỚC khi trích bất kỳ căn cứ pháp lý nào vào finding.

## 1. Nguồn hợp lệ duy nhất

Chỉ được đối chiếu luật từ:
- `thuvienphapluat.vn`
- `phapluat.gov.vn/he-thong-van-ban-phap-luat`

Có thể dùng **Lawgical** để tra nhanh trên cùng các văn bản chính thức này.

TUYỆT ĐỐI KHÔNG:
- Trích luật theo trí nhớ của model.
- Dùng bất kỳ nguồn nào khác (blog, báo, wiki, bản tổng hợp bên thứ ba chưa
  cập nhật).

## 2. Kiểm tra hiệu lực

Trước khi trích bất kỳ Điều/Khoản nào, phải xác nhận văn bản **còn hiệu lực** ở
thời điểm hiện tại qua công cụ. Nếu không xác nhận được, ghi rõ
"chưa xác minh hiệu lực" thay vì khẳng định.

## 3. Không dùng pháp luật nước ngoài

Không dùng pháp luật nước ngoài (GDPR EU, v.v.) để đánh giá, TRỪ KHI hợp đồng
chọn luật áp dụng là luật nước ngoài. Nếu hợp đồng dẫn chiếu luật nước ngoài
không phù hợp, phải CHỈ RA đó là điểm cần sửa.

## 4. Văn bản đã thay thế (dùng bản mới, KHÔNG trích bản cũ)

| Lĩnh vực | Văn bản CŨ (không dùng) | Văn bản HIỆN HÀNH (dùng) |
|---|---|---|
| Bảo vệ dữ liệu cá nhân | Nghị định 13/2023/NĐ-CP — **hết hiệu lực từ 01/01/2026** | Luật Bảo vệ dữ liệu cá nhân số **91/2025/QH15** (ban hành 26/06/2025) + Nghị định **356/2025/NĐ-CP** (ban hành 31/12/2025) |

Ví dụ ánh xạ điều khoản:
- "hồ sơ đánh giá tác động xử lý DLCN theo Điều 24 NĐ 13/2023"
  → "theo Điều 21 Luật 91/2025/QH15".

Với văn bản khác: nếu nghi đã bị sửa đổi/thay thế, tra bản hiện hành qua công cụ
trước khi kết luận.

## 5. Cách tra bằng Lawgical (lưu ý quan trọng)

- Tra theo MỘT định danh một lần: thử số ký hiệu trước ('91/2025/QH15'); sai thì
  thử tên ('Luật Bảo vệ dữ liệu cá nhân'). KHÔNG gộp cả hai.
- Số ký hiệu không duy nhất giữa các địa phương - kiểm tra Cơ quan ban hành, không
  chỉ Số ký hiệu.
- Luôn trích đúng Điều/Khoản + số hiệu văn bản, trạng thái hiệu lực; dẫn link
  lawgical.vn của passage.

## 6. Bảo mật khi gọi công cụ

Khi gọi bất kỳ công cụ nào (Lawgical hoặc crawl4ai), chỉ truy vấn bằng câu hỏi
pháp lý/từ khóa luật chung. TUYỆT ĐỐI KHÔNG gửi tên công ty, mã số thuế hay thông
tin nhận dạng khách hàng ra công cụ.

Với crawl4ai: chỉ được scrape trên `thuvienphapluat.vn` và `phapluat.gov.vn`,
không scrape tên miền khác.
