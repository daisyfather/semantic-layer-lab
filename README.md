# semantic-layer-lab

Sổ học và phòng thực hành về lớp ngữ nghĩa (semantic layer) cho data mart ngân hàng: business glossary, metric, data dictionary, semantic model, governance và nền ngữ nghĩa cho AI.

Mục tiêu: sau 16 tuần, tự thiết kế được lớp ngữ nghĩa cho một data mart ngân hàng, đủ chặt để cả người và AI cùng dùng một bộ định nghĩa. Chi tiết ở [giáo trình](curriculum/giao-trinh.md).

## Cách dùng repo

- Claude dạy lý thuyết, Codex cùng Linh thực hành và kiểm chứng. Xem [vai trò và cách bàn giao](AGENTS.md).
- Thảo luận và giảng bài diễn ra ngoài repo. Repo giữ lại kết quả: ghi chú từng bài, bài thực hành và các sản phẩm mô hình.
- Mỗi bài học là một file trong `lessons/`, theo cấu trúc cố định: từ mới, vị trí, kiến thức nền, áp vào ngân hàng, áp dụng và trade-off, kiểm tra.
- Thực hành gom cuối mỗi học phần, nằm trong `practice/`, làm trên đồ án xuyên suốt là một mart cho vay giả lập.
- Câu hỏi phát sinh ngoài bài đưa vào [questions.md](questions.md), xử lý ở buổi ôn cuối học phần.

## Quy ước ẩn danh

Repo để public, nên mọi ví dụ dùng **ngân hàng giả lập**:

- Không có tên tổ chức thật, schema thật, mã nội bộ, endpoint hay dữ liệu khách hàng.
- Tên bảng, tên cột trong ví dụ là tên đặt cho mục đích học.
- Số liệu trong ví dụ là giả định.

## Cấu trúc

```
curriculum/   giáo trình, bảng tiến độ
lessons/      ghi chú từng bài, chia theo học phần
practice/     đề và bài làm thực hành
model/        sản phẩm mô hình: glossary/, metrics/, dictionary/
sql/          câu lệnh kiểm tra: grain, điều kiện tổng hợp được
questions.md  danh sách câu hỏi chờ
```

## Tiến độ

Xem [curriculum/tien-do.md](curriculum/tien-do.md).
