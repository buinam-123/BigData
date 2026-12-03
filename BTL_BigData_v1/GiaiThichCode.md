# GIẢI THÍCH CODE: DỰ BÁO CHUYẾN BAY BỊ TRỄ

Tài liệu này giải thích toàn bộ 46 khối code trong notebook `Du_bao_chuyen_bay_tre_KETQUA.ipynb`, dành cho người chưa biết gì về lập trình hay học máy.

**Cách đọc:**

1. Đọc **Phần A** để hiểu dự án làm gì và đi theo những bước nào.
2. Đọc **Phần B** nếu bạn chưa quen Python. Phần này chỉ có những thứ xuất hiện trong notebook.
3. Từ **Phần 0** đến **Phần 11**, mỗi khối code được trình bày theo cùng một thứ tự: vì sao cần nó → đầu vào, đầu ra → code có đánh số dòng → bảng giải thích từng dòng → ví dụ bằng số và toán học → cách đọc kết quả.
4. **Phần C** ghi các điểm dễ hiểu sai hoặc dễ bị hỏi khi bảo vệ bài.

> Số `1 │`, `2 │` ở đầu mỗi dòng code chỉ để đối chiếu với bảng. Muốn chạy code, hãy dùng notebook.
>
> Để xem được công thức và hình, hãy mở file bằng VS Code rồi bấm `Ctrl + Shift + V`.

## Mục lục

  - [Mục lục](#mục-lục)
- [PHẦN A. CÁI SƯỜN CỦA DỰ ÁN](#phần-a-cái-sườn-của-dự-án)
  - [A1. Dự án này làm gì](#a1-dự-án-này-làm-gì)
  - [A2. Khung của dự án](#a2-khung-của-dự-án)
  - [A3. Từng bước làm gì và để làm gì](#a3-từng-bước-làm-gì-và-để-làm-gì)
  - [A4. Đi theo một chuyến bay qua cả dự án](#a4-đi-theo-một-chuyến-bay-qua-cả-dự-án)
  - [A5. Các thư viện được dùng](#a5-các-thư-viện-được-dùng)
- [PHẦN B. PYTHON TỐI THIỂU ĐỂ ĐỌC ĐƯỢC NOTEBOOK](#phần-b-python-tối-thiểu-để-đọc-được-notebook)
  - [B1. Các ký hiệu Python hay gặp](#b1-các-ký-hiệu-python-hay-gặp)
  - [B2. DataFrame và Series](#b2-dataframe-và-series)
  - [B3. Phép groupby](#b3-phép-groupby)
  - [B4. Vài từ học máy cần biết trước](#b4-vài-từ-học-máy-cần-biết-trước)
- [PHẦN 0. CHUẨN BỊ MÔI TRƯỜNG](#phần-0-chuẩn-bị-môi-trường)
  - [Khối 1. Cài đặt thư viện](#khối-1-cài-đặt-thư-viện)
  - [Khối 2. Nạp thư viện và đặt cấu hình](#khối-2-nạp-thư-viện-và-đặt-cấu-hình)
- [PHẦN 1. THU THẬP DỮ LIỆU](#phần-1-thu-thập-dữ-liệu)
  - [Khối 3. Tải dữ liệu và lưu ra CSV](#khối-3-tải-dữ-liệu-và-lưu-ra-csv)
  - [Khối 4. Ép kiểu dữ liệu](#khối-4-ép-kiểu-dữ-liệu)
- [PHẦN 2. EDA, KHÁM PHÁ DỮ LIỆU](#phần-2-eda-khám-phá-dữ-liệu)
  - [Khối 5. Thống kê mô tả, ô trống và dòng trùng](#khối-5-thống-kê-mô-tả-ô-trống-và-dòng-trùng)
  - [Khối 6. Phân bố nhãn Delay](#khối-6-phân-bố-nhãn-delay)
  - [Khối 7. Biến phân loại có nhiều giá trị](#khối-7-biến-phân-loại-có-nhiều-giá-trị)
  - [Khối 8. Tỷ lệ trễ theo hãng và theo thứ](#khối-8-tỷ-lệ-trễ-theo-hãng-và-theo-thứ)
  - [Khối 9. Tỷ lệ trễ theo giờ cất cánh](#khối-9-tỷ-lệ-trễ-theo-giờ-cất-cánh)
  - [Khối 10. Phân phối thời lượng bay và giờ bay](#khối-10-phân-phối-thời-lượng-bay-và-giờ-bay)
  - [Khối 11. Ma trận tương quan](#khối-11-ma-trận-tương-quan)
  - [Khối 12. Tạo cột ngày từ thứ tự dòng](#khối-12-tạo-cột-ngày-từ-thứ-tự-dòng)
- [PHẦN 3. LÀM SẠCH DỮ LIỆU](#phần-3-làm-sạch-dữ-liệu)
  - [Khối 13. Bỏ dòng lỗi](#khối-13-bỏ-dòng-lỗi)
- [PHẦN 4. TẠO ĐẶC TRƯNG](#phần-4-tạo-đặc-trưng)
  - [Khối 14. Hàm tạo đặc trưng](#khối-14-hàm-tạo-đặc-trưng)
  - [Khối 15. Kiểm tra đặc trưng mới](#khối-15-kiểm-tra-đặc-trưng-mới)
- [PHẦN 5. CHIA DỮ LIỆU THEO THỜI GIAN](#phần-5-chia-dữ-liệu-theo-thời-gian)
  - [Khối 16. Chia train và test](#khối-16-chia-train-và-test)
  - [Khối 17. Mã hóa tần suất](#khối-17-mã-hóa-tần-suất)
  - [Khối 18. Chọn cột đầu vào](#khối-18-chọn-cột-đầu-vào)
- [PHẦN 6. BÀI TOÁN A: PHÂN LOẠI CHUYẾN BAY TRỄ](#phần-6-bài-toán-a-phân-loại-chuyến-bay-trễ)
  - [Khối 19. Xây dựng ba mô hình](#khối-19-xây-dựng-ba-mô-hình)
  - [Khối 20. Chuẩn bị kiểm định chéo theo thời gian](#khối-20-chuẩn-bị-kiểm-định-chéo-theo-thời-gian)
  - [Khối 21. Chạy kiểm định chéo cho ba mô hình](#khối-21-chạy-kiểm-định-chéo-cho-ba-mô-hình)
  - [Khối 22. Tinh chỉnh GBT và chọn mô hình](#khối-22-tinh-chỉnh-gbt-và-chọn-mô-hình)
  - [Khối 23. Chọn ngưỡng quyết định](#khối-23-chọn-ngưỡng-quyết-định)
- [PHẦN 7. ĐÁNH GIÁ PHÂN LOẠI TRÊN TẬP TEST](#phần-7-đánh-giá-phân-loại-trên-tập-test)
  - [Khối 24. Chấm điểm trên tập test](#khối-24-chấm-điểm-trên-tập-test)
  - [Khối 25. Báo cáo chi tiết và ma trận nhầm lẫn](#khối-25-báo-cáo-chi-tiết-và-ma-trận-nhầm-lẫn)
  - [Khối 26. Đường cong ROC và Precision–Recall](#khối-26-đường-cong-roc-và-precisionrecall)
  - [Khối 27. Phân tích lỗi](#khối-27-phân-tích-lỗi)
- [PHẦN 8. BÀI TOÁN B: DỰ BÁO TỶ LỆ TRỄ THEO GIỜ](#phần-8-bài-toán-b-dự-báo-tỷ-lệ-trễ-theo-giờ)
  - [Khối 28. Gom dữ liệu thành chuỗi thời gian](#khối-28-gom-dữ-liệu-thành-chuỗi-thời-gian)
  - [Khối 29. Vẽ chuỗi và biểu đồ ACF](#khối-29-vẽ-chuỗi-và-biểu-đồ-acf)
  - [Khối 30. Tạo đặc trưng cho dự báo](#khối-30-tạo-đặc-trưng-cho-dự-báo)
  - [Khối 31. Thước đo dự báo](#khối-31-thước-đo-dự-báo)
  - [Khối 32. Ba mô hình dự báo và kiểm định chéo](#khối-32-ba-mô-hình-dự-báo-và-kiểm-định-chéo)
  - [Khối 33. Thi thật trên test, so với cách đoán đơn giản](#khối-33-thi-thật-trên-test-so-với-cách-đoán-đơn-giản)
  - [Khối 34. Vẽ dự báo và phần dư](#khối-34-vẽ-dự-báo-và-phần-dư)
- [PHẦN 9. SO SÁNH SPARK VÀ MỘT MÁY](#phần-9-so-sánh-spark-và-một-máy)
  - [Khối 35. Hàm đo thời gian và RAM](#khối-35-hàm-đo-thời-gian-và-ram)
  - [Khối 36. Tạo file dữ liệu ×1, ×2, ×4](#khối-36-tạo-file-dữ-liệu-1-2-4)
  - [Khối 37. Khởi động Spark](#khối-37-khởi-động-spark)
  - [Khối 38. Thí nghiệm 1: đọc, lọc, thống kê](#khối-38-thí-nghiệm-1-đọc-lọc-thống-kê)
  - [Khối 39. Vẽ kết quả thí nghiệm 1](#khối-39-vẽ-kết-quả-thí-nghiệm-1)
  - [Khối 40. Thí nghiệm 2: huấn luyện GBT](#khối-40-thí-nghiệm-2-huấn-luyện-gbt)
  - [Khối 41. Tắt Spark](#khối-41-tắt-spark)
- [PHẦN 10. DEMO](#phần-10-demo)
  - [Khối 42. Lưu mô hình ra file](#khối-42-lưu-mô-hình-ra-file)
  - [Khối 43. Hàm dự đoán một chuyến bay](#khối-43-hàm-dự-đoán-một-chuyến-bay)
  - [Khối 44. Cùng một chuyến, đổi giờ bay](#khối-44-cùng-một-chuyến-đổi-giờ-bay)
  - [Khối 45. Giao diện nhập liệu](#khối-45-giao-diện-nhập-liệu)
- [PHẦN 11. TỔNG KẾT](#phần-11-tổng-kết)
  - [Khối 46. In lại các bảng kết quả](#khối-46-in-lại-các-bảng-kết-quả)
- [PHẦN C. NHỮNG ĐIỂM DỄ HIỂU SAI, DỄ BỊ HỎI](#phần-c-những-điểm-dễ-hiểu-sai-dễ-bị-hỏi)
  - [C1. Nhận xét trong notebook cần sửa trước khi nộp](#c1-nhận-xét-trong-notebook-cần-sửa-trước-khi-nộp)
  - [C2. Điểm yếu của phương pháp nên biết](#c2-điểm-yếu-của-phương-pháp-nên-biết)
  - [C3. Câu hỏi thường gặp](#c3-câu-hỏi-thường-gặp)
  - [C4. Bảng tra các biến quan trọng](#c4-bảng-tra-các-biến-quan-trọng)

---

# PHẦN A. CÁI SƯỜN CỦA DỰ ÁN

## A1. Dự án này làm gì

Ta có một bảng **539.383 chuyến bay** nội địa Mỹ. Mỗi dòng là một chuyến bay, kèm câu trả lời "chuyến đó có trễ không". Máy tính học từ các chuyến cũ để trả lời hai câu hỏi:

| | Bài toán A: Phân loại | Bài toán B: Dự báo |
|---|---|---|
| Câu hỏi | *Chuyến bay này có bị trễ không?* | *Giờ tới có bao nhiêu % chuyến bay bị trễ?* |
| Một dòng dữ liệu là | 1 chuyến bay | 1 giờ (gom nhiều chuyến) |
| Câu trả lời | 0 (đúng giờ) hoặc 1 (trễ) | Một con số, ví dụ 0,48 = 48% |
| Nằm ở | Phần 6, 7 | Phần 8 |

Ngoài ra, dự án còn so sánh hai cách xử lý dữ liệu: **một máy** (pandas, scikit-learn) và **Spark** (công cụ dữ liệu lớn). Phần này nằm ở Phần 9.

## A2. Khung của dự án

```text
 ┌─────────────┐    ┌─────────────┐    ┌─────────────┐    ┌──────────────┐
 │ 1. THU THẬP │───►│   2. EDA    │───►│ 3. LÀM SẠCH │───►│ 4. TẠO       │
 │ tải bảng dữ │    │ xem dữ liệu │    │ bỏ dòng sai │    │ ĐẶC TRƯNG    │
 │ liệu về     │    │ có quy luật?│    │             │    │ thêm cột mới │
 └─────────────┘    └─────────────┘    └─────────────┘    └──────┬───────┘
                                                                 │
                         ┌───────────────────────────────────────┘
                         ▼
        ┌───────────────────────────────────────────┐
        │ 5. CHIA THEO THỜI GIAN                    │
        │ ngày 1 ────────────► 25 │ ngày 26 ──► 31  │
        │      TRAIN (để học)     │  TEST (để thi)  │
        └───────┬───────────────────────────┬───────┘
                ▼                           ▼
   ┌─────────────────────────┐  ┌─────────────────────────┐
   │ 6–7. BÀI TOÁN A         │  │ 8. BÀI TOÁN B           │
   │ Chuyến này trễ không?   │  │ Giờ tới bao nhiêu % trễ?│
   └────────────┬────────────┘  └────────────┬────────────┘
                └─────────────┬──────────────┘
                              ▼
        ┌──────────────────┐  ┌──────────┐  ┌──────────────┐
        │ 9. SPARK vs      │─►│ 10. DEMO │─►│ 11. TỔNG KẾT │
        │    MỘT MÁY       │  │          │  │              │
        └──────────────────┘  └──────────┘  └──────────────┘
```

## A3. Từng bước làm gì và để làm gì

| Phần | Làm gì | Để làm gì | Kết quả để lại cho bước sau |
|:-:|---|---|---|
| 0 | Nạp thư viện, đặt cấu hình | Có đủ "đồ nghề" | `np`, `pd`, `plt`, `RANDOM_STATE` |
| 1 | Tải bảng dữ liệu từ OpenML | Có nguyên liệu | `df_raw` (bản gốc), `df` (bản làm việc) |
| 2 | Thống kê, vẽ biểu đồ | Biết cái gì liên quan đến trễ, dữ liệu có lỗi gì | Hiểu biết, và cột `ngay_thu` |
| 3 | Bỏ 4 chuyến có thời lượng bay bằng 0 | Không để máy học từ dữ liệu sai | `df` sạch, 539.379 dòng |
| 4 | Thêm 10 cột mới như giờ, buổi, tuyến bay | Đưa thông tin về dạng máy dễ học | `df` có thêm cột |
| 5 | Chia 25 ngày đầu để học, 6 ngày cuối để thi | Chấm điểm trung thực | `X_train`, `y_train`, `X_test`, `y_test` |
| 6 | Huấn luyện 3 mô hình, chọn mô hình và ngưỡng | Có mô hình tốt nhất | `mo_hinh_tot_nhat`, `NGUONG_TOT` |
| 7 | Chấm điểm trên tập test | Biết mô hình giỏi tới đâu | `bang_test` |
| 8 | Gom theo giờ, dự báo tỷ lệ trễ | Giải bài toán B | `bang_ts` |
| 9 | Đo thời gian và RAM của Spark và một máy | Biết khi nào cần công cụ dữ liệu lớn | `bang_tn1`, `bang_tn2` |
| 10 | Lưu mô hình, viết hàm dự đoán | Dùng được trong thực tế | file `.joblib`, hàm `du_doan_chuyen_bay` |
| 11 | In lại các bảng kết quả | Viết báo cáo | |

## A4. Đi theo một chuyến bay qua cả dự án

Đây là một chuyến bay có thật trong tập test (ngày 26). Hãy xem nó biến đổi thế nào:

```text
BƯỚC 1  Dữ liệu gốc
        US | PHX → CLT | DayOfWeek 7 | Time 15 | Length 222 | Delay 0
              │
BƯỚC 4  Tạo đặc trưng
        giờ đi = 15 // 60 = 0h      buổi = Sang_som
        giờ đến = (15+222)//60 = 3h nhóm độ dài = Dai
        cuối tuần = 1               tuyến = PHX_CLT
              │
BƯỚC 5  Mã hóa tần suất (đếm trong train)
        PHX có 12.297 chuyến đi     tuyến PHX_CLT có 201 chuyến
              │
BƯỚC 6  Mô hình Logistic Regression tính
        điểm số z = −1,17   ──►   xác suất trễ = 23,7%
              │
BƯỚC 7  So với ngưỡng 0,5
        23,7% < 50%  ──►  dự đoán ĐÚNG GIỜ.  Thực tế: đúng giờ ✔
```

Cách tính ra con số 23,7% được làm từng bước ở Khối 19.

## A5. Các thư viện được dùng

**Thư viện** là bộ code người khác đã viết sẵn, ta chỉ việc gọi ra dùng.

| Thư viện | Ví như | Dùng để | Tên viết tắt |
|---|---|---|---|
| pandas | Excel chạy bằng code | Đọc, lọc, gom nhóm bảng dữ liệu | `pd` |
| NumPy | Máy tính bỏ túi cho hàng triệu số | Tính sin, cos, trung bình | `np` |
| Matplotlib | Bút vẽ | Vẽ biểu đồ | `plt` |
| seaborn | Bút vẽ có sẵn mẫu đẹp | Vẽ biểu đồ thống kê | `sns` |
| scikit-learn | Hộp mô hình học máy | Tiền xử lý, huấn luyện, chấm điểm | `sklearn` |
| statsmodels | Hộp công cụ thống kê | Vẽ biểu đồ tự tương quan (ACF) | |
| PySpark | Đội công nhân chia việc | Xử lý dữ liệu lớn song song | `F` cho các hàm |
| psutil | Đồng hồ đo RAM | Đo bộ nhớ đang dùng | |
| joblib | Hộp đóng gói | Lưu mô hình ra file | |
| ipywidgets | Nút bấm, thanh kéo | Làm form nhập liệu | `widgets` |
| `os`, `time`, `gc`, `threading`, `warnings` | Có sẵn trong Python | Làm việc với file, thời gian, RAM, luồng | |

---

# PHẦN B. PYTHON TỐI THIỂU ĐỂ ĐỌC ĐƯỢC NOTEBOOK

## B1. Các ký hiệu Python hay gặp

| Viết | Đọc là | Ví dụ |
|---|---|---|
| `x = 5` | Cất số 5 vào hộp tên `x` | Sau đó gõ `x` là lấy ra 5 |
| `"abc"` | Chuỗi chữ | `"Delay"` là tên một cột |
| `[a, b, c]` | Danh sách (list) | `[1, 2, 4]` |
| `{"a": 1}` | Từ điển (dict): khóa → giá trị | `{"Airline": 18}["Airline"]` cho ra 18 |
| `ham(x)` | Gọi hàm, đưa `x` vào | `len([7, 8])` cho ra 2 |
| `ham(a, ten=5)` | Đưa thêm tùy chọn có tên | `round=True`, `ax=...` |
| `vat.lam_gi()` | Bảo `vat` tự làm một việc | `df.head()`: bảng `df`, cho xem 5 dòng đầu |
| `a.b().c().d()` | Làm nối tiếp từ trái sang phải | Kết quả bước trước là đầu vào bước sau |
| `# ...` | Ghi chú, máy bỏ qua | |
| `for c in ds:` | Lặp: lần lượt lấy từng phần tử | Các dòng thụt vào là việc được lặp |
| `if ...: else:` | Nếu … thì …, ngược lại … | |
| `def f(x): return y` | Định nghĩa hàm mới tên `f` | |
| `lambda s: s + 1` | Hàm viết gọn trong một dòng, không tên | Nhận `s`, trả về `s + 1` |
| `[g * 2 for g in ds]` | Tạo danh sách mới từ danh sách cũ | `[1, 2]` → `[2, 4]` |
| `f"Có {n} dòng"` | Chuỗi có chỗ trống, điền giá trị `n` vào | `"Có 5 dòng"` |
| `f"{x:.3f}"` | Điền `x` với 3 số lẻ | `0.54321` → `0.543` |
| `f"{n:,}"` | Điền `n` có dấu phẩy phần nghìn | `539383` → `539,383` |
| `a // b` và `a % b` | Chia lấy phần nguyên, chia lấy dư | `615 // 60 = 10`, `615 % 60 = 15` |
| `a ** 2` | Lũy thừa | `3 ** 2 = 9` |
| `;` | Ngăn hai lệnh viết cùng một dòng | |

## B2. DataFrame và Series

**DataFrame** là một bảng. **Series** là một cột của bảng đó.

```text
            df (DataFrame)                          df["Delay"] (Series)
 index  Airline  AirportFrom  Delay                  index
   0      CO        SFO         1                      0     1
   1      US        PHX         1        ──►           1     1
   2      AS        ANC         0                      2     0
```

| Viết | Kết quả |
|---|---|
| `df["Delay"]` | Một cột |
| `df[["Airline", "Delay"]]` | Bảng con gồm 2 cột (hai lớp ngoặc vuông) |
| `df["Length"] > 0` | Cột đúng/sai: `True, True, False, …` |
| `df[df["Length"] > 0]` | Chỉ giữ các dòng `True` |
| `df["moi"] = ...` | Thêm cột mới |
| `df.iloc[3]` | Lấy dòng theo vị trí (đếm từ 0) |
| `df.loc["ten", "cot"]` | Lấy ô theo tên dòng và tên cột |

## B3. Phép groupby

`groupby` là phép được dùng nhiều nhất trong notebook. Nó **tách nhóm → tính trên từng nhóm → ghép lại**.

```text
df.groupby("Airline")["Delay"].mean()

 Airline Delay          tách nhóm              tính mean       ghép lại
   WN      1           WN: 1, 1, 0     ──►    2/3 = 0,67       WN  0,67
   AA      0    ──►                                      ──►   AA  0,50
   WN      1           AA: 0, 1        ──►    1/2 = 0,50
   WN      0
   AA      1
```

**Mẹo rất quan trọng:** `Delay` chỉ có 0 và 1, nên **trung bình của `Delay` chính là tỷ lệ chuyến bị trễ**. Ví dụ `(1 + 1 + 0) / 3 = 0,67`, tức 67% chuyến trễ. Cả notebook dùng mẹo này.

## B4. Vài từ học máy cần biết trước

| Từ | Nghĩa |
|---|---|
| **Đặc trưng** (feature), ký hiệu `X` | Thông tin đầu vào: giờ bay, hãng, sân bay… |
| **Nhãn** (label), ký hiệu `y` | Đáp án cần đoán: `Delay` |
| **Mô hình** (model) | Công thức biến `X` thành dự đoán của `y` |
| **Huấn luyện** (`fit`) | Cho mô hình xem `X` và `y` để tự tìm công thức |
| **Dự đoán** (`predict`) | Đưa `X` mới vào, lấy câu trả lời |
| **Train / Test** | Dữ liệu để học / dữ liệu để thi |
| **Rò rỉ dữ liệu** (leakage) | Mô hình lỡ thấy thông tin mà thực tế chưa thể biết, giống lộ đề thi |
| **Siêu tham số** | Nút vặn do người chọn trước khi học, ví dụ số cây |

---

# PHẦN 0. CHUẨN BỊ MÔI TRƯỜNG

## Khối 1. Cài đặt thư viện

**Vì sao cần:** máy phải có sẵn các thư viện thì các khối sau mới chạy được. Khối này chỉ cần chạy một lần trên mỗi máy.

**Đầu vào:** kết nối Internet. **Đầu ra:** các thư viện nằm trong máy. Hiện cả hai dòng đều bắt đầu bằng `#`, nên khối này **không làm gì**.

*Trong notebook: ô code thứ 1, mang số `[47]` ở lề trái.*

```python
 1 │ # Bỏ dấu # ở dòng dưới để cài đặt nếu máy chưa có
 2 │ # !pip install pandas numpy matplotlib seaborn scikit-learn statsmodels pyspark psutil joblib
```

| Phần của dòng 2 | Ý nghĩa |
|---|---|
| `#` | Biến dòng thành ghi chú. Xóa `#` đi thì lệnh mới chạy |
| `!` | Báo cho Jupyter: đây là lệnh của hệ điều hành, không phải Python |
| `pip install` | Chương trình tải và cài thư viện Python |
| `pandas numpy …` | Danh sách thư viện cần cài |

## Khối 2. Nạp thư viện và đặt cấu hình

**Vì sao cần:** cài thư viện giống như mua dụng cụ về nhà. `import` giống như lấy dụng cụ ra bàn. Mỗi lần mở notebook đều phải làm lại bước này.

**Đầu vào:** các thư viện đã cài. **Đầu ra:** các tên `np`, `pd`, `plt`, `sns`… dùng được ở mọi khối sau, hằng số `RANDOM_STATE` và thư mục `data`.

*Trong notebook: ô code thứ 2, mang số `[48]` ở lề trái.*

```python
 1 │ import os, time, gc, threading, warnings
 2 │ import numpy as np
 3 │ import pandas as pd
 4 │ import matplotlib.pyplot as plt
 5 │ import seaborn as sns
 6 │ import psutil, joblib
 7 │ import sklearn
 8 │
 9 │ warnings.filterwarnings("ignore")
10 │ plt.rcParams["figure.figsize"] = (12, 4)
11 │ sns.set_theme(style="whitegrid")
12 │
13 │ RANDOM_STATE = 42
14 │ np.random.seed(RANDOM_STATE)
15 │ os.makedirs("data", exist_ok=True)
16 │
17 │ print("pandas :", pd.__version__)
18 │ print("numpy  :", np.__version__)
19 │ print("sklearn:", sklearn.__version__)
```

| Dòng | Đoạn code | Thư viện | Đầu vào | Nó làm gì | Đầu ra |
|:-:|---|---|---|---|---|
| 1 | `import os, time, gc, threading, warnings` | Có sẵn trong Python | Tên 5 thư viện | Nạp công cụ làm việc với: hệ điều hành, đồng hồ, dọn RAM, luồng chạy song song, cảnh báo | 5 tên dùng được |
| 2 | `import numpy as np` | NumPy | – | Nạp NumPy, đặt tên ngắn là `np` | `np` |
| 3 | `import pandas as pd` | pandas | – | Nạp pandas, đặt tên ngắn là `pd` | `pd` |
| 4 | `import matplotlib.pyplot as plt` | Matplotlib | – | Nạp phần vẽ hình `pyplot` | `plt` |
| 5 | `import seaborn as sns` | seaborn | – | Nạp thư viện vẽ biểu đồ thống kê | `sns` |
| 6 | `import psutil, joblib` | psutil, joblib | – | Nạp công cụ đo RAM (dùng ở Phần 9) và lưu mô hình (Phần 10) | `psutil`, `joblib` |
| 7 | `import sklearn` | scikit-learn | – | Nạp thư viện học máy, ở đây chỉ để in phiên bản | `sklearn` |
| 9 | `warnings.filterwarnings("ignore")` | warnings | `"ignore"` = bỏ qua | Ẩn các dòng cảnh báo cho dễ nhìn. Lỗi thật vẫn hiện | Không có |
| 10 | `plt.rcParams["figure.figsize"] = (12, 4)` | Matplotlib | Rộng 12 inch, cao 4 inch | Đặt kích thước mặc định cho mọi hình | Không có |
| 11 | `sns.set_theme(style="whitegrid")` | seaborn | Tên kiểu `whitegrid` | Đặt nền trắng có lưới cho mọi hình | Không có |
| 13 | `RANDOM_STATE = 42` | Python | Số 42 (số nào cũng được) | Cất "hạt giống ngẫu nhiên" vào một hằng số | `RANDOM_STATE` |
| 14 | `np.random.seed(RANDOM_STATE)` | NumPy | 42 | Cố định dãy số ngẫu nhiên, để chạy lại vẫn ra kết quả cũ | Không có |
| 15 | `os.makedirs("data", exist_ok=True)` | os | Tên thư mục; `exist_ok=True` = có rồi thì thôi, đừng báo lỗi | Tạo thư mục `data` để chứa file CSV | Thư mục `data/` |
| 17 | `print("pandas :", pd.__version__)` | Python, pandas | Số phiên bản nằm trong `__version__` | In phiên bản pandas | `2.2.3` |
| 18 | `print("numpy  :", np.__version__)` | Python, NumPy | – | In phiên bản NumPy | `2.4.6` |
| 19 | `print("sklearn:", sklearn.__version__)` | Python, scikit-learn | – | In phiên bản scikit-learn | `1.6.1` |

**"Hạt giống ngẫu nhiên" là gì?** Máy tính tạo số ngẫu nhiên bằng công thức, bắt đầu từ một con số gọi là *seed*. Cùng seed thì ra cùng dãy số:

```text
seed = 42  ──►  51, 92, 14, 71, …     chạy lại  ──►  51, 92, 14, 71, …   (giống hệt)
không đặt  ──►   8, 33, 60,  5, …     chạy lại  ──►  77, 12, 49, 30, …   (khác nhau)
```

Nhờ đó người chấm chạy lại notebook sẽ ra kết quả gần như giống bạn.

---

# PHẦN 1. THU THẬP DỮ LIỆU

## Khối 3. Tải dữ liệu và lưu ra CSV

**Vì sao cần:** không có dữ liệu thì không có gì để học. Khối này tải một lần, lưu ra file, các lần sau đọc từ file cho nhanh và không cần mạng.

**Đầu vào:** mã bộ dữ liệu 1169 trên OpenML, hoặc file `data/airlines.csv` nếu đã có. **Đầu ra:** bảng `df_raw` gồm 539.383 dòng × 8 cột.

```text
            Đã có data/airlines.csv chưa?
                 │                │
                CÓ              CHƯA
                 │                │
         đọc file (nhanh)   tải từ OpenML ──► lưu thành CSV
                 │                │
                 └──────► df_raw ◄┘
```

*Trong notebook: ô code thứ 3, mang số `[3]` ở lề trái.*

```python
 1 │ from sklearn.datasets import fetch_openml
 2 │
 3 │ DUONG_DAN_CSV = "data/airlines.csv"
 4 │
 5 │ if os.path.exists(DUONG_DAN_CSV):
 6 │     df_raw = pd.read_csv(DUONG_DAN_CSV)
 7 │     print("✔ Đọc dữ liệu từ file có sẵn:", DUONG_DAN_CSV)
 8 │ else:
 9 │     print("Đang tải từ OpenML (lần đầu có thể mất 1–2 phút)...")
10 │     airlines = fetch_openml(data_id=1169, as_frame=True, parser="auto")
11 │     df_raw = airlines.frame
12 │     df_raw.to_csv(DUONG_DAN_CSV, index=False)      # lưu lại để lần sau đọc nhanh
13 │     print("✔ Đã tải và lưu vào", DUONG_DAN_CSV)
14 │
15 │ print("Kích thước:", df_raw.shape)
16 │ df_raw.head()
```

| Dòng | Đoạn code | Thư viện | Đầu vào | Nó làm gì | Đầu ra |
|:-:|---|---|---|---|---|
| 1 | `from sklearn.datasets import fetch_openml` | scikit-learn | – | Lấy riêng hàm `fetch_openml` ra dùng | Hàm `fetch_openml` |
| 3 | `DUONG_DAN_CSV = "data/airlines.csv"` | Python | Chuỗi đường dẫn | Cất đường dẫn vào biến, sau này muốn đổi chỉ sửa một chỗ | `DUONG_DAN_CSV` |
| 5 | `if os.path.exists(DUONG_DAN_CSV):` | os | Đường dẫn file | Hỏi: file này có tồn tại không? | `True` hoặc `False` |
| 6 | `df_raw = pd.read_csv(DUONG_DAN_CSV)` | pandas | Đường dẫn file CSV | Đọc file thành bảng | DataFrame `df_raw` |
| 7 | `print("✔ Đọc dữ liệu từ file có sẵn:"` | Python | – | Báo cho người dùng biết | Dòng chữ |
| 8 | `else:` | Python | – | Nếu file chưa có thì làm các dòng thụt vào bên dưới | – |
| 9 | `print("Đang tải từ OpenML` | Python | – | Báo là đang tải | Dòng chữ |
| 10 | `airlines = fetch_openml(data_id=1169, as_f…` | scikit-learn | `data_id`: mã bộ dữ liệu. `as_frame=True`: trả về dạng bảng pandas. `parser="auto"`: tự chọn cách đọc file | Tải dữ liệu từ trang OpenML | Một gói chứa bảng và thông tin kèm theo |
| 11 | `df_raw = airlines.frame` | scikit-learn | Gói `airlines` | Lấy riêng phần bảng | DataFrame `df_raw` |
| 12 | `df_raw.to_csv(DUONG_DAN_CSV, index=False)` | pandas | Đường dẫn; `index=False` = không ghi cột số thứ tự dòng | Lưu bảng ra file | File CSV trên đĩa |
| 13 | `print("✔ Đã tải và lưu vào"` | Python | – | Báo đã xong | Dòng chữ |
| 15 | `print("Kích thước:", df_raw.shape)` | pandas | `df_raw` | `.shape` cho biết (số dòng, số cột) | `(539383, 8)` |
| 16 | `df_raw.head()` | pandas | `df_raw` | Lấy 5 dòng đầu. Ở dòng cuối của ô, Jupyter tự hiển thị kết quả | Bảng 5 dòng |

**Đọc kết quả:**

| Airline | Flight | AirportFrom | AirportTo | DayOfWeek | Time | Length | Delay |
|---|---|---|---|---|---|---|---|
| CO | 269 | SFO | IAH | 3 | 15 | 205 | 1 |

Dòng này nghĩa là: hãng CO, chuyến số 269, bay từ SFO đến IAH, vào **thứ Tư** (1 = thứ Hai nên 3 = thứ Tư), cất cánh lúc 0h15 (15 phút sau nửa đêm), bay 205 phút, và **bị trễ**.

## Khối 4. Ép kiểu dữ liệu

**Vì sao cần:** dữ liệu tải về lưu `Delay` và `DayOfWeek` dưới dạng phân loại (chữ `'1'`), không phải số `1`. Với chữ thì không tính trung bình được. Khối này đưa mỗi cột về đúng kiểu.

**Đầu vào:** `df_raw`. **Đầu ra:** `df`, bảng làm việc chính, có 3 cột chữ và 5 cột số.

*Trong notebook: ô code thứ 4, mang số `[4]` ở lề trái.*

```python
 1 │ df = df_raw.copy()
 2 │
 3 │ cot_phan_loai_goc = ["Airline", "AirportFrom", "AirportTo"]
 4 │ cot_so_goc = ["Flight", "DayOfWeek", "Time", "Length", "Delay"]
 5 │
 6 │ for c in cot_phan_loai_goc:
 7 │     df[c] = df[c].astype(str).str.strip()
 8 │ for c in cot_so_goc:
 9 │     # astype(str) trước để xử lý được cả trường hợp cột đang là 'category'
10 │     df[c] = pd.to_numeric(df[c].astype(str), errors="coerce")
11 │
12 │ df.info()
```

| Dòng | Đoạn code | Thư viện | Đầu vào | Nó làm gì | Đầu ra |
|:-:|---|---|---|---|---|
| 1 | `df = df_raw.copy()` | pandas | `df_raw` | Tạo bản sao độc lập. Sửa `df` thì `df_raw` vẫn còn nguyên | DataFrame `df` |
| 3 | `cot_phan_loai_goc = ["Airline", "AirportFr…` | Python | 3 tên cột | Liệt kê các cột chữ | List |
| 4 | `cot_so_goc = ["Flight", "DayOfWeek", "Time…` | Python | 5 tên cột | Liệt kê các cột số | List |
| 6 | `for c in cot_phan_loai_goc:` | Python | List 3 cột | Lặp 3 lần, mỗi lần `c` là một tên cột | `c` |
| 7 | `df[c] = df[c].astype(str).str.strip()` | pandas | Một cột | `astype(str)`: đổi sang chữ. `.str.strip()`: cắt khoảng trắng hai đầu, `" SFO "` → `"SFO"` | Cột chữ sạch |
| 8 | `for c in cot_so_goc:` | Python | List 5 cột | Lặp 5 lần | `c` |
| 10 | `df[c] = pd.to_numeric(df[c].astype(str), e…` | pandas | Cột đã đổi sang chữ; `errors="coerce"` = gặp thứ không đổi được thì ghi `NaN` (ô trống) | Đổi chữ thành số | Cột số |
| 12 | `df.info()` | pandas | `df` | In tóm tắt: tên cột, số ô có dữ liệu, kiểu, RAM | Bảng tóm tắt |

**Vì sao phải đổi sang chữ rồi mới đổi sang số?** Vì cột đang ở kiểu `category`. Đi đường vòng qua chữ thì xử lý được cả hai trường hợp: cột là `category` (vừa tải về) hoặc đã là số (đọc từ CSV).

```text
category '1'  ──astype(str)──►  "1"  ──to_numeric──►  1
số       1    ──astype(str)──►  "1"  ──to_numeric──►  1
chữ     "abc" ──astype(str)──► "abc" ──to_numeric──►  NaN   (nhờ errors="coerce")
```

**Đọc kết quả:** cả 8 cột đều `539383 non-null`, tức **không có ô trống**. `object` là kiểu chữ, `int64` là kiểu số nguyên.

---

# PHẦN 2. EDA, KHÁM PHÁ DỮ LIỆU

**EDA** (Exploratory Data Analysis) là bước nhìn kỹ dữ liệu trước khi làm mô hình, giống bác sĩ khám trước khi kê đơn.

## Khối 5. Thống kê mô tả, ô trống và dòng trùng

**Vì sao cần:** phát hiện giá trị vô lý, ô trống và dòng bị lặp.

**Đầu vào:** `df`. **Đầu ra:** bảng thống kê, số ô trống mỗi cột, số dòng trùng.

*Trong notebook: ô code thứ 5, mang số `[5]` ở lề trái.*

```python
 1 │ display(df.describe().T)
 2 │
 3 │ print("Số giá trị thiếu mỗi cột:")
 4 │ print(df.isnull().sum())
 5 │ print("\nSố dòng trùng lặp:", df.duplicated().sum())
```

| Dòng | Đoạn code | Thư viện | Đầu vào | Nó làm gì | Đầu ra |
|:-:|---|---|---|---|---|
| 1 | `display(df.describe().T)` | pandas, Jupyter | `df` | `describe()` tính thống kê các cột số. `.T` xoay bảng (dòng thành cột) cho dễ đọc. `display` hiển thị bảng đẹp | Bảng thống kê |
| 3 | `print("Số giá trị thiếu mỗi cột:")` | Python | – | In tiêu đề | Dòng chữ |
| 4 | `print(df.isnull().sum())` | pandas | `df` | `isnull()` đánh dấu ô trống là `True`. `sum()` cộng lại theo cột (`True` tính là 1) | Số ô trống mỗi cột: toàn 0 |
| 5 | `print("\nSố dòng trùng lặp:", df.duplicate…` | pandas | `df`; `\n` = xuống dòng | `duplicated()` đánh dấu dòng giống hệt một dòng phía trước, rồi đếm | 216618 |

**Toán học: các con số trong `describe()`**

| Tên | Công thức | Ví dụ với 2, 4, 4, 6, 9 |
|---|---|---|
| `count` | Đếm | 5 |
| `mean` (trung bình) | $\bar x = \frac{1}{n}\sum x_i$ | 25 / 5 = 5 |
| `std` (độ lệch chuẩn) | $s = \sqrt{\frac{1}{n-1}\sum (x_i-\bar x)^2}$ | √(28 / 4) = 2,65 |
| `min`, `max` | Nhỏ nhất, lớn nhất | 2 và 9 |
| `25%`, `50%`, `75%` | Sắp tăng dần, lấy giá trị ở vị trí 25%, 50%, 75% | 4, 4, 6 |

`std` cho biết dữ liệu phân tán xa hay gần trung bình. `50%` còn gọi là **trung vị**.

**Đọc kết quả:**

- `Delay` có `mean` = 0,445, tức 44,5% chuyến bị trễ.
- `Length` có `min` = 0. Chuyến bay 0 phút là **vô lý**, sẽ xử lý ở Khối 13.
- Có 216.618 dòng "trùng". Đây **không phải lỗi**: bảng không có cột ngày, nên chuyến US1558 của thứ Tư tuần này trông giống hệt chuyến US1558 của thứ Tư tuần sau. Vì thế **không được xóa ngay**.

## Khối 6. Phân bố nhãn Delay

**Vì sao cần:** nếu 95% chuyến đúng giờ, một mô hình luôn nói "đúng giờ" cũng đạt 95% mà chẳng học được gì. Ta phải biết hai lớp có cân bằng không để chọn thước đo phù hợp.

**Đầu vào:** cột `Delay`. **Đầu ra:** tỷ lệ mỗi lớp và biểu đồ cột.

*Trong notebook: ô code thứ 6, mang số `[6]` ở lề trái.*

```python
 1 │ ty_le = df["Delay"].value_counts(normalize=True).sort_index()
 2 │ print(ty_le.round(3))
 3 │
 4 │ ax = sns.countplot(x="Delay", data=df, palette="viridis")
 5 │ ax.set_xticklabels(["Đúng giờ (0)", "Bị trễ (1)"])
 6 │ ax.set_title("Phân bố nhãn Delay"); ax.set_xlabel(""); ax.set_ylabel("Số chuyến bay")
 7 │ plt.show()
```

| Dòng | Đoạn code | Thư viện | Đầu vào | Nó làm gì | Đầu ra |
|:-:|---|---|---|---|---|
| 1 | `ty_le = df["Delay"].value_counts(normalize…` | pandas | Cột `Delay`; `normalize=True` = ra tỷ lệ thay vì số đếm | `value_counts`: đếm mỗi giá trị. `sort_index`: xếp theo 0 rồi 1 | Series: 0 → 0,555; 1 → 0,445 |
| 2 | `print(ty_le.round(3))` | pandas | `ty_le` | Làm tròn 3 số lẻ rồi in | Dòng chữ |
| 4 | `ax = sns.countplot(x="Delay", data=df, pal…` | seaborn | `x`: cột cần đếm. `data`: bảng. `palette`: bộ màu | Đếm và vẽ biểu đồ cột | `ax`, khung hình để chỉnh tiếp |
| 5 | `ax.set_xticklabels(["Đúng giờ (0)", "Bị tr…` | Matplotlib | 2 nhãn chữ | Thay chữ 0, 1 dưới trục ngang | Không có |
| 6 | `ax.set_title("Phân bố nhãn Delay"); ax.set…` | Matplotlib | Chữ | Đặt tiêu đề, xóa tên trục ngang, đặt tên trục dọc | Không có |
| 7 | `plt.show()` | Matplotlib | – | Hiển thị hình | Hình bên dưới |

![Biểu đồ phân bố nhãn Delay: khoảng 299 nghìn chuyến đúng giờ, 240 nghìn chuyến trễ][hinh_11_1]

**Đọc kết quả:** 55,5% đúng giờ và 44,5% trễ. Hai lớp **khá cân bằng**.

## Khối 7. Biến phân loại có nhiều giá trị

**Vì sao cần:** máy chỉ hiểu số, nên chữ như `SFO` phải đổi thành số. Cột càng nhiều giá trị khác nhau thì việc đổi càng tốn kém. Cần đếm trước để chọn cách làm ở Phần 6.

**Đầu vào:** các cột hãng bay, sân bay. **Đầu ra:** số giá trị khác nhau của từng cột, biểu đồ 30 sân bay đông nhất.

*Trong notebook: ô code thứ 7, mang số `[7]` ở lề trái.*

```python
 1 │ so_gia_tri = pd.Series({
 2 │     "Airline": df["Airline"].nunique(),
 3 │     "AirportFrom": df["AirportFrom"].nunique(),
 4 │     "AirportTo": df["AirportTo"].nunique(),
 5 │     "Tuyến (From→To)": (df["AirportFrom"] + "_" + df["AirportTo"]).nunique(),
 6 │ })
 7 │ print(so_gia_tri)
 8 │
 9 │ # Phân bố số chuyến theo sân bay đi: vài sân bay rất đông, rất nhiều sân bay ít chuyến
10 │ dem_san_bay = df["AirportFrom"].value_counts()
11 │ print("\n10 sân bay đông nhất:\n", dem_san_bay.head(10))
12 │ print("\nSố sân bay có < 100 chuyến:", (dem_san_bay < 100).sum())
13 │
14 │ dem_san_bay.head(30).plot(kind="bar", title="30 sân bay đi có nhiều chuyến nhất")
15 │ plt.ylabel("Số chuyến"); plt.show()
```

| Dòng | Đoạn code | Thư viện | Đầu vào | Nó làm gì | Đầu ra |
|:-:|---|---|---|---|---|
| 1 | `so_gia_tri = pd.Series({` | pandas | Một từ điển tên → số | Tạo một cột có tên dòng | Series `so_gia_tri` |
| 2 | `"Airline": df["Airline"].nunique(),` | pandas | Cột `Airline` | `nunique()` đếm số giá trị **khác nhau** | 18 |
| 3 | `"AirportFrom": df["AirportFrom"].nunique(),` | pandas | Cột sân bay đi | Như trên | 293 |
| 4 | `"AirportTo": df["AirportTo"].nunique(),` | pandas | Cột sân bay đến | Như trên | 293 |
| 5 | `"Tuyến (From→To)": (df["AirportFrom"] + "_…` | pandas | Hai cột chữ | Dấu `+` nối chữ: `"SFO" + "_" + "IAH"` = `"SFO_IAH"`, rồi đếm số tuyến khác nhau | 4190 |
| 6 | `})` | Python | – | Đóng từ điển và lời gọi hàm | – |
| 7 | `print(so_gia_tri)` | Python | `so_gia_tri` | In ra | 4 dòng |
| 10 | `dem_san_bay = df["AirportFrom"].value_coun…` | pandas | Cột sân bay đi | Đếm số chuyến mỗi sân bay, tự xếp từ nhiều đến ít | Series 293 dòng |
| 11 | `print("\n10 sân bay đông nhất:\n", dem_san…` | pandas | `dem_san_bay` | Lấy 10 dòng đầu | ATL 34449, ORD 24822… |
| 12 | `print("\nSố sân bay có < 100 chuyến:", (de…` | pandas | `dem_san_bay` | So sánh từng số với 100 được `True`/`False`, rồi đếm số `True` | 68 |
| 14 | `dem_san_bay.head(30).plot(kind="bar", titl…` | pandas (gọi Matplotlib) | `kind="bar"` = biểu đồ cột | Vẽ 30 sân bay đông nhất | Hình |
| 15 | `plt.ylabel("Số chuyến"); plt.show()` | Matplotlib | – | Đặt tên trục dọc, hiện hình | Hình bên dưới |

![30 sân bay đi đông nhất, ATL dẫn đầu với hơn 34 nghìn chuyến][hinh_13_1]

**Đọc kết quả:** phân bố **rất lệch**. ATL (Atlanta) có 34.449 chuyến, trong khi 68 sân bay có chưa tới 100 chuyến. Với 4.190 tuyến bay, nếu mỗi tuyến thành một cột 0/1 thì bảng sẽ có thêm hàng nghìn cột gần như rỗng. Cách xử lý nằm ở Khối 17 và Khối 19.

## Khối 8. Tỷ lệ trễ theo hãng và theo thứ

**Vì sao cần:** nếu tỷ lệ trễ khác nhau rõ giữa các hãng, thì "hãng bay" là thông tin hữu ích cho mô hình.

**Đầu vào:** `Airline`, `DayOfWeek`, `Delay`. **Đầu ra:** hai biểu đồ cột.

*Trong notebook: ô code thứ 8, mang số `[8]` ở lề trái.*

```python
 1 │ fig, ax = plt.subplots(1, 2, figsize=(15, 4))
 2 │
 3 │ (df.groupby("Airline")["Delay"].mean().sort_values(ascending=False)
 4 │    .plot(kind="bar", ax=ax[0], color="#4a5fa5"))
 5 │ ax[0].set_title("Tỷ lệ trễ theo hãng bay"); ax[0].set_ylabel("Tỷ lệ trễ")
 6 │
 7 │ df.groupby("DayOfWeek")["Delay"].mean().plot(kind="bar", ax=ax[1], color="#e07b39")
 8 │ ax[1].set_title("Tỷ lệ trễ theo thứ trong tuần (1 = Thứ Hai)"); ax[1].set_ylabel("Tỷ lệ trễ")
 9 │ plt.tight_layout(); plt.show()
```

| Dòng | Đoạn code | Thư viện | Đầu vào | Nó làm gì | Đầu ra |
|:-:|---|---|---|---|---|
| 1 | `fig, ax = plt.subplots(1, 2, figsize=(15,…` | Matplotlib | 1 hàng, 2 cột, kích thước 15×4 | Tạo tờ giấy `fig` có 2 ô vẽ: `ax[0]` (trái), `ax[1]` (phải) | `fig`, `ax` |
| 3 | `(df.groupby("Airline")["Delay"].mean().sor…` | pandas | `df` | Nhóm theo hãng → lấy cột `Delay` → tính trung bình (= tỷ lệ trễ) → xếp giảm dần | Series 18 dòng |
| 4 | `.plot(kind="bar", ax=ax[0], color="#4a5fa5…` | pandas | `ax=ax[0]`: vẽ vào ô trái. `color`: mã màu | Vẽ biểu đồ cột | Hình trái |
| 5 | `ax[0].set_title("Tỷ lệ trễ theo hãng bay")…` | Matplotlib | Chữ | Đặt tiêu đề, tên trục dọc | Không có |
| 7 | `df.groupby("DayOfWeek")["Delay"].mean().pl…` | pandas | `df` | Tương tự, nhóm theo thứ, vẽ vào ô phải | Hình phải |
| 8 | `ax[1].set_title("Tỷ lệ trễ theo thứ trong…` | Matplotlib | Chữ | Đặt tiêu đề, tên trục dọc | Không có |
| 9 | `plt.tight_layout(); plt.show()` | Matplotlib | – | `tight_layout` căn lại để chữ không đè nhau, rồi hiện hình | Hình bên dưới |

Cặp ngoặc tròn bao ngoài dòng 3–4 cho phép **xuống dòng giữa chừng** mà Python vẫn hiểu là một lệnh.

![Tỷ lệ trễ theo hãng bay và theo thứ trong tuần][hinh_15_0]

**Đọc kết quả:** khác biệt giữa các hãng **rất lớn**: WN trễ 69,8%, YV chỉ 24,3%. Khác biệt giữa các thứ thì nhỏ: cao nhất là thứ Tư (47,1%), thấp nhất là thứ Bảy (40,1%). Vậy hãng bay là thông tin mạnh, thứ trong tuần là thông tin yếu hơn.

## Khối 9. Tỷ lệ trễ theo giờ cất cánh

**Vì sao cần:** kiểm tra xem bay giờ nào dễ trễ nhất.

**Đầu vào:** `Time`, `Delay`. **Đầu ra:** một hình có hai trục dọc: đường đỏ là tỷ lệ trễ, vùng xám là số chuyến.

*Trong notebook: ô code thứ 9, mang số `[9]` ở lề trái.*

```python
 1 │ gio = df["Time"] // 60          # đổi phút -> giờ (0..23)
 2 │
 3 │ fig, ax1 = plt.subplots(figsize=(12, 4))
 4 │ df.groupby(gio)["Delay"].mean().plot(ax=ax1, marker="o", color="#c0392b", label="Tỷ lệ trễ")
 5 │ ax1.set_xlabel("Giờ cất cánh"); ax1.set_ylabel("Tỷ lệ trễ")
 6 │
 7 │ ax2 = ax1.twinx()               # trục y thứ hai để vẽ số chuyến
 8 │ df.groupby(gio).size().plot(ax=ax2, kind="area", alpha=0.15, color="gray", label="Số chuyến")
 9 │ ax2.set_ylabel("Số chuyến"); ax2.grid(False)
10 │ ax1.set_title("Tỷ lệ trễ và số chuyến theo giờ trong ngày")
11 │ plt.show()
```

| Dòng | Đoạn code | Thư viện | Đầu vào | Nó làm gì | Đầu ra |
|:-:|---|---|---|---|---|
| 1 | `gio = df["Time"] // 60` | pandas | Cột `Time` (phút từ 0h) | Chia lấy phần nguyên: 615 // 60 = 10, tức 10 giờ | Series giờ 0–23 |
| 3 | `fig, ax1 = plt.subplots(figsize=(12, 4))` | Matplotlib | Kích thước | Tạo hình có một ô vẽ | `fig`, `ax1` |
| 4 | `df.groupby(gio)["Delay"].mean().plot(ax=ax…` | pandas | `gio`: nhóm theo cột tính sẵn bên ngoài. `marker="o"`: chấm tròn tại mỗi điểm | Tính tỷ lệ trễ mỗi giờ và vẽ đường | Đường đỏ |
| 5 | `ax1.set_xlabel("Giờ cất cánh"); ax1.set_yl…` | Matplotlib | Chữ | Đặt tên trục | Không có |
| 7 | `ax2 = ax1.twinx()` | Matplotlib | `ax1` | Tạo trục dọc **thứ hai** bên phải, chung trục ngang. Cần vì tỷ lệ (0–1) và số chuyến (hàng chục nghìn) khác thang đo | `ax2` |
| 8 | `df.groupby(gio).size().plot(ax=ax2, kind="…` | pandas | `kind="area"`: tô vùng. `alpha=0.15`: rất trong suốt | `size()` đếm số dòng mỗi nhóm rồi vẽ | Vùng xám |
| 9 | `ax2.set_ylabel("Số chuyến"); ax2.grid(False)` | Matplotlib | – | Đặt tên trục, tắt lưới thứ hai cho đỡ rối | Không có |
| 10 | `ax1.set_title("Tỷ lệ trễ và số chuyến theo…` | Matplotlib | – | Đặt tiêu đề | Không có |
| 11 | `plt.show()` | Matplotlib | – | Hiện hình | Hình bên dưới |

![Tỷ lệ trễ thấp nhất lúc 5 giờ và tăng dần tới khoảng 20 giờ][hinh_17_0]

**Đọc kết quả:** tỷ lệ trễ thấp nhất lúc 5h (23,4%), tăng dần và đạt đỉnh lúc 20h (54,2%). Một cách giải thích hợp lý là **trễ dây chuyền**: cùng một máy bay bay nhiều chuyến trong ngày, chuyến đầu trễ thì các chuyến sau trễ theo. Các giờ 0–4h có rất ít chuyến, nên đường đỏ ở đó không đáng tin.

## Khối 10. Phân phối thời lượng bay và giờ bay

**Vì sao cần:** xem dữ liệu tập trung ở đâu, có giá trị bất thường không.

**Đầu vào:** `Length`, `Time`, `Delay`. **Đầu ra:** 2 histogram, 1 boxplot và số chuyến có thời lượng không hợp lệ.

*Trong notebook: ô code thứ 10, mang số `[10]` ở lề trái.*

```python
 1 │ fig, ax = plt.subplots(1, 3, figsize=(16, 4))
 2 │ df["Length"].hist(bins=50, ax=ax[0]); ax[0].set_title("Histogram Length (phút)")
 3 │ df["Time"].hist(bins=48, ax=ax[1]);   ax[1].set_title("Histogram Time (phút từ 0h)")
 4 │ sns.boxplot(x="Delay", y="Length", data=df, ax=ax[2]); ax[2].set_title("Length theo Delay")
 5 │ plt.tight_layout(); plt.show()
 6 │
 7 │ print("Số chuyến có Length <= 0:", (df["Length"] <= 0).sum())
```

| Dòng | Đoạn code | Thư viện | Đầu vào | Nó làm gì | Đầu ra |
|:-:|---|---|---|---|---|
| 1 | `fig, ax = plt.subplots(1, 3, figsize=(16,…` | Matplotlib | 1 hàng, 3 cột | Tạo 3 ô vẽ | `ax[0]`, `ax[1]`, `ax[2]` |
| 2 | `df["Length"].hist(bins=50, ax=ax[0]); ax[0…` | pandas | `bins=50`: chia thành 50 khoảng | Đếm số chuyến trong mỗi khoảng thời lượng, vẽ cột, đặt tiêu đề | Hình 1 |
| 3 | `df["Time"].hist(bins=48, ax=ax[1]);   ax[1…` | pandas | `bins=48`: mỗi khoảng xấp xỉ 30 phút | Tương tự cho giờ bay | Hình 2 |
| 4 | `sns.boxplot(x="Delay", y="Length", data=df…` | seaborn | `x`: chia nhóm. `y`: giá trị | Vẽ hộp so sánh thời lượng của nhóm đúng giờ và nhóm trễ | Hình 3 |
| 5 | `plt.tight_layout(); plt.show()` | Matplotlib | – | Căn chỉnh, hiện hình | Hình bên dưới |
| 7 | `print("Số chuyến có Length <= 0:", (df["Le…` | pandas | Cột `Length` | Đếm số chuyến có thời lượng ≤ 0 | 4 |

![Histogram của Length, histogram của Time, boxplot Length theo Delay][hinh_19_0]

**Cách đọc boxplot:**

```text
    o  o        ← giá trị xa bất thường (outlier)
   ─┬─          ← râu trên: giá trị lớn nhất còn ≤ Q3 + 1,5 × IQR
    │
 ┌──┴──┐        ← Q3: 75% dữ liệu nằm dưới mức này
 │─────│        ← trung vị (50%)
 └──┬──┘        ← Q1: 25% dữ liệu nằm dưới mức này
    │
   ─┴─          ← râu dưới: giá trị nhỏ nhất còn ≥ Q1 − 1,5 × IQR
```

**Toán học:** $IQR = Q_3 - Q_1$ là độ cao của hộp. Với toàn bộ `Length`: $Q_1 = 81$, $Q_3 = 162$, nên $IQR = 81$ và râu trên dừng ở mức $162 + 1{,}5 \times 81 = 283{,}5$ phút. Chuyến dài hơn bị vẽ thành chấm tròn, nhưng đó là chuyến thật nên notebook không xóa.

**Đọc kết quả:** hai hộp gần như bằng nhau, nghĩa là thời lượng bay chỉ ảnh hưởng **yếu** đến việc trễ. Có 4 chuyến bay dài 0 phút cần loại bỏ.

## Khối 11. Ma trận tương quan

**Vì sao cần:** đo xem từng cột số đi cùng chiều với `Delay` đến mức nào.

**Đầu vào:** 5 cột số. **Đầu ra:** bảng màu 5×5.

*Trong notebook: ô code thứ 11, mang số `[11]` ở lề trái.*

```python
 1 │ sns.heatmap(df[["Flight", "DayOfWeek", "Time", "Length", "Delay"]].corr(),
 2 │             annot=True, fmt=".2f", cmap="coolwarm")
 3 │ plt.title("Ma trận tương quan"); plt.show()
```

| Dòng | Đoạn code | Thư viện | Đầu vào | Nó làm gì | Đầu ra |
|:-:|---|---|---|---|---|
| 1 | `sns.heatmap(df[["Flight", "DayOfWeek", "Ti…` | seaborn, pandas | Bảng 5 cột số | `corr()` tính tương quan của từng cặp cột, `heatmap` tô màu bảng đó | Hình |
| 2 | `annot=True, fmt=".2f", cmap="coolwarm")` | seaborn | `annot`: ghi số vào ô. `fmt`: 2 số lẻ. `cmap`: xanh = âm, đỏ = dương | Tùy chỉnh cách hiển thị | – |
| 3 | `plt.title("Ma trận tương quan"); plt.show()` | Matplotlib | – | Đặt tiêu đề, hiện hình | Hình bên dưới |

![Ma trận tương quan, Time và Delay có tương quan 0,15][hinh_21_0]

**Toán học: hệ số tương quan Pearson**

$$r = \frac{\sum (x_i-\bar x)(y_i-\bar y)}{\sqrt{\sum (x_i-\bar x)^2}\;\sqrt{\sum (y_i-\bar y)^2}}$$

- $x_i - \bar x$ là độ lệch của $x$ so với trung bình.
- Nếu $x$ và $y$ thường **cùng lớn hoặc cùng nhỏ**, các tích đều dương và $r$ tiến về $+1$.
- Nếu cái này lớn khi cái kia nhỏ, $r$ tiến về $-1$. Không liên quan thì $r$ gần 0.

Ví dụ $x = (1, 2, 3)$, $y = (2, 4, 6)$: tử số $= (-1)(-2) + 0 + (1)(2) = 4$, mẫu số $= \sqrt{2}\,\sqrt{8} = 4$, vậy $r = 1$.

**Đọc kết quả:** `Time` có tương quan cao nhất với `Delay`, nhưng cũng chỉ 0,15. Không cột số nào đủ mạnh để đoán một mình. Lưu ý: $r$ chỉ đo quan hệ **đường thẳng**.

## Khối 12. Tạo cột ngày từ thứ tự dòng

**Vì sao cần:** bảng **không có cột ngày**, mà ta cần chia dữ liệu theo thời gian. May là các dòng được xếp theo ngày: hết thứ Tư đến thứ Năm, thứ Sáu… Khối này dựa vào đó để tự đánh số ngày.

**Đầu vào:** cột `DayOfWeek` theo thứ tự dòng. **Đầu ra:** cột mới `ngay_thu` (1 đến 31).

*Trong notebook: ô code thứ 12, mang số `[12]` ở lề trái.*

```python
 1 │ df["DayOfWeek"].iloc[::2000].reset_index(drop=True).plot(drawstyle="steps")
 2 │ plt.title("DayOfWeek theo thứ tự dòng (lấy mẫu 1/2000 dòng)")
 3 │ plt.xlabel("Thứ tự dòng (x2000)"); plt.ylabel("DayOfWeek"); plt.show()
 4 │
 5 │ # Mỗi khi DayOfWeek khác dòng trước -> bắt đầu một ngày mới
 6 │ doi_ngay = df["DayOfWeek"] != df["DayOfWeek"].shift()
 7 │ df["ngay_thu"] = doi_ngay.cumsum()          # 1, 1, 1, ..., 2, 2, ..., 3, ...
 8 │
 9 │ print("Số ngày trong dữ liệu:", df["ngay_thu"].nunique())
10 │ print("Thứ tự các thứ trong tuần:", df.groupby("ngay_thu")["DayOfWeek"].first().tolist())
11 │
12 │ # Kiểm tra: trong mỗi ngày, Time có tăng dần không?
13 │ tang_dan = df.groupby("ngay_thu")["Time"].apply(lambda s: s.is_monotonic_increasing)
14 │ print("Tỷ lệ ngày có Time tăng dần:", tang_dan.mean())
```

| Dòng | Đoạn code | Thư viện | Đầu vào | Nó làm gì | Đầu ra |
|:-:|---|---|---|---|---|
| 1 | `df["DayOfWeek"].iloc[::2000].reset_index(d…` | pandas | `[::2000]`: cứ 2000 dòng lấy 1. `reset_index(drop=True)`: đánh số lại từ 0. `drawstyle="steps"`: vẽ bậc thang | Vẽ thử để xem `DayOfWeek` có đi theo thứ tự không | Hình |
| 2 | `plt.title("DayOfWeek theo thứ tự dòng (lấy…` | Matplotlib | – | Đặt tiêu đề | Không có |
| 3 | `plt.xlabel("Thứ tự dòng (x2000)"); plt.yla…` | Matplotlib | – | Tên trục, hiện hình | Hình bên dưới |
| 6 | `doi_ngay = df["DayOfWeek"] != df["DayOfWee…` | pandas | Cột `DayOfWeek` | `shift()` đẩy cột xuống 1 dòng. `!=` hỏi: dòng này có khác dòng trước không? | Cột `True`/`False` |
| 7 | `df["ngay_thu"] = doi_ngay.cumsum()` | pandas | `doi_ngay` | `cumsum()` cộng dồn, gặp `True` thì tăng 1 | Cột `ngay_thu` |
| 9 | `print("Số ngày trong dữ liệu:", df["ngay_t…` | pandas | `ngay_thu` | Đếm số ngày khác nhau | 31 |
| 10 | `print("Thứ tự các thứ trong tuần:", df.gro…` | pandas | `df` | Mỗi ngày lấy giá trị `DayOfWeek` đầu tiên, đổi thành list | `[3, 4, 5, 6, 7, 1, 2, 3, …]` |
| 13 | `tang_dan = df.groupby("ngay_thu")["Time"].…` | pandas | `s` là cột `Time` của một ngày | Với mỗi ngày, hỏi: giờ bay có luôn tăng (hoặc giữ nguyên) không? | 31 giá trị `True`/`False` |
| 14 | `print("Tỷ lệ ngày có Time tăng dần:", tang…` | pandas | `tang_dan` | Trung bình của `True`/`False` = tỷ lệ `True` | 0,2258 |

![DayOfWeek tăng theo bậc thang 3, 4, 5, 6, 7, 1, 2 và lặp lại][hinh_23_0]

**Mẹo `shift` + `cumsum` hoạt động thế nào:**

```text
 DayOfWeek   shift()   khác nhau?   cumsum = ngay_thu
     3         NaN        True             1     ← ngày 1 bắt đầu
     3          3         False            1
     3          3         False            1
     4          3         True             2     ← đổi thứ, sang ngày 2
     4          4         False            2
     5          4         True             3     ← sang ngày 3
```

**Đọc kết quả:** hình bậc thang đều đặn 3 → 4 → 5 → 6 → 7 → 1 → 2 → 3 cho thấy dữ liệu đúng là xếp theo ngày, gồm 31 ngày.

> **Con số 0,2258 có đáng lo không?** Không. Notebook ghi rằng nếu số này khác 1 thì nên xem lại dữ liệu. Kiểm tra trên dữ liệu gốc cho thấy: mỗi ngày có khoảng 17.000 chuyến nhưng chỉ có **0 đến 4 chỗ** giờ bay bị lùi lại, và mỗi lần lùi **không quá 20 phút**. Thứ tự giữa các **ngày** hoàn toàn đúng, nên cột `ngay_thu` vẫn dùng được.


---

# PHẦN 3. LÀM SẠCH DỮ LIỆU

## Khối 13. Bỏ dòng lỗi

**Vì sao cần:** mô hình học theo những gì ta đưa vào. Đưa dữ liệu sai thì nó học sai.

**Đầu vào:** `df` có 539.383 dòng. **Đầu ra:** `df` sạch có 539.379 dòng.

*Trong notebook: ô code thứ 13, mang số `[13]` ở lề trái.*

```python
 1 │ n_truoc = len(df)
 2 │
 3 │ df = df.dropna(subset=["Airline", "AirportFrom", "AirportTo", "DayOfWeek", "Time", "Length", "Delay"])
 4 │ df = df[(df["Length"] > 0) & (df["Time"].between(0, 1439))]
 5 │ df = df.drop_duplicates()
 6 │ df = df.reset_index(drop=True)
 7 │
 8 │ df[["Flight", "DayOfWeek", "Time", "Length", "Delay"]] = df[["Flight", "DayOfWeek", "Time", "Length", "Delay"]].astype(int)
 9 │
10 │ print(f"Số dòng trước: {n_truoc:,} | sau: {len(df):,} | đã loại: {n_truoc - len(df):,}")
```

| Dòng | Đoạn code | Thư viện | Đầu vào | Nó làm gì | Đầu ra |
|:-:|---|---|---|---|---|
| 1 | `n_truoc = len(df)` | Python | `df` | Đếm số dòng trước khi làm sạch, để lát nữa so sánh | 539383 |
| 3 | `df = df.dropna(subset=["Airline", "Airport…` | pandas | `subset`: chỉ xét ô trống ở các cột này | Bỏ dòng có ô trống. Ở đây không có dòng nào | `df` |
| 4 | `df = df[(df["Length"] > 0) & (df["Time"].b…` | pandas | Hai điều kiện, `&` = "và" | Chỉ giữ chuyến dài hơn 0 phút và có giờ bay từ 0 đến 1439 (một ngày có 24 × 60 = 1440 phút) | `df` bớt 4 dòng |
| 5 | `df = df.drop_duplicates()` | pandas | `df` | Bỏ dòng trùng hoàn toàn, tính cả cột `ngay_thu` | `df` (không bớt dòng nào) |
| 6 | `df = df.reset_index(drop=True)` | pandas | `drop=True`: bỏ số thứ tự cũ | Đánh số dòng lại từ 0 cho liên tục | `df` |
| 8 | `df[["Flight", "DayOfWeek", "Time", "Length…` | pandas | 5 cột số | Đảm bảo chúng là số nguyên | 5 cột `int` |
| 10 | `print(f"Số dòng trước: {n_truoc:,} \| sau:…` | Python | – | In báo cáo | `539,383 \| 539,379 \| 4` |

**Vì sao 216.618 dòng "trùng" không bị xóa?** Vì lúc này bảng đã có cột `ngay_thu`:

```text
 Trước khi có ngay_thu               Sau khi có ngay_thu
 US 1558 PHX CLT 3 15 222 1          US 1558 PHX CLT 3 15 222 1 │ ngày 1
 US 1558 PHX CLT 3 15 222 1          US 1558 PHX CLT 3 15 222 1 │ ngày 8
        ↑ trông như trùng                    ↑ hai chuyến của hai tuần khác nhau
```

Nếu đảo thứ tự, xóa trùng trước rồi mới tạo `ngay_thu`, ta sẽ mất oan **40% dữ liệu**.

---

# PHẦN 4. TẠO ĐẶC TRƯNG

## Khối 14. Hàm tạo đặc trưng

**Vì sao cần:** cột gốc chưa chắc ở dạng dễ học. Ví dụ `Time = 1395` không nói ngay rằng đó là "buổi tối". Ta tạo thêm các cột nói thẳng điều đó.

Code được viết thành **hàm** để phần Demo dùng lại đúng các phép biến đổi này cho một chuyến bay mới.

**Đầu vào:** bảng có các cột gốc. **Đầu ra:** bảng đó, thêm 10 cột mới.

*Trong notebook: ô code thứ 14, mang số `[14]` ở lề trái.*

```python
 1 │ def tao_dac_trung(d):
 2 │     # Tạo các đặc trưng chỉ dựa trên thông tin của chính chuyến bay (không gây rò rỉ)
 3 │     d = d.copy()
 4 │     d["gio_di"] = d["Time"] // 60
 5 │     d["gio_sin"] = np.sin(2 * np.pi * d["gio_di"] / 24)
 6 │     d["gio_cos"] = np.cos(2 * np.pi * d["gio_di"] / 24)
 7 │     d["thu_sin"] = np.sin(2 * np.pi * d["DayOfWeek"] / 7)
 8 │     d["thu_cos"] = np.cos(2 * np.pi * d["DayOfWeek"] / 7)
 9 │     d["cuoi_tuan"] = d["DayOfWeek"].isin([6, 7]).astype(int)
10 │     d["buoi"] = pd.cut(d["gio_di"], bins=[-1, 5, 11, 17, 23],
11 │                        labels=["Sang_som", "Sang", "Chieu", "Toi"]).astype(str)
12 │     d["nhom_do_dai"] = pd.cut(d["Length"], bins=[0, 60, 120, 240, 2000],
13 │                               labels=["Ngan", "Trung_binh", "Dai", "Rat_dai"]).astype(str)
14 │     d["gio_den"] = ((d["Time"] + d["Length"]) // 60) % 24
15 │     d["tuyen"] = d["AirportFrom"] + "_" + d["AirportTo"]
16 │     return d
17 │
18 │ df = tao_dac_trung(df)
19 │ df[["Time", "gio_di", "gio_sin", "gio_cos", "buoi", "Length", "nhom_do_dai", "gio_den", "tuyen"]].head()
```

| Dòng | Đoạn code | Thư viện | Đầu vào | Nó làm gì | Đầu ra |
|:-:|---|---|---|---|---|
| 1 | `def tao_dac_trung(d):` | Python | `d`: một bảng chuyến bay | Bắt đầu định nghĩa hàm. Code bên trong chỉ chạy khi hàm được gọi | Hàm |
| 3 | `d = d.copy()` | pandas | `d` | Tạo bản sao để không làm thay đổi bảng gốc của người gọi | `d` mới |
| 4 | `d["gio_di"] = d["Time"] // 60` | pandas | `Time` | Phút → giờ: 615 → 10 | Số 0–23 |
| 5 | `d["gio_sin"] = np.sin(2 * np.pi * d["gio_d…` | NumPy | `gio_di` | Tọa độ **ngang** của giờ trên mặt đồng hồ 24h (xem bên dưới) | Số từ −1 đến 1 |
| 6 | `d["gio_cos"] = np.cos(2 * np.pi * d["gio_d…` | NumPy | `gio_di` | Tọa độ **dọc** của giờ | Số từ −1 đến 1 |
| 7 | `d["thu_sin"] = np.sin(2 * np.pi * d["DayOf…` | NumPy | `DayOfWeek` | Tương tự cho thứ, chu kỳ 7 | Số từ −1 đến 1 |
| 8 | `d["thu_cos"] = np.cos(2 * np.pi * d["DayOf…` | NumPy | `DayOfWeek` | Như trên | Số từ −1 đến 1 |
| 9 | `d["cuoi_tuan"] = d["DayOfWeek"].isin([6, 7…` | pandas | Danh sách `[6, 7]` | `isin`: có phải thứ Bảy hoặc Chủ Nhật không? `astype(int)`: `True` → 1, `False` → 0 | 0 hoặc 1 |
| 10 | `d["buoi"] = pd.cut(d["gio_di"], bins=[-1,…` | pandas | `bins`: các mốc cắt | Cắt giờ thành 4 khoảng | Nhóm |
| 11 | `labels=["Sang_som", "Sang", "Chieu", "Toi"…` | pandas | Tên 4 khoảng | Gắn tên cho từng khoảng, đổi sang chữ | Ví dụ `"Sang"` |
| 12 | `d["nhom_do_dai"] = pd.cut(d["Length"], bin…` | pandas | `Length` | Cắt thời lượng thành 4 khoảng | Nhóm |
| 13 | `labels=["Ngan", "Trung_binh", "Dai", "Rat_…` | pandas | Tên 4 khoảng | Gắn tên | Ví dụ `"Dai"` |
| 14 | `d["gio_den"] = ((d["Time"] + d["Length"])…` | pandas | `Time`, `Length` | Phút đi + phút bay → đổi ra giờ → `% 24` để quá nửa đêm thì quay về 0 | Số 0–23 |
| 15 | `d["tuyen"] = d["AirportFrom"] + "_" + d["A…` | pandas | Hai cột chữ | Nối thành tên tuyến | `"SFO_IAH"` |
| 16 | `return d` | Python | – | Trả bảng kết quả cho người gọi | DataFrame |
| 18 | `df = tao_dac_trung(df)` | Hàm vừa viết | `df` | Chạy hàm, cất kết quả lại vào `df` | `df` thêm 10 cột |
| 19 | `df[["Time", "gio_di", "gio_sin", "gio_cos"…` | pandas | `df` | Xem thử 5 dòng của vài cột | Bảng nhỏ |

**Toán học 1: vì sao phải dùng sin và cos?**

Với con người, 23h và 0h chỉ cách nhau 1 giờ. Nhưng với máy, 23 và 0 cách nhau 23 đơn vị. Cách sửa: đặt các giờ lên một **vòng tròn**, rồi ghi lại tọa độ.

```text
                  0h (sin 0, cos 1)
              23h  ●  1h
                ●     ●
              ●         ●
   18h       ●           ●       6h
 (−1, 0)      ●         ●      (1, 0)
                ●     ●
              13h  ●  11h
                  12h (0, −1)
```

$$\text{gio\_sin} = \sin\left(\frac{2\pi \cdot h}{24}\right), \qquad \text{gio\_cos} = \cos\left(\frac{2\pi \cdot h}{24}\right)$$

- $2\pi$ radian là một vòng tròn (360°).
- $h/24$ là phần vòng tròn đã đi được. Lúc 6h là $6/24 = 1/4$ vòng.

| Giờ | sin | cos | Khoảng cách tới 0h |
|:-:|:-:|:-:|---|
| 0 | 0 | 1 | 0 |
| 1 | 0,259 | 0,966 | 0,261 |
| 12 | 0 | −1 | 2 (xa nhất) |
| 23 | −0,259 | 0,966 | 0,261 (**gần như 1h**) |

Khoảng cách tính theo Pythagoras: $\sqrt{(\sin_1-\sin_2)^2+(\cos_1-\cos_2)^2}$. Cần **cả hai** cột, vì chỉ dùng sin thì 0h và 12h đều bằng 0, không phân biệt được.

**Toán học 2: `pd.cut` cắt khoảng thế nào?**

Mỗi khoảng **không lấy mốc trái, có lấy mốc phải**, viết là $(a, b]$:

```text
 bins:       -1        5         11        17        23
              │ Sang_som │  Sang   │  Chieu  │   Toi   │
 giờ nhận:      0 … 5      6 … 11    12 … 17   18 … 23
```

Mốc đầu là −1 chứ không phải 0, vì nếu dùng 0 thì khoảng đầu là $(0, 5]$ và chuyến bay lúc 0h sẽ bị bỏ sót.

**Ví dụ:** dòng đầu có `Time = 15`, `Length = 205`. Giờ đến = `(15 + 205) // 60 % 24` = `220 // 60` = 3h. Đây là giờ tính theo múi giờ của **sân bay đi**, code không quy đổi múi giờ.

## Khối 15. Kiểm tra đặc trưng mới

**Vì sao cần:** xác nhận việc chia buổi và chia độ dài thực sự tách được nhóm trễ nhiều và nhóm trễ ít.

**Đầu vào:** `buoi`, `nhom_do_dai`, `Delay`. **Đầu ra:** hai biểu đồ cột.

*Trong notebook: ô code thứ 15, mang số `[15]` ở lề trái.*

```python
 1 │ fig, ax = plt.subplots(1, 2, figsize=(14, 4))
 2 │ df.groupby("buoi")["Delay"].mean().reindex(["Sang_som", "Sang", "Chieu", "Toi"]).plot(kind="bar", ax=ax[0])
 3 │ ax[0].set_title("Tỷ lệ trễ theo buổi")
 4 │ df.groupby("nhom_do_dai")["Delay"].mean().reindex(["Ngan", "Trung_binh", "Dai", "Rat_dai"]).plot(kind="bar", ax=ax[1], color="#e07b39")
 5 │ ax[1].set_title("Tỷ lệ trễ theo nhóm thời lượng bay")
 6 │ plt.tight_layout(); plt.show()
```

| Dòng | Đoạn code | Thư viện | Đầu vào | Nó làm gì | Đầu ra |
|:-:|---|---|---|---|---|
| 1 | `fig, ax = plt.subplots(1, 2, figsize=(14,…` | Matplotlib | – | Tạo 2 ô vẽ | `ax` |
| 2 | `df.groupby("buoi")["Delay"].mean().reindex…` | pandas | `reindex`: thứ tự mong muốn | Tính tỷ lệ trễ theo buổi, xếp lại theo thời gian trong ngày (mặc định là theo bảng chữ cái), vẽ cột | Hình trái |
| 3 | `ax[0].set_title("Tỷ lệ trễ theo buổi")` | Matplotlib | – | Tiêu đề | Không có |
| 4 | `df.groupby("nhom_do_dai")["Delay"].mean().…` | pandas | – | Tương tự với nhóm thời lượng | Hình phải |
| 5 | `ax[1].set_title("Tỷ lệ trễ theo nhóm thời…` | Matplotlib | – | Tiêu đề | Không có |
| 6 | `plt.tight_layout(); plt.show()` | Matplotlib | – | Căn chỉnh, hiện hình | Hình bên dưới |

![Tỷ lệ trễ tăng dần theo buổi và theo thời lượng bay][hinh_30_0]

**Đọc kết quả:**

| Buổi | Tỷ lệ trễ | | Thời lượng | Tỷ lệ trễ |
|---|:-:|---|---|:-:|
| Sáng sớm (0–5h) | 27,9% | | Ngắn (≤ 60 phút) | 41,3% |
| Sáng (6–11h) | 36,4% | | Trung bình (61–120) | 43,6% |
| Chiều (12–17h) | 50,1% | | Dài (121–240) | 45,3% |
| Tối (18–23h) | 51,4% | | Rất dài (> 240) | 49,5% |

Buổi tách nhóm rất tốt (27,9% so với 51,4%). Thời lượng cũng có tác dụng nhưng yếu hơn.

---

# PHẦN 5. CHIA DỮ LIỆU THEO THỜI GIAN

## Khối 16. Chia train và test

**Vì sao cần:** muốn biết học sinh giỏi thật hay học thuộc, phải cho làm **đề mới**. Ta giấu 6 ngày cuối để làm đề thi.

**Vì sao không xáo trộn rồi chia ngẫu nhiên?** Vì ngoài đời ta luôn dùng **quá khứ để đoán tương lai**. Nếu xáo trộn, mô hình sẽ học cả từ những chuyến cùng ngày, cùng giờ với chuyến cần đoán, và điểm số sẽ cao giả tạo.

```text
 ĐÚNG  (theo thời gian)   [■■■■■■■■■■■■■■■■■■■■■■■■■][□□□□□□]
                           ngày 1 ─────────────► 25   26 ─► 31
 SAI   (xáo trộn)         [■■□■■■□■■□■■■■□■■■□■■■■□■■□■■■■]   ← tương lai lẫn vào train
```

**Đầu vào:** `df`. **Đầu ra:** `train_df` (431.915 dòng), `test_df` (107.464 dòng), `NGAY_CAT` = 25.

*Trong notebook: ô code thứ 16, mang số `[16]` ở lề trái.*

```python
 1 │ so_ngay = df["ngay_thu"].max()
 2 │ NGAY_CAT = int(round(so_ngay * 0.8))        # ngày cuối cùng của tập train
 3 │
 4 │ train_df = df[df["ngay_thu"] <= NGAY_CAT].copy()
 5 │ test_df  = df[df["ngay_thu"] >  NGAY_CAT].copy()
 6 │
 7 │ print(f"Tổng số ngày: {so_ngay} | Train: ngày 1 → {NGAY_CAT} | Test: ngày {NGAY_CAT + 1} → {so_ngay}")
 8 │ print(f"Train: {len(train_df):,} dòng | Test: {len(test_df):,} dòng")
 9 │ print(f"Tỷ lệ trễ - train: {train_df['Delay'].mean():.3f} | test: {test_df['Delay'].mean():.3f}")
```

| Dòng | Đoạn code | Thư viện | Đầu vào | Nó làm gì | Đầu ra |
|:-:|---|---|---|---|---|
| 1 | `so_ngay = df["ngay_thu"].max()` | pandas | `ngay_thu` | Lấy ngày lớn nhất | 31 |
| 2 | `NGAY_CAT = int(round(so_ngay * 0.8))` | Python | 31 | 31 × 0,8 = 24,8 → làm tròn thành 25 → đổi sang số nguyên | 25 |
| 4 | `train_df = df[df["ngay_thu"] <= NGAY_CAT].…` | pandas | `df`, 25 | Giữ các dòng từ ngày 1 đến ngày 25 | `train_df` |
| 5 | `test_df  = df[df["ngay_thu"] >  NGAY_CAT].…` | pandas | `df`, 25 | Giữ các dòng từ ngày 26 trở đi | `test_df` |
| 7 | `print(f"Tổng số ngày:` | Python | – | In khoảng ngày của mỗi phần | Dòng chữ |
| 8 | `print(f"Train: {len(train_df):,} dòng` | Python | – | In số dòng | Dòng chữ |
| 9 | `print(f"Tỷ lệ trễ - train:` | pandas | `Delay` của hai tập | In tỷ lệ trễ, 3 số lẻ | `0.424` và `0.531` |

**Đọc kết quả:** tỷ lệ trễ ở train là **42,4%** nhưng ở test là **53,1%**. Sáu ngày cuối trễ nhiều hơn hẳn. Hiện tượng này gọi là **dữ liệu trôi** (drift): tương lai không giống quá khứ. Nó làm bài toán khó hơn và ảnh hưởng đến cách đọc kết quả ở Phần 7.

## Khối 17. Mã hóa tần suất

**Vì sao cần:** sân bay là chữ, máy cần số. Một cách gọn là thay tên sân bay bằng **số chuyến bay của nó**. Ý tưởng: sân bay đông dễ tắc nghẽn, nên con số này có ý nghĩa.

**Chỉ đếm trên train.** Nếu đếm cả test, ta đã dùng thông tin của tương lai.

**Đầu vào:** `train_df`, `test_df`. **Đầu ra:** hai bảng đó có thêm 4 cột `ts_AirportFrom`, `ts_AirportTo`, `ts_tuyen`, `ts_Flight`, cùng `bang_tan_suat` để dùng lại khi Demo.

*Trong notebook: ô code thứ 17, mang số `[17]` ở lề trái.*

```python
 1 │ COT_TAN_SUAT = ["AirportFrom", "AirportTo", "tuyen", "Flight"]
 2 │
 3 │ def hoc_tan_suat(train, cac_cot):
 4 │     # Trả về dict: tên cột -> bảng đếm số lần xuất hiện của từng giá trị (chỉ đếm trên train)
 5 │     return {c: train[c].value_counts() for c in cac_cot}
 6 │
 7 │ def ap_dung_tan_suat(d, bang_tan_suat):
 8 │     d = d.copy()
 9 │     for c, bang in bang_tan_suat.items():
10 │         d["ts_" + c] = d[c].map(bang).fillna(0).astype(float)
11 │     return d
12 │
13 │ bang_tan_suat = hoc_tan_suat(train_df, COT_TAN_SUAT)
14 │ train_df = ap_dung_tan_suat(train_df, bang_tan_suat)
15 │ test_df  = ap_dung_tan_suat(test_df,  bang_tan_suat)
16 │
17 │ train_df[["AirportFrom", "ts_AirportFrom", "tuyen", "ts_tuyen"]].head()
```

| Dòng | Đoạn code | Thư viện | Đầu vào | Nó làm gì | Đầu ra |
|:-:|---|---|---|---|---|
| 1 | `COT_TAN_SUAT = ["AirportFrom", "AirportTo"…` | Python | 4 tên cột | Các cột cần mã hóa | List |
| 3 | `def hoc_tan_suat(train, cac_cot):` | Python | Bảng train, danh sách cột | Định nghĩa hàm "học": đếm | Hàm |
| 5 | `return {c: train[c].value_counts() for c i…` | pandas | Từng cột `c` | Với mỗi cột, đếm số lần xuất hiện từng giá trị, gom vào một từ điển | `{"AirportFrom": bảng đếm, …}` |
| 7 | `def ap_dung_tan_suat(d, bang_tan_suat):` | Python | Bảng bất kỳ, bảng đếm đã học | Định nghĩa hàm "áp dụng": tra bảng | Hàm |
| 8 | `d = d.copy()` | pandas | `d` | Tạo bản sao | `d` mới |
| 9 | `for c, bang in bang_tan_suat.items():` | Python | Từ điển | `.items()` đưa ra lần lượt từng cặp (tên cột, bảng đếm) | `c`, `bang` |
| 10 | `d["ts_" + c] = d[c].map(bang).fillna(0).as…` | pandas | Cột `c`, bảng đếm | `map`: tra từng giá trị trong bảng đếm. `fillna(0)`: không có trong bảng thì ghi 0. `astype(float)`: đổi sang số thực | Cột mới `ts_...` |
| 11 | `return d` | Python | – | Trả kết quả | DataFrame |
| 13 | `bang_tan_suat = hoc_tan_suat(train_df, COT…` | Hàm vừa viết | **Chỉ** `train_df` | Đếm trên train | 4 bảng đếm |
| 14 | `train_df = ap_dung_tan_suat(train_df, bang…` | Hàm vừa viết | `train_df` | Thêm 4 cột cho train | `train_df` |
| 15 | `test_df  = ap_dung_tan_suat(test_df,  bang…` | Hàm vừa viết | `test_df` | Thêm 4 cột cho test, dùng **số đếm của train** | `test_df` |
| 17 | `train_df[["AirportFrom", "ts_AirportFrom",…` | pandas | – | Xem thử 5 dòng | Bảng nhỏ |

```text
 BẢNG ĐẾM (học từ train)          ÁP DỤNG cho một dòng bất kỳ
 ATL  27809                       AirportFrom = SFO  ──tra bảng──►  ts_AirportFrom = 9454
 PHX  12297                       AirportFrom = ANC  ──tra bảng──►  1049
 SFO   9454                       AirportFrom = XYZ  ──không có──►  NaN ──fillna──► 0
 ANC   1049
```

## Khối 18. Chọn cột đầu vào

**Vì sao cần:** tách rõ phần "đề bài" `X` và phần "đáp án" `y`, đồng thời phân biệt cột số với cột chữ vì hai loại được xử lý khác nhau.

**Đầu vào:** `train_df`, `test_df`. **Đầu ra:** `X_train`, `y_train`, `X_test`, `y_test`.

*Trong notebook: ô code thứ 18, mang số `[18]` ở lề trái.*

```python
 1 │ COT_SO = ["Time", "Length", "gio_sin", "gio_cos", "thu_sin", "thu_cos", "cuoi_tuan", "gio_den",
 2 │           "ts_AirportFrom", "ts_AirportTo", "ts_tuyen", "ts_Flight"]
 3 │ COT_PHAN_LOAI = ["Airline", "AirportFrom", "AirportTo", "tuyen", "buoi", "nhom_do_dai"]
 4 │ COT_DAU_VAO = COT_SO + COT_PHAN_LOAI
 5 │
 6 │ X_train, y_train = train_df[COT_DAU_VAO], train_df["Delay"]
 7 │ X_test,  y_test  = test_df[COT_DAU_VAO],  test_df["Delay"]
 8 │ print("X_train:", X_train.shape, "| X_test:", X_test.shape)
```

| Dòng | Đoạn code | Thư viện | Đầu vào | Nó làm gì | Đầu ra |
|:-:|---|---|---|---|---|
| 1–2 | `COT_SO = ["Time", "Length", "gio_sin", "gi…` | Python | 12 tên cột | Danh sách cột số | List |
| 3 | `COT_PHAN_LOAI = ["Airline", "AirportFrom",…` | Python | 6 tên cột | Danh sách cột chữ | List |
| 4 | `COT_DAU_VAO = COT_SO + COT_PHAN_LOAI` | Python | Hai list | Dấu `+` nối hai danh sách | List 18 cột |
| 6 | `X_train, y_train = train_df[COT_DAU_VAO],…` | pandas | `train_df` | Gán cùng lúc: 18 cột đặc trưng vào `X_train`, đáp án vào `y_train` | `X_train`, `y_train` |
| 7 | `X_test,  y_test  = test_df[COT_DAU_VAO],…` | pandas | `test_df` | Tương tự cho test | `X_test`, `y_test` |
| 8 | `print("X_train:", X_train.shape, "\| X_test…` | Python | – | In kích thước | `(431915, 18)`, `(107464, 18)` |

`Delay` **không** nằm trong `X`. Nếu để lọt vào, mô hình chỉ việc chép đáp án. Cột `ngay_thu` cũng không được đưa vào, vì nó chỉ dùng để chia dữ liệu.


---

# PHẦN 6. BÀI TOÁN A: PHÂN LOẠI CHUYẾN BAY TRỄ

## Khối 19. Xây dựng ba mô hình

**Vì sao cần:** đây là nơi tạo ra "bộ não". Khối này mới chỉ **lắp ráp** ba mô hình, chưa cho học.

| Mô hình | Ý tưởng | Vai trò |
|---|---|---|
| Baseline (`DummyClassifier`) | Luôn đoán lớp đông nhất | Mốc tối thiểu phải vượt |
| Logistic Regression | Cộng điểm có trọng số rồi đổi ra xác suất | Mô hình đơn giản, dễ giải thích |
| HistGradientBoosting (GBT) | Nhiều cây hỏi đáp, cây sau sửa lỗi cây trước | Mô hình mạnh hơn |

**Đầu vào:** `COT_SO`, `COT_PHAN_LOAI`. **Đầu ra:** từ điển `cac_mo_hinh` chứa 3 mô hình chưa huấn luyện.

```text
 Pipeline = dây chuyền, dữ liệu đi qua từng trạm

 X ──► [ ColumnTransformer ] ─────────────────► [ mô hình ] ──► dự đoán
         ├─ cột số  ─► chuẩn hóa / giữ nguyên
         └─ cột chữ ─► đổi thành số
```

*Trong notebook: ô code thứ 19, mang số `[19]` ở lề trái.*

```python
 1 │ from sklearn.pipeline import Pipeline
 2 │ from sklearn.compose import ColumnTransformer
 3 │ from sklearn.preprocessing import StandardScaler, OneHotEncoder, OrdinalEncoder
 4 │ from sklearn.linear_model import LogisticRegression
 5 │ from sklearn.ensemble import HistGradientBoostingClassifier
 6 │ from sklearn.dummy import DummyClassifier
 7 │
 8 │ # --- Logistic Regression ---
 9 │ tien_xu_ly_tuyen_tinh = ColumnTransformer([
10 │     ("so", StandardScaler(), COT_SO),
11 │     ("phan_loai", OneHotEncoder(min_frequency=200, handle_unknown="infrequent_if_exist"), COT_PHAN_LOAI),
12 │ ])
13 │ mo_hinh_logreg = Pipeline([
14 │     ("tien_xu_ly", tien_xu_ly_tuyen_tinh),
15 │     ("clf", LogisticRegression(max_iter=1000)),
16 │ ])
17 │
18 │ # --- HistGradientBoosting (GBT) ---
19 │ tien_xu_ly_cay = ColumnTransformer([
20 │     ("so", "passthrough", COT_SO),
21 │     ("phan_loai", OrdinalEncoder(handle_unknown="use_encoded_value", unknown_value=-1), COT_PHAN_LOAI),
22 │ ])
23 │ mo_hinh_gbt = Pipeline([
24 │     ("tien_xu_ly", tien_xu_ly_cay),
25 │     ("clf", HistGradientBoostingClassifier(random_state=RANDOM_STATE)),
26 │ ])
27 │
28 │ # --- Baseline ---
29 │ mo_hinh_baseline = DummyClassifier(strategy="most_frequent")
30 │
31 │ cac_mo_hinh = {"Baseline (lớp đa số)": mo_hinh_baseline,
32 │                "Logistic Regression": mo_hinh_logreg,
33 │                "HistGradientBoosting": mo_hinh_gbt}
```

| Dòng | Đoạn code | Thư viện | Đầu vào | Nó làm gì | Đầu ra |
|:-:|---|---|---|---|---|
| 1 | `from sklearn.pipeline import Pipeline` | scikit-learn | – | Nạp công cụ nối các bước thành dây chuyền | `Pipeline` |
| 2 | `from sklearn.compose import ColumnTransfor…` | scikit-learn | – | Nạp công cụ xử lý từng nhóm cột theo cách riêng | `ColumnTransformer` |
| 3 | `from sklearn.preprocessing import Standard…` | scikit-learn | – | Nạp 3 công cụ tiền xử lý | 3 lớp |
| 4 | `from sklearn.linear_model import LogisticR…` | scikit-learn | – | Nạp mô hình Logistic Regression | Lớp mô hình |
| 5 | `from sklearn.ensemble import HistGradientB…` | scikit-learn | – | Nạp mô hình cây tăng cường | Lớp mô hình |
| 6 | `from sklearn.dummy import DummyClassifier` | scikit-learn | – | Nạp mô hình "đoán bừa" làm mốc | Lớp mô hình |
| 9 | `tien_xu_ly_tuyen_tinh = ColumnTransformer([` | scikit-learn | Danh sách các bộ ba (tên, công cụ, cột) | Bắt đầu định nghĩa tiền xử lý cho Logistic | Bộ tiền xử lý |
| 10 | `("so", StandardScaler(), COT_SO),` | scikit-learn | 12 cột số | Đưa các cột số về cùng thang đo | 12 cột |
| 11 | `("phan_loai", OneHotEncoder(min_frequency=…` | scikit-learn | 6 cột chữ. `min_frequency=200`: giá trị xuất hiện dưới 200 lần bị gộp vào nhóm "hiếm". `handle_unknown`: giá trị lạ cũng vào nhóm đó | Mỗi giá trị thành một cột 0/1 | 892 cột |
| 12 | `])` | Python | – | Đóng danh sách | – |
| 13 | `mo_hinh_logreg = Pipeline([` | scikit-learn | Danh sách (tên, bước) | Lắp dây chuyền thứ nhất | Mô hình |
| 14 | `("tien_xu_ly", tien_xu_ly_tuyen_tinh),` | scikit-learn | – | Trạm 1: tiền xử lý | – |
| 15 | `("clf", LogisticRegression(max_iter=1000)),` | scikit-learn | `max_iter`: tối đa 1000 bước tìm nghiệm | Trạm 2: mô hình. `clf` là tên đặt cho trạm này | – |
| 16 | `])` | Python | – | Đóng danh sách | `mo_hinh_logreg` |
| 19 | `tien_xu_ly_cay = ColumnTransformer([` | scikit-learn | – | Tiền xử lý cho mô hình cây | Bộ tiền xử lý |
| 20 | `("so", "passthrough", COT_SO),` | scikit-learn | 12 cột số | `passthrough` = giữ nguyên. Cây chỉ so sánh lớn/nhỏ nên không cần cùng thang đo | 12 cột |
| 21 | `("phan_loai", OrdinalEncoder(handle_unknow…` | scikit-learn | 6 cột chữ. Giá trị lạ → −1 | Đổi mỗi giá trị thành một số nguyên: AA → 1, AS → 2… | 6 cột |
| 22 | `])` | Python | – | Đóng danh sách | – |
| 23 | `mo_hinh_gbt = Pipeline([` | scikit-learn | – | Lắp dây chuyền thứ hai | Mô hình |
| 24 | `("tien_xu_ly", tien_xu_ly_cay),` | scikit-learn | – | Trạm 1 | – |
| 25 | `("clf", HistGradientBoostingClassifier(ran…` | scikit-learn | 42, để kết quả lặp lại được | Trạm 2: mô hình cây | – |
| 26 | `])` | Python | – | Đóng danh sách | `mo_hinh_gbt` |
| 29 | `mo_hinh_baseline = DummyClassifier(strateg…` | scikit-learn | `most_frequent` = lớp xuất hiện nhiều nhất | Mô hình luôn đoán "đúng giờ" | `mo_hinh_baseline` |
| 31–33 | `cac_mo_hinh = {"Baseline (lớp đa số)": mo_…` | Python | 3 mô hình | Gom vào từ điển để lát nữa lặp qua từng cái | `cac_mo_hinh` |

### Toán học 1: StandardScaler (chuẩn hóa)

$$z = \frac{x - \mu}{\sigma}$$

$\mu$ là trung bình, $\sigma$ là độ lệch chuẩn, cả hai tính trên train. Sau khi chuẩn hóa, cột nào cũng có trung bình 0 và độ lệch chuẩn 1.

Ví dụ `Time` có $\mu = 802{,}4$ và $\sigma = 277{,}1$. Chuyến bay lúc phút thứ 15 có $z = (15 - 802{,}4)/277{,}1 = -2{,}84$, nghĩa là sớm hơn trung bình 2,84 độ lệch chuẩn. Nếu không chuẩn hóa, cột có số lớn (như `ts_AirportFrom` tới 27.809) sẽ làm việc tìm nghiệm khó khăn.

### Toán học 2: OneHotEncoder và OrdinalEncoder

```text
              OneHotEncoder                    OrdinalEncoder
 Airline      AA  UA  WN                       Airline
   WN    ──►   0   0   1                         2
   AA    ──►   1   0   0                         0
   UA    ──►   0   1   0                         1
```

- **One-hot** hợp với mô hình tuyến tính vì không tạo ra thứ tự giả. Với Ordinal, mô hình tuyến tính sẽ tưởng `WN (2)` gấp đôi `UA (1)`.
- **Ordinal** gọn hơn (1 cột). Mô hình cây có thể cắt nhiều lần nên chịu được thứ tự giả.

Nhờ `min_frequency=200`, sau tiền xử lý Logistic có **904 cột**. Nếu không gộp giá trị hiếm thì sẽ có hơn 4.800 cột.

### Toán học 3: Logistic Regression

**Bước 1, cộng điểm:** mỗi đặc trưng $x_j$ có một trọng số $w_j$. Cộng tất cả lại với hằng số $b$:

$$z = b + w_1x_1 + w_2x_2 + \dots + w_kx_k$$

**Bước 2, đổi điểm thành xác suất** bằng hàm sigmoid, hàm này ép mọi số vào khoảng 0 đến 1:

$$p = \frac{1}{1+e^{-z}}$$

```text
 z :   −4     −2     −1      0      1      2      4
 p :  0,02   0,12   0,27   0,50   0,73   0,88   0,98
```

**Ví dụ thật:** chuyến US, PHX → CLT, lúc 0h15 ở mục A4. Các số này lấy từ một lần huấn luyện lại mô hình với đúng code của notebook:

| Thành phần | $x$ sau xử lý | trọng số $w$ | $x \cdot w$ | Đẩy về phía |
|---|:-:|:-:|:-:|---|
| Hằng số $b$ | | | −0,235 | đúng giờ |
| `Time` (rất sớm) | −2,842 | 0,307 | −0,872 | đúng giờ |
| `gio_cos` | 2,807 | −0,222 | −0,625 | đúng giờ |
| Tuyến PHX_CLT | 1 | 0,521 | +0,521 | trễ |
| Buổi sáng sớm | 1 | 0,380 | +0,380 | trễ |
| Hãng US | 1 | −0,370 | −0,370 | đúng giờ |
| Sân bay đi PHX | 1 | −0,278 | −0,278 | đúng giờ |
| Các cột còn lại | | | +0,312 | trễ |
| **Tổng $z$** | | | **−1,167** | |

$$p = \frac{1}{1+e^{1{,}167}} = \frac{1}{1+3{,}21} \approx 0{,}237$$

Vậy xác suất trễ là **23,7%**. (Không nên đọc riêng từng trọng số: `Time`, `gio_cos` và "sáng sớm" mô tả cùng một chuyện nên chúng bù trừ nhau.)

**Học nghĩa là gì?** Là tìm $w$ và $b$ sao cho **sai số log-loss** nhỏ nhất:

$$\text{loss} = -\frac{1}{n}\sum_{i=1}^{n}\Big[y_i\ln p_i + (1-y_i)\ln(1-p_i)\Big]$$

| Thực tế $y$ | Mô hình đoán $p$ | Loss | Nhận xét |
|:-:|:-:|:-:|---|
| 1 (trễ) | 0,9 | $-\ln 0{,}9 = 0{,}105$ | Đúng và tự tin: phạt ít |
| 1 (trễ) | 0,5 | $-\ln 0{,}5 = 0{,}693$ | Lưỡng lự: phạt vừa |
| 1 (trễ) | 0,1 | $-\ln 0{,}1 = 2{,}303$ | Sai mà tự tin: phạt nặng |

scikit-learn còn cộng thêm một khoản phạt nhỏ khi trọng số quá lớn (gọi là **điều chuẩn L2**) để mô hình khỏi học vẹt.

### Toán học 4: Gradient Boosting (GBT)

**Cây quyết định** là chuỗi câu hỏi có/không:

```text
                 Giờ bay < 9h ?
                 /           \
              CÓ               KHÔNG
        (điểm −2: ít trễ)   (điểm +1: dễ trễ)
```

**Boosting** là làm nhiều cây nối tiếp. Mỗi cây mới tập trung **sửa phần sai** của các cây trước, rồi cộng dồn điểm:

$$F_{\text{moi}}(x) = F_{\text{cu}}(x) + \eta \cdot \text{cay}(x), \qquad p = \frac{1}{1+e^{-F(x)}}$$

$\eta$ (đọc là "eta") là **tốc độ học** `learning_rate`: mỗi cây chỉ được sửa một ít.

**Ví dụ tính tay với 6 chuyến bay**, $\eta = 0{,}5$:

| Giờ bay | 6 | 7 | 9 | 14 | 18 | 20 |
|---|:-:|:-:|:-:|:-:|:-:|:-:|
| Trễ thật $y$ | 0 | 0 | 1 | 0 | 1 | 1 |
| Xác suất ban đầu $p$ | 0,5 | 0,5 | 0,5 | 0,5 | 0,5 | 0,5 |
| Sai số $g = p - y$ | 0,5 | 0,5 | −0,5 | 0,5 | −0,5 | −0,5 |
| Độ cong $h = p(1-p)$ | 0,25 | 0,25 | 0,25 | 0,25 | 0,25 | 0,25 |

1. Thử mọi mốc cắt. Mốc tốt là mốc có $\frac{G_T^2}{H_T}+\frac{G_P^2}{H_P}-\frac{G^2}{H}$ lớn nhất, trong đó $G$, $H$ là tổng $g$, $h$ của nhóm trái ($T$), phải ($P$) hoặc tất cả.
2. Cắt "giờ < 9" được 3,0. Cắt "giờ < 7" chỉ được 1,2. Chọn "giờ < 9".
3. Điểm của mỗi lá là $-G/H$. Lá trái: $-1/0{,}5 = -2$. Lá phải: $-(-1)/1 = +1$.
4. Cộng vào $F$ (nhân với 0,5), rồi đổi lại thành xác suất:

| Giờ bay | 6 | 7 | 9 | 14 | 18 | 20 |
|---|:-:|:-:|:-:|:-:|:-:|:-:|
| Trễ thật | 0 | 0 | 1 | 0 | 1 | 1 |
| $p$ sau cây 1 | 0,27 | 0,27 | 0,62 | 0,62 | 0,62 | 0,62 |
| $p$ sau cây 2 | 0,19 | 0,19 | 0,51 | 0,51 | 0,79 | 0,79 |

Cây 2 nhận ra chuyến lúc 14h bị đoán quá cao nên cắt tiếp tại "giờ < 18". Trong notebook có tới 200 cây như vậy.

Chữ **Hist** (histogram) nghĩa là các giá trị được gom vào tối đa 255 khoảng trước khi tìm mốc cắt. Nhờ đó mô hình chạy nhanh với hàng trăm nghìn dòng.

## Khối 20. Chuẩn bị kiểm định chéo theo thời gian

**Vì sao cần:** chấm điểm một lần có thể do may mắn. **Kiểm định chéo** (cross-validation) chấm nhiều lần trên nhiều đoạn khác nhau **bên trong tập train**, tập test vẫn được giấu kín.

**Đầu vào:** `X_train`. **Đầu ra:** `ts_cv` (cách chia 3 lượt) và `DO_DO` (5 thước đo).

*Trong notebook: ô code thứ 20, mang số `[20]` ở lề trái.*

```python
 1 │ from sklearn.model_selection import TimeSeriesSplit, cross_validate
 2 │
 3 │ ts_cv = TimeSeriesSplit(n_splits=3)
 4 │ DO_DO = ["precision", "recall", "f1", "roc_auc", "average_precision"]   # average_precision = PR-AUC
 5 │
 6 │ # In khoảng ngày của từng fold để kiểm tra fold val luôn ở sau train
 7 │ for i, (tr, va) in enumerate(ts_cv.split(X_train), start=1):
 8 │     ngay_tr = train_df["ngay_thu"].iloc[tr]; ngay_va = train_df["ngay_thu"].iloc[va]
 9 │     print(f"Fold {i}: train ngày {ngay_tr.min()}–{ngay_tr.max()} ({len(tr):,} dòng) | "
10 │           f"val ngày {ngay_va.min()}–{ngay_va.max()} ({len(va):,} dòng)")
```

| Dòng | Đoạn code | Thư viện | Đầu vào | Nó làm gì | Đầu ra |
|:-:|---|---|---|---|---|
| 1 | `from sklearn.model_selection import TimeSe…` | scikit-learn | – | Nạp công cụ chia theo thời gian và công cụ chấm điểm nhiều lượt | 2 công cụ |
| 3 | `ts_cv = TimeSeriesSplit(n_splits=3)` | scikit-learn | `n_splits=3`: 3 lượt | Tạo cách chia. Phần kiểm định luôn nằm **sau** phần học | `ts_cv` |
| 4 | `DO_DO = ["precision", "recall", "f1", "roc…` | Python | Tên 5 thước đo của scikit-learn | Liệt kê các thước đo cần tính | List |
| 7 | `for i, (tr, va) in enumerate(ts_cv.split(X…` | Python, scikit-learn | `X_train` | `split` đưa ra vị trí dòng học `tr` và dòng kiểm định `va` của từng lượt. `enumerate` đếm lượt từ 1 | `i`, `tr`, `va` |
| 8 | `ngay_tr = train_df["ngay_thu"].iloc[tr]; n…` | pandas | Vị trí dòng | Lấy số ngày tương ứng để kiểm tra | 2 Series |
| 9–10 | `print(f"Fold {i}: … ({len(va):,} dòng)")` | Python | – | In khoảng ngày của mỗi lượt | 3 dòng chữ |

```text
 ngày:    1 ──── 7 ──── 13 ──── 19 ──── 25
 Lượt 1:  [ học ][ chấm ]
 Lượt 2:  [    học      ][ chấm ]
 Lượt 3:  [        học          ][ chấm ]
```

Kết quả in ra có ngày 7 nằm ở cả hai phía (`train ngày 1–7`, `val ngày 7–13`). Đó là vì công cụ chia theo **số dòng**, nên nhát cắt rơi vào giữa ngày 7. Phần chấm vẫn nằm sau phần học.

### Toán học: 5 thước đo phân loại

Mọi thước đo xuất phát từ **ma trận nhầm lẫn**:

| | Đoán đúng giờ | Đoán trễ |
|---|---|---|
| **Thật sự đúng giờ** | TN: đúng | FP: báo động giả |
| **Thật sự trễ** | FN: bỏ sót | TP: bắt đúng |

| Thước đo | Công thức | Câu hỏi nó trả lời |
|---|---|---|
| Precision | $\frac{TP}{TP+FP}$ | Trong những chuyến mô hình **báo trễ**, bao nhiêu % trễ thật? |
| Recall | $\frac{TP}{TP+FN}$ | Trong những chuyến **trễ thật**, bắt được bao nhiêu %? |
| F1 | $\frac{2 \cdot P \cdot R}{P+R}$ | Precision và Recall có **cùng cao** không? |
| ROC-AUC | Xem bên dưới | Mô hình **xếp hạng** chuyến trễ lên trên chuyến đúng giờ tốt không? |
| PR-AUC (`average_precision`) | Xem bên dưới | Precision trung bình khi bắt dần các chuyến trễ |

**F1 khác trung bình cộng thế nào?** Nếu P = 1,0 và R = 0,1 thì trung bình cộng là 0,55, nghe có vẻ ổn. Nhưng F1 = 2 × 1 × 0,1 / 1,1 = **0,18**. F1 chỉ cao khi cả hai cùng cao.

**Ví dụ tính ROC-AUC và PR-AUC**, 6 chuyến xếp theo xác suất mô hình đưa ra:

| Hạng | 1 | 2 | 3 | 4 | 5 | 6 |
|---|:-:|:-:|:-:|:-:|:-:|:-:|
| Xác suất | 0,9 | 0,7 | 0,6 | 0,4 | 0,3 | 0,1 |
| Trễ thật | ✔ | ✔ | ✘ | ✔ | ✘ | ✘ |

- **ROC-AUC:** ghép mỗi chuyến trễ với mỗi chuyến đúng giờ, được 3 × 3 = 9 cặp. Cặp nào chuyến trễ có xác suất cao hơn là xếp đúng. Chỉ cặp (0,4; 0,6) sai, nên ROC-AUC = 8/9 = **0,889**. Đoán bừa thì được 0,5.
- **PR-AUC:** tại mỗi chuyến trễ, tính precision tới hạng đó: hạng 1 là 1/1, hạng 2 là 2/2, hạng 4 là 3/4. Trung bình = (1 + 1 + 0,75) / 3 = **0,917**. Đoán bừa thì được xấp xỉ tỷ lệ trễ của dữ liệu.

## Khối 21. Chạy kiểm định chéo cho ba mô hình

**Vì sao cần:** so sánh ba mô hình trong cùng điều kiện.

**Đầu vào:** `cac_mo_hinh`, `X_train`, `y_train`, `ts_cv`, `DO_DO`. **Đầu ra:** `bang_cv` (bảng điểm) và `pr_auc_cv` (PR-AUC dạng số).

*Trong notebook: ô code thứ 21, mang số `[21]` ở lề trái.*

```python
 1 │ ket_qua_cv = []
 2 │ pr_auc_cv = {}                      # lưu PR-AUC trung bình dạng số để chọn mô hình ở bước sau
 3 │ for ten, mh in cac_mo_hinh.items():
 4 │     t0 = time.perf_counter()
 5 │     r = cross_validate(mh, X_train, y_train, cv=ts_cv, scoring=DO_DO, n_jobs=1)
 6 │     dong = {"Mô hình": ten}
 7 │     for m in DO_DO:
 8 │         dong[m] = f"{r['test_' + m].mean():.3f} ± {r['test_' + m].std():.3f}"
 9 │     dong["Thời gian (s)"] = round(time.perf_counter() - t0, 1)
10 │     pr_auc_cv[ten] = r["test_average_precision"].mean()
11 │     ket_qua_cv.append(dong)
12 │     print("✔ Xong:", ten)
13 │
14 │ bang_cv = pd.DataFrame(ket_qua_cv).set_index("Mô hình")
15 │ bang_cv
```

| Dòng | Đoạn code | Thư viện | Đầu vào | Nó làm gì | Đầu ra |
|:-:|---|---|---|---|---|
| 1 | `ket_qua_cv = []` | Python | – | Tạo danh sách rỗng để chứa kết quả | List rỗng |
| 2 | `pr_auc_cv = {}` | Python | – | Tạo từ điển rỗng | Dict rỗng |
| 3 | `for ten, mh in cac_mo_hinh.items():` | Python | Từ điển 3 mô hình | Lặp qua từng cặp (tên, mô hình) | `ten`, `mh` |
| 4 | `t0 = time.perf_counter()` | time | – | Bấm đồng hồ | Mốc thời gian |
| 5 | `r = cross_validate(mh, X_train, y_train, c…` | scikit-learn | Mô hình, dữ liệu, cách chia, thước đo. `n_jobs=1`: dùng 1 lõi CPU | Lặp 3 lượt: học rồi chấm 5 thước đo | Dict, mỗi thước đo có 3 điểm |
| 6 | `dong = {"Mô hình": ten}` | Python | Tên mô hình | Bắt đầu một dòng của bảng kết quả | Dict |
| 7 | `for m in DO_DO:` | Python | 5 thước đo | Lặp qua từng thước đo | `m` |
| 8 | `dong[m] = f"{r['test_' + m].mean():.3f} ±…` | NumPy | 3 điểm của thước đo `m`; scikit-learn đặt tên là `test_precision`… | Ghép "trung bình ± độ lệch chuẩn" thành chữ | Ví dụ `"0.690 ± 0.012"` |
| 9 | `dong["Thời gian (s)"] = round(time.perf_co…` | time | – | Giờ hiện tại trừ giờ bắt đầu | Số giây |
| 10 | `pr_auc_cv[ten] = r["test_average_precision…` | NumPy | 3 điểm PR-AUC | Lưu dạng **số** để so sánh ở Khối 22 (dạng chữ ở trên thì không so sánh được) | Một số |
| 11 | `ket_qua_cv.append(dong)` | Python | `dong` | Thêm dòng vào cuối danh sách | List dài thêm 1 |
| 12 | `print("✔ Xong:", ten)` | Python | – | Báo tiến độ | Dòng chữ |
| 14 | `bang_cv = pd.DataFrame(ket_qua_cv).set_ind…` | pandas | List các dict | Biến thành bảng, lấy cột "Mô hình" làm tên dòng | `bang_cv` |
| 15 | `bang_cv` | Jupyter | – | Hiển thị bảng | Bảng bên dưới |

| Mô hình | Precision | Recall | F1 | ROC-AUC | PR-AUC | Giây |
|---|:-:|:-:|:-:|:-:|:-:|:-:|
| Baseline | 0,000 | 0,000 | 0,000 | 0,500 | 0,448 | 0,7 |
| Logistic Regression | 0,687 | 0,346 | 0,456 | 0,686 | 0,635 | 19,7 |
| HistGradientBoosting | 0,710 | 0,319 | 0,436 | 0,690 | 0,643 | 30,9 |

**Đọc kết quả:**

- Baseline luôn đoán "đúng giờ" nên không bắt được chuyến trễ nào.
- Hai mô hình thật đều hơn baseline rõ rệt.
- GBT chỉ hơn Logistic 0,008 PR-AUC, trong khi độ lệch chuẩn giữa các lượt là khoảng 0,08. Vậy **hai mô hình gần như ngang nhau**.

## Khối 22. Tinh chỉnh GBT và chọn mô hình

**Vì sao cần:** GBT có nhiều "nút vặn" (siêu tham số). `GridSearchCV` thử mọi tổ hợp và giữ tổ hợp tốt nhất.

**Đầu vào:** `mo_hinh_gbt`, dữ liệu train. **Đầu ra:** `grid` (kết quả tìm kiếm), `mo_hinh_tot_nhat`, `TEN_TOT_NHAT`.

*Trong notebook: ô code thứ 22, mang số `[22]` ở lề trái.*

```python
 1 │ from sklearn.model_selection import GridSearchCV
 2 │
 3 │ luoi_tham_so = {
 4 │     "clf__learning_rate": [0.05, 0.1],
 5 │     "clf__max_leaf_nodes": [31, 63],
 6 │     "clf__max_iter": [200],
 7 │ }
 8 │ grid = GridSearchCV(mo_hinh_gbt, luoi_tham_so, cv=ts_cv,
 9 │                     scoring="average_precision", n_jobs=1, refit=True)
10 │
11 │ t0 = time.perf_counter()
12 │ grid.fit(X_train, y_train)
13 │ print(f"Thời gian GridSearch: {time.perf_counter() - t0:.1f} s")
14 │ print("Tham số tốt nhất:", grid.best_params_)
15 │ print("PR-AUC CV tốt nhất:", round(grid.best_score_, 4))
16 │
17 │ display(pd.DataFrame(grid.cv_results_)[["params", "mean_test_score", "std_test_score", "rank_test_score"]]
18 │         .sort_values("rank_test_score"))
19 │
20 │ # Chọn mô hình cuối cùng: mô hình có PR-AUC trên CV cao hơn (chỉ dựa vào train, KHÔNG nhìn test)
21 │ if pr_auc_cv["Logistic Regression"] > grid.best_score_:
22 │     TEN_TOT_NHAT, mo_hinh_tot_nhat = "Logistic Regression", mo_hinh_logreg
23 │ else:
24 │     TEN_TOT_NHAT, mo_hinh_tot_nhat = "GBT đã tinh chỉnh", grid.best_estimator_
25 │ print(f"PR-AUC CV: Logistic = {pr_auc_cv['Logistic Regression']:.4f} | GBT tinh chỉnh = {grid.best_score_:.4f}")
26 │ print("=> Mô hình được chọn:", TEN_TOT_NHAT)
```

| Dòng | Đoạn code | Thư viện | Đầu vào | Nó làm gì | Đầu ra |
|:-:|---|---|---|---|---|
| 1 | `from sklearn.model_selection import GridSe…` | scikit-learn | – | Nạp công cụ dò siêu tham số | `GridSearchCV` |
| 3 | `luoi_tham_so = {` | Python | – | Bắt đầu danh sách giá trị cần thử | Dict |
| 4 | `"clf__learning_rate": [0.05, 0.1],` | scikit-learn | `clf__` (hai gạch dưới) = tham số của trạm `clf` trong Pipeline | Tốc độ học: thử 2 giá trị | – |
| 5 | `"clf__max_leaf_nodes": [31, 63],` | scikit-learn | – | Số lá tối đa mỗi cây: nhiều lá = cây chi tiết hơn | – |
| 6 | `"clf__max_iter": [200],` | scikit-learn | – | Tối đa 200 cây | – |
| 7 | `}` | Python | – | Đóng từ điển | `luoi_tham_so` |
| 8–9 | `grid = GridSearchCV(mo_hinh_gbt, luoi_tham…` | scikit-learn | Mô hình, lưới, cách chia. Chấm theo PR-AUC. `refit=True`: tìm xong thì học lại trên **toàn bộ** train | Thiết lập cuộc tìm kiếm, chưa chạy | `grid` |
| 11 | `t0 = time.perf_counter()` | time | – | Bấm đồng hồ | Mốc thời gian |
| 12 | `grid.fit(X_train, y_train)` | scikit-learn | Dữ liệu train | Chạy thật. Đây là dòng tốn thời gian nhất của khối | `grid` đã có kết quả |
| 13 | `print(f"Thời gian GridSearch:` | Python | – | In thời gian | 154.3 s |
| 14 | `print("Tham số tốt nhất:", grid.best_param…` | scikit-learn | – | In tổ hợp thắng | learning_rate 0,05; 63 lá; 200 cây |
| 15 | `print("PR-AUC CV tốt nhất:", round(grid.be…` | scikit-learn | – | In điểm của tổ hợp thắng | 0.6462 |
| 17–18 | `display(pd.DataFrame(grid.cv_results_)[["p…` | pandas | `cv_results_`: kết quả mọi tổ hợp | Lấy 4 cột cần xem, xếp theo hạng | Bảng 4 dòng |
| 21 | `if pr_auc_cv["Logistic Regression"] > grid…` | Python | 0,6348 và 0,6462 | Logistic có điểm cao hơn GBT không? | `False` |
| 22 | `TEN_TOT_NHAT, mo_hinh_tot_nhat = "Logistic…` | Python | – | Nếu có thì chọn Logistic (lần này không chạy vào đây) | – |
| 23 | `else:` | Python | – | Nếu không | – |
| 24 | `TEN_TOT_NHAT, mo_hinh_tot_nhat = "GBT đã t…` | scikit-learn | `best_estimator_`: mô hình thắng, đã học trên toàn bộ train | Chọn GBT | 2 biến |
| 25 | `print(f"PR-AUC CV: Logistic =` | Python | – | In điểm hai bên | `0.6348`, `0.6462` |
| 26 | `print("=> Mô hình được chọn:", TEN_TOT_NHAT)` | Python | – | In mô hình được chọn | GBT đã tinh chỉnh |

**Đếm số lần huấn luyện:** 2 tốc độ học × 2 số lá × 1 số cây = **4 tổ hợp**. Mỗi tổ hợp chấm 3 lượt, thành 12 lần, cộng 1 lần học lại cuối cùng = **13 lần**.

```text
                  31 lá      63 lá
 tốc độ 0,05     0,6429     0,6462  ← tốt nhất
 tốc độ 0,10     0,6451     0,6455
```

**Đọc kết quả:** bốn tổ hợp chênh nhau chưa tới 0,004, nên việc tinh chỉnh chỉ cải thiện rất ít. Việc chọn mô hình **chỉ dựa trên train**, chưa hề nhìn vào test.

## Khối 23. Chọn ngưỡng quyết định

**Vì sao cần:** mô hình trả về **xác suất**, ví dụ 0,42. Phải có một mốc để quyết định "trễ" hay "không". Mốc mặc định 0,5 chưa chắc tốt nhất.

**Đầu vào:** `mo_hinh_tot_nhat`, dữ liệu train. **Đầu ra:** `NGUONG_TOT` = 0,273 và biểu đồ.

Ngưỡng cũng là thứ "học được", nên không được chọn trên test. Code tách vài ngày cuối của train ra làm tập **validation**:

```text
 ngày 1 ───────────────────── 22 │ 23 ─ 25 │ 26 ─── 31
      học mô hình tạm (mh_tam)   │chọn ngưỡng│   TEST (chưa đụng tới)
```

*Trong notebook: ô code thứ 23, mang số `[23]` ở lề trái.*

```python
 1 │ from sklearn.base import clone
 2 │ from sklearn.metrics import precision_recall_curve
 3 │
 4 │ NGAY_CAT_VAL = int(round(NGAY_CAT * 0.9))
 5 │ la_val = train_df["ngay_thu"] > NGAY_CAT_VAL
 6 │
 7 │ mh_tam = clone(mo_hinh_tot_nhat)       # bản sao CHƯA huấn luyện của mô hình được chọn
 8 │ mh_tam.fit(X_train[~la_val], y_train[~la_val])
 9 │ xs_val = mh_tam.predict_proba(X_train[la_val])[:, 1]
10 │
11 │ precision, recall, nguong = precision_recall_curve(y_train[la_val], xs_val)
12 │ f1_cac_nguong = 2 * precision * recall / (precision + recall + 1e-12)
13 │ vi_tri = np.argmax(f1_cac_nguong[:-1])          # phần tử cuối không có ngưỡng tương ứng
14 │ NGUONG_TOT = float(nguong[vi_tri])
15 │
16 │ print(f"Ngưỡng tốt nhất trên validation: {NGUONG_TOT:.3f} "
17 │       f"(Precision={precision[vi_tri]:.3f}, Recall={recall[vi_tri]:.3f}, F1={f1_cac_nguong[vi_tri]:.3f})")
18 │
19 │ plt.plot(nguong, precision[:-1], label="Precision")
20 │ plt.plot(nguong, recall[:-1], label="Recall")
21 │ plt.plot(nguong, f1_cac_nguong[:-1], label="F1")
22 │ plt.axvline(NGUONG_TOT, color="k", linestyle="--", label=f"Ngưỡng chọn = {NGUONG_TOT:.2f}")
23 │ plt.xlabel("Ngưỡng"); plt.title("Precision / Recall / F1 theo ngưỡng (tập validation)")
24 │ plt.legend(); plt.show()
```

| Dòng | Đoạn code | Thư viện | Đầu vào | Nó làm gì | Đầu ra |
|:-:|---|---|---|---|---|
| 1 | `from sklearn.base import clone` | scikit-learn | – | Nạp công cụ nhân bản mô hình | `clone` |
| 2 | `from sklearn.metrics import precision_reca…` | scikit-learn | – | Nạp hàm tính precision, recall tại mọi ngưỡng | Hàm |
| 4 | `NGAY_CAT_VAL = int(round(NGAY_CAT * 0.9))` | Python | 25 | 25 × 0,9 = 22,5. Python làm tròn số đứng giữa về số **chẵn** gần nhất | 22 |
| 5 | `la_val = train_df["ngay_thu"] > NGAY_CAT_VAL` | pandas | `ngay_thu` | Đánh dấu dòng nào thuộc ngày 23–25 | Cột `True`/`False` |
| 7 | `mh_tam = clone(mo_hinh_tot_nhat)` | scikit-learn | Mô hình được chọn | Sao chép cấu hình nhưng **xóa hết những gì đã học** | Mô hình mới tinh |
| 8 | `mh_tam.fit(X_train[~la_val], y_train[~la_v…` | scikit-learn | `~` = đảo ngược, tức các dòng **không** thuộc validation | Học trên ngày 1–22 | Mô hình đã học |
| 9 | `xs_val = mh_tam.predict_proba(X_train[la_v…` | scikit-learn | Dữ liệu ngày 23–25 | `predict_proba` trả 2 cột: xác suất đúng giờ và xác suất trễ. `[:, 1]` lấy cột thứ hai | Xác suất trễ |
| 11 | `precision, recall, nguong = precision_reca…` | scikit-learn | Đáp án thật, xác suất | Thử mọi ngưỡng, tính precision và recall | 3 mảng số |
| 12 | `f1_cac_nguong = 2 * precision * recall / (…` | NumPy | 2 mảng | Tính F1 cho mọi ngưỡng cùng lúc. `1e-12` (số cực nhỏ) để tránh chia cho 0 | Mảng F1 |
| 13 | `vi_tri = np.argmax(f1_cac_nguong[:-1])` | NumPy | Mảng F1, bỏ phần tử cuối vì nó không ứng với ngưỡng nào | Tìm **vị trí** của F1 lớn nhất | Một số thứ tự |
| 14 | `NGUONG_TOT = float(nguong[vi_tri])` | NumPy | `vi_tri` | Lấy ngưỡng tại vị trí đó | 0,273 |
| 16–17 | `print(f"Ngưỡng tốt nhất trên validation:…` | Python | – | In ngưỡng và 3 điểm | P 0,495; R 0,867; F1 0,631 |
| 19 | `plt.plot(nguong, precision[:-1], label="Pr…` | Matplotlib | Trục ngang: ngưỡng. Trục dọc: precision | Vẽ đường precision | Đường 1 |
| 20 | `plt.plot(nguong, recall[:-1], label="Recal…` | Matplotlib | – | Vẽ đường recall | Đường 2 |
| 21 | `plt.plot(nguong, f1_cac_nguong[:-1], label…` | Matplotlib | – | Vẽ đường F1 | Đường 3 |
| 22 | `plt.axvline(NGUONG_TOT, color="k", linesty…` | Matplotlib | `color="k"`: màu đen. `"--"`: nét đứt | Kẻ đường dọc tại ngưỡng đã chọn | Đường dọc |
| 23 | `plt.xlabel("Ngưỡng"); plt.title("Precision…` | Matplotlib | – | Tên trục, tiêu đề | Không có |
| 24 | `plt.legend(); plt.show()` | Matplotlib | – | Hiện chú thích và hình | Hình bên dưới |

![Precision tăng, Recall giảm khi ngưỡng tăng; F1 cao nhất tại 0,27][hinh_45_1]

**Hiểu bằng hình ảnh tấm lưới đánh cá:** hạ ngưỡng giống như dùng lưới mắt nhỏ. Bắt được nhiều cá hơn (recall tăng) nhưng cũng dính nhiều rác hơn (precision giảm).

| Ngưỡng | Chuyến có xác suất 0,35 được đoán là | Recall | Precision |
|:-:|---|---|---|
| 0,5 | Đúng giờ | thấp | cao |
| 0,27 | **Trễ** | cao | thấp |


---

# PHẦN 7. ĐÁNH GIÁ PHÂN LOẠI TRÊN TẬP TEST

## Khối 24. Chấm điểm trên tập test

**Vì sao cần:** đây là kỳ thi thật. Mô hình chưa từng thấy 6 ngày cuối này.

**Đầu vào:** các mô hình đã học, `X_test`, `y_test`, `NGUONG_TOT`. **Đầu ra:** bảng điểm `bang_test` và xác suất `xs_logreg`, `xs_gbt`, `xs_tot`.

*Trong notebook: ô code thứ 24, mang số `[24]` ở lề trái.*

```python
 1 │ from sklearn.metrics import (accuracy_score, precision_score, recall_score, f1_score,
 2 │                              roc_auc_score, average_precision_score, confusion_matrix,
 3 │                              classification_report, ConfusionMatrixDisplay, roc_curve)
 4 │
 5 │ def danh_gia_phan_loai(y_that, xac_suat, nguong=0.5):
 6 │     y_du_doan = (xac_suat >= nguong).astype(int)
 7 │     return {"Accuracy": accuracy_score(y_that, y_du_doan),
 8 │             "Precision": precision_score(y_that, y_du_doan),
 9 │             "Recall": recall_score(y_that, y_du_doan),
10 │             "F1": f1_score(y_that, y_du_doan),
11 │             "ROC-AUC": roc_auc_score(y_that, xac_suat),
12 │             "PR-AUC": average_precision_score(y_that, xac_suat)}
13 │
14 │ # Huấn luyện Logistic Regression trên toàn bộ train (GBT đã được refit trong GridSearchCV)
15 │ mo_hinh_logreg.fit(X_train, y_train)
16 │
17 │ xs_logreg = mo_hinh_logreg.predict_proba(X_test)[:, 1]
18 │ xs_gbt    = grid.best_estimator_.predict_proba(X_test)[:, 1]
19 │ xs_tot    = mo_hinh_tot_nhat.predict_proba(X_test)[:, 1]     # xác suất của mô hình được chọn
20 │
21 │ bang_test = pd.DataFrame({
22 │     "Baseline (lớp đa số)": danh_gia_phan_loai(y_test, np.zeros(len(y_test))),
23 │     "Logistic Regression (ngưỡng 0.5)": danh_gia_phan_loai(y_test, xs_logreg),
24 │     "GBT (ngưỡng 0.5)": danh_gia_phan_loai(y_test, xs_gbt),
25 │     f"{TEN_TOT_NHAT} (ngưỡng {NGUONG_TOT:.2f})": danh_gia_phan_loai(y_test, xs_tot, NGUONG_TOT),
26 │ }).T.round(4)
27 │ bang_test
```

| Dòng | Đoạn code | Thư viện | Đầu vào | Nó làm gì | Đầu ra |
|:-:|---|---|---|---|---|
| 1–3 | `from sklearn.metrics import (accuracy_scor…` | scikit-learn | – | Nạp các hàm tính điểm và vẽ ma trận nhầm lẫn | Các hàm |
| 5 | `def danh_gia_phan_loai(y_that, xac_suat, n…` | Python | Đáp án thật, xác suất, ngưỡng (không đưa thì lấy 0,5) | Định nghĩa hàm chấm 6 thước đo | Hàm |
| 6 | `y_du_doan = (xac_suat >= nguong).astype(int)` | NumPy | Xác suất, ngưỡng | So từng số với ngưỡng, đổi `True`/`False` thành 1/0 | Mảng 0/1 |
| 7 | `return {"Accuracy": accuracy_score(y_that,…` | scikit-learn | Đáp án, dự đoán 0/1 | Tỷ lệ đoán đúng | Số 0–1 |
| 8 | `"Precision": precision_score(y_that, y_du_…` | scikit-learn | Như trên | Precision | Số 0–1 |
| 9 | `"Recall": recall_score(y_that, y_du_doan),` | scikit-learn | Như trên | Recall | Số 0–1 |
| 10 | `"F1": f1_score(y_that, y_du_doan),` | scikit-learn | Như trên | F1 | Số 0–1 |
| 11 | `"ROC-AUC": roc_auc_score(y_that, xac_suat),` | scikit-learn | Đáp án, **xác suất** (không phải 0/1) | ROC-AUC | Số 0–1 |
| 12 | `"PR-AUC": average_precision_score(y_that,…` | scikit-learn | Đáp án, **xác suất** | PR-AUC | Số 0–1 |
| 15 | `mo_hinh_logreg.fit(X_train, y_train)` | scikit-learn | Toàn bộ train | Huấn luyện Logistic. GBT đã được học lại trong GridSearch nên không cần | Mô hình đã học |
| 17 | `xs_logreg = mo_hinh_logreg.predict_proba(X…` | scikit-learn | `X_test` | Xác suất trễ theo Logistic | 107.464 số |
| 18 | `xs_gbt    = grid.best_estimator_.predict_p…` | scikit-learn | `X_test` | Xác suất trễ theo GBT | 107.464 số |
| 19 | `xs_tot    = mo_hinh_tot_nhat.predict_proba…` | scikit-learn | `X_test` | Xác suất của mô hình được chọn. Lần này chính là GBT nên giống dòng trên | 107.464 số |
| 21 | `bang_test = pd.DataFrame({` | pandas | Dict tên → kết quả | Bắt đầu lập bảng | – |
| 22 | `"Baseline (lớp đa số)": danh_gia_phan_loai…` | NumPy | `np.zeros`: mảng toàn số 0 | Baseline: xác suất trễ luôn bằng 0 | Dict điểm |
| 23 | `"Logistic Regression (ngưỡng 0.5)": danh_g…` | Hàm vừa viết | – | Chấm Logistic | Dict điểm |
| 24 | `"GBT (ngưỡng 0.5)": danh_gia_phan_loai(y_t…` | Hàm vừa viết | – | Chấm GBT ngưỡng 0,5 | Dict điểm |
| 25 | `f"{TEN_TOT_NHAT} (ngưỡng {NGUONG_TOT:.2f})…` | Hàm vừa viết | – | Chấm GBT ngưỡng 0,27 | Dict điểm |
| 26 | `}).T.round(4)` | pandas | – | Xoay bảng để mỗi mô hình là một dòng, làm tròn 4 số lẻ | `bang_test` |
| 27 | `bang_test` | Jupyter | – | Hiển thị bảng | Bảng bên dưới |

| Mô hình | Accuracy | Precision | Recall | F1 | ROC-AUC | PR-AUC |
|---|:-:|:-:|:-:|:-:|:-:|:-:|
| Baseline (luôn đoán đúng giờ) | 0,4686 | 0 | 0 | 0 | 0,5000 | 0,5314 |
| Logistic, ngưỡng 0,5 | 0,6129 | 0,7240 | 0,4389 | 0,5465 | 0,6879 | 0,7204 |
| GBT, ngưỡng 0,5 | 0,6094 | **0,7306** | 0,4198 | 0,5332 | 0,6888 | 0,7222 |
| GBT, ngưỡng 0,27 | 0,6059 | 0,5858 | **0,8818** | **0,7040** | 0,6888 | 0,7222 |

**Đọc kết quả:**

- Đổi ngưỡng làm Precision, Recall, F1 thay đổi nhưng **ROC-AUC và PR-AUC giữ nguyên**. Hai thước đo này dùng thẳng xác suất, không phụ thuộc ngưỡng.
- ROC-AUC = 0,689 nghĩa là: lấy ngẫu nhiên một chuyến trễ và một chuyến đúng giờ, mô hình xếp đúng trong khoảng 69% trường hợp. Đây là mức **trung bình khá**, do dữ liệu không có thời tiết hay tình trạng máy bay.
- F1 = 0,704 **không ấn tượng như vẻ ngoài**. Nếu cứ đoán "tất cả đều trễ" thì trên tập test này F1 cũng đã là 0,694. Lý do: 53,1% chuyến ở test là trễ, nên P = 0,531, R = 1, và F1 = 2 × 0,531 / 1,531 = 0,694.

## Khối 25. Báo cáo chi tiết và ma trận nhầm lẫn

**Vì sao cần:** một con số F1 không cho biết mô hình sai kiểu gì. Ma trận nhầm lẫn thì có.

**Đầu vào:** `xs_tot`, `xs_logreg`, `y_test`. **Đầu ra:** `y_du_doan_tot`, báo cáo chữ và 2 ma trận.

*Trong notebook: ô code thứ 25, mang số `[25]` ở lề trái.*

```python
 1 │ y_du_doan_tot = (xs_tot >= NGUONG_TOT).astype(int)
 2 │ print(classification_report(y_test, y_du_doan_tot, target_names=["Đúng giờ (0)", "Bị trễ (1)"]))
 3 │
 4 │ fig, ax = plt.subplots(1, 2, figsize=(12, 4.5))
 5 │ ConfusionMatrixDisplay.from_predictions(y_test, (xs_logreg >= 0.5).astype(int), ax=ax[0],
 6 │         display_labels=["Đúng giờ", "Bị trễ"], cmap="Blues", values_format="d")
 7 │ ax[0].set_title("Logistic Regression (ngưỡng 0.5)")
 8 │ ConfusionMatrixDisplay.from_predictions(y_test, y_du_doan_tot, ax=ax[1],
 9 │         display_labels=["Đúng giờ", "Bị trễ"], cmap="Oranges", values_format="d")
10 │ ax[1].set_title(f"{TEN_TOT_NHAT} (ngưỡng {NGUONG_TOT:.2f})")
11 │ plt.tight_layout(); plt.show()
```

| Dòng | Đoạn code | Thư viện | Đầu vào | Nó làm gì | Đầu ra |
|:-:|---|---|---|---|---|
| 1 | `y_du_doan_tot = (xs_tot >= NGUONG_TOT).ast…` | NumPy | Xác suất, 0,273 | Đổi xác suất thành 0/1 | Mảng 0/1 |
| 2 | `print(classification_report(y_test, y_du_d…` | scikit-learn | Đáp án, dự đoán, tên hai lớp | Tính precision, recall, F1 riêng cho từng lớp | Báo cáo chữ |
| 4 | `fig, ax = plt.subplots(1, 2, figsize=(12,…` | Matplotlib | – | Tạo 2 ô vẽ | `ax` |
| 5–6 | `ConfusionMatrixDisplay.from_predictions(y_…` | scikit-learn | Đáp án, dự đoán. `cmap`: màu. `"d"`: ghi số nguyên | Vẽ ma trận của Logistic | Hình trái |
| 7 | `ax[0].set_title("Logistic Regression (ngưỡ…` | Matplotlib | – | Tiêu đề | Không có |
| 8–9 | `ConfusionMatrixDisplay.from_predictions(y_…` | scikit-learn | – | Vẽ ma trận của GBT ngưỡng 0,27 | Hình phải |
| 10 | `ax[1].set_title(f"{TEN_TOT_NHAT} (ngưỡng {…` | Matplotlib | – | Tiêu đề | Không có |
| 11 | `plt.tight_layout(); plt.show()` | Matplotlib | – | Căn chỉnh, hiện hình | Hình bên dưới |

![Ma trận nhầm lẫn của Logistic Regression và GBT][hinh_48_1]

**Toán học: tính lại điểm của GBT từ ma trận bên phải** (TN = 14.754, FP = 35.604, FN = 6.749, TP = 50.357)

$$\text{Precision} = \frac{50357}{50357+35604} = 0{,}586 \qquad \text{Recall} = \frac{50357}{50357+6749} = 0{,}882$$

$$\text{Accuracy} = \frac{50357+14754}{107464} = 0{,}606 \qquad F_1 = \frac{2 \times 0{,}586 \times 0{,}882}{0{,}586+0{,}882} = 0{,}704$$

**Đọc kết quả:** GBT ngưỡng 0,27 bắt được 88% chuyến trễ, nhưng báo động giả tới 35.604 chuyến. Trong số chuyến đúng giờ, nó chỉ nhận ra 29%. Logistic ngưỡng 0,5 thì ngược lại: báo ít hơn nhưng đáng tin hơn. Chọn cái nào tùy **việc nào gây thiệt hại hơn**: bỏ sót chuyến trễ hay báo nhầm.

**Các dòng cuối của báo cáo:**

| Tên | Nghĩa |
|---|---|
| `support` | Số chuyến thật của lớp đó |
| `macro avg` | Trung bình cộng của hai lớp |
| `weighted avg` | Trung bình có tính đến số chuyến của mỗi lớp |

## Khối 26. Đường cong ROC và Precision–Recall

**Vì sao cần:** so sánh hai mô hình ở **mọi ngưỡng** cùng lúc.

**Đầu vào:** `y_test`, `xs_logreg`, `xs_gbt`. **Đầu ra:** 2 hình.

*Trong notebook: ô code thứ 26, mang số `[26]` ở lề trái.*

```python
 1 │ fig, ax = plt.subplots(1, 2, figsize=(13, 5))
 2 │ for ten, xs in [("Logistic Regression", xs_logreg), ("GBT", xs_gbt)]:
 3 │     fpr, tpr, _ = roc_curve(y_test, xs)
 4 │     ax[0].plot(fpr, tpr, label=f"{ten} (AUC = {roc_auc_score(y_test, xs):.3f})")
 5 │     p, r, _ = precision_recall_curve(y_test, xs)
 6 │     ax[1].plot(r, p, label=f"{ten} (PR-AUC = {average_precision_score(y_test, xs):.3f})")
 7 │
 8 │ ax[0].plot([0, 1], [0, 1], "r--", label="Ngẫu nhiên")
 9 │ ax[0].set(xlabel="FPR", ylabel="TPR", title="Đường cong ROC"); ax[0].legend()
10 │ ax[1].axhline(y_test.mean(), color="r", linestyle="--", label=f"Ngẫu nhiên = {y_test.mean():.2f}")
11 │ ax[1].set(xlabel="Recall", ylabel="Precision", title="Đường cong Precision–Recall"); ax[1].legend()
12 │ plt.tight_layout(); plt.show()
```

| Dòng | Đoạn code | Thư viện | Đầu vào | Nó làm gì | Đầu ra |
|:-:|---|---|---|---|---|
| 1 | `fig, ax = plt.subplots(1, 2, figsize=(13,…` | Matplotlib | – | Tạo 2 ô vẽ | `ax` |
| 2 | `for ten, xs in [("Logistic Regression", xs…` | Python | List 2 cặp | Lặp qua hai mô hình | `ten`, `xs` |
| 3 | `fpr, tpr, _ = roc_curve(y_test, xs)` | scikit-learn | Đáp án, xác suất | Tính FPR, TPR tại mọi ngưỡng. `_` = giá trị thứ ba (ngưỡng) không cần dùng | 2 mảng |
| 4 | `ax[0].plot(fpr, tpr, label=f"{ten} (AUC =…` | Matplotlib | – | Vẽ đường ROC, ghi AUC vào chú thích | Đường trái |
| 5 | `p, r, _ = precision_recall_curve(y_test, xs)` | scikit-learn | – | Tính precision, recall tại mọi ngưỡng | 2 mảng |
| 6 | `ax[1].plot(r, p, label=f"{ten} (PR-AUC = {…` | Matplotlib | – | Vẽ đường Precision–Recall | Đường phải |
| 8 | `ax[0].plot([0, 1], [0, 1], "r--", label="N…` | Matplotlib | Nối điểm (0,0) với (1,1). `"r--"`: đỏ, nét đứt | Đường của mô hình đoán bừa | Đường chéo |
| 9 | `ax[0].set(xlabel="FPR", ylabel="TPR", titl…` | Matplotlib | – | Đặt tên trục, tiêu đề, chú thích | Không có |
| 10 | `ax[1].axhline(y_test.mean(), color="r", li…` | Matplotlib | `y_test.mean()` = 0,53 | Kẻ đường ngang mức đoán bừa | Đường ngang |
| 11 | `ax[1].set(xlabel="Recall", ylabel="Precisi…` | Matplotlib | – | Tên trục, tiêu đề, chú thích | Không có |
| 12 | `plt.tight_layout(); plt.show()` | Matplotlib | – | Căn chỉnh, hiện hình | Hình bên dưới |

![Đường cong ROC và Precision–Recall của hai mô hình gần như trùng nhau][hinh_50_0]

**Toán học:**

$$TPR = \frac{TP}{TP+FN} \;(\text{= Recall}) \qquad FPR = \frac{FP}{FP+TN}$$

TPR là tỷ lệ bắt đúng chuyến trễ. FPR là tỷ lệ báo nhầm trong số chuyến đúng giờ. Mỗi ngưỡng cho một điểm (FPR, TPR), nối lại thành đường ROC. Đường càng **cong về góc trên bên trái** càng tốt. **AUC** (Area Under Curve) là diện tích phía dưới đường.

**Đọc kết quả:** hai đường gần như đè lên nhau, xác nhận Logistic và GBT ngang sức trên dữ liệu này.

## Khối 27. Phân tích lỗi

**Vì sao cần:** biết mô hình yếu ở giờ nào, hãng nào thì mới biết cải thiện ở đâu.

**Đầu vào:** `test_df`, `y_du_doan_tot`. **Đầu ra:** độ chính xác theo giờ, F1 theo hãng.

*Trong notebook: ô code thứ 27, mang số `[27]` ở lề trái.*

```python
 1 │ phan_tich = test_df[["gio_di", "Airline", "Delay"]].copy()
 2 │ phan_tich["du_doan"] = y_du_doan_tot
 3 │ phan_tich["dung"] = (phan_tich["du_doan"] == phan_tich["Delay"]).astype(int)
 4 │
 5 │ fig, ax = plt.subplots(1, 2, figsize=(15, 4))
 6 │ phan_tich.groupby("gio_di")["dung"].mean().plot(kind="bar", ax=ax[0], color="#4a5fa5")
 7 │ ax[0].set_title("Độ chính xác theo giờ cất cánh (tập test)"); ax[0].set_ylim(0, 1)
 8 │
 9 │ f1_hang = phan_tich.groupby("Airline").apply(lambda g: f1_score(g["Delay"], g["du_doan"], zero_division=0))
10 │ f1_hang.sort_values().plot(kind="bar", ax=ax[1], color="#e07b39")
11 │ ax[1].set_title("F1 theo hãng bay (tập test)")
12 │ plt.tight_layout(); plt.show()
```

| Dòng | Đoạn code | Thư viện | Đầu vào | Nó làm gì | Đầu ra |
|:-:|---|---|---|---|---|
| 1 | `phan_tich = test_df[["gio_di", "Airline",…` | pandas | `test_df` | Lấy 3 cột cần phân tích | `phan_tich` |
| 2 | `phan_tich["du_doan"] = y_du_doan_tot` | pandas | Dự đoán 0/1 | Thêm cột dự đoán | Cột mới |
| 3 | `phan_tich["dung"] = (phan_tich["du_doan"]…` | pandas | Hai cột | Dự đoán có trùng thực tế không? Có → 1, không → 0 | Cột mới |
| 5 | `fig, ax = plt.subplots(1, 2, figsize=(15,…` | Matplotlib | – | Tạo 2 ô vẽ | `ax` |
| 6 | `phan_tich.groupby("gio_di")["dung"].mean()…` | pandas | – | Trung bình cột `dung` theo giờ = độ chính xác mỗi giờ | Hình trái |
| 7 | `ax[0].set_title("Độ chính xác theo giờ cất…` | Matplotlib | – | Tiêu đề; trục dọc từ 0 đến 1 | Không có |
| 9 | `f1_hang = phan_tich.groupby("Airline").app…` | pandas, scikit-learn | `g`: bảng con của một hãng. `zero_division=0`: nếu chia cho 0 thì trả 0 | Tính F1 riêng từng hãng | Series 18 dòng |
| 10 | `f1_hang.sort_values().plot(kind="bar", ax=…` | pandas | – | Xếp tăng dần, vẽ cột | Hình phải |
| 11 | `ax[1].set_title("F1 theo hãng bay (tập tes…` | Matplotlib | – | Tiêu đề | Không có |
| 12 | `plt.tight_layout(); plt.show()` | Matplotlib | – | Căn chỉnh, hiện hình | Hình bên dưới |

![Độ chính xác theo giờ và F1 theo hãng bay trên tập test][hinh_52_0]

**Đọc kết quả:** mô hình đoán tốt nhất lúc 4–6h sáng (khoảng 65–70%), khi phần lớn chuyến đúng giờ. Thấp nhất là lúc 2h, nhưng giờ đó có rất ít chuyến nên không đáng tin. WN có F1 cao nhất, và đó cũng là hãng trễ nhiều nhất (69,8% trên toàn bộ dữ liệu), nên cứ báo trễ là dễ đúng.

---

# PHẦN 8. BÀI TOÁN B: DỰ BÁO TỶ LỆ TRỄ THEO GIỜ

Giờ ta đổi câu hỏi: không hỏi từng chuyến nữa mà hỏi *"giờ tới có bao nhiêu % chuyến bị trễ?"*. Dữ liệu dạng "mỗi giờ một con số, nối tiếp nhau" gọi là **chuỗi thời gian**.

## Khối 28. Gom dữ liệu thành chuỗi thời gian

**Vì sao cần:** dữ liệu đang là "mỗi dòng một chuyến", cần đổi thành "mỗi dòng một giờ".

**Đầu vào:** `df` (539.379 chuyến). **Đầu ra:** `ts` có 496 dòng = 31 ngày × 16 giờ.

```text
 df: mỗi dòng 1 chuyến                  ts: mỗi dòng 1 giờ
 ngày 1, 6h, trễ 0  ┐
 ngày 1, 6h, trễ 1  ├─ 1309 chuyến ──►  ngày 1, 6h │ tỷ lệ trễ 0,240 │ 1309 chuyến
 ngày 1, 6h, trễ 0  ┘
 ngày 1, 7h, …         1216 chuyến ──►  ngày 1, 7h │ tỷ lệ trễ 0,287 │ 1216 chuyến
```

*Trong notebook: ô code thứ 28, mang số `[28]` ở lề trái.*

```python
 1 │ GIO_BAT_DAU, GIO_KET_THUC = 6, 21
 2 │ CHU_KY = GIO_KET_THUC - GIO_BAT_DAU + 1        # 16 bước / ngày
 3 │
 4 │ ts = (df[df["gio_di"].between(GIO_BAT_DAU, GIO_KET_THUC)]
 5 │       .groupby(["ngay_thu", "gio_di"])
 6 │       .agg(ty_le_tre=("Delay", "mean"), so_chuyen=("Delay", "size"),
 7 │            do_dai_tb=("Length", "mean"), thu=("DayOfWeek", "first")))
 8 │
 9 │ # Đảm bảo chuỗi đều đặn: đủ mọi (ngày, giờ). Khung giờ thiếu (nếu có) điền tiến (ffill) – chỉ dùng quá khứ
10 │ day_du = pd.MultiIndex.from_product([range(1, so_ngay + 1), range(GIO_BAT_DAU, GIO_KET_THUC + 1)],
11 │                                     names=["ngay_thu", "gio_di"])
12 │ ts = ts.reindex(day_du)
13 │ print("Số khung giờ bị thiếu:", ts["ty_le_tre"].isna().sum())
14 │ ts = ts.ffill().reset_index()
15 │ ts["t"] = np.arange(len(ts))                   # chỉ số thời gian 0, 1, 2, ...
16 │ print("Độ dài chuỗi:", len(ts))
17 │ ts.head()
```

| Dòng | Đoạn code | Thư viện | Đầu vào | Nó làm gì | Đầu ra |
|:-:|---|---|---|---|---|
| 1 | `GIO_BAT_DAU, GIO_KET_THUC = 6, 21` | Python | – | Chỉ xét từ 6h đến 21h, vì ban đêm quá ít chuyến nên tỷ lệ nhảy lung tung | 6 và 21 |
| 2 | `CHU_KY = GIO_KET_THUC - GIO_BAT_DAU + 1` | Python | – | 21 − 6 + 1 = 16 giờ mỗi ngày | 16 |
| 4 | `ts = (df[df["gio_di"].between(GIO_BAT_DAU,…` | pandas | `df` | Giữ các chuyến từ 6h đến 21h (tính cả hai đầu) | Bảng đã lọc |
| 5 | `.groupby(["ngay_thu", "gio_di"])` | pandas | 2 cột | Nhóm theo từng cặp (ngày, giờ) | 496 nhóm |
| 6 | `.agg(ty_le_tre=("Delay", "mean"), so_chuye…` | pandas | Cú pháp `tên_mới=("cột", "phép tính")` | Tính tỷ lệ trễ và số chuyến của mỗi nhóm | 2 cột |
| 7 | `do_dai_tb=("Length", "mean"), thu=("DayOfW…` | pandas | – | Tính thời lượng bay trung bình và lấy thứ trong tuần | 2 cột |
| 10 | `day_du = pd.MultiIndex.from_product([range…` | pandas | `range(1, 32)` là 1…31 (không lấy số cuối) | Tạo **mọi** cặp (ngày, giờ) có thể | 496 cặp |
| 11 | `names=["ngay_thu", "gio_di"])` | pandas | – | Đặt tên hai thành phần | `day_du` |
| 12 | `ts = ts.reindex(day_du)` | pandas | `day_du` | Xếp `ts` theo danh sách đầy đủ. Giờ nào thiếu sẽ thành ô trống | `ts` |
| 13 | `print("Số khung giờ bị thiếu:", ts["ty_le_…` | pandas | – | Đếm ô trống | 0 |
| 14 | `ts = ts.ffill().reset_index()` | pandas | – | `ffill`: ô trống lấy giá trị **phía trước**. `reset_index`: đưa ngày, giờ về làm cột thường | `ts` |
| 15 | `ts["t"] = np.arange(len(ts))` | NumPy | 496 | Đánh số 0, 1, 2, …, 495 | Cột `t` |
| 16 | `print("Độ dài chuỗi:", len(ts))` | Python | – | In số dòng | 496 |
| 17 | `ts.head()` | pandas | – | Xem 5 dòng đầu | Bảng nhỏ |

**Vì sao `ffill` chứ không lấy trung bình hai bên?** Vì lấy giá trị phía sau là dùng thông tin của tương lai. Lần này không thiếu giờ nào, nên dòng này chỉ để phòng xa.

## Khối 29. Vẽ chuỗi và biểu đồ ACF

**Vì sao cần:** tìm xem chuỗi có lặp lại theo ngày không. Nếu có, "giờ này hôm qua" sẽ là manh mối tốt.

**Đầu vào:** `ts`. **Đầu ra:** hình chuỗi và hình ACF.

*Trong notebook: ô code thứ 29, mang số `[29]` ở lề trái.*

```python
 1 │ fig, ax = plt.subplots(figsize=(15, 4))
 2 │ ax.plot(ts["t"], ts["ty_le_tre"], lw=0.8, label="Tỷ lệ trễ theo giờ")
 3 │ ax.plot(ts["t"], ts["ty_le_tre"].rolling(CHU_KY).mean(), lw=2, label="Trung bình trượt 1 ngày")
 4 │ ax.set(title="Chuỗi tỷ lệ chuyến bay trễ theo giờ (6h–21h)", xlabel="Bước thời gian (giờ)", ylabel="Tỷ lệ trễ")
 5 │ ax.legend(); plt.show()
 6 │
 7 │ from statsmodels.graphics.tsaplots import plot_acf
 8 │ plot_acf(ts["ty_le_tre"], lags=CHU_KY * 3); plt.title("ACF của tỷ lệ trễ (đỉnh ở lag 16, 32 → chu kỳ ngày)"); plt.show()
```

| Dòng | Đoạn code | Thư viện | Đầu vào | Nó làm gì | Đầu ra |
|:-:|---|---|---|---|---|
| 1 | `fig, ax = plt.subplots(figsize=(15, 4))` | Matplotlib | – | Tạo ô vẽ | `ax` |
| 2 | `ax.plot(ts["t"], ts["ty_le_tre"], lw=0.8,…` | Matplotlib | `lw`: độ dày nét | Vẽ tỷ lệ trễ từng giờ | Đường mảnh |
| 3 | `ax.plot(ts["t"], ts["ty_le_tre"].rolling(C…` | pandas | `rolling(16)`: cửa sổ 16 giờ | Tại mỗi điểm, lấy trung bình 16 giờ gần nhất để thấy xu hướng | Đường dày |
| 4 | `ax.set(title="Chuỗi tỷ lệ chuyến bay trễ t…` | Matplotlib | – | Tiêu đề, tên trục | Không có |
| 5 | `ax.legend(); plt.show()` | Matplotlib | – | Chú thích, hiện hình | Hình 1 |
| 7 | `from statsmodels.graphics.tsaplots import…` | statsmodels | – | Nạp hàm vẽ ACF | `plot_acf` |
| 8 | `plot_acf(ts["ty_le_tre"], lags=CHU_KY * 3);` | statsmodels | `lags=48`: xét độ trễ từ 0 đến 48 bước (3 ngày) | Tính và vẽ tự tương quan | Hình 2 |
| 8 | `plt.title("ACF của tỷ lệ trễ` | Matplotlib | – | Tiêu đề, hiện hình | Không có |

![Chuỗi tỷ lệ trễ theo giờ và trung bình trượt một ngày][hinh_56_0]

![Biểu đồ ACF có đỉnh ở độ trễ 16, 32 và 48][hinh_56_1]

**Toán học 1: trung bình trượt** với cửa sổ 3, chuỗi 2, 4, 6, 8:

```text
 [2  4  6] 8   → 4
  2 [4  6  8]  → 6        Hai điểm đầu chưa đủ 3 số nên để trống (NaN)
```

**Toán học 2: ACF (hàm tự tương quan)** đo chuỗi giống **chính nó** đến mức nào khi lùi lại $k$ bước:

$$\rho_k = \frac{\sum_{t}(y_t-\bar y)(y_{t-k}-\bar y)}{\sum_{t}(y_t-\bar y)^2}$$

Công thức giống hệ số tương quan, chỉ khác là so $y_t$ với giá trị $k$ giờ trước, $y_{t-k}$.

| Lùi | 1 giờ | 8 giờ | **16 giờ (1 ngày)** | 24 giờ | **32 giờ (2 ngày)** |
|---|:-:|:-:|:-:|:-:|:-:|
| ACF | 0,85 | 0,27 | **0,77** | 0,09 | **0,60** |

**Đọc kết quả:** giá trị giống nhất với **1 giờ trước** (0,85) và **cùng giờ hôm qua** (0,77). Hai manh mối này sẽ thành đặc trưng ở khối sau. Vùng xanh nhạt trong hình là khoảng có thể do ngẫu nhiên; cột vượt ra ngoài mới đáng chú ý.

## Khối 30. Tạo đặc trưng cho dự báo

**Vì sao cần:** mô hình học máy cần bảng `X`, `y`. Ta biến "quá khứ" thành các cột.

**Đầu vào:** `ts`. **Đầu ra:** `X_tr_ts` (384 dòng), `X_te_ts` (96 dòng) và đáp án tương ứng.

*Trong notebook: ô code thứ 30, mang số `[30]` ở lề trái.*

```python
 1 │ dt = ts.copy()
 2 │ y_ts = dt["ty_le_tre"]
 3 │
 4 │ dt["lag_1"]  = y_ts.shift(1)
 5 │ dt["lag_2"]  = y_ts.shift(2)
 6 │ dt["lag_16"] = y_ts.shift(CHU_KY)
 7 │ dt["tb_truot_3"]  = y_ts.shift(1).rolling(3).mean()
 8 │ dt["tb_truot_16"] = y_ts.shift(1).rolling(CHU_KY).mean()
 9 │ dt["gio_sin"] = np.sin(2 * np.pi * dt["gio_di"] / 24)
10 │ dt["gio_cos"] = np.cos(2 * np.pi * dt["gio_di"] / 24)
11 │ dt["cuoi_tuan"] = dt["thu"].isin([6, 7]).astype(int)
12 │
13 │ n_truoc = len(dt)
14 │ dt = dt.dropna().reset_index(drop=True)
15 │ print(f"Đã loại {n_truoc - len(dt)} dòng đầu bị NaN do lag/rolling")
16 │
17 │ COT_TS = ["lag_1", "lag_2", "lag_16", "tb_truot_3", "tb_truot_16",
18 │           "gio_di", "gio_sin", "gio_cos", "thu", "cuoi_tuan", "so_chuyen", "do_dai_tb"]
19 │
20 │ # Chia theo thời gian, dùng CÙNG ngày cắt như bài toán phân loại
21 │ tr_ts = dt[dt["ngay_thu"] <= NGAY_CAT]
22 │ te_ts = dt[dt["ngay_thu"] >  NGAY_CAT]
23 │ X_tr_ts, y_tr_ts = tr_ts[COT_TS], tr_ts["ty_le_tre"]
24 │ X_te_ts, y_te_ts = te_ts[COT_TS], te_ts["ty_le_tre"]
25 │ print("Train:", X_tr_ts.shape, "| Test:", X_te_ts.shape)
```

| Dòng | Đoạn code | Thư viện | Đầu vào | Nó làm gì | Đầu ra |
|:-:|---|---|---|---|---|
| 1 | `dt = ts.copy()` | pandas | `ts` | Tạo bản sao | `dt` |
| 2 | `y_ts = dt["ty_le_tre"]` | pandas | – | Đặt tên ngắn cho cột cần dự báo | Series |
| 4 | `dt["lag_1"]  = y_ts.shift(1)` | pandas | `shift(1)`: đẩy xuống 1 dòng | Tỷ lệ trễ của **giờ trước** | Cột `lag_1` |
| 5 | `dt["lag_2"]  = y_ts.shift(2)` | pandas | – | Tỷ lệ trễ 2 giờ trước | Cột `lag_2` |
| 6 | `dt["lag_16"] = y_ts.shift(CHU_KY)` | pandas | 16 | Cùng giờ **hôm qua** | Cột `lag_16` |
| 7 | `dt["tb_truot_3"]  = y_ts.shift(1).rolling(…` | pandas | – | Trung bình 3 giờ trước đó | Cột mới |
| 8 | `dt["tb_truot_16"] = y_ts.shift(1).rolling(…` | pandas | – | Trung bình 16 giờ trước đó | Cột mới |
| 9 | `dt["gio_sin"] = np.sin(2 * np.pi * dt["gio…` | NumPy | `gio_di` | Mã hóa vòng tròn cho giờ, giống Khối 14 | Cột mới |
| 10 | `dt["gio_cos"] = np.cos(2 * np.pi * dt["gio…` | NumPy | `gio_di` | Như trên | Cột mới |
| 11 | `dt["cuoi_tuan"] = dt["thu"].isin([6, 7]).a…` | pandas | `thu` | Cuối tuần → 1 | 0 hoặc 1 |
| 13 | `n_truoc = len(dt)` | Python | – | Ghi lại số dòng | 496 |
| 14 | `dt = dt.dropna().reset_index(drop=True)` | pandas | – | Bỏ 16 dòng đầu vì chưa có "hôm qua" | 480 dòng |
| 15 | `print(f"Đã loại {n_truoc - len(dt)} dòng đ…` | Python | – | Báo số dòng đã bỏ | 16 |
| 17–18 | `COT_TS = ["lag_1", "lag_2", … "do_dai_tb"]` | Python | – | Liệt kê 12 cột đầu vào | List |
| 21 | `tr_ts = dt[dt["ngay_thu"] <= NGAY_CAT]` | pandas | 25 | Train: tới ngày 25, cùng mốc với bài toán A | 384 dòng |
| 22 | `te_ts = dt[dt["ngay_thu"] >  NGAY_CAT]` | pandas | 25 | Test: ngày 26–31 | 96 dòng |
| 23 | `X_tr_ts, y_tr_ts = tr_ts[COT_TS], tr_ts["t…` | pandas | – | Tách đặc trưng và đáp án của train | 2 biến |
| 24 | `X_te_ts, y_te_ts = te_ts[COT_TS], te_ts["t…` | pandas | – | Tách đặc trưng và đáp án của test | 2 biến |
| 25 | `print("Train:", X_tr_ts.shape, "\| Test:",…` | Python | – | In kích thước | `(384, 12)`, `(96, 12)` |

**Bảng thật sau khi tạo đặc trưng:**

| Ngày | Giờ | Cần đoán | `lag_1` | `lag_2` | `lag_16` | `tb_truot_3` |
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| 2 | 6 | **0,172** | 0,453 | 0,545 | 0,240 | 0,499 |
| 2 | 7 | **0,214** | 0,172 | 0,453 | 0,287 | 0,390 |
| 2 | 8 | **0,265** | 0,214 | 0,172 | 0,371 | 0,279 |

Nhìn theo đường chéo: số cần đoán ở dòng trên (0,172) trở thành `lag_1` ở dòng dưới.

**Vì sao phải `shift(1)` trước rồi mới `rolling`?** Để không nhìn trộm đáp án:

```text
 Cần đoán giờ 10. Dữ liệu: giờ 7, 8, 9, [10]

 rolling(3)           = trung bình giờ 8, 9, 10   ✘ có chứa chính đáp án!
 shift(1).rolling(3)  = trung bình giờ 7, 8, 9    ✔ chỉ có quá khứ
```

## Khối 31. Thước đo dự báo

**Vì sao cần:** ở đây ta đoán **một con số**, không phải "trễ/không trễ", nên cần thước đo khác: đoán lệch bao nhiêu.

**Đầu vào:** giá trị thật `y`, giá trị dự báo `yhat`. **Đầu ra:** 4 thước đo.

*Trong notebook: ô code thứ 31, mang số `[31]` ở lề trái.*

```python
 1 │ from sklearn.metrics import mean_absolute_error, mean_squared_error, r2_score
 2 │
 3 │ def mape(y, yhat):
 4 │     y, yhat = np.asarray(y), np.asarray(yhat)
 5 │     return np.mean(np.abs(y - yhat) / np.abs(y)) * 100
 6 │
 7 │ def danh_gia_du_bao(y, yhat):
 8 │     return {"MAE": mean_absolute_error(y, yhat),
 9 │             "RMSE": np.sqrt(mean_squared_error(y, yhat)),
10 │             "MAPE (%)": mape(y, yhat),
11 │             "R2": r2_score(y, yhat)}
```

| Dòng | Đoạn code | Thư viện | Đầu vào | Nó làm gì | Đầu ra |
|:-:|---|---|---|---|---|
| 1 | `from sklearn.metrics import mean_absolute_…` | scikit-learn | – | Nạp 3 hàm tính sai số | 3 hàm |
| 3 | `def mape(y, yhat):` | Python | Giá trị thật, dự báo | Tự viết hàm MAPE | Hàm |
| 4 | `y, yhat = np.asarray(y), np.asarray(yhat)` | NumPy | – | Đổi cả hai thành mảng để trừ đúng theo vị trí (pandas sẽ ghép theo số thứ tự dòng) | 2 mảng |
| 5 | `return np.mean(np.abs(y - yhat) / np.abs(y…` | NumPy | `np.abs`: trị tuyệt đối | Sai lệch chia giá trị thật, lấy trung bình, đổi ra % | Số % |
| 7 | `def danh_gia_du_bao(y, yhat):` | Python | – | Hàm gom 4 thước đo | Hàm |
| 8 | `return {"MAE": mean_absolute_error(y, yhat),` | scikit-learn | – | Sai số tuyệt đối trung bình | Số |
| 9 | `"RMSE": np.sqrt(mean_squared_error(y, yhat…` | scikit-learn, NumPy | – | Căn bậc hai của sai số bình phương trung bình | Số |
| 10 | `"MAPE (%)": mape(y, yhat),` | Hàm vừa viết | – | Sai số theo % | Số |
| 11 | `"R2": r2_score(y, yhat)}` | scikit-learn | – | R² | Số |

**Toán học, tính tay với 4 giờ:**

| | Giờ 1 | Giờ 2 | Giờ 3 | Giờ 4 |
|---|:-:|:-:|:-:|:-:|
| Thật $y$ | 0,4 | 0,5 | 0,6 | 0,5 |
| Dự báo $\hat y$ | 0,5 | 0,5 | 0,5 | 0,6 |
| Sai lệch $y-\hat y$ | −0,1 | 0 | 0,1 | −0,1 |

| Thước đo | Công thức | Tính | Ý nghĩa |
|---|---|---|---|
| MAE | $\frac1n\sum \lvert y-\hat y\rvert$ | (0,1 + 0 + 0,1 + 0,1) / 4 = **0,075** | Trung bình lệch 7,5 điểm % |
| RMSE | $\sqrt{\frac1n\sum (y-\hat y)^2}$ | √(0,03 / 4) = **0,087** | Phạt nặng lỗi lớn |
| MAPE | $\frac{100}{n}\sum\frac{\lvert y-\hat y\rvert}{\lvert y\rvert}$ | (25 + 0 + 16,7 + 20) / 4 = **15,4%** | Lệch bao nhiêu % so với giá trị thật |
| R² | $1-\frac{\sum(y-\hat y)^2}{\sum(y-\bar y)^2}$ | 1 − 0,03 / 0,02 = **−0,5** | 1 = hoàn hảo, 0 = bằng đoán trung bình, âm = tệ hơn đoán trung bình |

MAPE chia cho $y$, nên nếu $y$ gần 0 thì kết quả sẽ lớn vô lý. Đó là một lý do Khối 28 bỏ các giờ ban đêm.

## Khối 32. Ba mô hình dự báo và kiểm định chéo

**Vì sao cần:** so sánh ba mô hình bên trong tập train trước khi thi thật.

**Đầu vào:** `X_tr_ts`, `y_tr_ts`. **Đầu ra:** `mo_hinh_ts` (3 mô hình) và bảng điểm.

*Trong notebook: ô code thứ 32, mang số `[32]` ở lề trái.*

```python
 1 │ from sklearn.linear_model import Ridge
 2 │ from sklearn.ensemble import RandomForestRegressor, HistGradientBoostingRegressor
 3 │
 4 │ mo_hinh_ts = {
 5 │     "Ridge": Pipeline([("scaler", StandardScaler()), ("reg", Ridge(alpha=1.0))]),
 6 │     "RandomForest": RandomForestRegressor(n_estimators=300, min_samples_leaf=5, random_state=RANDOM_STATE, n_jobs=-1),
 7 │     "HistGradientBoosting": HistGradientBoostingRegressor(max_iter=200, learning_rate=0.05, random_state=RANDOM_STATE),
 8 │ }
 9 │
10 │ ts_cv_ts = TimeSeriesSplit(n_splits=4, test_size=CHU_KY * 2, gap=1)
11 │
12 │ dong_cv = []
13 │ for ten, mh in mo_hinh_ts.items():
14 │     r = cross_validate(mh, X_tr_ts, y_tr_ts, cv=ts_cv_ts,
15 │                        scoring=["neg_mean_absolute_error", "neg_root_mean_squared_error",
16 │                                 "neg_mean_absolute_percentage_error"])
17 │     dong_cv.append({"Mô hình": ten,
18 │                     "MAE (CV)": -r["test_neg_mean_absolute_error"].mean(),
19 │                     "RMSE (CV)": -r["test_neg_root_mean_squared_error"].mean(),
20 │                     "MAPE % (CV)": -r["test_neg_mean_absolute_percentage_error"].mean() * 100})
21 │ pd.DataFrame(dong_cv).set_index("Mô hình").round(4)
```

| Dòng | Đoạn code | Thư viện | Đầu vào | Nó làm gì | Đầu ra |
|:-:|---|---|---|---|---|
| 1 | `from sklearn.linear_model import Ridge` | scikit-learn | – | Nạp hồi quy Ridge | Lớp mô hình |
| 2 | `from sklearn.ensemble import RandomForestR…` | scikit-learn | `Regressor` = đoán con số, `Classifier` = đoán lớp | Nạp 2 mô hình cây | 2 lớp |
| 4 | `mo_hinh_ts = {` | Python | – | Từ điển chứa 3 mô hình | Dict |
| 5 | `"Ridge": Pipeline([("scaler", StandardScal…` | scikit-learn | `alpha`: mức phạt trọng số lớn | Chuẩn hóa rồi hồi quy tuyến tính | Mô hình |
| 6 | `"RandomForest": RandomForestRegressor(n_es…` | scikit-learn | 300 cây; mỗi lá ít nhất 5 dòng; `n_jobs=-1`: dùng mọi lõi CPU | Rừng cây | Mô hình |
| 7 | `"HistGradientBoosting": HistGradientBoosti…` | scikit-learn | 200 cây, tốc độ học 0,05 | Cây tăng cường | Mô hình |
| 8 | `}` | Python | – | Đóng từ điển | `mo_hinh_ts` |
| 10 | `ts_cv_ts = TimeSeriesSplit(n_splits=4, tes…` | scikit-learn | 4 lượt; mỗi lượt chấm 32 giờ (2 ngày); `gap=1`: chừa trống 1 giờ giữa học và chấm | Tạo cách chia | `ts_cv_ts` |
| 12 | `dong_cv = []` | Python | – | Danh sách rỗng | List |
| 13 | `for ten, mh in mo_hinh_ts.items():` | Python | – | Lặp qua 3 mô hình | `ten`, `mh` |
| 14–16 | `r = cross_validate(mh, X_tr_ts, y_tr_ts, c…` | scikit-learn | 3 thước đo có chữ `neg_` | Học và chấm 4 lượt | Dict điểm |
| 17 | `dong_cv.append({"Mô hình": ten,` | Python | – | Thêm một dòng kết quả | – |
| 18 | `"MAE (CV)": -r["test_neg_mean_absolute_err…` | NumPy | – | Trung bình 4 lượt, đổi dấu về dương | Số |
| 19 | `"RMSE (CV)": -r["test_neg_root_mean_square…` | NumPy | – | Như trên | Số |
| 20 | `"MAPE % (CV)": -r["test_neg_mean_absolute_…` | NumPy | – | Như trên, nhân 100 để ra % | Số |
| 21 | `pd.DataFrame(dong_cv).set_index("Mô hình")…` | pandas | – | Lập bảng và hiển thị | Bảng bên dưới |

**Vì sao có `neg_` và dấu trừ?** scikit-learn quy ước "điểm càng **cao** càng tốt". Sai số thì ngược lại, nên nó đổi thành số âm: sai số 0,03 tốt hơn 0,05 vì −0,03 > −0,05. Khi in ra, ta thêm dấu trừ để về số dương.

```text
 dòng:    0 ──────────── 254 · 256 ─ 287 ─ 319 ─ 351 ─ 383
 Lượt 1:  [     học     ] ·  [chấm]
 Lượt 2:  [        học         ] ·  [chấm]
 Lượt 3:  [           học            ] ·  [chấm]
 Lượt 4:  [              học               ] ·  [chấm]        · = chừa 1 giờ
```

### Toán học: ba mô hình

**Ridge** cộng có trọng số như Logistic, nhưng không đổi ra xác suất. Nó tìm $w$ làm nhỏ nhất:

$$\underbrace{\sum_i (y_i-\hat y_i)^2}_{\text{sai so}} + \underbrace{\alpha\sum_j w_j^2}_{\text{phat trong so lon}}$$

**Random Forest** trồng 300 cây, mỗi cây học từ một mẫu dữ liệu bốc ngẫu nhiên, rồi **lấy trung bình**:

```text
 cây 1: 0,48 ┐
 cây 2: 0,52 ├──► trung bình = 0,50      Giống hỏi 300 người rồi lấy ý kiến chung
 cây 3: 0,50 ┘
```

**HistGradientBoosting** cũng gồm nhiều cây, nhưng nối tiếp, cây sau sửa lỗi cây trước (xem Khối 19).

| | MAE | RMSE | MAPE |
|---|:-:|:-:|:-:|
| Ridge | 0,0346 | 0,0479 | 8,43% |
| RandomForest | 0,0299 | 0,0421 | 7,23% |
| **HistGradientBoosting** | **0,0270** | **0,0357** | **6,14%** |

## Khối 33. Thi thật trên test, so với cách đoán đơn giản

**Vì sao cần:** mô hình phức tạp chỉ đáng dùng nếu thắng được cách đoán ngây thơ.

| Cách đoán ngây thơ | Nội dung |
|---|---|
| Persistence | Giờ tới sẽ giống **giờ trước** |
| Seasonal naive | Giờ tới sẽ giống **cùng giờ hôm qua** |

**Đầu vào:** 3 mô hình, dữ liệu train và test. **Đầu ra:** `bang_ts`, `du_bao_test`.

*Trong notebook: ô code thứ 33, mang số `[33]` ở lề trái.*

```python
 1 │ ket_qua_ts = {
 2 │     "Persistence (y[t-1])": danh_gia_du_bao(y_te_ts, te_ts["lag_1"]),
 3 │     "Seasonal naive (y[t-16])": danh_gia_du_bao(y_te_ts, te_ts["lag_16"]),
 4 │ }
 5 │ du_bao_test = {}
 6 │ for ten, mh in mo_hinh_ts.items():
 7 │     mh.fit(X_tr_ts, y_tr_ts)
 8 │     du_bao_test[ten] = mh.predict(X_te_ts)
 9 │     ket_qua_ts[ten] = danh_gia_du_bao(y_te_ts, du_bao_test[ten])
10 │
11 │ bang_ts = pd.DataFrame(ket_qua_ts).T.round(4)
12 │ bang_ts["MASE"] = (bang_ts["MAE"] / bang_ts.loc["Persistence (y[t-1])", "MAE"]).round(3)   # < 1: tốt hơn naive
13 │ bang_ts
```

| Dòng | Đoạn code | Thư viện | Đầu vào | Nó làm gì | Đầu ra |
|:-:|---|---|---|---|---|
| 1 | `ket_qua_ts = {` | Python | – | Từ điển kết quả | Dict |
| 2 | `"Persistence (y[t-1])": danh_gia_du_bao(y_…` | Hàm ở Khối 31 | Thật, giờ trước | Dùng cột `lag_1` làm dự báo luôn | 4 thước đo |
| 3 | `"Seasonal naive (y[t-16])": danh_gia_du_ba…` | Hàm ở Khối 31 | Thật, hôm qua | Dùng cột `lag_16` làm dự báo | 4 thước đo |
| 4 | `}` | Python | – | Đóng từ điển | – |
| 5 | `du_bao_test = {}` | Python | – | Nơi cất dự báo của từng mô hình | Dict rỗng |
| 6 | `for ten, mh in mo_hinh_ts.items():` | Python | – | Lặp qua 3 mô hình | `ten`, `mh` |
| 7 | `mh.fit(X_tr_ts, y_tr_ts)` | scikit-learn | Train | Huấn luyện | Mô hình đã học |
| 8 | `du_bao_test[ten] = mh.predict(X_te_ts)` | scikit-learn | Đặc trưng test | Dự báo 96 giờ | 96 số |
| 9 | `ket_qua_ts[ten] = danh_gia_du_bao(y_te_ts,…` | Hàm ở Khối 31 | – | Chấm điểm | 4 thước đo |
| 11 | `bang_ts = pd.DataFrame(ket_qua_ts).T.round…` | pandas | – | Lập bảng, xoay, làm tròn | `bang_ts` |
| 12 | `bang_ts["MASE"] = (bang_ts["MAE"] / bang_t…` | pandas | MAE của từng mô hình và của Persistence | Chia hai MAE cho nhau | Cột `MASE` |
| 13 | `bang_ts` | Jupyter | – | Hiển thị | Bảng bên dưới |

| | MAE | RMSE | MAPE | R² | MASE |
|---|:-:|:-:|:-:|:-:|:-:|
| Persistence | 0,0405 | 0,0698 | 9,14% | 0,42 | 1,000 |
| Seasonal naive | 0,0673 | 0,0840 | 13,42% | 0,16 | 1,662 |
| Ridge | 0,0359 | 0,0451 | 7,22% | 0,76 | 0,886 |
| **RandomForest** | **0,0313** | **0,0402** | **6,18%** | **0,81** | **0,773** |
| HistGradientBoosting | 0,0331 | 0,0462 | 6,74% | 0,75 | 0,817 |

**Toán học: MASE** $= \frac{MAE_{\text{model}}}{MAE_{\text{Persistence}}}$. Với RandomForest: 0,0313 / 0,0405 = 0,773, tức sai số **ít hơn 22,7%** so với cách "lấy giờ trước". Dưới 1 là có ích.

**Đọc kết quả:** cả ba mô hình đều thắng cách đoán ngây thơ. RandomForest tốt nhất trên test: trung bình lệch khoảng 3,1 điểm %. Trên CV thì HistGradientBoosting lại đứng đầu, cho thấy hai mô hình này khá ngang nhau.

## Khối 34. Vẽ dự báo và phần dư

**Vì sao cần:** nhìn bằng mắt xem mô hình lệch ở đâu, lúc nào.

**Đầu vào:** `bang_ts`, `du_bao_test`, `te_ts`. **Đầu ra:** 3 hình và độ lệch trung bình.

*Trong notebook: ô code thứ 34, mang số `[34]` ở lề trái.*

```python
 1 │ ten_tot = bang_ts.drop(index=["Persistence (y[t-1])", "Seasonal naive (y[t-16])"])["MAE"].idxmin()
 2 │ yhat_tot = du_bao_test[ten_tot]
 3 │ print("Mô hình dự báo tốt nhất:", ten_tot)
 4 │
 5 │ fig, ax = plt.subplots(2, 1, figsize=(15, 8))
 6 │ ax[0].plot(te_ts["t"], y_te_ts.values, label="Thực tế", lw=1.5)
 7 │ ax[0].plot(te_ts["t"], yhat_tot, label=f"Dự báo - {ten_tot}", lw=1.5)
 8 │ ax[0].plot(te_ts["t"], te_ts["lag_16"].values, label="Seasonal naive", lw=1, alpha=0.6, ls="--")
 9 │ ax[0].set(title="Tỷ lệ trễ: thực tế vs dự báo (tập test)", ylabel="Tỷ lệ trễ"); ax[0].legend()
10 │
11 │ phan_du = y_te_ts.values - yhat_tot
12 │ ax[1].bar(te_ts["t"], phan_du, color=np.where(phan_du > 0, "#c0392b", "#2980b9"))
13 │ ax[1].set(title="Phần dư (thực tế − dự báo)", xlabel="Bước thời gian")
14 │ plt.tight_layout(); plt.show()
15 │
16 │ print(f"Phần dư trung bình (bias): {phan_du.mean():.4f}")
17 │ pd.Series(np.abs(phan_du), index=te_ts["gio_di"].values).groupby(level=0).mean() \
18 │   .plot(kind="bar", title="MAE theo giờ trong ngày (tập test)"); plt.show()
```

| Dòng | Đoạn code | Thư viện | Đầu vào | Nó làm gì | Đầu ra |
|:-:|---|---|---|---|---|
| 1 | `ten_tot = bang_ts.drop(index=["Persistence…` | pandas | `drop(index=…)`: bỏ 2 dòng ngây thơ | `idxmin()`: lấy **tên dòng** có MAE nhỏ nhất | `"RandomForest"` |
| 2 | `yhat_tot = du_bao_test[ten_tot]` | Python | – | Lấy dự báo của mô hình đó | 96 số |
| 3 | `print("Mô hình dự báo tốt nhất:", ten_tot)` | Python | – | In tên | RandomForest |
| 5 | `fig, ax = plt.subplots(2, 1, figsize=(15,…` | Matplotlib | 2 hàng, 1 cột | Tạo 2 ô vẽ chồng lên nhau | `ax` |
| 6 | `ax[0].plot(te_ts["t"], y_te_ts.values, lab…` | Matplotlib | `.values`: lấy mảng số thuần | Vẽ đường thực tế | Đường 1 |
| 7 | `ax[0].plot(te_ts["t"], yhat_tot, label=f"D…` | Matplotlib | – | Vẽ đường dự báo | Đường 2 |
| 8 | `ax[0].plot(te_ts["t"], te_ts["lag_16"].val…` | Matplotlib | `ls="--"`: nét đứt | Vẽ cách đoán "hôm qua" để so | Đường 3 |
| 9 | `ax[0].set(title="Tỷ lệ trễ: thực tế vs dự…` | Matplotlib | – | Tiêu đề, chú thích | Không có |
| 11 | `phan_du = y_te_ts.values - yhat_tot` | NumPy | Thật, dự báo | **Phần dư** = thật − dự báo | 96 số |
| 12 | `ax[1].bar(te_ts["t"], phan_du, color=np.wh…` | Matplotlib, NumPy | `np.where(điều kiện, a, b)`: đúng thì `a`, sai thì `b` | Vẽ cột: đỏ nếu dự báo quá thấp, xanh nếu quá cao | Hình dưới |
| 13 | `ax[1].set(title="Phần dư (thực tế − dự báo…` | Matplotlib | – | Tiêu đề, tên trục | Không có |
| 14 | `plt.tight_layout(); plt.show()` | Matplotlib | – | Căn chỉnh, hiện hình | Hình 1 |
| 16 | `print(f"Phần dư trung bình (bias): {phan_d…` | NumPy | – | Trung bình phần dư | 0.0106 |
| 17 | `pd.Series(np.abs(phan_du), index=te_ts["gi…` | pandas | `index`: gắn giờ làm tên dòng. `level=0`: nhóm theo tên dòng | Sai số trung bình theo từng giờ | Series 16 dòng |
| 18 | `.plot(kind="bar", title="MAE theo giờ tron…` | pandas | Dấu `\` cuối dòng trước = lệnh còn tiếp | Vẽ cột | Hình 2 |

![Thực tế so với dự báo trên tập test, và phần dư][hinh_65_1]

![MAE theo giờ trong ngày, cao nhất lúc 6 giờ và 8 giờ][hinh_65_3]

**Đọc kết quả:**

- Phần dư trung bình +0,0106: mô hình đoán **thấp hơn** thực tế khoảng 1 điểm %. Điều này hợp lý, vì 6 ngày test trễ nhiều hơn giai đoạn train.
- Sai nhiều nhất lúc 6h và 8h sáng. Lúc 6h, "giờ trước" là 21h **tối hôm trước**, nên manh mối mạnh nhất bị mất giá trị.


---

# PHẦN 9. SO SÁNH SPARK VÀ MỘT MÁY

**pandas** nạp toàn bộ dữ liệu vào RAM của một chương trình và xử lý. **Spark** chia dữ liệu thành nhiều phần (*partition*) rồi giao cho nhiều "công nhân" làm song song.

```text
 pandas:  [██████████████] ──► 1 người làm hết

 Spark:   [████] ──► lõi CPU 1 ┐
          [████] ──► lõi CPU 2 ├──► gộp kết quả
          [████] ──► lõi CPU 1 ┘       (notebook chạy trên máy có 2 lõi)
```

## Khối 35. Hàm đo thời gian và RAM

**Vì sao cần:** muốn so sánh phải đo được. Đo thời gian thì dễ. RAM thì lên xuống liên tục, nên cần một "người quan sát" đọc RAM trong lúc chương trình chạy.

**Đầu vào:** một hàm bất kỳ cần đo. **Đầu ra:** kết quả của hàm đó, số giây, số MB RAM tăng thêm ở lúc cao nhất.

```text
 luồng chính:   ──► bấm giờ ──► chạy ham() ················ xong ──► dừng giờ
 luồng phụ:          đọc RAM, 0,1s, đọc RAM, 0,1s, … (nhớ số lớn nhất) ──► nghỉ
```

*Trong notebook: ô code thứ 35, mang số `[35]` ở lề trái.*

```python
 1 │ def ram_hien_tai_MB():
 2 │     # RAM (MB) của tiến trình hiện tại + mọi tiến trình con (ví dụ JVM của Spark)
 3 │     p = psutil.Process(os.getpid())
 4 │     tong = p.memory_info().rss
 5 │     for con in p.children(recursive=True):
 6 │         try:
 7 │             tong += con.memory_info().rss
 8 │         except psutil.NoSuchProcess:
 9 │             pass
10 │     return tong / 1024 ** 2
11 │
12 │ def do_hieu_nang(ham):
13 │     # Chạy ham(), trả về (kết quả, thời gian giây, RAM đỉnh tăng thêm MB)
14 │     gc.collect()
15 │     ram_dau = ram_hien_tai_MB()
16 │     dinh = [ram_dau]
17 │     dang_chay = [True]
18 │
19 │     def theo_doi():                       # luồng phụ: liên tục ghi lại RAM lớn nhất
20 │         while dang_chay[0]:
21 │             dinh[0] = max(dinh[0], ram_hien_tai_MB())
22 │             time.sleep(0.1)
23 │
24 │     luong = threading.Thread(target=theo_doi); luong.start()
25 │     t0 = time.perf_counter()
26 │     ket_qua = ham()
27 │     thoi_gian = time.perf_counter() - t0
28 │     dang_chay[0] = False; luong.join()
29 │     return ket_qua, thoi_gian, dinh[0] - ram_dau
```

| Dòng | Đoạn code | Thư viện | Đầu vào | Nó làm gì | Đầu ra |
|:-:|---|---|---|---|---|
| 1 | `def ram_hien_tai_MB():` | Python | Không cần | Hàm trả về RAM đang dùng | Hàm |
| 3 | `p = psutil.Process(os.getpid())` | psutil, os | `getpid()`: mã số của chương trình này | Lấy thông tin chương trình đang chạy notebook | `p` |
| 4 | `tong = p.memory_info().rss` | psutil | `p` | `rss`: số byte RAM chương trình đang chiếm | Số byte |
| 5 | `for con in p.children(recursive=True):` | psutil | `recursive=True`: cả con của con | Lặp qua các chương trình con (Spark chạy bằng Java là một chương trình con) | `con` |
| 6 | `try:` | Python | – | Thử làm, nếu lỗi thì xử lý ở `except` | – |
| 7 | `tong += con.memory_info().rss` | psutil | `con` | Cộng thêm RAM của chương trình con | `tong` |
| 8 | `except psutil.NoSuchProcess:` | psutil | – | Chương trình con vừa tắt mất thì… | – |
| 9 | `pass` | Python | – | …bỏ qua, không làm gì | – |
| 10 | `return tong / 1024 ** 2` | Python | Số byte | 1 MB = 1024 × 1024 byte | Số MB |
| 12 | `def do_hieu_nang(ham):` | Python | `ham`: hàm cần đo | Định nghĩa hàm đo | Hàm |
| 14 | `gc.collect()` | gc | – | Dọn rác trong RAM để đo chính xác hơn | Không có |
| 15 | `ram_dau = ram_hien_tai_MB()` | Hàm vừa viết | – | Ghi RAM lúc đầu | Số MB |
| 16 | `dinh = [ram_dau]` | Python | – | RAM cao nhất từng thấy, để trong list | List 1 phần tử |
| 17 | `dang_chay = [True]` | Python | – | Cờ báo "vẫn đang chạy" | List 1 phần tử |
| 19 | `def theo_doi():` | Python | – | Hàm của người quan sát | Hàm |
| 20 | `while dang_chay[0]:` | Python | – | Lặp mãi cho tới khi cờ thành `False` | – |
| 21 | `dinh[0] = max(dinh[0], ram_hien_tai_MB())` | Python | Đỉnh cũ, RAM hiện tại | Giữ lại số lớn hơn | `dinh` |
| 22 | `time.sleep(0.1)` | time | 0,1 giây | Nghỉ một chút rồi đo tiếp | Không có |
| 24 | `luong = threading.Thread(target=theo_doi);…` | threading | `target`: hàm cần chạy | Tạo luồng phụ và cho nó chạy song song | `luong` |
| 25 | `t0 = time.perf_counter()` | time | – | Bấm đồng hồ | Mốc thời gian |
| 26 | `ket_qua = ham()` | Hàm được đưa vào | – | Chạy việc cần đo | Kết quả |
| 27 | `thoi_gian = time.perf_counter() - t0` | time | – | Tính số giây đã trôi qua | Số giây |
| 28 | `dang_chay[0] = False; luong.join()` | threading | – | Hạ cờ, rồi đợi luồng phụ kết thúc | Không có |
| 29 | `return ket_qua, thoi_gian, dinh[0] - ram_dau` | Python | – | Trả về 3 thứ cùng lúc | (kết quả, giây, MB) |

**Vì sao `dinh` là list chứ không phải một số?** Trong Python, nếu hàm con viết `dinh = ...` thì nó tạo biến mới của riêng nó, hàm ngoài không thấy. Sửa **phần tử** của list (`dinh[0] = ...`) thì cả hai hàm cùng thấy.

## Khối 36. Tạo file dữ liệu ×1, ×2, ×4

**Vì sao cần:** muốn thấy công cụ nào chịu tải tốt hơn khi dữ liệu lớn dần, ta nhân bản dữ liệu lên.

**Đầu vào:** `df_raw`. **Đầu ra:** 3 file CSV.

*Trong notebook: ô code thứ 36, mang số `[36]` ở lề trái.*

```python
 1 │ COT_GOC = ["Airline", "Flight", "AirportFrom", "AirportTo", "DayOfWeek", "Time", "Length", "Delay"]
 2 │ goc = df_raw[COT_GOC].copy()
 3 │
 4 │ KICH_THUOC = [1, 2, 4]
 5 │ for k in KICH_THUOC:
 6 │     duong_dan = f"data/airlines_x{k}.csv"
 7 │     if not os.path.exists(duong_dan):
 8 │         pd.concat([goc] * k, ignore_index=True).to_csv(duong_dan, index=False)
 9 │     print(f"x{k}: {os.path.getsize(duong_dan) / 1024**2:.0f} MB, {len(goc) * k:,} dòng")
```

| Dòng | Đoạn code | Thư viện | Đầu vào | Nó làm gì | Đầu ra |
|:-:|---|---|---|---|---|
| 1 | `COT_GOC = ["Airline", "Flight", "AirportFr…` | Python | – | 8 cột gốc | List |
| 2 | `goc = df_raw[COT_GOC].copy()` | pandas | `df_raw` | Lấy bản sao dữ liệu gốc | `goc` |
| 4 | `KICH_THUOC = [1, 2, 4]` | Python | – | Các mức nhân | List |
| 5 | `for k in KICH_THUOC:` | Python | – | Lặp 3 lần | `k` |
| 6 | `duong_dan = f"data/airlines_x{k}.csv"` | Python | `k` | Ghép tên file | `"data/airlines_x2.csv"`… |
| 7 | `if not os.path.exists(duong_dan):` | os | – | Nếu file chưa có thì mới tạo | – |
| 8 | `pd.concat([goc] * k, ignore_index=True).to…` | pandas | `[goc] * 2` = `[goc, goc]` | `concat` xếp chồng các bảng, rồi lưu ra file | File CSV |
| 9 | `print(f"x{k}:` | os | `getsize`: số byte của file | In dung lượng và số dòng | `x4: 57 MB, 2,157,532 dòng` |

## Khối 37. Khởi động Spark

**Vì sao cần:** Spark là một hệ thống riêng chạy bằng Java, phải bật lên trước khi dùng.

**Đầu vào:** cấu hình. **Đầu ra:** `spark`, cổng để ra lệnh cho Spark.

*Trong notebook: ô code thứ 37, mang số `[37]` ở lề trái.*

```python
 1 │ from pyspark.sql import SparkSession
 2 │ from pyspark.sql import functions as F
 3 │
 4 │ spark = (SparkSession.builder
 5 │          .appName("DuBaoChuyenBayTre")
 6 │          .master("local[*]")
 7 │          .config("spark.driver.memory", "4g")
 8 │          .config("spark.sql.shuffle.partitions", "8")
 9 │          .getOrCreate())
10 │ spark.sparkContext.setLogLevel("ERROR")
11 │ print("Spark version:", spark.version, "| Số lõi:", spark.sparkContext.defaultParallelism)
```

| Dòng | Đoạn code | Thư viện | Đầu vào | Nó làm gì | Đầu ra |
|:-:|---|---|---|---|---|
| 1 | `from pyspark.sql import SparkSession` | PySpark | – | Nạp công cụ tạo phiên Spark | `SparkSession` |
| 2 | `from pyspark.sql import functions as F` | PySpark | – | Nạp các hàm tính toán cho cột, đặt tên `F` | `F` |
| 4 | `spark = (SparkSession.builder` | PySpark | – | Bắt đầu khai báo phiên Spark | – |
| 5 | `.appName("DuBaoChuyenBayTre")` | PySpark | Tên tùy ý | Đặt tên ứng dụng | – |
| 6 | `.master("local[*]")` | PySpark | `local` = chạy trên máy này, `*` = dùng mọi lõi CPU | Chọn nơi chạy | – |
| 7 | `.config("spark.driver.memory", "4g")` | PySpark | 4 GB | Giới hạn RAM cho Spark | – |
| 8 | `.config("spark.sql.shuffle.partitions", "8")` | PySpark | 8 (mặc định 200 là quá nhiều cho dữ liệu nhỏ) | Số phần dữ liệu khi gom nhóm | – |
| 9 | `.getOrCreate())` | PySpark | – | Có phiên sẵn thì dùng lại, chưa có thì tạo | `spark` |
| 10 | `spark.sparkContext.setLogLevel("ERROR")` | PySpark | `"ERROR"` | Chỉ in lỗi, không in thông báo lặt vặt | Không có |
| 11 | `print("Spark version:", spark.version, "\|…` | PySpark | – | In phiên bản và số lõi | `4.0.5`, 2 lõi |

## Khối 38. Thí nghiệm 1: đọc, lọc, thống kê

**Vì sao cần:** cho hai công cụ làm **cùng một việc** trên cùng dữ liệu để so thời gian và RAM.

**Đầu vào:** 3 file CSV. **Đầu ra:** `bang_tn1`.

*Trong notebook: ô code thứ 38, mang số `[38]` ở lề trái.*

```python
 1 │ def thong_ke_pandas(duong_dan):
 2 │     d = pd.read_csv(duong_dan)
 3 │     d = d[d["Length"] > 0]
 4 │     theo_hang = d.groupby("Airline")["Delay"].agg(["mean", "size"])
 5 │     theo_san_bay = d.groupby("AirportFrom")["Delay"].agg(["mean", "size"])
 6 │     return theo_hang, theo_san_bay
 7 │
 8 │ def thong_ke_spark(duong_dan):
 9 │     d = spark.read.csv(duong_dan, header=True, inferSchema=True)
10 │     d = d.filter(F.col("Length") > 0)
11 │     theo_hang = d.groupBy("Airline").agg(F.mean("Delay").alias("mean"), F.count("*").alias("size")).toPandas()
12 │     theo_san_bay = d.groupBy("AirportFrom").agg(F.mean("Delay").alias("mean"), F.count("*").alias("size")).toPandas()
13 │     return theo_hang, theo_san_bay
14 │
15 │ # Chạy "khởi động" Spark một lần (lần đầu JVM phải nạp nhiều thư viện -> chậm bất thường)
16 │ _ = thong_ke_spark("data/airlines_x1.csv")
17 │
18 │ kq_tn1 = []
19 │ for k in KICH_THUOC:
20 │     duong_dan = f"data/airlines_x{k}.csv"
21 │     _, t_pd, m_pd = do_hieu_nang(lambda: thong_ke_pandas(duong_dan))
22 │     _, t_sp, m_sp = do_hieu_nang(lambda: thong_ke_spark(duong_dan))
23 │     kq_tn1.append({"Kích thước": f"x{k} ({len(goc) * k / 1e6:.2f} triệu dòng)",
24 │                    "pandas - thời gian (s)": t_pd, "Spark - thời gian (s)": t_sp,
25 │                    "pandas - RAM tăng (MB)": m_pd, "Spark - RAM tăng (MB)": m_sp})
26 │     print(f"✔ x{k}: pandas {t_pd:.2f}s | Spark {t_sp:.2f}s")
27 │
28 │ bang_tn1 = pd.DataFrame(kq_tn1).set_index("Kích thước").round(2)
29 │ bang_tn1
```

| Dòng | Đoạn code | Thư viện | Đầu vào | Nó làm gì | Đầu ra |
|:-:|---|---|---|---|---|
| 1 | `def thong_ke_pandas(duong_dan):` | Python | Đường dẫn file | Việc cần làm, bản pandas | Hàm |
| 2 | `d = pd.read_csv(duong_dan)` | pandas | – | Đọc toàn bộ file vào RAM | DataFrame |
| 3 | `d = d[d["Length"] > 0]` | pandas | – | Bỏ chuyến có thời lượng 0 | DataFrame |
| 4 | `theo_hang = d.groupby("Airline")["Delay"].…` | pandas | – | Tỷ lệ trễ và số chuyến theo hãng | Bảng 18 dòng |
| 5 | `theo_san_bay = d.groupby("AirportFrom")["D…` | pandas | – | Tương tự theo sân bay | Bảng 293 dòng |
| 6 | `return theo_hang, theo_san_bay` | Python | – | Trả 2 bảng | – |
| 8 | `def thong_ke_spark(duong_dan):` | Python | Đường dẫn file | Việc đó, bản Spark | Hàm |
| 9 | `d = spark.read.csv(duong_dan, header=True,…` | PySpark | `header`: dòng đầu là tên cột. `inferSchema`: tự đoán kiểu (phải đọc file thêm một lượt) | Khai báo nguồn dữ liệu | Bảng Spark |
| 10 | `d = d.filter(F.col("Length") > 0)` | PySpark | `F.col("Length")`: cột Length | Ghi vào kế hoạch: lọc | Bảng Spark |
| 11 | `theo_hang = d.groupBy("Airline").agg(F.mea…` | PySpark | `alias`: đặt tên cột | Gom nhóm, tính. `toPandas()` khiến Spark **chạy thật** | Bảng pandas |
| 12 | `theo_san_bay = d.groupBy("AirportFrom").ag…` | PySpark | – | Tương tự theo sân bay | Bảng pandas |
| 13 | `return theo_hang, theo_san_bay` | Python | – | Trả 2 bảng | – |
| 16 | `_ = thong_ke_spark("data/airlines_x1.csv")` | Hàm vừa viết | – | Chạy nháp một lần cho Spark "nóng máy". `_` = không cần kết quả | – |
| 18 | `kq_tn1 = []` | Python | – | Danh sách kết quả | List rỗng |
| 19 | `for k in KICH_THUOC:` | Python | 1, 2, 4 | Lặp qua 3 kích thước | `k` |
| 20 | `duong_dan = f"data/airlines_x{k}.csv"` | Python | – | Tên file | Chuỗi |
| 21 | `_, t_pd, m_pd = do_hieu_nang(lambda: thong…` | Hàm ở Khối 35 | Một hàm **chưa chạy** | Đo bản pandas | Giây, MB |
| 22 | `_, t_sp, m_sp = do_hieu_nang(lambda: thong…` | Hàm ở Khối 35 | – | Đo bản Spark | Giây, MB |
| 23–25 | `kq_tn1.append({"Kích thước": … "Spark - RA…` | Python | – | Lưu 5 thông tin của lần đo này | – |
| 26 | `print(f"✔ x{k}: pandas` | Python | – | In tiến độ | Dòng chữ |
| 28 | `bang_tn1 = pd.DataFrame(kq_tn1).set_index(…` | pandas | – | Lập bảng | `bang_tn1` |
| 29 | `bang_tn1` | Jupyter | – | Hiển thị | Bảng bên dưới |

**Vì sao cần `lambda:`?** `do_hieu_nang` cần nhận một hàm để **tự bấm giờ rồi mới chạy**:

```text
 do_hieu_nang(thong_ke_pandas(f))          ✘ chạy xong rồi mới đưa kết quả vào, không đo được gì
 do_hieu_nang(lambda: thong_ke_pandas(f))  ✔ đưa "tờ hướng dẫn", do_hieu_nang tự chạy lúc cần
```

**Lazy (lười) trong Spark:** `filter`, `groupBy` chỉ ghi vào kế hoạch. Đến khi cần kết quả (`toPandas`), Spark mới chạy. Ở đây có **hai lần** `toPandas` nên Spark đọc file **hai lần**.

| Dữ liệu | pandas | Spark | Spark chậm hơn |
|---|:-:|:-:|:-:|
| ×1 (0,54 triệu dòng) | 0,45 s | 4,93 s | 11 lần |
| ×2 (1,08 triệu dòng) | 1,50 s | 6,29 s | 4,2 lần |
| ×4 (2,16 triệu dòng) | 1,89 s | 15,36 s | 8,1 lần |

**Đọc kết quả:** pandas nhanh hơn ở cả ba mức. Dữ liệu chỉ 14–57 MB là quá nhỏ với Spark, nên phần lớn thời gian của nó là chi phí tổ chức: lập kế hoạch, chia việc, chuyển kết quả từ Java sang Python.

## Khối 39. Vẽ kết quả thí nghiệm 1

**Vì sao cần:** nhìn hình dễ so sánh hơn nhìn bảng. **Đầu vào:** `bang_tn1`. **Đầu ra:** 2 biểu đồ cột.

*Trong notebook: ô code thứ 39, mang số `[39]` ở lề trái.*

```python
 1 │ fig, ax = plt.subplots(1, 2, figsize=(14, 4))
 2 │ bang_tn1[["pandas - thời gian (s)", "Spark - thời gian (s)"]].plot(kind="bar", ax=ax[0], rot=0)
 3 │ ax[0].set_title("Thời gian: đọc + làm sạch + thống kê"); ax[0].set_ylabel("Giây")
 4 │ bang_tn1[["pandas - RAM tăng (MB)", "Spark - RAM tăng (MB)"]].plot(kind="bar", ax=ax[1], rot=0, color=["#4a5fa5", "#e07b39"])
 5 │ ax[1].set_title("Bộ nhớ đỉnh tăng thêm"); ax[1].set_ylabel("MB")
 6 │ plt.tight_layout(); plt.show()
```

| Dòng | Đoạn code | Thư viện | Đầu vào | Nó làm gì | Đầu ra |
|:-:|---|---|---|---|---|
| 1 | `fig, ax = plt.subplots(1, 2, figsize=(14,…` | Matplotlib | – | Tạo 2 ô vẽ | `ax` |
| 2 | `bang_tn1[["pandas - thời gian (s)", "Spark…` | pandas | 2 cột thời gian. `rot=0`: chữ nằm ngang | Vẽ cột đôi | Hình trái |
| 3 | `ax[0].set_title("Thời gian: đọc + làm sạch…` | Matplotlib | – | Tiêu đề, tên trục | Không có |
| 4 | `bang_tn1[["pandas - RAM tăng (MB)", "Spark…` | pandas | 2 cột RAM | Vẽ cột đôi | Hình phải |
| 5 | `ax[1].set_title("Bộ nhớ đỉnh tăng thêm");…` | Matplotlib | – | Tiêu đề, tên trục | Không có |
| 6 | `plt.tight_layout(); plt.show()` | Matplotlib | – | Căn chỉnh, hiện hình | Hình bên dưới |

![Thời gian và RAM của pandas và Spark ở ba kích thước dữ liệu][hinh_74_0]

**Đọc kết quả:** RAM của pandas tăng theo dữ liệu: 66 → 167 → 314 MB. RAM của Spark trông như giảm (267 → 46 → 44 MB), nhưng **không phải Spark dùng ít RAM**. Java đã xin RAM từ trước rồi giữ lại dùng tiếp, nên phần *tăng thêm* ở các lần sau nhỏ.

## Khối 40. Thí nghiệm 2: huấn luyện GBT

**Vì sao cần:** so sánh việc nặng hơn là huấn luyện mô hình. Hai bên cùng dùng 50 cây, sâu 5 tầng, cùng đặc trưng, cùng cách chia train/test.

**Đầu vào:** `df`, `NGAY_CAT`. **Đầu ra:** `bang_tn2` gồm thời gian, RAM, ROC-AUC.

*Trong notebook: ô code thứ 40, mang số `[40]` ở lề trái.*

```python
 1 │ COT_SO_SPARK = ["DayOfWeek", "Time", "Length", "gio_di", "gio_den", "cuoi_tuan"]
 2 │ COT_PL_SPARK = ["Airline", "AirportFrom", "AirportTo"]
 3 │
 4 │ # Lưu dữ liệu đã làm sạch + có cột ngay_thu để cả hai bên dùng chung
 5 │ du_lieu_mh = df[COT_SO_SPARK + COT_PL_SPARK + ["Delay", "ngay_thu"]]
 6 │ du_lieu_mh.to_csv("data/airlines_clean.csv", index=False)
 7 │
 8 │ # ---------- scikit-learn ----------
 9 │ def huan_luyen_sklearn():
10 │     tr = du_lieu_mh[du_lieu_mh["ngay_thu"] <= NGAY_CAT]
11 │     te = du_lieu_mh[du_lieu_mh["ngay_thu"] > NGAY_CAT]
12 │     mh = Pipeline([
13 │         ("tien_xu_ly", ColumnTransformer([
14 │             ("so", "passthrough", COT_SO_SPARK),
15 │             ("pl", OrdinalEncoder(handle_unknown="use_encoded_value", unknown_value=-1), COT_PL_SPARK)])),
16 │         ("clf", HistGradientBoostingClassifier(max_iter=50, max_depth=5, early_stopping=False,
17 │                                                random_state=RANDOM_STATE)),
18 │     ])
19 │     mh.fit(tr[COT_SO_SPARK + COT_PL_SPARK], tr["Delay"])
20 │     xs = mh.predict_proba(te[COT_SO_SPARK + COT_PL_SPARK])[:, 1]
21 │     return roc_auc_score(te["Delay"], xs)
22 │
23 │ # ---------- Spark MLlib ----------
24 │ from pyspark.ml import Pipeline as SparkPipeline
25 │ from pyspark.ml.feature import StringIndexer, VectorAssembler
26 │ from pyspark.ml.classification import GBTClassifier
27 │ from pyspark.ml.evaluation import BinaryClassificationEvaluator
28 │
29 │ def huan_luyen_spark():
30 │     d = spark.read.csv("data/airlines_clean.csv", header=True, inferSchema=True)
31 │     tr = d.filter(F.col("ngay_thu") <= NGAY_CAT)
32 │     te = d.filter(F.col("ngay_thu") > NGAY_CAT)
33 │     cac_buoc = [StringIndexer(inputCol=c, outputCol=c + "_idx", handleInvalid="keep") for c in COT_PL_SPARK]
34 │     cac_buoc.append(VectorAssembler(inputCols=COT_SO_SPARK + [c + "_idx" for c in COT_PL_SPARK],
35 │                                     outputCol="features"))
36 │     cac_buoc.append(GBTClassifier(featuresCol="features", labelCol="Delay", maxIter=50, maxDepth=5,
37 │                                   maxBins=400, seed=RANDOM_STATE))
38 │     mh = SparkPipeline(stages=cac_buoc).fit(tr)
39 │     du_doan = mh.transform(te)
40 │     return BinaryClassificationEvaluator(labelCol="Delay", metricName="areaUnderROC").evaluate(du_doan)
41 │
42 │ auc_sk, t_sk, m_sk = do_hieu_nang(huan_luyen_sklearn)
43 │ print(f"✔ sklearn: {t_sk:.1f}s, AUC = {auc_sk:.4f}")
44 │ auc_sp, t_sp, m_sp = do_hieu_nang(huan_luyen_spark)
45 │ print(f"✔ Spark  : {t_sp:.1f}s, AUC = {auc_sp:.4f}")
46 │
47 │ bang_tn2 = pd.DataFrame({
48 │     "Thời gian (s)": [t_sk, t_sp],
49 │     "RAM đỉnh tăng (MB)": [m_sk, m_sp],
50 │     "ROC-AUC (test)": [auc_sk, auc_sp],
51 │ }, index=["scikit-learn HistGradientBoosting (đơn máy)", "Spark MLlib GBTClassifier"]).round(3)
52 │ bang_tn2
```

| Dòng | Đoạn code | Thư viện | Đầu vào | Nó làm gì | Đầu ra |
|:-:|---|---|---|---|---|
| 1 | `COT_SO_SPARK = ["DayOfWeek", "Time", "Leng…` | Python | – | 6 cột số | List |
| 2 | `COT_PL_SPARK = ["Airline", "AirportFrom",…` | Python | – | 3 cột chữ | List |
| 5 | `du_lieu_mh = df[COT_SO_SPARK + COT_PL_SPAR…` | pandas | `df` | Chọn 11 cột dùng chung | `du_lieu_mh` |
| 6 | `du_lieu_mh.to_csv("data/airlines_clean.csv…` | pandas | – | Lưu ra file cho Spark đọc | File CSV |
| 9 | `def huan_luyen_sklearn():` | Python | – | Bản scikit-learn | Hàm |
| 10 | `tr = du_lieu_mh[du_lieu_mh["ngay_thu"] <=…` | pandas | 25 | Train: ngày 1–25 | `tr` |
| 11 | `te = du_lieu_mh[du_lieu_mh["ngay_thu"] > N…` | pandas | 25 | Test: ngày 26–31 | `te` |
| 12 | `mh = Pipeline([` | scikit-learn | – | Dây chuyền giống Khối 19 | – |
| 13 | `("tien_xu_ly", ColumnTransformer([` | scikit-learn | – | Trạm tiền xử lý | – |
| 14 | `("so", "passthrough", COT_SO_SPARK),` | scikit-learn | – | Giữ nguyên cột số | – |
| 15 | `("pl", OrdinalEncoder(handle_unknown="use_…` | scikit-learn | – | Đổi chữ thành số | – |
| 16–17 | `("clf", HistGradientBoostingClassifier(max…` | scikit-learn | 50 cây, sâu 5. `early_stopping=False`: không được dừng sớm, phải đủ 50 cây | Mô hình | – |
| 18 | `])` | Python | – | Đóng danh sách | `mh` |
| 19 | `mh.fit(tr[COT_SO_SPARK + COT_PL_SPARK], tr…` | scikit-learn | Train | Huấn luyện | Mô hình đã học |
| 20 | `xs = mh.predict_proba(te[COT_SO_SPARK + CO…` | scikit-learn | Test | Xác suất trễ | Mảng số |
| 21 | `return roc_auc_score(te["Delay"], xs)` | scikit-learn | – | Chấm ROC-AUC | Một số |
| 24 | `from pyspark.ml import Pipeline as SparkPi…` | PySpark ML | `as SparkPipeline`: đổi tên để khỏi trùng `Pipeline` của scikit-learn | Nạp Pipeline của Spark | – |
| 25 | `from pyspark.ml.feature import StringIndex…` | PySpark ML | – | Nạp công cụ đổi chữ thành số và gộp cột | – |
| 26 | `from pyspark.ml.classification import GBTC…` | PySpark ML | – | Nạp mô hình GBT | – |
| 27 | `from pyspark.ml.evaluation import BinaryCl…` | PySpark ML | – | Nạp công cụ chấm điểm | – |
| 29 | `def huan_luyen_spark():` | Python | – | Bản Spark | Hàm |
| 30 | `d = spark.read.csv("data/airlines_clean.cs…` | PySpark | – | Đọc file | Bảng Spark |
| 31 | `tr = d.filter(F.col("ngay_thu") <= NGAY_CAT)` | PySpark | 25 | Train | Bảng Spark |
| 32 | `te = d.filter(F.col("ngay_thu") > NGAY_CAT)` | PySpark | 25 | Test | Bảng Spark |
| 33 | `cac_buoc = [StringIndexer(inputCol=c, outp…` | PySpark ML | `handleInvalid="keep"`: giá trị lạ được xếp vào nhóm riêng | Với mỗi cột chữ, tạo bước đổi sang số ở cột mới `..._idx` | List 3 bước |
| 34–35 | `cac_buoc.append(VectorAssembler(inputCols=…` | PySpark ML | 9 cột | Gộp 9 cột thành **một** cột dạng vector, vì Spark ML yêu cầu thế | Thêm 1 bước |
| 36–37 | `cac_buoc.append(GBTClassifier(featuresCol=…` | PySpark ML | 50 cây, sâu 5. `maxBins=400` phải ≥ số giá trị của cột phân loại lớn nhất (293 sân bay) | Thêm mô hình GBT | Thêm 1 bước |
| 38 | `mh = SparkPipeline(stages=cac_buoc).fit(tr)` | PySpark ML | 5 bước, train | Lắp dây chuyền và huấn luyện | Mô hình đã học |
| 39 | `du_doan = mh.transform(te)` | PySpark ML | Test | Dự đoán (`transform` ở Spark ≈ `predict` ở scikit-learn) | Bảng có cột dự đoán |
| 40 | `return BinaryClassificationEvaluator(label…` | PySpark ML | – | Tính ROC-AUC | Một số |
| 42 | `auc_sk, t_sk, m_sk = do_hieu_nang(huan_luy…` | Hàm ở Khối 35 | Tên hàm **không có** `()`: đưa hàm, chưa chạy | Đo scikit-learn | AUC, giây, MB |
| 43 | `print(f"✔ sklearn:` | Python | – | In kết quả | `3.5s, AUC = 0.6777` |
| 44 | `auc_sp, t_sp, m_sp = do_hieu_nang(huan_luy…` | Hàm ở Khối 35 | – | Đo Spark | AUC, giây, MB |
| 45 | `print(f"✔ Spark  :` | Python | – | In kết quả | `149.0s, AUC = 0.6890` |
| 47 | `bang_tn2 = pd.DataFrame({` | pandas | – | Lập bảng so sánh | – |
| 48 | `"Thời gian (s)": [t_sk, t_sp],` | Python | – | Cột thời gian | – |
| 49 | `"RAM đỉnh tăng (MB)": [m_sk, m_sp],` | Python | – | Cột RAM | – |
| 50 | `"ROC-AUC (test)": [auc_sk, auc_sp],` | Python | – | Cột điểm | – |
| 51 | `}, index=["scikit-learn HistGradientBoosti…` | pandas | `index`: tên 2 dòng | Hoàn tất, làm tròn | `bang_tn2` |
| 52 | `bang_tn2` | Jupyter | – | Hiển thị | Bảng bên dưới |

```text
 DÂY CHUYỀN SPARK
 Airline     ─StringIndexer─► Airline_idx     ┐
 AirportFrom ─StringIndexer─► AirportFrom_idx ├─VectorAssembler─► features ─GBT─► dự đoán
 AirportTo   ─StringIndexer─► AirportTo_idx   │   (1 cột chứa 9 số)
 6 cột số    ─────────────────────────────────┘
```

| | Thời gian | RAM tăng | ROC-AUC |
|---|:-:|:-:|:-:|
| scikit-learn | **3,5 s** | **107 MB** | 0,678 |
| Spark MLlib | 149,0 s | 1.949 MB | **0,689** |

**Đọc kết quả:** Spark chậm hơn khoảng 42 lần nhưng điểm cao hơn một chút. Lý do có khả năng nhất: Spark hiểu `AirportFrom_idx` là **phân loại** nên có thể gom các sân bay tùy ý, còn bản scikit-learn ở đây coi mã sân bay là **số có thứ tự**.

**Phép so sánh chưa hoàn toàn công bằng:** thời gian của Spark gồm cả việc đọc file CSV, còn scikit-learn dùng dữ liệu đã nằm sẵn trong RAM. Dù vậy, khoảng cách 3,5 và 149 giây quá lớn để việc đọc file giải thích được.

## Khối 41. Tắt Spark

**Vì sao cần:** Spark đang giữ nhiều RAM, dùng xong thì trả lại. **Đầu vào:** `spark`. **Đầu ra:** không có.

*Trong notebook: ô code thứ 41, mang số `[41]` ở lề trái.*

```python
 1 │ spark.stop()     # giải phóng tài nguyên Spark
```

| Dòng | Đoạn code | Thư viện | Đầu vào | Nó làm gì | Đầu ra |
|:-:|---|---|---|---|---|
| 1 | `spark.stop()` | PySpark | – | Đóng phiên Spark, giải phóng RAM và CPU. Muốn dùng lại phải chạy lại Khối 37 | Không có |

---

# PHẦN 10. DEMO

## Khối 42. Lưu mô hình ra file

**Vì sao cần:** tắt notebook là mất mô hình trong RAM. Lưu ra file thì lần sau dùng ngay, không cần học lại.

**Đầu vào:** mô hình, ngưỡng, bảng tần suất, danh sách cột. **Đầu ra:** file `mo_hinh_du_bao_tre.joblib`.

*Trong notebook: ô code thứ 42, mang số `[42]` ở lề trái.*

```python
 1 │ goi_mo_hinh = {"mo_hinh": mo_hinh_tot_nhat, "nguong": NGUONG_TOT,
 2 │                "bang_tan_suat": bang_tan_suat, "cot_dau_vao": COT_DAU_VAO}
 3 │ joblib.dump(goi_mo_hinh, "mo_hinh_du_bao_tre.joblib")
 4 │ print("✔ Đã lưu mo_hinh_du_bao_tre.joblib")
```

| Dòng | Đoạn code | Thư viện | Đầu vào | Nó làm gì | Đầu ra |
|:-:|---|---|---|---|---|
| 1–2 | `goi_mo_hinh = {"mo_hinh": mo_hinh_tot_nhat…` | Python | 4 thứ cần để dự đoán | Gom vào một từ điển | `goi_mo_hinh` |
| 3 | `joblib.dump(goi_mo_hinh, "mo_hinh_du_bao_t…` | joblib | Từ điển, tên file | Ghi ra đĩa | File `.joblib` |
| 4 | `print("✔ Đã lưu mo_hinh_du_bao_tre.joblib")` | Python | – | Báo đã xong | Dòng chữ |

Vì sao lưu cả 4 thứ? Mô hình chỉ hiểu dữ liệu đã biến đổi **giống hệt** lúc học, nên phải có đúng bảng tần suất và đúng thứ tự cột. Muốn mở lại, dùng `joblib.load("mo_hinh_du_bao_tre.joblib")`. Chỉ mở file `.joblib` từ nguồn tin cậy, vì file lạ có thể chứa mã độc.

## Khối 43. Hàm dự đoán một chuyến bay

**Vì sao cần:** người dùng chỉ biết "hãng nào, bay từ đâu, mấy giờ". Hàm này nhận đúng những thông tin đó và lo mọi bước còn lại.

**Đầu vào:** 8 thông tin chuyến bay. **Đầu ra:** xác suất trễ, kèm một câu kết luận in ra màn hình.

```text
 thông tin chuyến bay ─► bảng 1 dòng ─► tao_dac_trung ─► ap_dung_tan_suat ─► mô hình ─► 29,5%
                                                                                        │
                                                          so với ngưỡng 27,3% ◄─────────┘
                                                          29,5% ≥ 27,3% → CÓ KHẢ NĂNG BỊ TRỄ
```

*Trong notebook: ô code thứ 43, mang số `[43]` ở lề trái.*

```python
 1 │ def du_doan_chuyen_bay(hang_bay, so_hieu, san_bay_di, san_bay_den, thu, gio, phut, thoi_luong_phut,
 2 │                        goi=goi_mo_hinh):
 3 │     chuyen_bay = pd.DataFrame([{
 4 │         "Airline": hang_bay, "Flight": so_hieu, "AirportFrom": san_bay_di, "AirportTo": san_bay_den,
 5 │         "DayOfWeek": thu, "Time": gio * 60 + phut, "Length": thoi_luong_phut,
 6 │     }])
 7 │     chuyen_bay = tao_dac_trung(chuyen_bay)
 8 │     chuyen_bay = ap_dung_tan_suat(chuyen_bay, goi["bang_tan_suat"])
 9 │     xac_suat = goi["mo_hinh"].predict_proba(chuyen_bay[goi["cot_dau_vao"]])[0, 1]
10 │     ket_luan = "CÓ KHẢ NĂNG BỊ TRỄ" if xac_suat >= goi["nguong"] else "Có khả năng ĐÚNG GIỜ"
11 │     print(f"{hang_bay}{so_hieu} {san_bay_di}→{san_bay_den} | thứ {thu}, {gio:02d}:{phut:02d}, "
12 │           f"bay {thoi_luong_phut} phút  =>  xác suất trễ {xac_suat:.1%}  ->  {ket_luan}")
13 │     return xac_suat
14 │
15 │ # Lấy vài chuyến bay mẫu có thật trong tập test để thử
16 │ mau = test_df.sample(5, random_state=RANDOM_STATE)
17 │ for _, r in mau.iterrows():
18 │     du_doan_chuyen_bay(r["Airline"], r["Flight"], r["AirportFrom"], r["AirportTo"],
19 │                        r["DayOfWeek"], r["Time"] // 60, r["Time"] % 60, r["Length"])
20 │     print("   (thực tế:", "trễ)" if r["Delay"] == 1 else "đúng giờ)")
```

| Dòng | Đoạn code | Thư viện | Đầu vào | Nó làm gì | Đầu ra |
|:-:|---|---|---|---|---|
| 1–2 | `def du_doan_chuyen_bay(hang_bay, so_hieu,…` | Python | 8 thông tin; `goi` mặc định là gói vừa lưu | Định nghĩa hàm | Hàm |
| 3 | `chuyen_bay = pd.DataFrame([{` | pandas | List có 1 từ điển | Tạo bảng **một dòng** | DataFrame |
| 4 | `"Airline": hang_bay, "Flight": so_hieu, "A…` | Python | – | Điền 4 cột | – |
| 5 | `"DayOfWeek": thu, "Time": gio * 60 + phut,…` | Python | – | Điền 3 cột. 7h20 → 7 × 60 + 20 = 440 phút | – |
| 6 | `}])` | Python | – | Đóng lại | `chuyen_bay` |
| 7 | `chuyen_bay = tao_dac_trung(chuyen_bay)` | Hàm ở Khối 14 | Bảng 1 dòng | Thêm 10 cột đặc trưng | Bảng 1 dòng |
| 8 | `chuyen_bay = ap_dung_tan_suat(chuyen_bay,…` | Hàm ở Khối 17 | – | Thêm 4 cột tần suất | Bảng 1 dòng |
| 9 | `xac_suat = goi["mo_hinh"].predict_proba(ch…` | scikit-learn | 18 cột đúng thứ tự | Dự đoán. `[0, 1]`: dòng đầu, cột "trễ" | Ví dụ 0,295 |
| 10 | `ket_luan = "CÓ KHẢ NĂNG BỊ TRỄ" if xac_sua…` | Python | Xác suất, ngưỡng | `A if điều kiện else B`: đúng thì A, sai thì B | Chuỗi |
| 11–12 | `print(f"{hang_bay}{so_hieu} … {ket_luan}")` | Python | `02d`: luôn 2 chữ số (7 → 07). `.1%`: dạng phần trăm | In kết quả | Dòng chữ |
| 13 | `return xac_suat` | Python | – | Trả xác suất để nơi khác dùng tiếp | Số 0–1 |
| 16 | `mau = test_df.sample(5, random_state=RANDO…` | pandas | – | Bốc ngẫu nhiên 5 chuyến có thật trong test | Bảng 5 dòng |
| 17 | `for _, r in mau.iterrows():` | pandas | – | Lặp qua từng dòng. `_` là số thứ tự (bỏ qua), `r` là nội dung dòng | `r` |
| 18–19 | `du_doan_chuyen_bay(r["Airline"], r["Flight…` | Hàm vừa viết | `// 60` lấy giờ, `% 60` lấy phút | Dự đoán chuyến đó | Dòng chữ |
| 20 | `print("   (thực tế:", "trễ)" if r["Delay"]…` | Python | – | In đáp án thật để so | Dòng chữ |

| Chuyến | Xác suất trễ | Dự đoán (ngưỡng 27,3%) | Thực tế | |
|---|:-:|---|---|:-:|
| B6 1438, LGB → SFO | 29,5% | Trễ | Trễ | ✔ |
| UA 446, MCI → ORD | 22,0% | Đúng giờ | Đúng giờ | ✔ |
| US 507, PHX → LAS | 27,9% | Trễ | Trễ | ✔ |
| WN 231, MDW → LGA | 49,7% | Trễ | Trễ | ✔ |
| US 714, DFW → PHL | 32,1% | Trễ | Đúng giờ | ✘ |

Đúng 4/5, nhưng 5 chuyến là quá ít để kết luận. Trên toàn bộ test, độ chính xác là 60,6%.

> Chữ "thứ 3" trong kết quả in ra là `DayOfWeek = 3`, tức **thứ Tư**. Tương tự "thứ 1" là thứ Hai, "thứ 7" là **Chủ Nhật**.

## Khối 44. Cùng một chuyến, đổi giờ bay

**Vì sao cần:** giữ nguyên mọi thứ, chỉ đổi giờ cất cánh, để thấy mô hình phản ứng với giờ thế nào.

**Đầu vào:** chuyến mẫu đầu tiên. **Đầu ra:** 17 dự đoán và một đường biểu diễn.

*Trong notebook: ô code thứ 44, mang số `[44]` ở lề trái.*

```python
 1 │ r = mau.iloc[0]
 2 │ cac_gio = list(range(6, 23))
 3 │ xs_theo_gio = [du_doan_chuyen_bay(r["Airline"], r["Flight"], r["AirportFrom"], r["AirportTo"],
 4 │                                   r["DayOfWeek"], g, 0, r["Length"]) for g in cac_gio]
 5 │ plt.plot(cac_gio, xs_theo_gio, marker="o")
 6 │ plt.axhline(NGUONG_TOT, color="r", ls="--", label="Ngưỡng")
 7 │ plt.title(f"Xác suất trễ của chuyến {r['AirportFrom']}→{r['AirportTo']} theo giờ cất cánh")
 8 │ plt.xlabel("Giờ cất cánh"); plt.ylabel("Xác suất trễ"); plt.legend(); plt.show()
```

| Dòng | Đoạn code | Thư viện | Đầu vào | Nó làm gì | Đầu ra |
|:-:|---|---|---|---|---|
| 1 | `r = mau.iloc[0]` | pandas | `mau` | Lấy dòng đầu tiên (B6 1438, LGB → SFO) | Một dòng |
| 2 | `cac_gio = list(range(6, 23))` | Python | `range` không lấy số cuối | Danh sách 6, 7, …, 22 | 17 số |
| 3–4 | `xs_theo_gio = [du_doan_chuyen_bay(r["Airli…` | Hàm ở Khối 43 | `g`: giờ, phút = 0 | Dự đoán 17 lần, gom xác suất vào danh sách | 17 số |
| 5 | `plt.plot(cac_gio, xs_theo_gio, marker="o")` | Matplotlib | Giờ, xác suất | Vẽ đường có chấm tròn | Đường |
| 6 | `plt.axhline(NGUONG_TOT, color="r", ls="--"…` | Matplotlib | 0,273 | Kẻ đường ngang tại ngưỡng | Đường đỏ |
| 7 | `plt.title(f"Xác suất trễ của chuyến` | Matplotlib | – | Tiêu đề | Không có |
| 8 | `plt.xlabel("Giờ cất cánh"); plt.ylabel("Xá…` | Matplotlib | – | Tên trục, chú thích, hiện hình | Hình bên dưới |

![Xác suất trễ tăng từ 22% lúc 6 giờ lên gần 60% lúc 14 giờ][hinh_84_1]

**Đọc kết quả:** xác suất trễ là 22,3% lúc 6h, lên cao nhất 59,4% lúc 14h. Nếu tin mô hình, **bay càng sớm càng ít trễ**, khớp với điều thấy ở Khối 9.

## Khối 45. Giao diện nhập liệu

**Vì sao cần:** người không biết code cũng dùng được, chỉ cần chọn và bấm nút.

**Đầu vào:** hàm `du_doan_chuyen_bay`. **Đầu ra:** form có ô chọn, thanh kéo và nút chạy.

*Trong notebook: ô code thứ 45, mang số `[45]` ở lề trái.*

```python
 1 │ try:
 2 │     import ipywidgets as widgets
 3 │     widgets.interact_manual(
 4 │         du_doan_chuyen_bay,
 5 │         hang_bay=sorted(df["Airline"].unique()),
 6 │         so_hieu=widgets.IntText(value=100),
 7 │         san_bay_di=sorted(df["AirportFrom"].unique()),
 8 │         san_bay_den=sorted(df["AirportTo"].unique()),
 9 │         thu=widgets.IntSlider(min=1, max=7, value=5),
10 │         gio=widgets.IntSlider(min=0, max=23, value=18),
11 │         phut=widgets.IntSlider(min=0, max=59, step=5, value=0),
12 │         thoi_luong_phut=widgets.IntSlider(min=20, max=660, value=120),
13 │         goi=widgets.fixed(goi_mo_hinh),
14 │     )
15 │ except ImportError:
16 │     print("Chưa cài ipywidgets – bỏ qua phần giao diện.")
```

| Dòng | Đoạn code | Thư viện | Đầu vào | Nó làm gì | Đầu ra |
|:-:|---|---|---|---|---|
| 1 | `try:` | Python | – | Thử làm các dòng dưới | – |
| 2 | `import ipywidgets as widgets` | ipywidgets | – | Nạp thư viện nút bấm. Nếu máy chưa cài sẽ gây lỗi `ImportError` | `widgets` |
| 3 | `widgets.interact_manual(` | ipywidgets | Hàm và các ô nhập | Tạo form. `manual` = chỉ chạy khi bấm nút | Form |
| 4 | `du_doan_chuyen_bay,` | Hàm ở Khối 43 | – | Hàm được gọi khi bấm nút | – |
| 5 | `hang_bay=sorted(df["Airline"].unique()),` | pandas | `unique()`: các giá trị khác nhau | Đưa vào danh sách thì thành **ô chọn thả xuống** | Ô chọn |
| 6 | `so_hieu=widgets.IntText(value=100),` | ipywidgets | Giá trị ban đầu 100 | Ô gõ số | Ô nhập |
| 7 | `san_bay_di=sorted(df["AirportFrom"].unique…` | pandas | – | Ô chọn sân bay đi | Ô chọn |
| 8 | `san_bay_den=sorted(df["AirportTo"].unique(…` | pandas | – | Ô chọn sân bay đến | Ô chọn |
| 9 | `thu=widgets.IntSlider(min=1, max=7, value=…` | ipywidgets | Từ 1 đến 7 | Thanh kéo chọn thứ | Thanh kéo |
| 10 | `gio=widgets.IntSlider(min=0, max=23, value…` | ipywidgets | Từ 0 đến 23 | Thanh kéo chọn giờ | Thanh kéo |
| 11 | `phut=widgets.IntSlider(min=0, max=59, step…` | ipywidgets | `step=5`: mỗi nấc 5 phút | Thanh kéo chọn phút | Thanh kéo |
| 12 | `thoi_luong_phut=widgets.IntSlider(min=20,…` | ipywidgets | Từ 20 đến 660 phút | Thanh kéo thời lượng | Thanh kéo |
| 13 | `goi=widgets.fixed(goi_mo_hinh),` | ipywidgets | Gói mô hình | Giá trị cố định, không hiện lên form | – |
| 14 | `)` | Python | – | Đóng lời gọi hàm | – |
| 15 | `except ImportError:` | Python | – | Nếu chưa cài `ipywidgets` thì… | – |
| 16 | `print("Chưa cài ipywidgets – bỏ qua phần g…` | Python | – | …báo một câu thay vì dừng chương trình | Dòng chữ |

Tên các ô (`hang_bay`, `gio`…) phải trùng với tên tham số của hàm `du_doan_chuyen_bay`. Nhờ vậy form biết giá trị nào đi vào đâu. Form chỉ dùng được khi notebook **đang chạy**.

---

# PHẦN 11. TỔNG KẾT

## Khối 46. In lại các bảng kết quả

**Vì sao cần:** gom mọi kết quả về một chỗ để viết báo cáo. **Đầu vào:** 4 bảng đã tạo. **Đầu ra:** 4 bảng hiển thị lại.

*Trong notebook: ô code thứ 46, mang số `[46]` ở lề trái.*

```python
 1 │ print("=== BÀI TOÁN A – PHÂN LOẠI (tập test) ===")
 2 │ display(bang_test)
 3 │ print("\n=== BÀI TOÁN B – DỰ BÁO TỶ LỆ TRỄ THEO GIỜ (tập test) ===")
 4 │ display(bang_ts)
 5 │ print("\n=== SPARK vs ĐƠN MÁY ===")
 6 │ display(bang_tn1); display(bang_tn2)
```

| Dòng | Đoạn code | Thư viện | Đầu vào | Nó làm gì | Đầu ra |
|:-:|---|---|---|---|---|
| 1 | `print("=== BÀI TOÁN A – PHÂN LOẠI (tập tes…` | Python | – | In tiêu đề | Dòng chữ |
| 2 | `display(bang_test)` | Jupyter | Bảng ở Khối 24 | Hiển thị bảng phân loại | Bảng |
| 3 | `print("\n=== BÀI TOÁN B – DỰ BÁO TỶ LỆ TRỄ…` | Python | `\n`: xuống dòng trước | In tiêu đề | Dòng chữ |
| 4 | `display(bang_ts)` | Jupyter | Bảng ở Khối 33 | Hiển thị bảng dự báo | Bảng |
| 5 | `print("\n=== SPARK vs ĐƠN MÁY ===")` | Python | – | In tiêu đề | Dòng chữ |
| 6 | `display(bang_tn1); display(bang_tn2)` | Jupyter | Bảng ở Khối 38 và Khối 40 | Hiển thị hai bảng thí nghiệm | 2 bảng |

**Tóm tắt kết quả:**

| Câu hỏi | Trả lời |
|---|---|
| Đoán một chuyến có trễ không? | ROC-AUC 0,689, mức trung bình khá. GBT và Logistic ngang nhau |
| Đoán tỷ lệ trễ giờ tới? | RandomForest lệch trung bình 3,1 điểm %, tốt hơn cách đoán ngây thơ 22,7% |
| Spark hay một máy? | Với 14–57 MB dữ liệu, một máy nhanh hơn rõ rệt |
| Điều gì ảnh hưởng đến trễ nhiều nhất? | Trong phần EDA, hãng bay và giờ cất cánh cho khác biệt rõ nhất |

---

# PHẦN C. NHỮNG ĐIỂM DỄ HIỂU SAI, DỄ BỊ HỎI

## C1. Nhận xét trong notebook cần sửa trước khi nộp

| Chỗ | Notebook viết | Số liệu thực tế cho thấy |
|---|---|---|
| Mục 9.6 | Dữ liệu tăng thì khoảng cách giữa Spark và pandas "thu hẹp dần" | Không rõ như vậy. Từ ×2 lên ×4, pandas tăng 1,3 lần còn Spark tăng 2,4 lần |
| Mục 2.8 | Tỷ lệ ngày có `Time` tăng dần khác 1 thì dữ liệu có thể không theo thời gian | Ra 0,2258 nhưng vẫn ổn: mỗi ngày chỉ 0–4 chỗ lệch, không quá 20 phút |
| Phần Demo | In "thứ 3" | `DayOfWeek = 3` là thứ Tư |

## C2. Điểm yếu của phương pháp nên biết

1. **F1 = 0,704 chỉ nhỉnh hơn "đoán tất cả đều trễ" (0,694).** Khi báo cáo nên nhấn vào ROC-AUC và PR-AUC.
2. **Dữ liệu trôi:** train trễ 42,4%, test trễ 53,1%. Ngưỡng 0,273 được chọn trên 3 ngày nên có thể không còn tối ưu.
3. **Rò rỉ nhẹ khi kiểm định chéo:** bảng tần suất được đếm trên toàn bộ train **trước khi** chia 3 lượt, nên mỗi lượt có dùng số đếm của các ngày sau. Phép đếm không dùng nhãn `Delay`, nên ảnh hưởng có lẽ nhỏ. Điểm trên tập test không bị ảnh hưởng.
4. **MASE trong notebook là bản đơn giản hóa:** chia cho MAE của Persistence trên **test**. Định nghĩa chuẩn chia cho MAE của cách đoán ngây thơ trên **train**.

## C3. Câu hỏi thường gặp

| Câu hỏi | Trả lời ngắn |
|---|---|
| Vì sao không chia train/test ngẫu nhiên? | Vì thực tế phải dùng quá khứ đoán tương lai. Xem Khối 16 |
| Vì sao không xóa 216.618 dòng trùng? | Chúng là các chuyến của những tuần khác nhau. Xem Khối 13 |
| Vì sao dùng sin/cos cho giờ? | Để 23h và 0h gần nhau. Xem Khối 14 |
| Vì sao cần baseline? | Để biết mô hình có thực sự học được gì không. Xem Khối 19 |
| Vì sao không dùng ngưỡng 0,5? | Ngưỡng 0,273 cho F1 cao nhất trên validation. Xem Khối 23 |
| Vì sao phải `shift(1)` trước `rolling`? | Để không nhìn trộm đáp án. Xem Khối 30 |
| Spark chậm hơn thì dùng làm gì? | Để xử lý dữ liệu lớn hơn RAM, hoặc chạy trên nhiều máy. Xem Khối 38 |

## C4. Bảng tra các biến quan trọng

| Biến | Là gì | Tạo ở |
|---|---|---|
| `df_raw`, `df` | Dữ liệu gốc, dữ liệu làm việc | Khối 3, Khối 4 |
| `ngay_thu` | Ngày thứ mấy (1–31) | Khối 12 |
| `NGAY_CAT` | Ngày cuối của train (25) | Khối 16 |
| `bang_tan_suat` | Số chuyến của từng sân bay, tuyến, số hiệu | Khối 17 |
| `X_train`, `y_train`, `X_test`, `y_test` | Đặc trưng và đáp án | Khối 18 |
| `grid`, `mo_hinh_tot_nhat` | Kết quả dò tham số, mô hình được chọn | Khối 22 |
| `NGUONG_TOT` | Ngưỡng quyết định (0,273) | Khối 23 |
| `xs_tot`, `y_du_doan_tot` | Xác suất và dự đoán 0/1 trên test | Khối 24, Khối 25 |
| `ts`, `dt` | Chuỗi theo giờ, chuỗi đã có đặc trưng | Khối 28, Khối 30 |
| `goi_mo_hinh` | Gói để dự đoán chuyến mới | Khối 42 |

<!-- Dữ liệu hình ảnh (không cần đọc phần bên dưới) -->

[hinh_11_1]: data:image/png;base64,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BAuwAAsEC7AACwQLsAALBAuwAAsEC7BAsAALsECwQLBAsECwQLBAsECwQLBAsECwQLBAsECwQLAAC7BAsAALsECwAAuwQLAAC7BAsAALsECwAAuwQLAAC7BAsAALsECwAAuwQLAACwQLsAALBAsECwQLBAsECwQLBAsECwQLBAsECwQLBAsEC7AACwQLsAALBAuwAAv097PQmDie1YoJMZO6nFqVenM344z+YnHurUz1NREzV968qFdlxhv3LQULsEB3zMJ81Kh0dx3FwryoSqpV01WjtrDiQuQ240rbb6tVpt+ujDdZIRKLRa2xmsACLNAds5DWN4N1TMwO7/WirCoRgoZabSeE6LoJkVx3lQh2X21cBGp7oioLsAALdOf7FgyZemeh6+phgzUUYvWqFvKyLCryWS31bCGGlh5SuB1YgAW6cxZGjhpEbLztrKzvzEV0+yQNtZAIDMWGHly0gqSwRtHI48MPLTxdUxIWbsBC8oketsJvsFDaqf0HnVapYflqt+J0qtf1lyIjG3ppYwpzqxfqMiPsgV6aTD+wULqqZ1i4AQvPJXrcrmch48xi0dKTPf09FthaYGuB7mprIbVYHA849p2zQUTrVwcR7Ftg3wLd076F5HyVEacsXNzlmGeXIyzQw7AQn7j5450nPSOBA5SwQA/OwkC29TSmRGnSqjQtv/BxOpMRTWfaGkxnggV6FBbscM6zzOamju9Owq2A08nP2+Pk5y2Tn2GB+KgUH5WCBYIFWIAFggVYgAWCBViAhT9RjDfepxeDBfriWwv/Q58dWwv05Vn4X/rcYIFggWCBYIFggWCBYIH3KSwQLMACLBAswAIsECzAAiwQLMACLMACLMACLMACLMACLMACLMACLMACLMACLMACLMACLMACLMACwQIswALBAizAAsECLMACwQIswALBAsECwQJ9BgvTZhIWYAEWYOG0ZbAZVmOwAAuwAAvvFV6dndN7hgVYgAVYeC9WHW12CzMDC7AAC7DwXmoUBP6sBguwAAuwEFUauMGibSx2XViABViABSHyXfuwb2HgwgIswAIsCGvnjWr7IxGNABZgARZgQcxaqeNyMgsLsAALsMAsR1iABViABYIFWPind2ht6vo7HSzAAizAQlh9t+gHo9HG6pysbEwcz2rpHZGt5XYRTmdIvbmbcTjjqTj3Vqb+WsxcefOiXpUZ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sEfR8oitBViABVjQn57siU4wyMVjucHOhAVYgAVYCIsPg53v74K3GCzAAizAwmGTwRwMzA+nW8gNLH8RLrWW20VNL6Te3M04PJNTce6tTK1IzFx586JelRlv3LcULMACLNzx5OfaarwIWWgE3crA12/96apRW1hxRcZmXGn7bbXK9NuV8SarDnUuFrXGagILsAALd8NCrtM3zv/Uq22BYcjCUu+RnE/VJoJUhy1yQUMd1rQT+oywCZFcq7kOCbuv8VCnfKvKAizAAiz89SwYS/3BiNpWnbXN/vgRiZCFrNQDCMNPKAf0sMEaCrF61SMPWRYV+awPZ6hDGEN9DZqY24EFWICFv56F6VTvdHS8Zt70Xy+xUJP6zK9VdTuah4cx5+JJ6pkOicAQhkzqnQ9BUljhUc756PyHFp6uKQkLN2Ah+fTHSsLCDVi45gUt/IAFR/99r4bznkfLSyw0pd6IeJHFSBDRX4qMbOiljSnMcAZUXWaEPdBLk+k5C6WreoaFG7DwXPpjPcPCDVi46gV9+cklpXq7b3qg4P3HWWBrga0F+gu3Fmw9h2m+ieuxwPqXBxGtXxxEsG+BfQv0F+5bGC9TIu+H15PqLX9jl2OeXY6wAAt3N/l568zW/rdww+HtEgscoIQFWHi4eQvFyXJaDU/RtKierk/W67NVvZ5Wb/hO+cJ0JiOazrQ1mM4EC7DwKLMcszJMncqtZfvfT37eHic/b5n8DAuwwJmf+agULMACLMACLMACLMACLMACLMACLMACLMACwQIswALBAizAAsECLMACwQIswALBAsECwQLBAsECwQLBAsECLMACwQIswALBAizAAsECLMACLMACLMACLMACLMACLMACLMACLMACLMACLMACLMACLMACLBAswAIsECzAAiwQLMACLBAswAIsECwQLBAsECwQLBAsECwQLMACLBAswAIsECzAAiwQLMACLMACLMACLMACLMACLMACLMACLMACLMACLMACLFysJXU9vbTcLmp6VerN3Ywzeqk491ZmTC3EzJU3L8ICLMDCg7BQLRaLCoFG0K0MfP3Wn64atYUVFyK3GVfaflutMv12ZbzJwgIswMJjsJCOFpYjdTOfqk0EWVUiBA0hBnZCiK6bEMl1V4iE3YcFWICFR2IhK/UAwvATygE9bLCGQqxe1UJelkVFPqulng0LsAALj8GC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
[hinh_13_1]: data:image/png;base64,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
[hinh_15_0]: data:image/png;base64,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
[hinh_17_0]: data:image/png;base64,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
[hinh_19_0]: data:image/png;base64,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
[hinh_21_0]: data:image/png;base64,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
[hinh_23_0]: data:image/png;base64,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
[hinh_30_0]: data:image/png;base64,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
[hinh_45_1]: data:image/png;base64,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
[hinh_48_1]: data:image/png;base64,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
[hinh_50_0]: data:image/png;base64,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
[hinh_52_0]: data:image/png;base64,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
[hinh_56_0]: data:image/png;base64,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
[hinh_56_1]: data:image/png;base64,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
[hinh_65_1]: data:image/png;base64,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
[hinh_65_3]: data:image/png;base64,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
[hinh_74_0]: data:image/png;base64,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
[hinh_84_1]: data:image/png;base64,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
