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

![Biểu đồ phân bố nhãn Delay: khoảng 299 nghìn chuyến đúng giờ, 240 nghìn chuyến trễ](hinh/hinh_11_1.png)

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

![30 sân bay đi đông nhất, ATL dẫn đầu với hơn 34 nghìn chuyến](hinh/hinh_13_1.png)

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

![Tỷ lệ trễ theo hãng bay và theo thứ trong tuần](hinh/hinh_15_0.png)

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

![Tỷ lệ trễ thấp nhất lúc 5 giờ và tăng dần tới khoảng 20 giờ](hinh/hinh_17_0.png)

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

![Histogram của Length, histogram của Time, boxplot Length theo Delay](hinh/hinh_19_0.png)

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

![Ma trận tương quan, Time và Delay có tương quan 0,15](hinh/hinh_21_0.png)

**Toán học: hệ số tương quan Pearson**

$$r = \frac{\sum (x_i-\bar x)(y_i-\bar y)}{\sqrt{\sum (x_i-\bar x)^2} \cdot \sqrt{\sum (y_i-\bar y)^2}}$$

- $x_i - \bar x$ là độ lệch của $x$ so với trung bình.
- Nếu $x$ và $y$ thường **cùng lớn hoặc cùng nhỏ**, các tích đều dương và $r$ tiến về $+1$.
- Nếu cái này lớn khi cái kia nhỏ, $r$ tiến về $-1$. Không liên quan thì $r$ gần 0.

Ví dụ $x = (1, 2, 3)$, $y = (2, 4, 6)$: tử số $= (-1)(-2) + 0 + (1)(2) = 4$, mẫu số $= \sqrt{2} \cdot \sqrt{8} = 4$, vậy $r = 1$.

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

![DayOfWeek tăng theo bậc thang 3, 4, 5, 6, 7, 1, 2 và lặp lại](hinh/hinh_23_0.png)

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
 5 │     d["gio sin"] = np.sin(2 * np.pi * d["gio_di"] / 24)
 6 │     d["gio cos"] = np.cos(2 * np.pi * d["gio_di"] / 24)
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
19 │ df[["Time", "gio_di", "gio sin", "gio cos", "buoi", "Length", "nhom_do_dai", "gio_den", "tuyen"]].head()
```

| Dòng | Đoạn code | Thư viện | Đầu vào | Nó làm gì | Đầu ra |
|:-:|---|---|---|---|---|
| 1 | `def tao_dac_trung(d):` | Python | `d`: một bảng chuyến bay | Bắt đầu định nghĩa hàm. Code bên trong chỉ chạy khi hàm được gọi | Hàm |
| 3 | `d = d.copy()` | pandas | `d` | Tạo bản sao để không làm thay đổi bảng gốc của người gọi | `d` mới |
| 4 | `d["gio_di"] = d["Time"] // 60` | pandas | `Time` | Phút → giờ: 615 → 10 | Số 0–23 |
| 5 | `d["gio sin"] = np.sin(2 * np.pi * d["gio_d…` | NumPy | `gio_di` | Tọa độ **ngang** của giờ trên mặt đồng hồ 24h (xem bên dưới) | Số từ −1 đến 1 |
| 6 | `d["gio cos"] = np.cos(2 * np.pi * d["gio_d…` | NumPy | `gio_di` | Tọa độ **dọc** của giờ | Số từ −1 đến 1 |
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
| 19 | `df[["Time", "gio_di", "gio sin", "gio cos"…` | pandas | `df` | Xem thử 5 dòng của vài cột | Bảng nhỏ |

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

$$\text{gio sin} = \sin\left(\frac{2\pi \cdot h}{24}\right), \qquad \text{gio cos} = \cos\left(\frac{2\pi \cdot h}{24}\right)$$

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

![Tỷ lệ trễ tăng dần theo buổi và theo thời lượng bay](hinh/hinh_30_0.png)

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
 1 │ COT_SO = ["Time", "Length", "gio sin", "gio cos", "thu_sin", "thu_cos", "cuoi_tuan", "gio_den",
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
| 1–2 | `COT_SO = ["Time", "Length", "gio sin", "gi…` | Python | 12 tên cột | Danh sách cột số | List |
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
| `gio cos` | 2,807 | −0,222 | −0,625 | đúng giờ |
| Tuyến PHX_CLT | 1 | 0,521 | +0,521 | trễ |
| Buổi sáng sớm | 1 | 0,380 | +0,380 | trễ |
| Hãng US | 1 | −0,370 | −0,370 | đúng giờ |
| Sân bay đi PHX | 1 | −0,278 | −0,278 | đúng giờ |
| Các cột còn lại | | | +0,312 | trễ |
| **Tổng $z$** | | | **−1,167** | |

$$p = \frac{1}{1+e^{1{,}167}} = \frac{1}{1+3{,}21} \approx 0{,}237$$

Vậy xác suất trễ là **23,7%**. (Không nên đọc riêng từng trọng số: `Time`, `gio cos` và "sáng sớm" mô tả cùng một chuyện nên chúng bù trừ nhau.)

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

![Precision tăng, Recall giảm khi ngưỡng tăng; F1 cao nhất tại 0,27](hinh/hinh_45_1.png)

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

![Ma trận nhầm lẫn của Logistic Regression và GBT](hinh/hinh_48_1.png)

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

![Đường cong ROC và Precision–Recall của hai mô hình gần như trùng nhau](hinh/hinh_50_0.png)

**Toán học:**

$$TPR = \frac{TP}{TP+FN} = \text{Recall} \qquad FPR = \frac{FP}{FP+TN}$$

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

![Độ chính xác theo giờ và F1 theo hãng bay trên tập test](hinh/hinh_52_0.png)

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

![Chuỗi tỷ lệ trễ theo giờ và trung bình trượt một ngày](hinh/hinh_56_0.png)

![Biểu đồ ACF có đỉnh ở độ trễ 16, 32 và 48](hinh/hinh_56_1.png)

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
 9 │ dt["gio sin"] = np.sin(2 * np.pi * dt["gio_di"] / 24)
10 │ dt["gio cos"] = np.cos(2 * np.pi * dt["gio_di"] / 24)
11 │ dt["cuoi_tuan"] = dt["thu"].isin([6, 7]).astype(int)
12 │
13 │ n_truoc = len(dt)
14 │ dt = dt.dropna().reset_index(drop=True)
15 │ print(f"Đã loại {n_truoc - len(dt)} dòng đầu bị NaN do lag/rolling")
16 │
17 │ COT_TS = ["lag_1", "lag_2", "lag_16", "tb_truot_3", "tb_truot_16",
18 │           "gio_di", "gio sin", "gio cos", "thu", "cuoi_tuan", "so_chuyen", "do_dai_tb"]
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
| 9 | `dt["gio sin"] = np.sin(2 * np.pi * dt["gio…` | NumPy | `gio_di` | Mã hóa vòng tròn cho giờ, giống Khối 14 | Cột mới |
| 10 | `dt["gio cos"] = np.cos(2 * np.pi * dt["gio…` | NumPy | `gio_di` | Như trên | Cột mới |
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

![Thực tế so với dự báo trên tập test, và phần dư](hinh/hinh_65_1.png)

![MAE theo giờ trong ngày, cao nhất lúc 6 giờ và 8 giờ](hinh/hinh_65_3.png)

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

![Thời gian và RAM của pandas và Spark ở ba kích thước dữ liệu](hinh/hinh_74_0.png)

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

![Xác suất trễ tăng từ 22% lúc 6 giờ lên gần 60% lúc 14 giờ](hinh/hinh_84_1.png)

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
