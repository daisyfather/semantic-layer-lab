# Thực hành Học phần 0: Phân loại cột

Bảng `FCT_LOAN_DAILY` của ngân hàng giả lập, chốt số liệu cuối mỗi ngày.

| # | Cột | Mô tả |
|---|---|---|
| 1 | SNAPSHOT_DATE | Ngày chốt số liệu |
| 2 | LOAN_ID | Mã khế ước |
| 3 | BRANCH_CODE | Mã chi nhánh, kiểu NUMBER |
| 4 | DEBT_GROUP | Nhóm nợ 1 đến 5 |
| 5 | OUTSTANDING_BAL_VND | Dư nợ gốc quy đổi VND |
| 6 | INTEREST_RATE | Lãi suất cho vay, %/năm |
| 7 | DAYS_PAST_DUE | Số ngày quá hạn |
| 8 | ACCRUED_INT_TODAY | Lãi dự thu phát sinh trong ngày |
| 9 | DISBURSED_AMT_TODAY | Số tiền giải ngân trong ngày |
| 10 | PROVISION_BAL | Số dư dự phòng cụ thể |
| 11 | MATURITY_DATE | Ngày đáo hạn |
| 12 | FX_RATE | Tỷ giá quy đổi dùng trong ngày |

## Yêu cầu

1. Khai báo grain của bảng bằng một câu: "Một dòng là...".
2. Với mỗi cột, ghi:
    - Thang đo: định danh, thứ bậc, khoảng hay tỷ lệ.
    - Vai trò: thuộc tính (dimension) hay measure.
    - Nếu là measure: loại đại lượng (flow, stock, value-per-unit), cách gộp theo khách hàng hoặc chi nhánh, cách gộp theo thời gian.

Bảng có ít nhất một cột gài bẫy, đừng chỉ nhìn kiểu dữ liệu.

## Bài làm

Grain:

| # | Cột | Thang đo | Vai trò | Loại đại lượng | Gộp theo KH, chi nhánh | Gộp theo thời gian |
|---|---|---|---|---|---|---|
| 1 | SNAPSHOT_DATE | | | | | |
| 2 | LOAN_ID | | | | | |
| 3 | BRANCH_CODE | | | | | |
| 4 | DEBT_GROUP | | | | | |
| 5 | OUTSTANDING_BAL_VND | | | | | |
| 6 | INTEREST_RATE | | | | | |
| 7 | DAYS_PAST_DUE | | | | | |
| 8 | ACCRUED_INT_TODAY | | | | | |
| 9 | DISBURSED_AMT_TODAY | | | | | |
| 10 | PROVISION_BAL | | | | | |
| 11 | MATURITY_DATE | | | | | |
| 12 | FX_RATE | | | | | |

## Nhận xét

(điền sau khi chữa bài)
