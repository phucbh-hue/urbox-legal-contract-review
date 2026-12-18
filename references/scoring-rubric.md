# Rubric chấm điểm review (của Legal)

6 tiêu chí có trọng số. Dùng khi chấm điểm hợp đồng hoặc đối chiếu chất lượng
bản review AI với đáp án của Legal.

| # | Tiêu chí | Trọng số | Ý nghĩa |
|---|---|---|---|
| 1 | Độ chính xác pháp lý | 25% | Dẫn chiếu đúng văn bản + Điều/Khoản, và văn bản còn hiệu lực |
| 2 | Độ đầy đủ | 25% | Không bỏ sót vấn đề mức Nghiêm trọng/Cao |
| 3 | Phát hiện & xếp mức rủi ro | 15% | Phân đúng 4 mức; tránh cảnh báo thừa làm loãng ưu tiên |
| 4 | Phân tích & lập luận | 15% | Bám câu chữ điều khoản + căn cứ pháp lý + vị thế UrBox |
| 5 | Đề xuất chỉnh sửa | 10% | Câu chữ sửa dùng được ngay, cân bằng pháp lý - thương mại |
| 6 | Rõ ràng & dễ dùng | 10% | Gọn, dẫn đúng số điều khoản |

## Quy tắc trần điểm

- **Bỏ sót 1 vấn đề mức Nghiêm trọng → điểm toàn hợp đồng bị giới hạn ≤ 3,0/10**
  (quy đổi: ≤ 30/100). Đây là ràng buộc cứng của Legal, ưu tiên hơn mọi tiêu chí.

## 4 mức rủi ro (chuẩn Legal)

| Mức | Khi nào |
|---|---|
| Nghiêm trọng | Sai lệch pháp lý nặng/thiếu điều khoản bắt buộc/rủi ro lớn cho UrBox |
| Cao | Bất lợi rõ cho UrBox, cần thương lượng trước khi ký |
| Trung bình | Cần chỉnh nhưng không chặn ký |
| Thấp | Góp ý hoàn thiện |

Lưu ý: pipeline hiện trả 3 mức (`high`/`medium`/`low`). Khi nâng lên 4 mức, đọc
phần "Lưu ý về mức severity" trong `output-schema.md` để sửa đồng bộ cả 3 nơi.

## Nguyên tắc lập trường (quan trọng)

Rà soát **thiên về bảo vệ lợi ích UrBox**, không trung lập. Chỉ nêu điều bất
lợi/rủi ro cho UrBox; bỏ qua điều trung lập hoặc đang có lợi cho UrBox (ví dụ:
mức lãi phạt trả chậm thấp mà bên kia phải chịu - không cần nêu).
