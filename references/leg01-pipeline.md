# Pipeline LEG-01 (vận hành kỹ thuật)

Tài liệu nội bộ về luồng tự động. Chỉ cần khi chỉnh/giải thích pipeline, không
cần khi review hợp đồng trong chat.

## Luồng tổng quan

```
BD tạo Lark Approval ticket + đính kèm hợp đồng
  → OE/lark-service đẩy file sang webhook n8n
  → n8n: giải nén .docx → trích text → AI Agent review (tra luật) → dựng .docx có comment
  → callback kết quả về phiếu Lark (tóm tắt + điểm + file đính kèm)
```

## Thông số n8n

- Workflow ID: `rFWJNk6Y50Mh2igI` ("Legal AI - Webhook Intake")
- Webhook path: `legal-contract-intake`
- Prod URL: `https://workflow.urbox.vn/webhook/legal-contract-intake`
- 23 node. Các node chính: `AI review (Agent + Luat VN)` (prompt rà soát),
  `Build commented DOCX` (dựng file comment), `Build callback payload`,
  `POST callback to Lark`, vòng retry (`Check AI result` → `Retry AI?`).

## Kết nối n8n khi connector lỗi

Connector `claude_ai_n8n` hay timeout. Cách vòng: dùng script
`n8n_mcp.mjs` trong scratchpad gọi thẳng endpoint MCP self-hosted
`https://workflow.urbox.vn/mcp-server/http` (JSON-RPC, Bearer JWT đọc từ file
config `C:/work/mcp-n8n.json`).

- TUYỆT ĐỐI không in token JWT ra output.
- Lệnh: `node n8n_mcp.mjs list | schema <tool> | call <tool> <json>`.

## Đăng ký lại webhook sau khi sửa

n8n self-hosted cache webhook trong bộ nhớ. Sau `update_workflow` + `publish`,
phải `unpublish` rồi `publish` lại để ép đăng ký webhook production mới - nếu
không, ticket vẫn chạy bản cũ.

## Dựng comment chuẩn Microsoft 365

File hợp đồng thường đã có sẵn bộ comment M365. Khi chèn comment AI:
- **Gộp** vào `word/comments.xml` có sẵn, id bắt đầu sau id lớn nhất hiện có
  (không tạo file comments.xml thứ 2, không trùng id - lỗi này làm Word 365 vỡ
  định dạng).
- Cập nhật đồng bộ: `commentsExtended.xml` (w15), `commentsIds.xml` (w16cid),
  `people.xml`, các override trong `[Content_Types].xml` và quan hệ trong
  `document.xml.rels`.
- Mỗi comment cần `w14:paraId` khớp giữa comment ↔ commentEx ↔ commentId.
- Code node sandbox CHẶN `require('zlib')` → zip bằng method STORE + tự tính
  CRC32 thuần JS.

## Neo comment vào điều khoản

Dùng `anchor` (trích nguyên văn 6-20 từ) để tìm paragraph khớp. Chiến lược khớp:
chuẩn hóa text + fallback so khớp 6 từ đầu. Anchor sai/rỗng → bỏ neo, đưa comment
vào tổng hợp.

## Test an toàn (không đụng phiếu khách thật)

POST trực tiếp 1 file hợp đồng hợp lệ vào webhook với `ticket_id` test (vd
`TEST-MCP-<ngày>-NN`). Callback sẽ báo "dispatch log not found" cho ticket giả -
đây là bình thường (auth vẫn pass). Kiểm tra execution qua
`search_workflow_executions` + `get_workflow_execution` (lọc `nodeNames`, loại
node `Attach report_file` vì file base64 quá lớn gây lỗi "terminated").

## Lưu ý file đầu vào hỏng

Đã gặp file .docx hỏng zip (thiếu central directory + EOCD) → n8n giải nén rỗng →
kết quả rỗng. Kiểm tra: file hợp lệ phải có cả local header (PK0304), central
directory (PK0102) và EOCD (PK0506). Nếu Word mở được nhưng n8n nhận rỗng → nghi
khâu đẩy file của OE cắt file.
