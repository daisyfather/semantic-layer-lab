# Giáo trình Semantic Layer cho Data Mart ngân hàng

Cập nhật: 2026-11-30

## 1. Mục tiêu và đầu ra

Sau 16 tuần, bạn tự thiết kế được lớp ngữ nghĩa cho một data mart ngân hàng: glossary, metric, data dictionary và semantic model. Bộ định nghĩa này phải đủ chặt để cả người và AI cùng dùng.

Năng lực đầu ra:

1.  Giải thích được nền lý thuyết của mỗi quyết định thiết kế, gọi đúng tên lý thuyết và tác giả.

2.  Viết được term và định nghĩa đạt chuẩn, quản lý được quan hệ và phiên bản.

3.  Đặc tả được metric: đối tượng đo, loại đại lượng, cách gộp, thời gian, loại metric.

4.  Nối được ba lớp term, metric và cột vật lý, kiểm tra được bằng quy tắc dữ liệu.

5.  Đánh giá được một semantic layer có sẵn (như RPD), chỉ ra chỗ thiếu, kèm trade-off.

6.  Dựng được nền ngữ nghĩa cho AI hỏi đáp dữ liệu và đo được độ chính xác.

Phạm vi: tầng ý nghĩa của dữ liệu. Không đi sâu cấu hình công cụ, hiệu năng truy vấn hay nghiệp vụ chi tiết từng sản phẩm. Ví dụ đều dùng ngân hàng giả lập.

Giả định thời lượng: khoảng 4 giờ mỗi tuần, tức một nửa ngân sách học hằng tuần. Thời lượng khác thì giãn hoặc nén lịch theo tỷ lệ.

## 2. Cách mỗi bài diễn ra

Mỗi bài trả lời đúng một câu hỏi trung tâm và đi qua năm bước cố định:

1.  Vị trí: bài nằm ở đâu trên bản đồ học phần, nối với bài trước thế nào.

2.  Kiến thức nền: khái niệm được công nhận chung, tên lý thuyết, tác giả, nguồn.

3.  Áp vào ngân hàng: điều gì đúng trong bối cảnh ngân hàng, minh họa bằng tối đa một ví dụ.

4.  Áp dụng và trade-off: cách làm, các phương án, mỗi phương án hợp đến đâu và trong bao lâu.

5.  Kiểm tra: một câu hỏi để tự kiểm tra đã hiểu bản chất chưa.

Thực hành gom vào cuối mỗi học phần và làm trên đồ án xuyên suốt (mục 11).

Quy tắc để không sa đà:

- Mỗi bài một khái niệm. Khái niệm mới phát sinh thì ghi lại, để dành cho bài của nó.

- Không đào sâu nghiệp vụ hay triển khai khi lý thuyết của bài chưa xong.

- Câu hỏi ngoài lề đưa vào danh sách chờ, xử lý ở buổi ôn cuối học phần.

- Chỉ sang bài mới khi trả lời được câu kiểm tra.

## 3. Bản đồ học phần

Bước tiếp theo là học lại Học phần 0 cho có hệ thống, rồi mới quay lại phần Metric đang học dở.

![Lộ trình 7 học phần, 16 tuần](images/lo-trinh.png)

lộ trình 7 học phần · 16 tuần

Mỗi học phần dùng kết quả của học phần trước: glossary là đầu vào của metric, metric và dictionary là đầu vào của semantic layer, còn semantic layer là đầu vào của AI.

## 4. Học phần 0: Nền tảng lý thuyết (tuần 1–2)

Mục tiêu: có bộ khái niệm gốc, để mọi quyết định ở các học phần sau đều quy được về một lý thuyết có tên.

| Bài                                         | Câu hỏi trung tâm                                                | Nền lý thuyết                                                                                                  | Điều cần nắm trong ngân hàng                                          |
|---------------------------------------------|------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------|
| 0.1 Thang đo                                | Phép toán nào có nghĩa với một đại lượng?                        | Stevens (1946): định danh, thứ bậc, khoảng, tỷ lệ                                                              | Nhóm nợ là thang thứ bậc: lấy max được, lấy trung bình thì vô nghĩa   |
| 0.2 Mô hình chiều                           | Phép đo và ngữ cảnh tách nhau thế nào?                           | Kimball: fact, dimension, grain, ba loại fact table                                                            | Giao dịch là transaction, dư nợ hằng ngày là periodic snapshot        |
| 0.3 Điều kiện tổng hợp được                 | Khi nào một phép gộp cho kết quả đúng?                           | Lenz và Shoshani (1997): rời nhau, đầy đủ, tương thích loại                                                    | Phân loại nợ phải đầy đủ, không chồng lấn; số dư không cộng theo ngày |
| 0.4 Metadata và tách lớp                    | Vì sao phải tách nghĩa khỏi chỗ lưu?                             | Kiến trúc ba mức ANSI-SPARC (1975); DAMA-DMBOK2, chương Metadata                                               | Quy định đổi thì sửa nghĩa, hệ thống đổi thì sửa chỗ lưu              |
| 0.5 Khám phá nghiệp vụ và hiện thực dữ liệu | Hiểu nghiệp vụ và dữ liệu thế nào để thiết kế ra bảng dùng được? | Kimball: business requirements và data realities; BEAM✲ (Corr và Stagnitto, 2011); Event Storming (Brandolini) | Mô hình hóa hiện thực; nhu cầu chỉ dùng để kiểm tra mô hình           |

Cách học bài 0.5: một buổi, không thêm tuần. Chỉ học khung ba nguồn hiểu biết (quy trình nghiệp vụ, câu hỏi quản trị, hiện thực dữ liệu) và cách mỗi nguồn nối sang glossary và metric. Quy trình khám phá chi tiết (canvas, bộ câu hỏi phỏng vấn) đã có ở phần kiến trúc mart nên không học lại. GQM để dành cho bài 2.1. Phần thực hành gộp vào thực hành Học phần 1.

Thực hành: lấy một fact table của mart giả lập, gắn cho mỗi cột thang đo, loại đại lượng (flow, stock, value-per-unit) và hàm gộp hợp lệ.

Đạt khi: nhìn một cột bất kỳ, nói được nó gộp bằng hàm nào, theo chiều nào, và vì sao.

## 5. Học phần 1: Business glossary (tuần 3)

Phần lý thuyết đã học xong, nội dung có trong tài liệu tổng kết Lớp 1. Tuần 3 dùng để học phần còn thiếu và chốt lại bằng thực hành.

| Bài                   | Câu hỏi trung tâm                                 | Nền lý thuyết                                                                             | Trạng thái                 |
|-----------------------|---------------------------------------------------|-------------------------------------------------------------------------------------------|----------------------------|
| 1.1 Term và khái niệm | Term khác từ ở đâu? Nội hàm, ngoại diên là gì?    | Logic học cổ điển: nội hàm, ngoại diên, quan hệ ngược                                     | Xong                       |
| 1.2 Viết định nghĩa   | Định nghĩa tốt trông thế nào?                     | Genus và differentia; ISO/IEC 11179-4                                                     | Xong                       |
| 1.3 Quan hệ giữa term | Term nối với nhau ra sao?                         | Taxonomy, thesaurus; chuẩn SKOS của W3C (broader, narrower, related, prefLabel, altLabel) | Xong phần ý; chưa học SKOS |
| 1.4 Phiên bản         | Định nghĩa đổi theo thời gian thì xử lý sao?      | Effective dating; SCD Type 2                                                              | Xong                       |
| 1.5 Bounded context   | Cùng một từ mà mỗi khối một nghĩa hợp lệ thì sao? | Evans, Domain-Driven Design (2003)                                                        | Xong                       |

Thực hành: lập glossary 20 đến 30 term cho mart giả lập, đủ trường, có quan hệ và căn cứ. Mỗi term đi qua ba bước của bài 0.5: đặt giả thuyết, đưa nghiệp vụ bác bỏ, kiểm trên dữ liệu.

Đạt khi: mỗi term qua được phép thử "hai người có thể hiểu khác nhau không", và không định nghĩa nào lẫn công thức hay tên bảng.

## 6. Học phần 2: Metric (tuần 4–6)

Mục tiêu: biến nội hàm viết bằng lời thành quy tắc tính có thể kiểm chứng.

| Bài                        | Câu hỏi trung tâm                            | Nền lý thuyết                                                          | Trạng thái                |
|----------------------------|----------------------------------------------|------------------------------------------------------------------------|---------------------------|
| 2.1 Từ mục tiêu đến metric | Đo để quyết định gì?                         | Goal-Question-Metric (Basili và cộng sự)                               | Chưa học                  |
| 2.2 Đối tượng đo           | Đếm cái gì, ở bậc nào?                       | Grain (Kimball); bậc thực thể và cardinality                           | Xong                      |
| 2.3 Loại đại lượng         | Tại một thời điểm hay trong một khoảng?      | Stock và flow (Irving Fisher, 1896); value-per-unit (Lenz và Shoshani) | Xong stock, flow          |
| 2.4 Cộng dồn               | Metric gộp được theo chiều nào?              | Additive, semi-additive, non-additive (Kimball)                        | Đã giới thiệu             |
| 2.5 Phân loại metric       | Metric gốc và metric ghép có những dạng nào? | Simple, ratio, derived, cumulative, conversion (dbt MetricFlow)        | Đã giới thiệu gốc và ghép |
| 2.6 Thời gian trong metric | Kỳ, lũy kế, so cùng kỳ tính thế nào?         | Time spine, to-date, offset                                            | Chưa học                  |
| 2.7 Đặc tả metric          | Một định nghĩa metric đầy đủ gồm gì?         | Mẫu đặc tả; metric trỏ về term thay vì chép lại nội hàm                | Chưa học                  |

Thực hành: đặc tả 10 metric cốt lõi của mart giả lập. Mỗi metric ghi loại metric, đối tượng đo, hàm gộp theo từng chiều và term gốc.

Đạt khi: mỗi metric thỏa ba điều kiện tổng hợp được của Lenz và Shoshani trên mọi chiều được phép cắt.

## 7. Học phần 3: Data dictionary và metadata kỹ thuật (tuần 7–8)

Mục tiêu: nối định nghĩa với dữ liệu vật lý, để mỗi cột biết mình phục vụ term và metric nào.

| Bài                          | Câu hỏi trung tâm                                          | Nền lý thuyết                                       |
|------------------------------|------------------------------------------------------------|-----------------------------------------------------|
| 3.1 Ba loại metadata         | Metadata nghiệp vụ, kỹ thuật và vận hành khác nhau ra sao? | DAMA-DMBOK2, chương Metadata Management             |
| 3.2 Data element             | Một cột được mô tả chuẩn thế nào?                          | ISO/IEC 11179: object class, property, value domain |
| 3.3 Mã và dữ liệu tham chiếu | Ý nghĩa của mã trạng thái nằm ở đâu?                       | Reference data management (DAMA-DMBOK2)             |
| 3.4 Lineage                  | Một con số đi từ nguồn đến báo cáo qua những bước nào?     | Data lineage, impact analysis                       |

Thực hành: lập dictionary cho một fact và các dim của mart giả lập, mỗi cột map ngược lên term hoặc metric.

Đạt khi: chọn một metric bất kỳ, lần ra được đủ cột nguồn và các bước biến đổi.

## 8. Học phần 4: Kiến trúc semantic layer (tuần 9–11)

Mục tiêu: hiểu semantic layer như một trình biên dịch từ câu hỏi nghiệp vụ sang SQL, và đánh giá được semantic layer đang có.

| Bài                                | Câu hỏi trung tâm                              | Nền lý thuyết, tài liệu                                                                                    |
|------------------------------------|------------------------------------------------|------------------------------------------------------------------------------------------------------------|
| 4.1 Lớp logic và lớp vật lý        | Semantic layer tách những gì ra khỏi nhau?     | BusinessObjects Universe; Oracle BI repository ba lớp (Physical, Business Model and Mapping, Presentation) |
| 4.2 Mô hình thực thể và join graph | Máy chọn đường join thế nào?                   | Entity, cardinality, role-playing dimension                                                                |
| 4.3 Bẫy gộp                        | Vì sao SQL đúng cú pháp vẫn ra số sai?         | Fan trap, chasm trap                                                                                       |
| 4.4 Thời gian                      | Lấy thuộc tính SCD2 và ngày chốt đúng thế nào? | As-of join, time spine                                                                                     |
| 4.5 So sánh kiến trúc              | Gắn với công cụ BI hay tách riêng (headless)?  | RPD so với dbt MetricFlow và Cube                                                                          |

Trade-off chính: semantic layer gắn với công cụ BI (như RPD) ổn định và quen thuộc, nhưng chỉ phục vụ được công cụ đó. Semantic layer tách riêng phục vụ được nhiều bên, kể cả AI, nhưng thêm một thành phần phải vận hành.

Thực hành: rà một subject area trong RPD của mart giả lập, xếp các đối tượng vào bốn lớp (glossary, metric, dictionary, semantic) và chỉ ra logic nào đang nằm sai chỗ.

Đạt khi: giải thích được một câu Logical SQL được dịch ra SQL vật lý qua những bước nào, và fan trap được tránh ở bước nào.

## 9. Học phần 5: Governance (tuần 12–13)

Mục tiêu: giữ cho định nghĩa đúng theo thời gian, có người chịu trách nhiệm và có quy trình thay đổi.

| Bài                             | Câu hỏi trung tâm                                      | Nền lý thuyết                                               |
|---------------------------------|--------------------------------------------------------|-------------------------------------------------------------|
| 5.1 Vai trò                     | Ai sở hữu, ai chăm sóc, ai vận hành?                   | Data owner, data steward, data custodian (DAMA-DMBOK2)      |
| 5.2 Vòng đời                    | Term và metric đi qua những trạng thái nào?            | Nháp, đã duyệt, ngừng dùng; change request; certification   |
| 5.3 Kiểm tra sinh từ định nghĩa | Định nghĩa sinh ra quy tắc chất lượng dữ liệu thế nào? | Quan hệ rộng-hẹp, phân loại đầy đủ, phương trình stock-flow |
| 5.4 Đo mức áp dụng              | Làm sao biết glossary đang được dùng thật?             | Chỉ số áp dụng, mô hình mức trưởng thành                    |

Thực hành: thiết kế quy trình đổi định nghĩa cho một term chịu quy định của NHNN, từ lúc đề xuất đến lúc cập nhật báo cáo.

Đạt khi: quy trình trả lời được ba câu: báo cáo cũ theo định nghĩa nào, chuỗi số liệu bị gãy xử lý ra sao, và ai duyệt.

## 10. Học phần 6: Semantic layer làm nền cho AI (tuần 14–16)

Mục tiêu: dùng chính lớp ngữ nghĩa đã dựng để AI trả lời câu hỏi dữ liệu đúng và kiểm chứng được.

| Bài                                          | Câu hỏi trung tâm                                      | Nền lý thuyết, tài liệu                                          |
|----------------------------------------------|--------------------------------------------------------|------------------------------------------------------------------|
| 6.1 Vì sao LLM sai trên dữ liệu doanh nghiệp | Lỗi đến từ mô hình hay từ việc thiếu ngữ nghĩa?        | Benchmark của dbt Labs (2023, 2026); Rumiantsau và Fokeev (2026) |
| 6.2 Hai kiến trúc                            | Để LLM tự viết SQL hay để nó chọn metric và dimension? | Text-to-SQL có ngữ cảnh; truy vấn qua semantic layer             |
| 6.3 Biểu diễn cho máy                        | Glossary và metric lưu dạng nào để máy đọc được?       | Metadata có cấu trúc; knowledge graph                            |
| 6.4 Đánh giá                                 | Đo độ chính xác thế nào cho đúng?                      | Bộ câu hỏi chuẩn; so kết quả chạy thay vì so chuỗi SQL           |

Thực hành: lập bộ 30 câu hỏi kèm đáp án chuẩn trên mart giả lập. Chạy LLM khi có và khi không có đặc tả metric, rồi so độ chính xác.

Đạt khi: chỉ ra được loại câu hỏi nào semantic layer giải được, loại nào vẫn sai, và vì sao.

## 11. Đồ án xuyên suốt

Một mart cho vay của ngân hàng giả lập đi qua cả sáu học phần. Mỗi học phần để lại một sản phẩm, và sản phẩm sau xây trên sản phẩm trước.

| Học phần | Sản phẩm                                           | Dùng lại ở       |
|----------|----------------------------------------------------|------------------|
| 0        | Bảng phân loại cột theo thang đo và loại đại lượng | Học phần 2       |
| 1        | Glossary 20 đến 30 term                            | Học phần 2, 3, 6 |
| 2        | Đặc tả 10 metric cốt lõi                           | Học phần 4, 6    |
| 3        | Data dictionary có map lên term và metric          | Học phần 4, 5    |
| 4        | Bản rà soát RPD theo bốn lớp                       | Học phần 5       |
| 5        | Quy trình đổi định nghĩa                           | Vận hành thật    |
| 6        | Bộ đánh giá 30 câu hỏi                             | Vận hành thật    |

Cuối mỗi học phần có một buổi ôn: xử lý danh sách câu hỏi chờ, rà lại sản phẩm, rồi mới mở học phần sau.

## 12. Tài liệu tham khảo

Nền tảng:

- Stevens, S. S. (1946). [On the Theory of Scales of Measurement](https://www.jstor.org/stable/1671815). Science 103(2684).

- Kimball, R. và Ross, M. (2013). The Data Warehouse Toolkit, 3rd ed. Tóm tắt kỹ thuật: [Kimball Dimensional Modeling Techniques](https://www.kimballgroup.com/data-warehouse-business-intelligence-resources/kimball-techniques/dimensional-modeling/).

- Lenz, H.-J. và Shoshani, A. (1997). [Summarizability in OLAP and Statistical Data Bases](https://sciweavers.org/node/173071). SSDBM 1997.

- Basili, V. R., Caldiera, G. và Rombach, H. D. [The Goal Question Metric Approach](https://umiacs.umd.edu/node/12160).

- Fisher, I. (1896). What is Capital? The Economic Journal.

Glossary và metadata:

- DAMA International. DAMA-DMBOK2: các chương Data Governance, Metadata Management, Reference and Master Data.

- [ISO/IEC 11179-4:2004, Formulation of data definitions](https://www.iso.org/standard/35346.html).

- W3C. [SKOS Simple Knowledge Organization System Reference](https://www.w3.org/TR/skos-reference/).

- UK Government Data Architecture Community. [Business Glossaries Definitions](https://dataarchitecture.blog.gov.uk/wp-content/uploads/sites/220/2020/06/GDAC_Business_Glossaries_Definitions_2020-1.pdf): phân biệt glossary, dictionary, taxonomy, ontology.

- Evans, E. (2003). Domain-Driven Design.

Metric và semantic layer:

- dbt Labs. [Creating metrics, MetricFlow](https://docs.getdbt.com/docs/build/metrics-overview).

- Oracle. [About Layers in the Oracle BI Repository](https://docs.oracle.com/en/middleware/bi/analytics-server/metadata-oas/layers-oracle-bi-repository.html).

- Snowflake. [Why Do We Need Semantic Views?](https://www.snowflake.com/en/blog/engineering/why-we-need-semantic-views/): fan trap, chasm trap.

AI và semantic layer:

- dbt Labs (2026). [Semantic Layer vs. Text-to-SQL: 2026 Benchmark Update](https://docs.getdbt.com/blog/semantic-layer-vs-text-to-sql-2026).

- Rumiantsau, M. và Fokeev, I. (2026). [Semantic Layers for Reliable LLM-Powered Data Analytics](https://arxiv.org/abs/2604.25149).
