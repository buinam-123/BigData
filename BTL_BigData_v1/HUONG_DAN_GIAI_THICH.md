# HƯỚNG DẪN & GIẢI THÍCH CHI TIẾT DỰ ÁN
# DỰ BÁO CHUYẾN BAY BỊ TRỄ (OpenML – Airlines, ID 1169)

> Tài liệu đi kèm notebook `Du_bao_chuyen_bay_tre.ipynb`. Đọc theo 4 tầng:
>
> - **Tầng 1 – Cấu trúc tổng thể:** dự án gồm những phần nào, phần nào đáp ứng yêu cầu nào.
> - **Tầng 2 – Kiến thức nền:** giải thích sâu các khái niệm mà từng phần sử dụng.
> - **Tầng 3 – Giải thích code:** đi qua từng cell, từng dòng quan trọng.
> - **Tầng 4 – Tự làm dự án tương tự:** checklist, lỗi thường gặp, câu hỏi tự kiểm tra.
>
> Mỗi kiến thức đều ghi rõ đã học ở bài thực hành nào (TH1 … TH5) để em ôn lại. Phần duy nhất **vượt ra ngoài 5 bài thực hành** là Spark (Phần 9) – do đề bài bắt buộc có yếu tố dữ liệu lớn – nên tài liệu giải thích Spark từ con số 0.

---

## MỤC LỤC

- [TẦNG 1. CẤU TRÚC TỔNG THỂ](#tầng-1-cấu-trúc-tổng-thể)
  - [1.1. Bài toán là gì?](#11-bài-toán-là-gì)
  - [1.2. Sơ đồ quy trình](#12-sơ-đồ-quy-trình)
  - [1.3. Bảng các phần trong notebook](#13-bảng-các-phần-trong-notebook)
  - [1.4. Đối chiếu với yêu cầu đề bài](#14-đối-chiếu-với-yêu-cầu-đề-bài)
  - [1.5. Cấu trúc thư mục & cách chạy](#15-cấu-trúc-thư-mục--cách-chạy)
- [TẦNG 2. KIẾN THỨC NỀN](#tầng-2-kiến-thức-nền)
- [TẦNG 3. GIẢI THÍCH CHI TIẾT CODE](#tầng-3-giải-thích-chi-tiết-code)
- [TẦNG 4. TỰ LÀM MỘT DỰ ÁN TƯƠNG TỰ](#tầng-4-tự-làm-một-dự-án-tương-tự)

---

# TẦNG 1. CẤU TRÚC TỔNG THỂ

## 1.1. Bài toán là gì?

Bộ dữ liệu có ~539 nghìn chuyến bay nội địa Mỹ. Mỗi chuyến bay có: hãng bay, số hiệu, sân bay đi, sân bay đến, thứ trong tuần, giờ cất cánh, thời lượng bay và **nhãn `Delay`** (1 = bị trễ, 0 = đúng giờ).

Đề bài yêu cầu cả **đánh giá phân loại** lẫn **đánh giá dự báo**, nên dự án giải **hai bài toán** trên cùng một bộ dữ liệu:

| | **Bài toán A – Phân loại** | **Bài toán B – Dự báo (chuỗi thời gian)** |
|---|---|---|
| Câu hỏi | *Chuyến bay này có bị trễ không?* | *Giờ tới có bao nhiêu % chuyến bay bị trễ?* |
| Đơn vị dữ liệu | 1 dòng = 1 chuyến bay | 1 dòng = 1 giờ (gom nhiều chuyến bay) |
| Đầu ra | Xác suất trễ (0–1) → nhãn 0/1 | Một con số liên tục (tỷ lệ trễ) |
| Metric | Precision, Recall, F1, ROC-AUC, PR-AUC, ma trận nhầm lẫn | MAE, RMSE, MAPE (+ R², MASE) |
| Mô hình | Baseline, Logistic Regression, HistGradientBoosting (GBT) | Persistence, Seasonal naive, Ridge, Random Forest, HistGradientBoosting |
| Giống bài thực hành | TH2 (Logistic), TH4 (CV, GridSearch) | TH3, TH5 (lag, rolling, baseline) |

**Điểm đặc biệt của bộ dữ liệu** (đề bài ghi "Biến phân loại nhiều giá trị, GBT, Spark MLlib"):
1. **Biến phân loại nhiều giá trị** – sân bay ~290 giá trị, tuyến bay hàng nghìn giá trị.
2. **Không có cột ngày tháng**, nhưng các dòng đã được **sắp xếp theo thời gian** → ta tự tạo cột "ngày thứ mấy" (`ngay_thu`) để chia dữ liệu theo thời gian.

## 1.2. Sơ đồ quy trình

```
┌──────────────┐   ┌──────────┐   ┌────────────┐   ┌─────────────────┐
│ 1. Thu thập  │──▶│  2. EDA  │──▶│ 3. Làm sạch│──▶│ 4. Tạo đặc trưng│
│ fetch_openml │   │ biểu đồ  │   │ lọc lỗi    │   │ giờ, sin/cos,   │
│ → lưu CSV    │   │ thống kê │   │ bỏ trùng   │   │ pd.cut, tuyến   │
└──────────────┘   └──────────┘   └────────────┘   └────────┬────────┘
                                                            │
                                     ┌──────────────────────▼───────────────────────┐
                                     │ 5. Chia theo THỜI GIAN: 80% ngày đầu = train │
                                     │                         20% ngày cuối = test │
                                     └───────┬──────────────────────────┬───────────┘
                                             │                          │
                        ┌────────────────────▼─────────┐   ┌────────────▼──────────────┐
                        │ 6–7. BÀI TOÁN A: PHÂN LOẠI   │   │ 8. BÀI TOÁN B: DỰ BÁO     │
                        │ Pipeline + TimeSeriesSplit   │   │ gom theo giờ → chuỗi      │
                        │ GridSearchCV, chọn ngưỡng    │   │ lag, rolling → mô hình    │
                        │ P, R, F1, ROC/PR-AUC, CM     │   │ MAE, RMSE, MAPE           │
                        └────────────────┬─────────────┘   └───────────────────────────┘
                                         │
              ┌──────────────────────────▼───────┐     ┌──────────────────────────────┐
              │ 10. DEMO: hàm du_doan_chuyen_bay │     │ 9. SPARK vs ĐƠN MÁY          │
              │ lưu mô hình joblib, widget       │     │ thời gian + bộ nhớ           │
              └──────────────────────────────────┘     └──────────────────────────────┘
```

## 1.3. Bảng các phần trong notebook

| Phần | Tên | Làm gì | Đầu ra chính |
|---|---|---|---|
| 0 | Chuẩn bị môi trường | Import thư viện, đặt `RANDOM_STATE` | — |
| 1 | Thu thập dữ liệu | Tải từ OpenML (lần đầu), lưu CSV, ép kiểu | `df_raw`, `df` |
| 2 | EDA | Thống kê, phân bố nhãn, số giá trị phân loại, tỷ lệ trễ theo hãng/thứ/giờ, histogram, tương quan, **kiểm tra thứ tự thời gian**, tạo `ngay_thu` | Hiểu dữ liệu + cột `ngay_thu` |
| 3 | Làm sạch | Bỏ thiếu, bỏ `Length <= 0`, bỏ trùng | `df` sạch |
| 4 | Tạo đặc trưng | Hàm `tao_dac_trung()` | thêm 10 cột mới |
| 5 | Chia dữ liệu | Train/test theo ngày; mã hóa tần suất học từ train | `X_train, X_test, y_train, y_test` |
| 6 | Mô hình phân loại | 3 mô hình, CV theo thời gian, GridSearch, chọn mô hình, chọn ngưỡng | `mo_hinh_tot_nhat`, `NGUONG_TOT` |
| 7 | Đánh giá phân loại | Bảng metric test, ma trận nhầm lẫn, ROC, PR, phân tích lỗi | `bang_test` |
| 8 | Dự báo | Chuỗi tỷ lệ trễ theo giờ, lag/rolling, 2 baseline + 3 mô hình | `bang_ts` |
| 9 | Spark vs đơn máy | 2 thí nghiệm đo thời gian & RAM | `bang_tn1`, `bang_tn2` |
| 10 | Demo | Lưu mô hình, hàm dự đoán 1 chuyến bay, biểu đồ theo giờ, widget | file `.joblib` |
| 11 | Tổng kết | In lại mọi bảng, kết luận, hạn chế | — |

## 1.4. Đối chiếu với yêu cầu đề bài

| Yêu cầu | Đáp ứng ở đâu |
|---|---|
| Quy trình Thu thập → EDA → Làm sạch → Tạo đặc trưng → Mô hình hóa → Đánh giá → Demo | Phần 1 → 2 → 3 → 4 → 6/8 → 7/8 → 10 |
| Đánh giá phân loại: Precision, Recall, F1, ROC-AUC/PR-AUC, ma trận nhầm lẫn | Phần 6.2 (CV), Phần 7 (test, `ConfusionMatrixDisplay`, đường ROC & PR) |
| Đánh giá dự báo: MAE, RMSE, MAPE | Phần 8.3–8.5 (hàm `danh_gia_du_bao`) |
| Chia tập theo thời gian, không xáo trộn | Phần 5 (cắt theo `ngay_thu`), `TimeSeriesSplit` ở 6.2 và 8.4 |
| Ít nhất một thí nghiệm so sánh thời gian/bộ nhớ Spark vs đơn máy | Phần 9 – **hai** thí nghiệm, đo cả thời gian lẫn RAM |
| (Đặc thù đề tài) Biến phân loại nhiều giá trị, GBT, Spark MLlib | `min_frequency`, mã hóa tần suất, `OrdinalEncoder` (Phần 5–6); `HistGradientBoosting` & `GBTClassifier` (Phần 6, 9); `maxBins` trong Spark |
| Sản phẩm demo | Phần 10: hàm dự đoán + widget nhập liệu + file mô hình |

## 1.5. Cấu trúc thư mục & cách chạy

```
du_an_chuyen_bay/
├── Du_bao_chuyen_bay_tre.ipynb      # notebook chính
├── HUONG_DAN_GIAI_THICH.md          # tài liệu này
├── mo_hinh_du_bao_tre.joblib        # (sinh ra sau khi chạy Phần 10)
└── data/                            # (tự tạo khi chạy)
    ├── airlines.csv                 # dữ liệu gốc lưu từ OpenML
    ├── airlines_x1.csv, _x2, _x4    # dữ liệu nhân bản cho thí nghiệm Spark
    └── airlines_clean.csv           # dữ liệu sạch cho thí nghiệm 2
```

**Cách chạy:**
1. Cài thư viện: `pip install pandas numpy matplotlib seaborn scikit-learn statsmodels pyspark psutil joblib ipywidgets`.
2. Cài **Java 17 trở lên** (PySpark 4.x cần). Kiểm tra: `java -version`. Trên Windows nếu Spark báo lỗi khó sửa, chạy notebook trên **Google Colab**.
3. Mở notebook, chọn *Kernel → Restart & Run All*. Toàn bộ chạy khoảng **3–8 phút** tùy máy (lâu nhất là GridSearch và Spark GBT).
4. Nếu máy không tải được từ OpenML: vào trang dữ liệu trên OpenML, tải file CSV, đổi tên thành `data/airlines.csv`.

> **Lưu ý về kết quả:** các con số (AUC, MAE, thời gian…) phụ thuộc máy và dữ liệu thật. Mọi "nhận xét gợi ý" trong notebook em cần **viết lại theo số liệu của chính em**.

---

# TẦNG 2. KIẾN THỨC NỀN

Phần này giải thích *vì sao* làm như vậy, trước khi đọc code ở Tầng 3.

## 2.1. Phân loại khác dự báo thế nào?

- **Phân loại (classification):** đầu ra là **nhãn** (trễ / không trễ). Mô hình thường trả về **xác suất**, rồi so với **ngưỡng** (mặc định 0.5) để ra nhãn. (TH2 Bước 7, TH4)
- **Dự báo (forecasting):** đầu ra là **giá trị số trong tương lai** của một chuỗi theo thời gian. Đặc thù: thứ tự thời gian quan trọng, có chu kỳ, giá trị hiện tại phụ thuộc giá trị quá khứ (tự tương quan). (TH3, TH5)

Trong dự án, ta "biến" dữ liệu chuyến bay thành chuỗi thời gian bằng cách **gom (groupby) theo từng giờ** và tính tỷ lệ trễ.

## 2.2. Rò rỉ dữ liệu (data leakage) – khái niệm quan trọng nhất

**Rò rỉ dữ liệu** = mô hình được "nhìn thấy" thông tin mà lúc dùng thật nó **không thể có** (thông tin của tập test hoặc của tương lai). Hậu quả: điểm đánh giá đẹp giả tạo, đem dùng thật thì tệ. (TH1 Phần 9, TH4 Bài 5)

Các nguồn rò rỉ trong dự án và cách chặn:

| Nguồn rò rỉ | Cách chặn trong dự án |
|---|---|
| Xáo trộn dữ liệu rồi chia train/test → train chứa chuyến bay "tương lai" | Chia theo `ngay_thu` (Phần 5) và `TimeSeriesSplit` |
| `fit` StandardScaler / OneHotEncoder trên toàn bộ dữ liệu | Đặt trong `Pipeline`, chỉ fit trên train của từng fold |
| Đếm tần suất sân bay trên toàn bộ dữ liệu | Hàm `hoc_tan_suat()` chỉ đếm trên `train_df` |
| Chọn ngưỡng quyết định dựa trên tập test | Chọn trên tập **validation** tách từ cuối train (Phần 6.4) |
| `rolling` không `shift(1)` khi dự báo | `y.shift(1).rolling(w)` (Phần 8.2) |
| Dùng thông tin không biết trước để dự báo | Chỉ dùng lag (quá khứ) + lịch bay (biết trước) |

## 2.3. Chia dữ liệu theo thời gian & `TimeSeriesSplit`

Dữ liệu có thứ tự thời gian thì tập kiểm tra phải **nằm sau** tập huấn luyện – giống như thực tế: ta huấn luyện bằng dữ liệu quá khứ để dự đoán tương lai. (TH3 mục 6, TH4 câu hỏi tổng hợp 3)

```
Toàn bộ 28 ngày:  [■■■■■■■■■■■■■■■■■■■■■■■ train (ngày 1–22) ■■■][□□□ test (23–28) □□□]

TimeSeriesSplit(n_splits=3) bên trong train:
Fold 1: [ train ][ val ]
Fold 2: [ train ........ ][ val ]
Fold 3: [ train ................ ][ val ]
```

- `TimeSeriesSplit` = cửa sổ **mở rộng** (expanding window): mỗi fold sau có train dài hơn.
- Tham số `test_size`: kích thước mỗi fold kiểm định; `gap`: số mẫu bỏ trống giữa train và val (giảm rò rỉ ở ranh giới khi có lag). (TH3 mục 6.2)
- **Hold-out test** (20% ngày cuối) chỉ dùng **một lần duy nhất** ở cuối (TH4 – quy tắc vàng 1).

**Vì sao dữ liệu này có thứ tự?** Bộ Airlines được sắp theo ngày, trong mỗi ngày sắp theo giờ cất cánh. Khi vẽ `DayOfWeek` theo số thứ tự dòng ta thấy dạng bậc thang 3→4→5→6→7→1→2→3… Mỗi lần `DayOfWeek` đổi giá trị = sang ngày mới. Đếm số lần đổi bằng `cumsum()` ra cột `ngay_thu`.

## 2.4. Biến phân loại nhiều giá trị (high cardinality)

Mô hình chỉ hiểu số, nên phải **mã hóa** biến phân loại. Có 3 cách dùng trong dự án:

**a) One-Hot Encoding** (TH1 Phần 9): mỗi giá trị → một cột 0/1.
```
AirportFrom = ATL  →  [ATL=1, ORD=0, LAX=0, ...]
```
Vấn đề: 290 sân bay + hàng nghìn tuyến → hàng nghìn cột, đa số gần như toàn 0, giá trị hiếm không đủ dữ liệu để học.
**Giải pháp:** `OneHotEncoder(min_frequency=200, handle_unknown="infrequent_if_exist")`
- `min_frequency=200`: giá trị xuất hiện **< 200 lần** trong train bị **gộp chung** thành một cột "infrequent" (hiếm).
- `handle_unknown="infrequent_if_exist"`: giá trị **mới** ở test (chưa thấy trong train) được xếp vào nhóm hiếm thay vì báo lỗi.

**b) Ordinal Encoding:** mỗi giá trị → một số nguyên (ATL=0, ORD=1, …). Gọn (1 cột), hợp với **mô hình cây** vì cây chia nhánh theo ngưỡng (`code <= 57`?) và có thể tách nhóm sân bay qua nhiều lần chia. Với mô hình tuyến tính thì không hợp vì nó hiểu nhầm "ORD lớn hơn ATL".
- `handle_unknown="use_encoded_value", unknown_value=-1`: giá trị mới ở test → mã -1.

**c) Frequency Encoding (mã hóa tần suất):** thay mỗi giá trị bằng **số lần xuất hiện trong train**. Ý nghĩa nghiệp vụ: sân bay càng đông → càng dễ tắc nghẽn → càng dễ trễ. Ưu điểm: chỉ 1 cột số, dùng được cho mọi mô hình. Chỉ đếm trên train để tránh rò rỉ.

## 2.5. Đặc trưng thời gian: mã hóa tuần hoàn và rời rạc hóa

**Mã hóa tuần hoàn (cyclical encoding)** (TH3 mục 5.4): giờ 23 và giờ 0 thực tế cách nhau 1 giờ nhưng số học cách nhau 23. Ta đặt giờ lên một **vòng tròn**:
```
gio_sin = sin(2π · giờ / 24),   gio_cos = cos(2π · giờ / 24)
```
Khi đó điểm (sin, cos) của 23h và 0h nằm sát nhau trên vòng tròn. Tương tự cho thứ (chu kỳ 7). Cần **cả sin và cos** vì chỉ sin thì hai giờ khác nhau (ví dụ 3h và 9h) có thể cho cùng giá trị.

**Rời rạc hóa (discretization)** (TH1 Phần 8): đổi biến liên tục thành nhóm có ý nghĩa nghiệp vụ bằng `pd.cut`:
- `buoi`: 0–5h Sáng sớm, 6–11h Sáng, 12–17h Chiều, 18–23h Tối.
- `nhom_do_dai`: ≤60 phút Ngắn, 60–120 Trung bình, 120–240 Dài, >240 Rất dài.
Giúp mô hình tuyến tính học được quan hệ **không tuyến tính** (ví dụ tỷ lệ trễ tăng theo bậc thang qua các buổi) và giúp **diễn giải** dễ hơn.

## 2.6. Pipeline và ColumnTransformer

(TH1 Phần 9, TH4 Bài 5)
- **`ColumnTransformer`**: áp dụng các phép biến đổi **khác nhau** cho các nhóm cột khác nhau (cột số → `StandardScaler`, cột phân loại → `OneHotEncoder`) rồi ghép lại.
- **`Pipeline`**: nối các bước thành **một mô hình duy nhất**: `tiền xử lý → mô hình`. Khi gọi `pipeline.fit(X_train)`, mọi bước chỉ học từ `X_train`; khi gọi `pipeline.predict(X_test)`, các bước chỉ `transform`. Khi đưa Pipeline vào `cross_validate` / `GridSearchCV`, việc fit tiền xử lý tự động diễn ra **trong từng fold** → chặn rò rỉ.

## 2.7. Các mô hình phân loại

| Mô hình | Ý tưởng | Ưu / nhược |
|---|---|---|
| `DummyClassifier(strategy="most_frequent")` | Luôn đoán lớp đông nhất | **Baseline** – mô hình thật phải vượt qua. Recall = 0 → cho thấy accuracy dễ đánh lừa |
| `LogisticRegression` (TH2 Bước 7) | Tổ hợp tuyến tính các đặc trưng → hàm sigmoid → xác suất | Nhanh, dễ diễn giải; cần chuẩn hóa; chỉ học quan hệ tuyến tính (nên cần one-hot, rời rạc hóa, sin/cos) |
| `HistGradientBoostingClassifier` – **GBT** (TH3 mục 7.2) | Xây **nhiều cây quyết định nhỏ nối tiếp**; mỗi cây sau sửa lỗi của các cây trước. "Hist" = gom giá trị số vào ≤255 "thùng" (histogram) nên rất nhanh với dữ liệu lớn | Học được quan hệ phi tuyến & tương tác; không cần chuẩn hóa; xử lý được NaN |

**Siêu tham số của GBT** được tinh chỉnh:
- `learning_rate`: mỗi cây đóng góp bao nhiêu (nhỏ → học chậm, ổn định hơn).
- `max_leaf_nodes`: số lá tối đa mỗi cây (lớn → cây phức tạp hơn, dễ overfit).
- `max_iter`: số cây.

**Chọn mô hình cuối:** so sánh **PR-AUC trên CV** của Logistic Regression và GBT đã tinh chỉnh, lấy mô hình cao hơn. Chỉ dựa vào CV trên train, **không nhìn test**.

## 2.8. GridSearchCV

(TH4 Bài 7) Thử **mọi tổ hợp** trong lưới tham số, mỗi tổ hợp chấm điểm bằng CV, chọn tổ hợp tốt nhất. `refit=True` → huấn luyện lại tổ hợp tốt nhất trên toàn bộ train, lưu ở `grid.best_estimator_`. Lưới 2 × 2 = 4 tổ hợp × 3 fold = 12 lần huấn luyện.

Lưu ý (TH4 7.3): `best_score_` hơi **lạc quan** vì ta "chọn người thắng" trên chính các fold đó → điểm test thường thấp hơn một chút.

## 2.9. Chọn ngưỡng quyết định

Mô hình cho xác suất `p`. Dự đoán "trễ" nếu `p ≥ ngưỡng`.
- Ngưỡng **thấp** → báo trễ nhiều → **Recall tăng**, Precision giảm.
- Ngưỡng **cao** → báo trễ ít → Precision tăng, Recall giảm.

Ta chọn ngưỡng cho **F1 lớn nhất** trên **tập validation** (10% số ngày cuối của train), dùng `precision_recall_curve` để tính Precision/Recall ở mọi ngưỡng. (TH4 bài mở rộng E)

Thực tế: hãng bay có thể chọn ngưỡng theo chi phí – nếu bỏ sót một chuyến trễ (FN) tốn kém hơn báo nhầm (FP), nên hạ ngưỡng để tăng Recall.

## 2.10. Metric phân loại

(TH2 Bước 7, TH4 Bài 6, 8)

Ma trận nhầm lẫn:
```
                     Dự đoán: Đúng giờ    Dự đoán: Trễ
Thực tế: Đúng giờ          TN                  FP   (báo động giả)
Thực tế: Trễ               FN (bỏ sót)         TP
```

| Metric | Công thức | Trả lời câu hỏi |
|---|---|---|
| Accuracy | (TP+TN)/Tổng | Đoán đúng bao nhiêu %? |
| **Precision** | TP/(TP+FP) | Khi mô hình báo "trễ", bao nhiêu % thật sự trễ? |
| **Recall** | TP/(TP+FN) | Trong các chuyến thật sự trễ, mô hình bắt được bao nhiêu %? |
| **F1** | 2·P·R/(P+R) | Cân bằng Precision và Recall |
| **ROC-AUC** | Diện tích dưới đường ROC (TPR theo FPR ở mọi ngưỡng) | Xác suất mô hình xếp một chuyến trễ cao hơn một chuyến đúng giờ. 0.5 = đoán bừa, 1 = hoàn hảo |
| **PR-AUC** (`average_precision`) | Diện tích dưới đường Precision–Recall | Tập trung vào lớp dương. Mốc ngẫu nhiên = tỷ lệ lớp dương (~0.45) |

ROC-AUC và PR-AUC **không phụ thuộc ngưỡng** (đo khả năng xếp hạng), còn Precision/Recall/F1 **phụ thuộc ngưỡng**.

## 2.11. Kiến thức dự báo chuỗi thời gian

(TH3, TH5)

**Tạo chuỗi:** gom theo (`ngay_thu`, `gio_di`) → `ty_le_tre` = trung bình `Delay` trong giờ đó. Chỉ lấy 6h–21h → mỗi ngày có **16 bước**, chu kỳ ngày = 16.

**Đặc trưng trễ (lag)** – giá trị quá khứ: `lag_1` (1 giờ trước), `lag_2`, `lag_16` (cùng giờ hôm qua). Vì sao lag 16? Biểu đồ **ACF** (tự tương quan) có đỉnh ở lag 16, 32 → chuỗi lặp lại theo ngày.

**Đặc trưng cửa sổ trượt (rolling):** trung bình 3 giờ trước, trung bình 1 ngày trước. Phải `shift(1)` trước `rolling` để giá trị tại `t` không chứa chính `y(t)`.

```
t      :   1    2    3    4    5
y      :  .40  .42  .50  .48  .55
shift(1):  NaN .40  .42  .50  .48
shift(1).rolling(3).mean() tại t=5 = mean(.42, .50, .48)  ← chỉ dùng quá khứ ✔
rolling(3).mean() tại t=5          = mean(.50, .48, .55)  ← chứa y(5) ✘ rò rỉ
```

**Biến ngoại sinh biết trước:** `so_chuyen` và `do_dai_tb` của giờ `t` lấy từ **lịch bay** – hãng bay biết trước giờ đó có bao nhiêu chuyến cất cánh, nên dùng hợp lệ. (TH5 bài 6.3: biến ngoại sinh phải là biến *biết trước*.)

**Baseline bắt buộc** (TH3 mục 7.1):
- *Persistence:* ŷ(t) = y(t−1) – "giờ tới giống giờ này".
- *Seasonal naive:* ŷ(t) = y(t−16) – "giống cùng giờ hôm qua".
Mô hình học máy chỉ có giá trị nếu **thắng** các baseline này.

**Metric dự báo** (TH3 mục 8.1):
| Metric | Công thức | Ghi chú |
|---|---|---|
| MAE | mean(\|y−ŷ\|) | Cùng đơn vị y (ở đây là tỷ lệ: 0.02 = sai 2 điểm %) |
| RMSE | √mean((y−ŷ)²) | Phạt nặng sai số lớn; RMSE ≥ MAE |
| MAPE | mean(\|y−ŷ\|/\|y\|)·100% | "Nổ" khi y ≈ 0 → lý do bỏ khung giờ đêm |
| R² | 1 − SS_res/SS_tot | Có thể âm |
| MASE | MAE_mô hình / MAE_persistence | < 1 = tốt hơn naive |

## 2.12. Spark – xử lý dữ liệu lớn (kiến thức mới)

**Vì sao cần?** pandas nạp **toàn bộ** dữ liệu vào RAM của **một** máy. Dữ liệu 100 GB thì không máy tính thường nào chứa nổi. **Apache Spark** chia dữ liệu thành nhiều **partition** (mảnh), xử lý **song song** trên nhiều lõi CPU hoặc nhiều máy, và có thể ghi tạm ra đĩa khi thiếu RAM.

**Các khái niệm cần nhớ:**

| Khái niệm | Giải thích đơn giản |
|---|---|
| `SparkSession` | "Cửa ngõ" để dùng Spark, giống như mở kết nối |
| `master("local[*]")` | Chạy Spark ngay trên máy mình, dùng mọi lõi CPU (mỗi lõi giống một "máy con") |
| Driver / JVM | Spark viết bằng Scala, chạy trong **máy ảo Java (JVM)** – một tiến trình riêng. Python chỉ gửi lệnh sang |
| Spark DataFrame | Giống pandas DataFrame nhưng dữ liệu được chia partition |
| **Lazy evaluation** | `filter`, `groupBy` chỉ ghi lại **kế hoạch**, chưa chạy. Chỉ khi gọi *action* (`count`, `collect`, `toPandas`) Spark mới tối ưu kế hoạch rồi chạy |
| Spark MLlib | Thư viện học máy của Spark, cũng có Pipeline giống sklearn |

**Bảng tương ứng sklearn ↔ Spark MLlib:**

| scikit-learn | Spark MLlib |
|---|---|
| `Pipeline([...])` | `pyspark.ml.Pipeline(stages=[...])` |
| `OrdinalEncoder` | `StringIndexer` |
| (X là bảng nhiều cột) | `VectorAssembler` gộp các cột thành 1 cột vector `features` |
| `HistGradientBoostingClassifier` | `GBTClassifier` |
| `roc_auc_score` | `BinaryClassificationEvaluator(metricName="areaUnderROC")` |

**`maxBins` và biến nhiều giá trị:** `StringIndexer` đánh dấu cột là phân loại. `GBTClassifier` khi chia nhánh trên biến phân loại cần số "thùng" `maxBins` **≥ số giá trị** của biến đó. Mặc định `maxBins=32` < 290 sân bay → **lỗi**. Ta đặt `maxBins=400`.

**Đo bộ nhớ:** `psutil` đọc RSS (RAM thực dùng) của tiến trình Python **cộng tiến trình con** (JVM của Spark là con của notebook). Một luồng phụ đọc RAM mỗi 0,1 giây để lấy **đỉnh**. JVM xin RAM một lần rồi giữ lại → số đo dao động giữa các lần chạy, nên nhìn **xu hướng**.

**Kết quả thường gặp & ý nghĩa:**
- Dữ liệu vài trăm MB: pandas/sklearn **nhanh hơn** nhiều (Spark tốn thời gian khởi động JVM, lập kế hoạch, chuyển dữ liệu Python ↔ Java).
- Khi dữ liệu ×2, ×4: thời gian pandas tăng gần tỷ lệ thuận; Spark tăng chậm hơn → khoảng cách thu hẹp.
- Spark có "chi phí RAM nền" lớn (JVM) nhưng **không giới hạn bởi RAM một máy** khi chạy cụm.
- **Kết luận đúng đắn:** chọn công cụ theo kích thước dữ liệu, không phải "Spark luôn tốt hơn".

---

# TẦNG 3. GIẢI THÍCH CHI TIẾT CODE

Đi theo đúng thứ tự cell trong notebook.

## Phần 0 – Chuẩn bị môi trường

```python
import os, time, gc, threading, warnings
```
- `os`: tạo thư mục, kiểm tra file tồn tại. `time`: đo thời gian. `gc`: dọn bộ nhớ trước khi đo. `threading`: luồng phụ đo RAM. `warnings`: tắt cảnh báo cho gọn.

```python
import psutil, joblib
```
- `psutil`: đọc RAM của tiến trình. `joblib`: lưu/đọc mô hình ra file.

```python
RANDOM_STATE = 42
np.random.seed(RANDOM_STATE)
os.makedirs("data", exist_ok=True)
```
- Cố định hạt giống ngẫu nhiên → chạy lại ra kết quả giống nhau (TH4 – tiêu chí tái lập).
- `exist_ok=True`: không báo lỗi nếu thư mục `data` đã có.

## Phần 1 – Thu thập dữ liệu

```python
if os.path.exists(DUONG_DAN_CSV):
    df_raw = pd.read_csv(DUONG_DAN_CSV)
else:
    airlines = fetch_openml(data_id=1169, as_frame=True, parser="auto")
    df_raw = airlines.frame
    df_raw.to_csv(DUONG_DAN_CSV, index=False)
```
- Kỹ thuật **cache**: có file rồi thì đọc file (nhanh, không cần mạng), chưa có thì tải về rồi lưu.
- `fetch_openml(data_id=1169)`: hàm của scikit-learn tải dữ liệu từ OpenML theo ID (giống `fetch_ucirepo(id=...)` ở TH1–TH4).
- `as_frame=True`: trả về pandas DataFrame. `.frame` = bảng gồm cả đặc trưng và nhãn.
- `index=False`: không ghi cột chỉ số vào CSV.

```python
for c in cot_phan_loai_goc:
    df[c] = df[c].astype(str).str.strip()
for c in cot_so_goc:
    df[c] = pd.to_numeric(df[c].astype(str), errors="coerce")
```
- Dữ liệu OpenML có thể ở kiểu `category` (ví dụ `Delay` là `'0'`/`'1'` dạng chữ). Ta chuẩn hóa:
  - Cột phân loại → chuỗi, `.str.strip()` bỏ khoảng trắng thừa.
  - Cột số → `astype(str)` trước (đổi category về chữ) rồi `pd.to_numeric(..., errors="coerce")`: chữ nào không đổi được thành số sẽ thành `NaN` thay vì báo lỗi (xử lý ở Phần 3).

## Phần 2 – EDA

**2.1:** `df.describe().T` (thống kê mô tả, `.T` xoay bảng cho dễ đọc), `df.isnull().sum()` (đếm thiếu mỗi cột), `df.duplicated().sum()` (đếm dòng trùng). `display(...)` hiển thị bảng đẹp trong Jupyter.

**2.2:** `value_counts(normalize=True)` → tỷ lệ mỗi lớp. `sns.countplot` vẽ cột số lượng.

**2.3 – số giá trị phân loại:**
```python
(df["AirportFrom"] + "_" + df["AirportTo"]).nunique()
```
- Ghép hai cột chuỗi thành "tuyến bay", `nunique()` đếm số giá trị khác nhau.
- `value_counts()` đếm số chuyến mỗi sân bay; `(dem_san_bay < 100).sum()` đếm số sân bay ít chuyến (True được tính là 1).

**2.4 – tỷ lệ trễ theo nhóm:**
```python
df.groupby("Airline")["Delay"].mean()
```
- Vì `Delay` là 0/1 nên **trung bình = tỷ lệ trễ**. Mẹo này dùng xuyên suốt dự án.

**2.5 – theo giờ:**
```python
gio = df["Time"] // 60
ax2 = ax1.twinx()
```
- `//` là chia lấy phần nguyên: 615 phút // 60 = 10 giờ.
- `twinx()` tạo trục y thứ hai cùng trục x để vẽ chung tỷ lệ trễ (0–1) và số chuyến (hàng nghìn).

**2.8 – kiểm tra thứ tự và tạo `ngay_thu`:**
```python
doi_ngay = df["DayOfWeek"] != df["DayOfWeek"].shift()
df["ngay_thu"] = doi_ngay.cumsum()
```
- `shift()` dịch cột xuống 1 dòng → so sánh mỗi dòng với dòng **trước** nó.
- `doi_ngay` là True ở dòng đầu tiên của mỗi ngày mới (dòng 0 cũng True vì so với NaN).
- `cumsum()` cộng dồn True (=1): `[T,F,F,T,F,T] → [1,1,1,2,2,3]` → đúng số thứ tự ngày.

```python
tang_dan = df.groupby("ngay_thu")["Time"].apply(lambda s: s.is_monotonic_increasing)
```
- Trong mỗi ngày, kiểm tra `Time` có không giảm không. `.mean()` của dãy True/False = tỷ lệ ngày thỏa mãn. Bằng 1.0 → dữ liệu đúng là sắp theo thời gian.

## Phần 3 – Làm sạch

```python
df = df.dropna(subset=[...])
df = df[(df["Length"] > 0) & (df["Time"].between(0, 1439))]
df = df.drop_duplicates()
df = df.reset_index(drop=True)
```
- `dropna(subset=...)`: chỉ bỏ dòng thiếu ở các cột liệt kê.
- Lọc bằng điều kiện logic; `&` = "và" (mỗi điều kiện phải đặt trong ngoặc). `between(0, 1439)`: 1439 = 23h59.
- `reset_index(drop=True)`: đánh lại chỉ số 0, 1, 2… sau khi lọc (quan trọng vì `TimeSeriesSplit` dùng vị trí dòng).
- **Không** làm sạch bằng cách xáo trộn hay sắp xếp lại → giữ nguyên thứ tự thời gian.

## Phần 4 – Tạo đặc trưng

Hàm `tao_dac_trung(d)`:
```python
d = d.copy()
```
- Làm việc trên bản sao để không sửa dữ liệu gốc ngoài ý muốn.

```python
d["gio_sin"] = np.sin(2 * np.pi * d["gio_di"] / 24)
```
- Công thức mã hóa tuần hoàn ở mục 2.5.

```python
d["cuoi_tuan"] = d["DayOfWeek"].isin([6, 7]).astype(int)
```
- `isin` trả về True/False, `astype(int)` → 1/0.

```python
d["buoi"] = pd.cut(d["gio_di"], bins=[-1, 5, 11, 17, 23],
                   labels=["Sang_som", "Sang", "Chieu", "Toi"]).astype(str)
```
- `pd.cut` chia theo các mốc: (-1, 5] → Sáng sớm (0–5h), (5, 11] → Sáng, … Mốc đầu là -1 để giờ 0 được tính.
- `.astype(str)` đổi kiểu `category` sang chuỗi để `OneHotEncoder`/`OrdinalEncoder` xử lý đồng nhất.

```python
d["gio_den"] = ((d["Time"] + d["Length"]) // 60) % 24
```
- Giờ hạ cánh dự kiến; `% 24` để 25h thành 1h (bay qua nửa đêm).

```python
d["tuyen"] = d["AirportFrom"] + "_" + d["AirportTo"]
```
- Đặc trưng **tương tác** giữa sân bay đi và đến.

**Vì sao viết thành hàm?** Phần Demo phải tạo đặc trưng **giống hệt** cho chuyến bay mới. Viết hàm một lần, dùng hai nơi → không sai lệch.

## Phần 5 – Chia dữ liệu theo thời gian

```python
NGAY_CAT = int(round(so_ngay * 0.8))
train_df = df[df["ngay_thu"] <= NGAY_CAT].copy()
test_df  = df[df["ngay_thu"] >  NGAY_CAT].copy()
```
- Cắt theo **ngày**, không cắt giữa ngày. Ví dụ 28 ngày → train ngày 1–22, test 23–28.

**Mã hóa tần suất:**
```python
def hoc_tan_suat(train, cac_cot):
    return {c: train[c].value_counts() for c in cac_cot}
```
- Dict comprehension: với mỗi cột, lưu một Series "giá trị → số lần xuất hiện" **chỉ tính trên train**.

```python
d["ts_" + c] = d[c].map(bang).fillna(0).astype(float)
```
- `map(bang)`: tra mỗi giá trị trong bảng đếm. Giá trị không có trong train → NaN → `fillna(0)`.

**Danh sách cột:**
- `COT_SO`: cột số (sẽ chuẩn hóa với Logistic, giữ nguyên với GBT).
- `COT_PHAN_LOAI`: cột chuỗi (sẽ one-hot hoặc ordinal).
- Không đưa `ngay_thu` vào mô hình: nó chỉ là "số thứ tự ngày", ở test luôn lớn hơn mọi giá trị train → mô hình không học được gì có ý nghĩa và dễ ngoại suy sai.

## Phần 6 – Mô hình phân loại

**6.1 – Pipeline Logistic Regression:**
```python
tien_xu_ly_tuyen_tinh = ColumnTransformer([
    ("so", StandardScaler(), COT_SO),
    ("phan_loai", OneHotEncoder(min_frequency=200, handle_unknown="infrequent_if_exist"), COT_PHAN_LOAI),
])
mo_hinh_logreg = Pipeline([
    ("tien_xu_ly", tien_xu_ly_tuyen_tinh),
    ("clf", LogisticRegression(max_iter=1000)),
])
```
- Mỗi bước trong `ColumnTransformer` là bộ 3: `(tên, bộ biến đổi, danh sách cột)`.
- `max_iter=1000`: cho thuật toán tối ưu đủ vòng lặp để hội tụ (dữ liệu lớn, nhiều cột).

**Pipeline GBT:**
```python
("so", "passthrough", COT_SO)
("phan_loai", OrdinalEncoder(handle_unknown="use_encoded_value", unknown_value=-1), COT_PHAN_LOAI)
```
- `"passthrough"`: giữ nguyên cột số (cây không cần chuẩn hóa – TH4 câu 2a).

**6.2 – Cross-validation theo thời gian:**
```python
ts_cv = TimeSeriesSplit(n_splits=3)
DO_DO = ["precision", "recall", "f1", "roc_auc", "average_precision"]
```
- `average_precision` là tên scikit-learn dùng cho **PR-AUC**.

```python
for i, (tr, va) in enumerate(ts_cv.split(X_train), start=1):
```
- `split` trả về **vị trí dòng** của train và val mỗi fold. Ta in khoảng `ngay_thu` để **tự kiểm chứng** val luôn sau train (TH3 – TODO 10). Ranh giới fold có thể nằm giữa một ngày – không sao vì vẫn đúng thứ tự thời gian.

```python
r = cross_validate(mh, X_train, y_train, cv=ts_cv, scoring=DO_DO, n_jobs=1)
dong[m] = f"{r['test_' + m].mean():.3f} ± {r['test_' + m].std():.3f}"
pr_auc_cv[ten] = r["test_average_precision"].mean()
```
- `cross_validate` trả dict có khóa `test_precision`, `test_f1`, … mỗi khóa là mảng điểm của các fold.
- Báo cáo dạng **trung bình ± độ lệch chuẩn** (TH3, TH4).
- `pr_auc_cv` lưu dạng số để so sánh chọn mô hình sau.

**6.3 – GridSearchCV:**
```python
luoi_tham_so = {"clf__learning_rate": [0.05, 0.1], "clf__max_leaf_nodes": [31, 63], "clf__max_iter": [200]}
```
- Tiền tố `clf__` (2 dấu gạch dưới) = tham số của bước tên `"clf"` trong Pipeline (TH4 Bài 7).

```python
if pr_auc_cv["Logistic Regression"] > grid.best_score_:
    TEN_TOT_NHAT, mo_hinh_tot_nhat = "Logistic Regression", mo_hinh_logreg
else:
    TEN_TOT_NHAT, mo_hinh_tot_nhat = "GBT đã tinh chỉnh", grid.best_estimator_
```
- Chọn mô hình cuối **dựa vào CV** (chỉ dùng train). Gán hai biến cùng lúc bằng tuple.

**6.4 – Chọn ngưỡng:**
```python
NGAY_CAT_VAL = int(round(NGAY_CAT * 0.9))
la_val = train_df["ngay_thu"] > NGAY_CAT_VAL
mh_tam = clone(mo_hinh_tot_nhat)
mh_tam.fit(X_train[~la_val], y_train[~la_val])
xs_val = mh_tam.predict_proba(X_train[la_val])[:, 1]
```
- `la_val`: True cho các dòng thuộc 10% ngày cuối của train. `~` = phủ định (lấy phần còn lại).
- `clone`: tạo bản sao **chưa huấn luyện** cùng cấu hình (TH4 gợi ý 4.1) để không làm hỏng mô hình chính.
- `predict_proba(...)[:, 1]`: cột thứ 2 = xác suất lớp 1 (trễ).

```python
precision, recall, nguong = precision_recall_curve(y_train[la_val], xs_val)
f1_cac_nguong = 2 * precision * recall / (precision + recall + 1e-12)
vi_tri = np.argmax(f1_cac_nguong[:-1])
NGUONG_TOT = float(nguong[vi_tri])
```
- `precision_recall_curve` trả về Precision, Recall ở **mọi ngưỡng có thể**. Mảng precision/recall dài hơn mảng ngưỡng 1 phần tử → bỏ phần tử cuối (`[:-1]`).
- `+ 1e-12` tránh chia cho 0. `np.argmax` = vị trí F1 lớn nhất.

## Phần 7 – Đánh giá phân loại

```python
def danh_gia_phan_loai(y_that, xac_suat, nguong=0.5):
    y_du_doan = (xac_suat >= nguong).astype(int)
    return {..., "ROC-AUC": roc_auc_score(y_that, xac_suat),
            "PR-AUC": average_precision_score(y_that, xac_suat)}
```
- Precision/Recall/F1 dùng **nhãn** (sau ngưỡng); ROC-AUC/PR-AUC dùng **xác suất**.
- Baseline được đánh giá bằng `np.zeros(...)` (xác suất trễ luôn = 0 ↔ luôn đoán đúng giờ) → ROC-AUC = 0.5, Recall = 0.

```python
ConfusionMatrixDisplay.from_predictions(y_test, y_du_doan, display_labels=[...], values_format="d")
```
- Vẽ ma trận nhầm lẫn; `values_format="d"` hiện số nguyên thay vì dạng khoa học.

**Đường ROC & PR:** `roc_curve` → (FPR, TPR); `precision_recall_curve` → (P, R). Đường chéo đỏ ở ROC = đoán ngẫu nhiên; đường ngang ở PR = tỷ lệ lớp dương.

**Phân tích lỗi:**
```python
phan_tich["dung"] = (phan_tich["du_doan"] == phan_tich["Delay"]).astype(int)
phan_tich.groupby("gio_di")["dung"].mean()
f1_hang = phan_tich.groupby("Airline").apply(lambda g: f1_score(g["Delay"], g["du_doan"], zero_division=0))
```
- Độ chính xác theo giờ, F1 theo hãng → tìm **chỗ mô hình yếu** (TH3 mục 8.3). `zero_division=0` tránh cảnh báo khi một hãng không có dự đoán dương.

## Phần 8 – Dự báo

**8.1 – Tạo chuỗi:**
```python
ts = (df[df["gio_di"].between(GIO_BAT_DAU, GIO_KET_THUC)]
      .groupby(["ngay_thu", "gio_di"])
      .agg(ty_le_tre=("Delay", "mean"), so_chuyen=("Delay", "size"),
           do_dai_tb=("Length", "mean"), thu=("DayOfWeek", "first")))
```
- *Named aggregation*: `tên_cột_mới=("cột_gốc", "hàm")`. `size` = đếm số dòng, `first` = lấy giá trị đầu.

```python
day_du = pd.MultiIndex.from_product([range(1, so_ngay + 1), range(GIO_BAT_DAU, GIO_KET_THUC + 1)])
ts = ts.reindex(day_du)
ts = ts.ffill().reset_index()
```
- Tạo **đủ mọi tổ hợp** (ngày, giờ). `reindex` thêm dòng NaN cho khung giờ không có chuyến nào → chuỗi **đều đặn** (TH3 mục 5.1 – `asfreq`).
- `ffill()` điền tiến – chỉ dùng quá khứ, an toàn (TH3 mục 5.2).

```python
plot_acf(ts["ty_le_tre"], lags=CHU_KY * 3)
```
- Vẽ ACF 48 lag để thấy đỉnh ở 16, 32 (chu kỳ ngày). (TH3 TODO 5)

**8.2 – Đặc trưng:**
```python
dt["lag_16"] = y_ts.shift(CHU_KY)
dt["tb_truot_3"] = y_ts.shift(1).rolling(3).mean()
dt = dt.dropna().reset_index(drop=True)
```
- `shift(k)`: lấy giá trị k bước trước. Các dòng đầu không đủ quá khứ → NaN → bỏ và **in số dòng bị loại** (TH3 yêu cầu).
- Chia train/test dùng **cùng `NGAY_CAT`** với bài toán phân loại → nhất quán.

**8.3 – Metric:** hàm `mape` tự viết theo công thức; `danh_gia_du_bao` trả dict 4 metric.

**8.4 – Mô hình và CV:**
```python
ts_cv_ts = TimeSeriesSplit(n_splits=4, test_size=CHU_KY * 2, gap=1)
```
- Mỗi fold kiểm định 2 ngày (32 bước); `gap=1` bỏ 1 bước giữa train và val.

```python
scoring=["neg_mean_absolute_error", "neg_root_mean_squared_error", "neg_mean_absolute_percentage_error"]
-r["test_neg_mean_absolute_error"].mean()
```
- scikit-learn quy ước "điểm càng cao càng tốt" nên các sai số được trả về dạng **âm** → nhân −1 (TH3 mục 7.2).

```python
"Persistence (y[t-1])": danh_gia_du_bao(y_te_ts, te_ts["lag_1"]),
"Seasonal naive (y[t-16])": danh_gia_du_bao(y_te_ts, te_ts["lag_16"]),
```
- Baseline không cần huấn luyện: dự báo chính là cột lag tương ứng.

```python
bang_ts["MASE"] = bang_ts["MAE"] / bang_ts.loc["Persistence (y[t-1])", "MAE"]
```
- MASE tính so với Persistence trên cùng tập test.

**8.5 – Trực quan:**
```python
ten_tot = bang_ts.drop(index=[...baseline...])["MAE"].idxmin()
```
- `idxmin()` trả về **tên dòng** có MAE nhỏ nhất.
- Biểu đồ phần dư tô đỏ (dự báo thấp hơn thực tế) / xanh (cao hơn); `phan_du.mean()` ≈ 0 → không thiên lệch (TH3 mục 8.3).

## Phần 9 – Spark vs đơn máy

**9.1 – Đo RAM:**
```python
def ram_hien_tai_MB():
    p = psutil.Process(os.getpid())
    tong = p.memory_info().rss
    for con in p.children(recursive=True):
        try:
            tong += con.memory_info().rss
        except psutil.NoSuchProcess:
            pass
    return tong / 1024 ** 2
```
- `os.getpid()`: mã tiến trình hiện tại (kernel Jupyter). `rss` = RAM thực đang dùng (byte).
- `children(recursive=True)`: mọi tiến trình con (gồm JVM của Spark). `try/except` phòng trường hợp tiến trình con vừa kết thúc.
- Chia `1024**2` đổi byte → MB.

```python
def do_hieu_nang(ham):
    ...
    def theo_doi():
        while dang_chay[0]:
            dinh[0] = max(dinh[0], ram_hien_tai_MB())
            time.sleep(0.1)
    luong = threading.Thread(target=theo_doi); luong.start()
    t0 = time.perf_counter()
    ket_qua = ham()
    thoi_gian = time.perf_counter() - t0
    dang_chay[0] = False; luong.join()
    return ket_qua, thoi_gian, dinh[0] - ram_dau
```
- Hàm nhận **một hàm khác** làm tham số và chạy nó; ta truyền vào bằng `lambda: thong_ke_pandas(duong_dan)` (hàm không tham số bọc lời gọi).
- Luồng phụ `theo_doi` chạy **song song** với `ham()`, cứ 0,1 giây cập nhật RAM lớn nhất.
- Dùng list `[True]`, `[ram_dau]` thay vì biến thường để hàm con **sửa được** giá trị của hàm cha.
- `luong.join()`: đợi luồng phụ dừng hẳn.
- Trả về **RAM đỉnh tăng thêm** = đỉnh − RAM lúc bắt đầu.

**9.2 – Dữ liệu ×1, ×2, ×4:** `pd.concat([goc] * k)` nối k bản sao → mô phỏng dữ liệu lớn gấp k lần.

**9.3 – Khởi động Spark:**
```python
spark = (SparkSession.builder.appName("DuBaoChuyenBayTre").master("local[*]")
         .config("spark.driver.memory", "4g")
         .config("spark.sql.shuffle.partitions", "8")
         .getOrCreate())
```
- `shuffle.partitions`: số partition sau `groupBy` (mặc định 200 – quá nhiều cho máy cá nhân, gây chậm).

**9.4 – Thí nghiệm 1:** hai hàm làm cùng việc.
```python
d = spark.read.csv(duong_dan, header=True, inferSchema=True)
d = d.filter(F.col("Length") > 0)
d.groupBy("Airline").agg(F.mean("Delay").alias("mean"), F.count("*").alias("size")).toPandas()
```
- `inferSchema=True`: Spark tự đoán kiểu cột. `F.col("Length")` tham chiếu cột. `.alias()` đặt tên cột kết quả.
- `toPandas()` là **action** → lúc này Spark mới thật sự đọc file và tính.
- Chạy "khởi động" một lần trước khi đo vì lần đầu JVM nạp thư viện rất chậm → đo cho công bằng.

**9.5 – Thí nghiệm 2:**
```python
cac_buoc = [StringIndexer(inputCol=c, outputCol=c + "_idx", handleInvalid="keep") for c in COT_PL_SPARK]
cac_buoc.append(VectorAssembler(inputCols=..., outputCol="features"))
cac_buoc.append(GBTClassifier(featuresCol="features", labelCol="Delay", maxIter=50, maxDepth=5, maxBins=400, seed=RANDOM_STATE))
mh = SparkPipeline(stages=cac_buoc).fit(tr)
```
- `handleInvalid="keep"`: giá trị mới ở test được gán một chỉ số riêng (giống `unknown_value=-1`).
- `maxIter=50, maxDepth=5`: 50 cây, độ sâu 5 – khớp với sklearn `max_iter=50, max_depth=5, early_stopping=False` để so sánh công bằng.
- `BinaryClassificationEvaluator(...).evaluate(du_doan)`: tính ROC-AUC từ cột xác suất Spark tạo ra.
- `spark.stop()` ở cuối giải phóng JVM.

## Phần 10 – Demo

```python
goi_mo_hinh = {"mo_hinh": mo_hinh_tot_nhat, "nguong": NGUONG_TOT,
               "bang_tan_suat": bang_tan_suat, "cot_dau_vao": COT_DAU_VAO}
joblib.dump(goi_mo_hinh, "mo_hinh_du_bao_tre.joblib")
```
- Lưu **mọi thứ cần để dự đoán** vào một file: mô hình (đã gồm cả tiền xử lý vì là Pipeline), ngưỡng, bảng tần suất, danh sách cột. Ứng dụng khác chỉ cần `joblib.load(...)`.

```python
def du_doan_chuyen_bay(hang_bay, so_hieu, san_bay_di, san_bay_den, thu, gio, phut, thoi_luong_phut, goi=goi_mo_hinh):
    chuyen_bay = pd.DataFrame([{...}])
    chuyen_bay = tao_dac_trung(chuyen_bay)
    chuyen_bay = ap_dung_tan_suat(chuyen_bay, goi["bang_tan_suat"])
    xac_suat = goi["mo_hinh"].predict_proba(chuyen_bay[goi["cot_dau_vao"]])[0, 1]
```
- Tạo DataFrame **1 dòng** từ dữ liệu người dùng nhập, đi qua **đúng các bước** như lúc huấn luyện → dự đoán. `[0, 1]` = dòng đầu, xác suất lớp 1.
- `Time = gio * 60 + phut` đổi giờ:phút về phút từ 0h như dữ liệu gốc.

**Widget:** `widgets.interact_manual` tự tạo ô chọn/thanh trượt cho từng tham số và nút "Run"; `widgets.fixed(...)` giữ cố định tham số `goi`.

## Phần 11 – Tổng kết
In lại mọi bảng kết quả để chép vào báo cáo; phần kết luận và hạn chế để em điền theo số liệu thực tế.

---

# TẦNG 4. TỰ LÀM MỘT DỰ ÁN TƯƠNG TỰ

## 4.1. Checklist các bước (áp dụng cho bộ dữ liệu bất kỳ)

1. **Hiểu bài toán:** mục tiêu là nhãn (phân loại) hay số (hồi quy/dự báo)? Dữ liệu có thứ tự thời gian không?
2. **Thu thập:** tải bằng thư viện (`fetch_openml`, `ucimlrepo`), lưu CSV làm cache.
3. **Ép kiểu** đúng: cột phân loại → chuỗi, cột số → số.
4. **EDA:** kích thước, thiếu, trùng, phân bố nhãn, số giá trị phân loại, tỷ lệ mục tiêu theo từng nhóm, histogram, tương quan. Mỗi biểu đồ viết 2–3 câu nhận xét.
5. **Làm sạch:** bỏ/điền thiếu, bỏ giá trị vô lý, bỏ trùng. Ghi lại số dòng bị loại.
6. **Tạo đặc trưng** không rò rỉ (chỉ dùng thông tin của chính dòng đó) → viết thành hàm.
7. **Chia dữ liệu:** có thời gian → chia theo thời gian; không → `train_test_split(stratify=y)`.
8. **Biến đổi học từ dữ liệu** (scaler, encoder, tần suất) → chỉ học trên train, ưu tiên đặt trong `Pipeline`.
9. **Baseline trước**, mô hình sau. Ít nhất 2 mô hình.
10. **CV** đúng loại (`TimeSeriesSplit` / `StratifiedKFold`), nhiều metric, báo cáo mean ± std.
11. **Tinh chỉnh** bằng `GridSearchCV` với cùng loại CV.
12. **Đánh giá test một lần**, phân tích lỗi.
13. **Demo:** lưu mô hình, viết hàm dự đoán dùng lại hàm tạo đặc trưng.
14. **Báo cáo:** bảng so sánh, biểu đồ chính, kết luận, hạn chế.

## 4.2. Lỗi thường gặp

| Lỗi | Hậu quả | Cách tránh |
|---|---|---|
| Xáo trộn dữ liệu có thời gian | Điểm số ảo | `TimeSeriesSplit`, cắt theo ngày |
| `fit` scaler/encoder trên toàn bộ dữ liệu | Rò rỉ | `Pipeline` |
| Chọn ngưỡng/mô hình theo tập test | Test mất khách quan | Dùng validation/CV |
| Chỉ báo cáo accuracy | Nhận định sai (baseline cũng ~56%) | Báo cáo P, R, F1, ROC/PR-AUC |
| One-hot toàn bộ biến nhiều giá trị | Hàng nghìn cột, chậm, overfit | `min_frequency`, mã hóa tần suất |
| `rolling` không `shift(1)` | Nhìn trộm giá trị cần dự báo | Luôn `shift(1).rolling(...)` |
| MAPE khi y ≈ 0 | MAPE "nổ số" | Bỏ khung giờ y nhỏ hoặc dùng MAE/MASE |
| Spark GBT báo lỗi `maxBins` | Không huấn luyện được | `maxBins` ≥ số giá trị phân loại lớn nhất |
| Spark không khởi động | Thiếu Java hoặc sai phiên bản | Cài Java 17+, hoặc dùng Google Colab |
| Kết luận "Spark luôn nhanh hơn" | Sai bản chất | Spark có chi phí khởi động; lợi thế khi dữ liệu rất lớn |

## 4.3. Gợi ý mở rộng (lấy điểm cộng)

1. Thêm **Random Forest** cho bài toán phân loại và so sánh.
2. **Target encoding** (tỷ lệ trễ trung bình của từng sân bay) – nhưng phải tính **trong từng fold** để không rò rỉ.
3. Dự báo **nhiều bước** (H = 16: dự báo cả ngày mai) theo chiến lược Direct/Recursive (TH5 bài 7.3).
4. Dự báo **khoảng** bằng `HistGradientBoostingRegressor(loss="quantile")` (TH3 bài mở rộng 5).
5. Thí nghiệm Spark với dữ liệu ×8, ×16 để thấy điểm Spark bắt đầu cạnh tranh; thử `spark.read.parquet` thay CSV.
6. Làm dashboard nhỏ bằng Streamlit dùng file `mo_hinh_du_bao_tre.joblib`.

## 4.4. Câu hỏi tự kiểm tra (nên trả lời trong báo cáo)

1. Vì sao không thể dùng `train_test_split(shuffle=True)` cho bộ dữ liệu này?
2. Cột `ngay_thu` được tạo như thế nào? Nếu dữ liệu không được sắp theo thời gian thì sao?
3. `min_frequency=200` làm gì? Vì sao cần `handle_unknown`?
4. Vì sao mô hình cây dùng được `OrdinalEncoder` còn Logistic Regression thì không nên?
5. Vì sao Baseline có accuracy ~56% nhưng F1 = 0?
6. Hạ ngưỡng từ 0.5 xuống 0.3 thì Precision, Recall, F1 thay đổi thế nào? Vì sao ROC-AUC không đổi?
7. Vì sao phải `shift(1)` trước `rolling` trong bài toán dự báo?
8. Vì sao được dùng `so_chuyen` của giờ `t` để dự báo tỷ lệ trễ của chính giờ `t`?
9. MASE < 1 nghĩa là gì?
10. Trong thí nghiệm của em, Spark chậm hơn hay nhanh hơn pandas? Khi nào Spark sẽ có lợi?
11. Vì sao cần `maxBins=400` trong `GBTClassifier`?

---

*Nguồn dữ liệu: OpenML – Airlines (ID 1169), https://www.openml.org/search?type=data&id=1169. Tài liệu tham khảo: các bài thực hành BDA TH1–TH5; scikit-learn documentation; Apache Spark MLlib documentation; Hyndman & Athanasopoulos, Forecasting: Principles and Practice.*
