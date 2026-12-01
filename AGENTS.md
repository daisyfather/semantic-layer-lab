# Phối hợp học Semantic Layer

## Vai trò

- **Linh** chọn câu hỏi cần hiểu, tự lập luận hoặc làm bài trước khi xem lời giải, và quyết định khi nào chuyển bài.
- **Claude** dạy lý thuyết theo `curriculum/giao-trinh.md`. Mỗi bài lấy một câu hỏi trung tâm, nêu nguyên lý và căn cứ, dùng một ví dụ ngân hàng, rồi kiểm tra khả năng giải thích bằng một tình huống mới. Sau mỗi buổi giảng, Claude cập nhật ghi chú bài học tương ứng trong `lessons/`.
- **Codex** cùng Linh làm thực hành, chữa lập luận, đọc mô hình và kiểm chứng bằng SQL hoặc kết quả chạy. Khi Linh yêu cầu đối chiếu công việc thực tế, dùng nguồn được phép trong workspace nội bộ của Linh. RPD là ví dụ thực tế để đối chiếu ở Học phần 4.

## Bàn giao giữa hai buổi

Đầu buổi, đọc `curriculum/tien-do.md`, bài hoặc đề đang làm và mục bàn giao cuối cùng có liên quan. GitHub và bản repo được cập nhật là điểm chung giữa các phiên làm việc.

1. **Claude → Codex.** Ghi vào cuối ghi chú bài trong `lessons/` khi bài cần chuyển sang thực hành. Ghi mã bài, nguyên lý Linh đã giải thích được, điều còn vướng và phép thử cần làm. Viết phép thử dưới dạng câu hỏi hoặc thao tác để Linh dự đoán trước. Giữ đáp án và kết quả kiểm chứng cho phần chữa bài trong `practice/`. Nếu thực hành được gom cuối học phần, trỏ đến đề trong `practice/`.
2. **Codex → Claude.** Ghi vào cuối bài trong `practice/` kết quả Linh dự đoán, kết quả kiểm chứng, và giả định hoặc khái niệm cần làm rõ. Chuyển câu hỏi để dành sang `questions.md` kèm mã bài và nơi xử lý dự kiến.
3. **Tiến độ.** Người phụ trách buổi cập nhật `curriculum/tien-do.md` sau khi Linh xác nhận đã đạt tiêu chí. Nếu còn vướng, ghi rõ chỗ cần tiếp tục trong bàn giao. Việc có ghi chú hoặc có SQL chưa đủ để đánh dấu hoàn thành.

Mỗi lần bàn giao dùng vài dòng với mẫu sau.

```markdown
### Bàn giao YYYY-MM-DD · Claude → Codex hoặc Codex → Claude

- Bài và trạng thái
- Linh đã giải thích hoặc kiểm chứng được gì
- Câu hỏi còn mở hoặc phép thử tiếp theo
- Liên kết đến bài học, bài làm hoặc SQL giả lập liên quan
```

Nếu một phiên không ghi được vào repo, đưa đoạn bàn giao theo mẫu trong chat để Linh có thể chuyển tiếp. Mỗi bên đọc bản mới nhất trước khi tiếp tục.

## Dữ liệu dùng trong bài học

Repo này public. Bài làm, SQL, dẫn chứng và bàn giao trên GitHub chỉ dùng ngân hàng giả lập, tên tự đặt và số liệu giả định. Dữ liệu, RPD, catalog, SQL và tên nội bộ của ngân hàng được giữ trong workspace nội bộ. Khi một ca thực tế có giá trị học tập, tái hiện vấn đề bằng dữ liệu giả lập rồi ghi nguyên lý và cách kiểm vào lab.
