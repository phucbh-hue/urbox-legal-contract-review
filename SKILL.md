---
name: urbox-legal-contract-review
description: Rà soát hợp đồng tiếng Việt cho bộ phận Pháp chế (Legal) UrBox theo pháp luật Việt Nam, đứng về phía bảo vệ lợi ích UrBox (LEG-01). Sử dụng khi người dùng đưa một hợp đồng, phụ lục, biên bản hoặc điều khoản (file .docx/.pdf, link Google Drive, hoặc nội dung dán vào) và muốn soát lỗi pháp lý, xác định rủi ro, đối chiếu luật hiện hành, kiểm tra bảng và phụ lục, đề xuất chỉnh sửa. Cũng dùng khi cần tạo bản review có comment neo đúng điều khoản (.docx chuẩn Microsoft 365) hoặc chấm điểm hợp đồng theo rubric của Legal.
---

# Rà soát hợp đồng cho Pháp chế UrBox (LEG-01)

## Mục đích

Skill này đóng gói quy trình AI review hợp đồng đang vận hành thật tại UrBox
(use case LEG-01, chạy trên n8n + Lark ticket). Mục tiêu: rà soát hợp đồng theo
pháp luật Việt Nam, **thiên về bảo vệ lợi ích UrBox** (không trung lập), trả ra
findings có căn cứ pháp lý chính xác và đề xuất câu chữ dùng được ngay.

Skill phục vụ hai tình huống:
1. Review trực tiếp trong hội thoại (người dùng dán/đính kèm hợp đồng).
2. Vận hành/chỉnh sửa pipeline tự động LEG-01 (prompt của AI Agent, node dựng
   file .docx có comment, callback về Lark).

## Khi nào dùng

- Người dùng đưa hợp đồng/phụ lục/điều khoản và yêu cầu "review", "soát",
  "kiểm tra pháp lý", "chấm điểm", "tìm rủi ro".
- Cần đối chiếu một điều khoản với luật Việt Nam hiện hành.
- Cần tạo file .docx review có comment neo đúng điều khoản.
- Cần sửa/giải thích pipeline LEG-01 trên n8n.

KHÔNG dùng pháp luật nước ngoài làm chuẩn đánh giá (xem quy tắc bên dưới), cũng
không dùng để tư vấn pháp lý ràng buộc - kết quả là bản rà soát tham khảo, Legal
nghiệm thu lần cuối.

## Quy trình rà soát (bắt buộc theo thứ tự)

1. **Xác định vai trò UrBox** trong hợp đồng (bên cung cấp giải pháp/bên bán/bên
   mua) từ nội dung, rồi soát theo hướng bảo vệ vai trò đó.
2. **Đọc toàn bộ**, gồm cả BẢNG và PHỤ LỤC - không bỏ qua. Kiểm tra số liệu
   (cộng/nhân/%/tổng), khớp Việt - Anh, chính tả, từ viết tắt chưa định nghĩa,
   dịch vụ có khớp ngành nghề UrBox không.
3. **Đối chiếu chéo nội bộ**: phát hiện dẫn chiếu sai (Điều/Khoản/Phụ lục/Chính
   sách nhắc tới nhưng không tồn tại hoặc sai số) và chỗ bản Việt - Anh mâu thuẫn.
4. **Tra luật qua công cụ** cho các điều khoản trọng yếu (thanh toán, phạt vi
   phạm, chấm dứt, bảo mật & bảo vệ dữ liệu cá nhân, trách nhiệm, thuế & hóa đơn,
   SHTT). Tuân thủ `references/legal-citation-rules.md` - đọc file này TRƯỚC khi
   trích bất kỳ căn cứ pháp lý nào.
5. **Chỉ nêu điều bất lợi/rủi ro cho UrBox** và điểm cần thương lượng. Bỏ qua
   điều khoản trung lập hoặc đang có lợi cho UrBox.
6. **Xếp mức rủi ro + đề xuất câu chữ sửa** dùng được ngay cho mỗi điểm.
7. **Trả kết quả** theo `references/output-schema.md` (JSON chuẩn của pipeline)
   khi vận hành tự động, hoặc dạng memo + bảng findings khi review trong chat.

## Quy tắc không được vi phạm

- **Nguồn luật hợp lệ DUY NHẤT**: `thuvienphapluat.vn` và
  `phapluat.gov.vn/he-thong-van-ban-phap-luat`. Có thể dùng Lawgical để tra nhanh
  trên cùng các văn bản chính thức. TUYỆT ĐỐI không trích luật theo trí nhớ,
  không dùng nguồn khác. Chi tiết + bảng văn bản đã thay thế:
  `references/legal-citation-rules.md`.
- **Kiểm tra hiệu lực** trước khi trích; không xác nhận được thì ghi "chưa xác
  minh hiệu lực".
- **Bảo mật**: khi gọi công cụ tra luật, chỉ truy vấn bằng câu hỏi pháp lý/từ
  khóa chung. KHÔNG gửi tên công ty, mã số thuế, hay thông tin nhận dạng khách
  hàng ra công cụ ngoài.
- **Trích nguyên văn (anchor)**: khi cần neo comment, anchor phải copy chính xác
  từng ký tự một cụm 6-20 từ từ hợp đồng (giữ nguyên dấu), không diễn giải. Không
  chắc vị trí thì để anchor rỗng.

## Vận hành pipeline LEG-01

Khi cần chỉnh prompt AI Agent, node dựng .docx, hay callback: đọc
`references/leg01-pipeline.md` để biết workflow ID, cấu trúc node, cách build
comment chuẩn M365 và cách test an toàn (POST trực tiếp với ticket_id test).

## Rubric chấm điểm

Khi chấm điểm/đối chiếu chất lượng review với Legal, dùng 6 tiêu chí có trọng số
trong `references/scoring-rubric.md` (bỏ sót 1 lỗi Nghiêm trọng là điểm toàn hợp
đồng bị giới hạn).
