# Semantic Layer, Lớp 1: Business Glossary (tổng kết)

Cập nhật: 2026-11-30

## 1. Glossary giải quyết vấn đề gì

Glossary trả lời một câu hỏi duy nhất: "chúng ta đang nói về cái gì", trước khi bàn tính thế nào và lấy dữ liệu ở đâu. Mọi ví dụ trong tài liệu này là giả định, trên một ngân hàng giả lập.

Tình huống: giám đốc hỏi "Tháng 10 có bao nhiêu khách hàng mới?". Ba bên báo ba số, và không ai báo sai.

| Bên báo       | Số    | Đang đếm                                                    |
|---------------|-------|-------------------------------------------------------------|
| Khối Bán lẻ   | 5.000 | Người lần đầu mở CIF trong tháng                            |
| Trung tâm Thẻ | 8.000 | Người có thẻ đầu tiên trong tháng, kể cả đã có CIF từ trước |
| Phòng Data    | 6.200 | CIF mở mới có ít nhất một sản phẩm đang hoạt động           |

Đây là ba khái niệm dùng chung một tên. Glossary không ép ba khối dùng một nghĩa. Nó tách ba khái niệm ra, đặt tên riêng, gắn owner, để người hỏi phải nói rõ "theo nghĩa nào".

Glossary là lớp đầu tiên trong bốn lớp của semantic layer:

| Lớp               | Trả lời câu hỏi                        | Ai sở hữu                   |
|-------------------|----------------------------------------|-----------------------------|
| Business glossary | Từ này nghĩa là gì trong nghiệp vụ?    | Nghiệp vụ                   |
| Metric definition | Con số tính bằng công thức nào?        | Nghiệp vụ và data cùng chốt |
| Data dictionary   | Cột này chứa gì, lấy từ đâu?           | Kỹ thuật                    |
| Semantic layer    | Có câu hỏi rồi, sinh SQL đúng thế nào? | Data platform               |

## 2. Term, mã term, tên và định nghĩa

Mã term mới là định danh. Định nghĩa chỉ là nội dung mô tả, đổi được theo thời gian.

| Thứ        | Là gì                   | So với CIF            | Đổi được không                         |
|------------|-------------------------|-----------------------|----------------------------------------|
| Term       | Bản thân khái niệm      | Bản thân khách hàng   |                                        |
| Mã term    | Định danh của khái niệm | Số CIF                | Không bao giờ đổi, không tái sử dụng   |
| Tên        | Nhãn để gọi             | Tên khách hàng        | Đổi được, có thể có nhiều tên gọi khác |
| Định nghĩa | Câu mô tả khái niệm     | Thông tin trong hồ sơ | Đổi được, mỗi lần đổi là một phiên bản |

Hai hệ quả:

- Một tên có thể ứng với nhiều term, như "khách hàng mới" ở mục 1. Glossary tách thành nhiều term, mỗi term một mã.

- Nhiều tên có thể ứng với một term: "dư nợ", "số dư cho vay", "outstanding". Glossary giữ một term, chọn một tên chuẩn, các tên còn lại ghi vào mục tên gọi khác.

Trước khi gộp phải kiểm tra hai thứ có thật là một không. "Giao dịch cảnh báo" và "giao dịch đáng ngờ" trông như đồng nghĩa, nhưng giao dịch đáng ngờ chỉ là phần cảnh báo được kết luận sau khi rà soát (mục 6).

So với CIF chỉ đúng ở chuyện định danh. Về nguồn gốc thì khái niệm khác khách hàng (mục 4).

## 3. Nội hàm và ngoại diên

Term là cái thước dùng để đếm, khách hàng là thứ được đếm.

- Nội hàm: bộ tiêu chí của khái niệm. Định nghĩa là nội hàm viết thành lời.

- Ngoại diên: tập đối tượng thật thỏa bộ tiêu chí tại một thời điểm. Mart và query tính ra ngoại diên mỗi ngày.

Ví dụ với term "Khách hàng hoạt động". Phiên bản 3 (PB3): khách hàng cá nhân, có ít nhất một giao dịch do khách hàng chủ động, trong 60 ngày tính đến ngày báo cáo. Phiên bản 1 (PB1): mọi loại giao dịch, trong 90 ngày.

| Khách hàng         | Dữ liệu                                                               | PB3 ngày 31/10 | PB3 ngày 30/11 | PB1 ngày 31/10        |
|--------------------|-----------------------------------------------------------------------|----------------|----------------|-----------------------|
| An                 | Chuyển khoản trên app 10/09                                           | ✓              | ✗              | ✓                     |
| Bình               | Phí SMS tự động ngày 25 hằng tháng; giao dịch chủ động gần nhất 05/06 | ✗              | ✗              | ✓                     |
| Chi                | Rút ATM 20/10                                                         | ✓              | ✓              | ✓                     |
| Dũng               | Nộp tiền tại quầy 15/08, chuyển khoản 12/11                           | ✗              | ✓              | ✓                     |
| Công ty Hưng Thịnh | Chuyển khoản 25/10                                                    | ✗              | ✗              | ✗                     |
| Ngoại diên         |                                                                       | {An, Chi}      | {Chi, Dũng}    | {An, Bình, Chi, Dũng} |

Rút ra:

- Cùng nội hàm, khác ngày: ngoại diên đổi theo hành vi thực tế. Hai tháng đều ra 2 khách hàng nhưng không cùng người. Con số tổng che mất chuyện An rời đi, Dũng vào.

- Cùng ngày, khác nội hàm: ngoài đời không ai đổi gì, chỉ cái thước đổi, số đi từ 4 xuống 2. Đây là lý do số liệu "giảm đột ngột" khi đổi định nghĩa.

- Quan hệ ngược giữa nội hàm và ngoại diên: thêm tiêu chí thì ngoại diên chỉ hẹp lại, không bao giờ rộng ra. {An, Chi} nằm trọn trong {An, Bình, Chi, Dũng}.

## 4. Hai loại khái niệm và cách tạo một term

Có khái niệm ngân hàng chỉ được ghi nhận, có khái niệm ngân hàng tự đặt ra và kiểm soát hoàn toàn.

| Loại         | Ví dụ                                           | Giống với                                                                     | Ai được sửa                                           |
|--------------|-------------------------------------------------|-------------------------------------------------------------------------------|-------------------------------------------------------|
| Từ bên ngoài | Nợ xấu, giao dịch đáng ngờ, doanh thu           | Khách hàng thật: ghi nhận trung thực, đối chiếu căn cứ như làm KYC            | Không khối nào tự sửa; quy định đổi thì cập nhật theo |
| Tự đặt ra    | Khách hàng hoạt động, khách hàng mới, phân khúc | Sản phẩm ngân hàng: thiết kế, trình duyệt, cấp mã, có phiên bản, có ngày đóng | Người có thẩm quyền quyết định                        |

Khái niệm thường đã có sẵn trong đầu mọi người, chỉ mơ hồ và mỗi người hiểu một kiểu. Tạo term là biến hiểu biết ngầm thành quy ước được ghi rõ:

1.  Phát hiện: một từ xuất hiện trong báo cáo, trong yêu cầu, hoặc hai bên báo hai số khác nhau.

2.  Hỏi từng bên hiểu từ đó thế nào, viết hết các cách hiểu ra.

3.  Cùng nội hàm thì gộp thành một term, khác nội hàm thì tách ra.

4.  Xác định loại: từ bên ngoài thì chép đúng văn bản và ghi căn cứ; tự đặt ra thì cần người đủ thẩm quyền quyết.

5.  Viết định nghĩa (mục 5), kèm ví dụ và phản ví dụ ở các trường hợp sát biên.

6.  Owner duyệt, cấp mã, chuyển trạng thái sang đã duyệt.

Trước bước 6, khái niệm chỉ là một từ dùng lỏng lẻo. Sau bước 6 nó mới là một term.

## 5. Cấu trúc một term và cách viết định nghĩa

Mỗi trường của term trả lời một câu mà người khác sẽ hỏi về khái niệm đó.

| Trường                      | Trả lời câu hỏi                                  | Ví dụ: Nợ xấu                                                                   |
|-----------------------------|--------------------------------------------------|---------------------------------------------------------------------------------|
| Mã term                     | Đây là khái niệm nào?                            | GT-CRD-001 (giả định)                                                           |
| Tên chuẩn, tên gọi khác     | Gọi nó là gì, người ta còn gọi là gì?            | Nợ xấu; NPL                                                                     |
| Định nghĩa                  | Nó là gì?                                        | Dư nợ cho vay của các khoản thuộc nhóm 3, 4, 5 sau khi đồng bộ nhóm nợ theo CIC |
| Căn cứ                      | Lấy từ đâu, ai được sửa?                         | Quy định phân loại nợ của NHNN                                                  |
| Ngữ cảnh                    | Khối nào, báo cáo nào dùng?                      | Quản lý rủi ro, báo cáo NHNN                                                    |
| Ví dụ, phản ví dụ           | Ranh giới nằm ở đâu?                             | Khoản nhóm 1 tại ngân hàng mình nhưng CIC báo nhóm 3 ở nơi khác: có tính        |
| Quan hệ                     | Nó nằm trong gì, gắn với gì?                     | Thuộc dư nợ cho vay; liên quan trích lập dự phòng                               |
| Owner, trạng thái, hiệu lực | Ai chịu trách nhiệm, còn dùng không, từ khi nào? | Quản lý rủi ro; đã duyệt; từ ngày duyệt                                         |

Công thức viết định nghĩa (genus và differentia):

> X là [nhóm lớn hơn mà nó thuộc về] có [đặc điểm phân biệt nó với các thứ khác trong nhóm].

Vế đầu cho biết nó cùng loại, cộng gộp được với cái gì. Vế sau cho biết ranh giới của nó.

Năm lỗi hay gặp:

- Định nghĩa vòng quanh: "Khách hàng hoạt động là khách hàng đang hoạt động."

- Định nghĩa bằng phủ định: "Nợ tốt là nợ không phải nợ xấu." Chỉ dùng được khi nhóm cha đã rõ và chỉ có hai nhánh.

- Lẫn công thức: SUM hay phép chia thuộc lớp metric, glossary chỉ nói bằng lời.

- Lẫn vị trí vật lý: tên bảng, tên cột, tên hệ thống. Chuyển hệ thống là định nghĩa thành sai.

- Thiếu mốc thời gian: số dư tại thời điểm nào, doanh số trong khoảng nào.

## 6. Quan hệ giữa các term

Glossary không phải danh sách phẳng. Các term nối với nhau, và mỗi loại quan hệ cho sẵn một quy tắc kiểm tra dữ liệu.

![Quan hệ giữa các term](images/quan-he-term.png)

quan hệ giữa các term · dư nợ, nhóm nợ, nợ xấu, dự phòng

| Quan hệ          | Ý nghĩa                                                                                                  | Quy tắc kiểm tra rút ra                         |
|------------------|----------------------------------------------------------------------------------------------------------|-------------------------------------------------|
| Rộng-hẹp         | Term hẹp nằm trọn trong term rộng: dư nợ cho vay chứa nợ xấu; giao dịch cảnh báo chứa giao dịch đáng ngờ | Số của term hẹp không bao giờ lớn hơn term rộng |
| Phân loại đầy đủ | Term rộng chia hết thành các term hẹp, đầy đủ và không chồng lấn: nhóm nợ 1 đến 5                        | Cộng các nhóm con đúng bằng nhóm cha            |
| Liên quan        | Hai term không chứa nhau nhưng gắn với nhau: nợ xấu và trích lập dự phòng                                | Đổi định nghĩa term này thì xem lại term kia    |

Cộng 5 nhóm nợ ra lớn hơn tổng dư nợ nghĩa là có khoản vay nằm ở hai nhóm. Trong mart, lỗi này thường đến từ join nhân dòng với bảng CIC (fan trap), snapshot có hai dòng cho một khoản vay trong ngày, hoặc không lọc đúng ngày chốt khi khoản vay chuyển nhóm trong kỳ.

## 7. Định nghĩa thay đổi theo thời gian

Mỗi lần định nghĩa đổi là một phiên bản mới, lưu theo kiểu SCD Type 2: mã term giữ nguyên, mỗi phiên bản có khoảng hiệu lực riêng.

Ví dụ term GT-CUS-001 (giả định):

| PB  | Tên                  | Định nghĩa                                                                                                                        | Hiệu lực            |
|-----|----------------------|-----------------------------------------------------------------------------------------------------------------------------------|---------------------|
| 3   | Khách hàng hoạt động | KH cá nhân có ít nhất 1 giao dịch do khách hàng chủ động trong 60 ngày tính đến ngày báo cáo, không tính thu phí, trả lãi tự động | 07/2025 đến nay     |
| 2   | Khách hàng hoạt động | Như PB1, chỉ đổi tên cho thống nhất tiếng Việt                                                                                    | 01/2024 đến 06/2025 |
| 1   | KH active            | KH cá nhân có ít nhất 1 giao dịch trong 90 ngày tính đến ngày báo cáo                                                             | 01/2022 đến 12/2023 |

Mỗi dòng còn ghi căn cứ, lý do thay đổi và người duyệt. Muốn biết term nghĩa là gì vào một ngày, tìm dòng có khoảng hiệu lực chứa ngày đó, giống lấy thuộc tính trong dimension SCD2.

Ba câu hỏi phải trả lời khi đổi định nghĩa:

- Báo cáo cũ theo định nghĩa nào? Số đã báo cáo (đã nộp NHNN, đã trình họp) giữ theo phiên bản có hiệu lực lúc báo cáo. Không âm thầm tính lại.

- So sánh qua các năm thế nào? Chuỗi số liệu gãy tại điểm đổi. Đánh dấu điểm gãy, hoặc tính lại quá khứ theo định nghĩa mới làm số tham khảo, giống trình bày lại số liệu so sánh khi đổi chính sách kế toán theo VAS 29.

- Khi nào thành term mới? Khái niệm vẫn là nó, chỉ đổi phạm vi hoặc tiêu chí: phiên bản mới. Khái niệm khác hẳn: term mới, mã mới, term cũ chuyển sang ngừng dùng chứ không xóa. "Khách hàng có giao dịch trên app trong 30 ngày" là term mới GT-CUS-002, không phải PB4.

## 8. Từ nào đáng làm term

Phép thử: hai người trong ngân hàng có thể hiểu từ này theo hai cách khác nhau không? Có thì nên là một term.

Đưa vào glossary khi thỏa ít nhất một tiêu chí:

- Dùng để ra quyết định hoặc báo cáo lên trên: KPI, báo cáo NHNN, giới hạn tín dụng.

- Đã từng làm lệch số hoặc gây tranh cãi.

- Có căn cứ là quy định bên ngoài; ghi sai là rủi ro pháp lý.

- Nhiều khối cùng dùng.

Không đưa vào: tên cột, mã trạng thái, thuật ngữ ETL. Những thứ đó thuộc data dictionary.

Cách tìm ứng viên: tách tên và bộ lọc của các metric trên báo cáo cấp Ban điều hành. "Tỷ lệ nợ xấu KHDN theo chi nhánh" tách ra được:

- nợ xấu

- dư nợ cho vay (mẫu số)

- KHDN: hộ kinh doanh có tính không?

- chi nhánh: chi nhánh quản lý hay chi nhánh giải ngân? khách hàng chuyển chi nhánh giữa kỳ thì tính về đâu?

Từ trông hiển nhiên như "chi nhánh" vẫn qua được phép thử.

## 9. Bounded context

Khi mỗi khối dùng một nghĩa và nghĩa nào cũng đúng cho công việc của khối đó, glossary gắn term với context thay vì ép một nghĩa chung.

Khác với mục 1: ở "khách hàng mới", các nghĩa lệch nhau do tai nạn nên tách ra và đặt tên riêng. Ở đây các nghĩa đều hợp lệ và ổn định.

| Context              | "Khách hàng" nghĩa là                                | Vì sao phải như vậy                |
|----------------------|------------------------------------------------------|------------------------------------|
| Phòng chống rửa tiền | Mọi người có giao dịch, kể cả vãng lai không có CIF  | Phạm vi rộng để phát hiện rửa tiền |
| Bán lẻ               | Người có CIF và ít nhất một sản phẩm                 | Phạm vi hẹp để đo doanh số         |
| Tín dụng             | Bên vay; bên bảo lãnh, bên thế chấp là bên liên quan | Gắn với trách nhiệm trả nợ         |

Bounded context (khái niệm từ Domain-Driven Design) là phạm vi mà bên trong nó mỗi từ có đúng một nghĩa. Áp vào glossary:

- Mỗi term thuộc một context: Khách hàng [PCRT], Khách hàng [Bán lẻ], Khách hàng [Tín dụng].

- Trong một context, một từ chỉ ứng với một term.

- Báo cáo đi qua nhiều khối phải nói rõ dùng term của context nào, hoặc dùng một term cấp toàn hàng do Ban điều hành sở hữu.

- Quan hệ giữa các context ghi bằng quan hệ rộng-hẹp: thông thường Khách hàng [Bán lẻ] nằm trong Khách hàng [PCRT].

Liên hệ với kiến trúc mart theo khối, tách biệt hoàn toàn: mỗi mart chính là một bounded context. Mart tự dựng dim riêng, conformed dimension chỉ dùng chung giữa các domain trong cùng mart. Thứ nối các context là định danh kế thừa từ DWH (CIF, surrogate key). Fact của mỗi mart quyết định ai nằm trong phạm vi của mart đó.

## 10. Tóm tắt một trang

| Ý                   | Cần nhớ                                                                                                     |
|---------------------|-------------------------------------------------------------------------------------------------------------|
| Vai trò             | Glossary chốt "đang nói về cái gì"; metric chốt "tính thế nào"; data dictionary chốt "lấy ở đâu"            |
| Term                | Một khái niệm. Mã là định danh không đổi; tên và định nghĩa đổi được                                        |
| Nội hàm, ngoại diên | Định nghĩa là cái thước; dữ liệu trong mart là thứ đo được tại từng ngày; thêm tiêu chí thì tập chỉ hẹp lại |
| Nguồn gốc           | Từ bên ngoài thì ghi nhận theo căn cứ; tự đặt ra thì thiết kế và phê duyệt như một sản phẩm                 |
| Định nghĩa tốt      | Genus và differentia; không vòng quanh, không công thức, không tên bảng, có mốc thời gian                   |
| Quan hệ             | Rộng-hẹp, phân loại đầy đủ, liên quan; cho sẵn quy tắc kiểm tra dữ liệu và bản đồ ảnh hưởng                 |
| Thời gian           | Phiên bản kiểu SCD2; số đã báo cáo giữ theo phiên bản cũ; khái niệm khác hẳn thì tạo term mới               |
| Phạm vi             | Chỉ những từ qua được phép thử "hai người có thể hiểu khác nhau không"                                      |
| Bounded context     | Nghĩa hợp lệ theo khối thì gắn term với context, không ép một nghĩa chung                                   |

Lớp 2 (metric) sẽ biến nội hàm viết bằng lời thành quy tắc tính: measure, cách cộng dồn, bộ lọc, mốc thời gian và các chiều được phép cắt.
