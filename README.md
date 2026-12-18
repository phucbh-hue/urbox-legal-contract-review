LEG-01 · PHÁP CHẾ URBOX

# Hướng dẫn dùng skill Rà soát hợp đồng cho Legal

Cách đọc, kích hoạt và bảo trì skill `urbox-legal-contract-review`

Cập nhật: 18/12/2026 · Phụ trách: Ban AI

## ? Skill là gì

Skill là một "gói hướng dẫn" cho Claude: khi gặp đúng loại việc, Claude tự nạp các quy tắc và quy trình trong skill để làm theo. Skill này đóng gói **chính quy trình AI review hợp đồng đang chạy thật** của UrBox (LEG-01 trên n8n + Lark), để Claude rà soát hợp đồng nhất quán, đúng luật Việt Nam và thiên về bảo vệ lợi ích UrBox.

Nói ngắn gọn: thay vì mỗi lần phải nhắc lại "rà soát theo luật VN, bảo vệ UrBox, chỉ dùng nguồn X...", skill ghi sẵn tất cả - Claude đọc và áp dụng tự động.

## 1 Skill nằm ở đâu

### Dùng ngay

Đã cài sẵn trong thư mục skill cá nhân, dùng được ngay trên máy này - gọi thẳng bằng lệnh:

```
/urbox-legal-contract-review
```

Hoặc chỉ cần nhắn yêu cầu review hợp đồng, Claude tự nạp skill (xem mục 3).

### Vị trí file

C:\\Users\\phuc.bh_urbox\\.claude\\skills\\urbox-legal-contract-review\\

├─ SKILL.md Não của skill: quy trình + quy tắc chính

└─ references\\ Tài liệu tham chiếu chi tiết

├─ legal-citation-rules.md Quy tắc trích dẫn luật

├─ output-schema.md Cấu trúc JSON đầu ra của pipeline

├─ scoring-rubric.md 6 tiêu chí chấm điểm của Legal

└─ leg01-pipeline.md Chi tiết kỹ thuật n8n/webhook/docx

Bản đóng gói để chia sẻ: `C:\work\AI For Legal\dist\urbox-legal-contract-review.zip`

## 2 Cách đọc skill (thứ tự khuyến nghị)

Đọc theo lớp, từ tổng quan tới chi tiết - đây cũng là cách Claude nạp (progressive disclosure):

① SKILL.md

Đọc đầu tiên. Gồm: mục đích, khi nào dùng, **quy trình rà soát 7 bước**, và các quy tắc không được vi phạm. Đọc file này là nắm được 80% skill.

② references/legal-citation-rules.md

Đọc khi cần trích luật. Nguồn hợp lệ duy nhất, kiểm tra hiệu lực, bảng văn bản đã thay thế (vd NĐ 13/2023 → Luật 91/2025/QH15), cách tra Lawgical.

③ references/output-schema.md

Đọc khi vận hành pipeline. Cấu trúc JSON bắt buộc, ý nghĩa từng trường, ràng buộc (tối đa 8 findings, anchor trích nguyên văn).

④ references/scoring-rubric.md

Đọc khi chấm điểm. 6 tiêu chí có trọng số, quy tắc trần điểm (bỏ sót 1 lỗi Nghiêm trọng → điểm ≤ 3,0), 4 mức rủi ro chuẩn Legal.

⑤ references/leg01-pipeline.md

Đọc khi sửa kỹ thuật. Workflow ID, webhook, cách đăng ký lại webhook, dựng comment chuẩn M365, cách test an toàn.

**Mẹo:** SKILL.md luôn trỏ tới file reference phù hợp ở từng bước. Không cần đọc hết 4 file reference cùng lúc - chỉ mở file khi bước đang làm cần tới.

## 3 Cách kích hoạt skill

### Cách 1 - Tự động (khuyến nghị)

Chỉ cần nhắn yêu cầu liên quan, Claude tự nhận diện qua phần *description* và nạp skill. Ví dụ:

- "Review giúp anh hợp đồng này" + đính kèm .docx
- "Soát pháp lý điều khoản thanh toán trong file này, bảo vệ UrBox"
- "Chấm điểm hợp đồng Shinhan theo rubric của Legal"
- "Điều khoản bảo vệ dữ liệu cá nhân này còn đúng luật không?"

### Cách 2 - Gọi thẳng tên

```
/urbox-legal-contract-review
```

Dùng khi muốn chắc chắn skill được nạp, hoặc để tham chiếu nhanh các quy tắc.

## 4 Quy tắc cốt lõi (tóm tắt)

| Chủ đề | Quy tắc |
| --- | --- |
| Nguồn luật | Chỉ `thuvienphapluat.vn` và `phapluat.gov.vn` (Lawgical tra nhanh trên cùng văn bản). Không trích theo trí nhớ, không nguồn khác. |
| Hiệu lực | Kiểm tra văn bản còn hiệu lực trước khi trích. Không xác nhận được → ghi "chưa xác minh hiệu lực". |
| Luật nước ngoài | Không dùng GDPR EU... làm chuẩn, trừ khi hợp đồng chọn luật nước ngoài. |
| Lập trường | Thiên về bảo vệ UrBox, không trung lập. Chỉ nêu điều bất lợi/rủi ro cho UrBox. |
| Bảng & phụ lục | Đọc hết, kiểm tra số liệu, khớp Việt-Anh, dẫn chiếu chéo sai. |
| Bảo mật | Không gửi tên công ty, mã số thuế, thông tin khách hàng ra công cụ tra luật. |

## 5 Cách bảo trì / chỉnh sửa

- **Sửa quy tắc rà soát** → sửa `SKILL.md` hoặc file reference tương ứng, rồi đóng gói lại bằng `package_skill.py` (tự validate).
- **Đồng bộ với pipeline**: khi đổi prompt AI Agent trên n8n, nhớ cập nhật `output-schema.md` và `legal-citation-rules.md` cho khớp.
- **Nâng 4 mức rủi ro**: sửa đồng bộ 3 nơi - enum severity trong prompt, map nhãn ở node "Build commented DOCX", nhãn ở "Build callback payload" (xem `output-schema.md`).

**Lưu ý bảo mật:** file `leg01-pipeline.md` chỉ mô tả cấu trúc, KHÔNG chứa token. Token n8n nằm ở `C:\work\mcp-n8n.json` - không commit, không chia sẻ ra ngoài.

Skill nội bộ UrBox · Ban AI · Tài liệu tham khảo, Legal nghiệm thu bản rà soát cuối cùng.
