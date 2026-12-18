# Cấu trúc đầu ra (JSON chuẩn pipeline)

Khi vận hành tự động (LEG-01), AI Agent phải trả về **DUY NHẤT một JSON hợp lệ**,
không thêm bất kỳ chữ nào ngoài JSON.

```json
{
  "status": "pass | warning | fail",
  "score": 0,
  "summary": "",
  "customer": { "company_name": "", "tax_code": "" },
  "contract": {
    "project_name": "",
    "product": "",
    "cooperation_type": "",
    "operation_method": "",
    "rebate_reconciliation": ""
  },
  "findings": [
    {
      "severity": "high|medium|low",
      "clause": "",
      "anchor": "",
      "issue": "",
      "suggestion": "",
      "law": ""
    }
  ]
}
```

## Giải thích các trường

| Trường | Ý nghĩa |
|---|---|
| `status` | `pass` nếu không rủi ro đáng kể; `warning` nếu cần chỉnh; `fail` nếu sai lệch nghiêm trọng/thiếu điều khoản bắt buộc |
| `score` | 0-100 |
| `summary` | Tóm tắt ngắn kết quả rà soát |
| `customer.company_name` | Tên công ty đối tác |
| `customer.tax_code` | Mã số thuế (giữ nguyên chuỗi số) |
| `contract.project_name` | Tên chương trình/dự án |
| `contract.product` | Sản phẩm/dịch vụ |
| `contract.cooperation_type` | Hình thức & nội dung hợp tác |
| `contract.operation_method` | Phương thức vận hành |
| `contract.rebate_reconciliation` | Chiết khấu/đối soát/thanh toán |

## Mỗi finding

| Trường | Yêu cầu |
|---|---|
| `severity` | `high` / `medium` / `low` (xem lưu ý rubric bên dưới) |
| `clause` | Điều khoản hợp đồng, vd 'Điều 3', 'Phụ lục 01' |
| `anchor` | **Trích nguyên văn** một cụm/câu ngắn (~6-20 từ), copy chính xác từng ký tự từ hợp đồng (giữ nguyên dấu tiếng Việt, không diễn giải, không rút gọn, không tự chế). Dùng để hệ thống neo comment vào đúng điều khoản. Không chắc vị trí → để rỗng `''` |
| `issue` | Vấn đề/rủi ro; nếu đối chiếu được luật thì dẫn chiếu Điều/Khoản |
| `suggestion` | Đề xuất chỉnh sửa (ưu tiên câu chữ dùng được ngay) |
| `law` | Căn cứ pháp lý (tên văn bản + Điều/Khoản) nếu có, không thì để rỗng |

## Ràng buộc

- Tối đa **8 findings**.
- Nếu nội dung hợp đồng trống/không đọc được: trả `status` = `warning`,
  `summary` = "Chưa đọc được nội dung file", các trường khác để rỗng.
- CHỈ xuất JSON, không văn bản bao quanh, không markdown fence.

## Lưu ý về mức severity (hiện tại vs rubric Legal)

Pipeline hiện chạy **3 mức**: `high` / `medium` / `low` (node dựng file map
`high`/`critical` → "NGHIÊM TRỌNG", `medium` → "CẦN LƯU Ý", `low` → "GÓP Ý").

Rubric của Legal yêu cầu **4 mức**: Nghiêm trọng / Cao / Trung bình / Thấp. Khi
nâng cấp lên 4 mức, phải sửa đồng bộ: enum `severity` trong prompt, map nhãn ở
node "Build commented DOCX", và nhãn trong "Build callback payload". Xem
`references/scoring-rubric.md`.
