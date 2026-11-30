# Học phần 2: Ghi chú phần đã học

Phần này học trước khi có giáo trình, nên chưa đi theo đúng thứ tự bài. Khi học lại theo giáo trình sẽ tách thành từng file bài.

## Từ term đến metric

Term cho biết đang đếm cái gì. Metric cho biết đo nó bằng con số nào. Glossary chỉ chốt nội hàm bằng lời; metric thêm các quyết định để máy tính ra con số. Vì vậy một term có thể sinh nhiều metric:

| Metric (term "Nợ xấu") | Đếm trên | Con số lấy từ | Theo thời gian |
|---|---|---|---|
| Dư nợ xấu cuối kỳ | Khoản vay | Tổng dư nợ quy đổi VND | Ngày cuối kỳ |
| Dư nợ xấu bình quân tháng | Khoản vay | Tổng dư nợ quy đổi VND | Trung bình các ngày |
| Số khách hàng có nợ xấu | Khách hàng | Đếm CIF không trùng | Tại ngày cuối kỳ |
| Tỷ lệ nợ xấu | Ghép từ hai metric | Nợ xấu chia dư nợ cho vay | Cùng ngày chốt |

Thành phần của một metric ("Dư nợ xấu cuối kỳ"):

| Thành phần | Quyết định | Lấy từ đâu |
|---|---|---|
| Đối tượng đếm | Khoản vay | Metric tự quyết |
| Bộ lọc | Nhóm 3 đến 5 sau đồng bộ CIC | Kế thừa từ term |
| Measure | Dư nợ gốc quy đổi VND | Metric tự quyết |
| Cộng theo đối tượng | SUM | Metric tự quyết |
| Cộng theo thời gian | Ngày cuối kỳ | Metric tự quyết |
| Quy đổi | Tỷ giá ngày cuối kỳ | Metric tự quyết |
| Chiều được cắt | Chi nhánh, sản phẩm, phân khúc | Metric tự quyết |

Nguyên tắc: metric trỏ về term chứ không tự chép lại nội hàm. Sửa term một lần thì mọi metric đi theo.

## Bốn câu hỏi thiết kế một metric

| Câu hỏi | Nền lý thuyết |
|---|---|
| 1. Đo để quyết định gì | Goal-Question-Metric (Basili) |
| 2. Đo trên đối tượng nào | Grain (Kimball) |
| 3. Tại thời điểm hay trong khoảng | Stock/flow (Irving Fisher, 1896); loại đại lượng (Lenz và Shoshani) |
| 4. Số gốc hay số ghép | Additivity (Kimball); điều kiện tổng hợp được |

## 2.3 Stock và flow

- Stock: tại một thời điểm (dư nợ, số dư tiền gửi, số thẻ đang lưu hành, số khách hàng hoạt động). Không cộng theo thời gian.
- Flow: trong một khoảng (giải ngân, thu nợ gốc, thu lãi, số khách hàng mở mới). Cộng theo thời gian.
- Phép nhận diện: "tại ngày X" là stock, "trong khoảng X đến Y" là flow.
- Khách hàng hoạt động có cửa sổ nhìn lại 60 ngày nhưng vẫn là stock: trạng thái tại một ngày.

> Dư nợ cuối kỳ = Dư nợ đầu kỳ + Giải ngân − Thu nợ gốc ± Điều chỉnh

Phương trình cho sẵn một quy tắc kiểm tra dữ liệu, và là cách giải thích biến động.

## 2.2 Đối tượng đo

Chuỗi đối tượng cho vay doanh nghiệp: nhóm khách hàng liên quan → khách hàng → hạn mức → hợp đồng tín dụng → khế ước nhận nợ. Mỗi bậc một-nhiều với bậc dưới.

- "Đếm ở bậc nào" nghĩa là "đếm cái gì": mỗi lần cộng 1 là cho cái gì. Đếm ở bậc trên mà dữ liệu ở bậc dưới thì phải đếm không trùng.
- Thuộc tính lọc thuộc bậc nào: nhóm nợ lưu trên khế ước nhưng theo quy định là thuộc tính khách hàng (toàn bộ dư nợ một khách hàng xếp cùng một nhóm, nhóm cao nhất).
- Thuộc tính bậc trên, đếm bậc dưới: kéo thuộc tính xuống. Thuộc tính bậc dưới, đếm bậc trên: phải chốt quy tắc gộp (bất kỳ, tất cả, cao nhất) và ghi vào định nghĩa metric.

Ví dụ: "dư nợ bình quân trên một khách hàng" có tử số là tổng dư nợ (cộng trên khế ước), mẫu số đếm khách hàng không trùng. Đếm khế ước ở mẫu số là ra metric khác: dư nợ bình quân trên một khoản vay. Tổng dư nợ cộng ở bậc nào cũng như nhau; phép đếm thì phụ thuộc bậc.

## Metric gốc và metric ghép

- Metric gốc: một hàm gộp áp trực tiếp lên measure ở grain của fact.
- Metric ghép: biểu thức trên các metric khác (tỷ lệ, hiệu, tăng trưởng, bình quân trên đơn vị).

Bốn nguyên lý:

1. Chỉ metric gốc chạm vào dữ liệu; metric ghép tham chiếu metric gốc.
2. Gộp trước, ghép sau: tỷ lệ ở mọi grain bằng tổng tử chia tổng mẫu, không phải trung bình các tỷ lệ con.
3. Tính cộng dồn của metric ghép kế thừa từ thành phần: hiệu hai đại lượng cộng được thì cộng được; tỷ số thì không.
4. Mart lưu measure gốc; metric ghép định nghĩa ở semantic layer, tính lúc truy vấn.
