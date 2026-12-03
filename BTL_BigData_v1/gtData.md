# GIẢI THÍCH DỮ LIỆU: CHUYẾN BAY BỊ TRỄ

Tài liệu này giúp bạn mở file dữ liệu ra và **hiểu từng con số đang nói gì**. Không cần biết lập trình.

- [1. Dữ liệu này nói về cái gì](#1-dữ-liệu-này-nói-về-cái-gì)
- [2. Đọc thử một dòng](#2-đọc-thử-một-dòng)
- [3. Giải thích từng cột](#3-giải-thích-từng-cột)
- [4. Bảng tra mã hãng bay](#4-bảng-tra-mã-hãng-bay)
- [5. Bảng tra mã sân bay](#5-bảng-tra-mã-sân-bay)
- [6. Dữ liệu còn thiếu sót gì](#6-dữ-liệu-còn-thiếu-sót-gì)
- [7. Các bước để máy học được](#7-các-bước-để-máy-học-được)
- [8. Tự kiểm tra](#8-tự-kiểm-tra)

---

## 1. Dữ liệu này nói về cái gì

Đây là danh sách **539.383 chuyến bay nội địa Mỹ** trong **31 ngày** liên tiếp. Mỗi dòng là một chuyến bay, kèm thông tin chuyến đó **có bị trễ hay không**.

| | |
|---|---|
| Tên bộ dữ liệu | Airlines, trang OpenML, mã số 1169 |
| Số dòng | 539.383 (mỗi dòng = 1 chuyến bay) |
| Số cột | 8 (7 cột thông tin + 1 cột đáp án) |
| Số hãng bay | 18 |
| Số sân bay | 293 |
| Tỷ lệ chuyến bị trễ | 44,5% |

**Mục đích:** cho máy xem các chuyến cũ để nó học cách trả lời câu hỏi *"chuyến bay này có bị trễ không?"*

---

## 2. Đọc thử một dòng

Mở file CSV, bạn sẽ thấy như sau. Dòng đầu là tên cột, các dòng sau là dữ liệu, dấu phẩy ngăn các cột:

```text
Airline,Flight,AirportFrom,AirportTo,DayOfWeek,Time,Length,Delay
CO,269,SFO,IAH,3,15,205,1
```

Dòng thứ hai được giải mã như sau:

```text
 CO       269      SFO       IAH       3        15       205        1
 │         │        │         │        │         │         │         │
 hãng    chuyến   đi từ     đến      thứ Tư   0 giờ 15   bay 205   BỊ TRỄ
 Conti-  số 269   San       Houston           phút       phút
 nental           Francisco                              (3h25)
```

> **Đọc thành câu:** Chuyến số 269 của hãng Continental, bay từ San Francisco đến Houston vào thứ Tư, cất cánh lúc 0h15, bay 3 giờ 25 phút, và **bị trễ**.

Thêm vài dòng có thật để bạn quen mắt:

| Dữ liệu thô | Đọc là |
|---|---|
| `AS,108,ANC,SEA,3,30,202,0` | Alaska Airlines 108, Anchorage → Seattle, thứ Tư, 0h30, bay 202 phút, **đúng giờ** |
| `WN,634,BWI,SDF,1,1100,110,1` | Southwest 634, Baltimore → Louisville, thứ Hai, 18h20, bay 110 phút, **bị trễ** |
| `WN,317,BNA,PHL,4,1155,125,0` | Southwest 317, Nashville → Philadelphia, thứ Năm, 19h15, bay 125 phút, **đúng giờ** |

---

## 3. Giải thích từng cột

| Cột | Nghĩa | Ví dụ | Giá trị có thể có |
|---|---|:-:|---|
| `Airline` | Hãng bay (viết tắt) | `CO` | 18 mã |
| `Flight` | Số hiệu chuyến bay | `269` | 1 đến 7814 |
| `AirportFrom` | Sân bay **đi** (viết tắt) | `SFO` | 293 mã |
| `AirportTo` | Sân bay **đến** (viết tắt) | `IAH` | 293 mã |
| `DayOfWeek` | Thứ trong tuần | `3` | 1 đến 7 |
| `Time` | Giờ cất cánh theo lịch, **tính bằng phút** | `15` | 10 đến 1439 |
| `Length` | Thời gian bay, tính bằng phút | `205` | 0 đến 655 |
| `Delay` | **Đáp án:** có trễ không | `1` | 0 hoặc 1 |

### 3.1. Airline: hãng bay

Mã 2 ký tự của hãng, ví dụ `AA` là American Airlines. Tra đủ 18 hãng ở [mục 4](#4-bảng-tra-mã-hãng-bay).

**Có ích cho việc đoán trễ không?** Rất có ích. Hãng `WN` trễ 69,8%, còn hãng `YV` chỉ 24,3%.

![Tỷ lệ trễ theo hãng bay và theo thứ trong tuần](hinh/hinh_15_0.png)

### 3.2. Flight: số hiệu chuyến bay

Số này là **tên gọi**, giống số nhà hay số xe buýt. Nó không phải số lượng.

> Chuyến 2400 **không** "lớn gấp đôi" chuyến 1200. Cộng trừ hay so sánh lớn nhỏ các số này đều vô nghĩa.

### 3.3. AirportFrom và AirportTo: sân bay đi và đến

Mã 3 chữ cái. Nhiều mã lấy từ tên thành phố: `ATL` là Atlanta, `DEN` là Denver. Cũng có mã khó đoán: `ORD` là Chicago. Tra các sân bay lớn ở [mục 5](#5-bảng-tra-mã-sân-bay).

Ghép hai cột lại thành **tuyến bay**: `SFO` → `IAH`. Cả bộ dữ liệu có 4.190 tuyến.

### 3.4. DayOfWeek: thứ trong tuần

Cột này **rất dễ đọc nhầm**, vì số lệch 1 so với cách gọi của người Việt:

| Số trong file | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| Nghĩa là | Thứ Hai | Thứ Ba | **Thứ Tư** | Thứ Năm | Thứ Sáu | Thứ Bảy | Chủ Nhật |

### 3.5. Time: giờ cất cánh

Đây là cột khó hiểu nhất. Nó **không ghi giờ** mà ghi **số phút tính từ nửa đêm**.

**Cách đổi:** chia cho 60. Phần nguyên là giờ, phần dư là phút.

```text
 615 phút  =  10 × 60 + 15  ──►  10h15
```

| `Time` | Phép tính | Giờ thật |
|:-:|---|:-:|
| 15 | 0 × 60 + 15 | 0h15 |
| 360 | 6 × 60 + 0 | 6h00 |
| 615 | 10 × 60 + 15 | 10h15 |
| 1100 | 18 × 60 + 20 | 18h20 |
| 1439 | 23 × 60 + 59 | 23h59 |

**Có ích không?** Rất có ích. Bay lúc 5h sáng chỉ trễ 23,4%, bay lúc 20h trễ 54,2%:

![Tỷ lệ trễ theo giờ cất cánh](hinh/hinh_17_0.png)

*Đường đỏ là tỷ lệ trễ, vùng xám là số chuyến bay.*

### 3.6. Length: thời gian bay

Chuyến bay kéo dài bao nhiêu phút. `205` là 3 giờ 25 phút.

- Ngắn nhất (hợp lệ): 23 phút, từ Idaho Falls đến Salt Lake City.
- Dài nhất: 655 phút, từ Newark đến Honolulu (Hawaii).
- Có 4 chuyến ghi **0 phút**. Đây là lỗi, xem mục 6.

### 3.7. Delay: đáp án

| Giá trị | Nghĩa |
|:-:|---|
| `0` | Đúng giờ |
| `1` | Bị trễ |

Đây là cột máy **phải học cách đoán**, gọi là **nhãn**. Bảy cột còn lại là manh mối để đoán, gọi là **đặc trưng**.

```text
 Airline, Flight, AirportFrom, AirportTo, DayOfWeek, Time, Length   ──►   Delay
 └───────────────────── 7 đặc trưng (manh mối) ─────────────────┘        nhãn (đáp án)
```

Hai nhóm khá cân bằng: 55,5% đúng giờ và 44,5% trễ.

---

## 4. Bảng tra mã hãng bay

Xếp theo tỷ lệ trễ, từ cao xuống thấp:

| Mã | Tên hãng | Số chuyến | Tỷ lệ trễ |
|:-:|---|--:|:-:|
| `WN` | Southwest Airlines | 94.097 | 69,8% |
| `CO` | Continental Airlines | 21.118 | 56,6% |
| `B6` | JetBlue Airways | 18.112 | 46,7% |
| `OO` | SkyWest Airlines | 50.254 | 45,3% |
| `DL` | Delta Air Lines | 60.940 | 45,0% |
| `F9` | Frontier Airlines | 6.456 | 44,9% |
| `EV` | Atlantic Southeast Airlines | 27.983 | 40,2% |
| `9E` | Pinnacle Airlines | 20.686 | 39,8% |
| `AA` | American Airlines | 45.656 | 38,8% |
| `XE` | ExpressJet Airlines | 31.126 | 37,9% |
| `MQ` | American Eagle Airlines | 36.605 | 34,8% |
| `AS` | Alaska Airlines | 11.471 | 33,9% |
| `US` | US Airways | 34.500 | 33,6% |
| `UA` | United Airlines | 27.619 | 32,4% |
| `HA` | Hawaiian Airlines | 5.578 | 32,0% |
| `FL` | AirTran Airways | 20.827 | 30,1% |
| `OH` | Comair | 12.630 | 27,7% |
| `YV` | Mesa Airlines | 13.725 | 24,3% |

File dữ liệu chỉ có mã. Tên hãng ở đây tra theo mã hàng không quốc tế (IATA). Một số hãng nay đã sáp nhập hoặc ngừng hoạt động.

---

## 5. Bảng tra mã sân bay

Đây là 30 sân bay có nhiều chuyến đi nhất. Mười sân bay đầu đã chiếm hơn một phần ba số chuyến.

| Mã | Thành phố | Mã | Thành phố | Mã | Thành phố |
|:-:|---|:-:|---|:-:|---|
| `ATL` | Atlanta | `CLT` | Charlotte | `PHL` | Philadelphia |
| `ORD` | Chicago (O'Hare) | `MCO` | Orlando | `MDW` | Chicago (Midway) |
| `DFW` | Dallas – Fort Worth | `SLC` | Salt Lake City | `DCA` | Washington (Reagan) |
| `DEN` | Denver | `MSP` | Minneapolis | `MIA` | Miami |
| `LAX` | Los Angeles | `EWR` | Newark | `IAD` | Washington (Dulles) |
| `IAH` | Houston | `JFK` | New York (JFK) | `MEM` | Memphis |
| `PHX` | Phoenix | `BOS` | Boston | `SAN` | San Diego |
| `DTW` | Detroit | `BWI` | Baltimore | `TPA` | Tampa |
| `LAS` | Las Vegas | `LGA` | New York (LaGuardia) | `FLL` | Fort Lauderdale |
| `SFO` | San Francisco | `SEA` | Seattle | `STL` | St. Louis |

Gặp mã lạ, hãy tìm trên Google: `ABE airport code`.

---

## 6. Dữ liệu còn thiếu sót gì

**Tin tốt:** không có ô trống nào, và không có chuyến nào có sân bay đi trùng sân bay đến.

### 6.1. Lỗi và điểm cần xử lý

| Vấn đề | Cụ thể | Cách xử lý |
|---|---|---|
| Thời gian bay bằng 0 | 4 chuyến có `Length = 0`, vô lý | Xóa 4 dòng |
| **Không có ngày tháng** | Chỉ biết thứ mấy, không biết ngày nào | Suy ra từ thứ tự dòng (bước 2, mục 7) |
| Trông như bị trùng | 216.618 dòng giống hệt dòng khác | **Không xóa**, xem giải thích bên dưới |
| Cột chữ | Máy không hiểu `SFO`, `WN` | Đổi thành số |
| Sân bay quá lệch | `ATL` có 34.449 chuyến đi, 68 sân bay có chưa tới 100 | Gộp các giá trị hiếm |

**Vì sao không xóa dòng trùng?** Cùng một chuyến bay lặp lại mỗi tuần. Vì thiếu cột ngày nên chúng trông giống nhau, nhưng thật ra là các chuyến khác nhau.

### 6.2. Thông tin không có trong dữ liệu

Dữ liệu chỉ có **lịch bay**. Nó thiếu những thứ thường gây ra trễ:

- Thời tiết ở sân bay đi và đến.
- Máy bay ở chuyến trước có đến muộn không.
- Sự cố kỹ thuật, thiếu phi hành đoàn, tắc nghẽn trên không.
- Trễ **bao nhiêu phút**. Ta chỉ biết có hoặc không, và dữ liệu không ghi rõ trễ từ mấy phút thì tính là "trễ".

**Ví dụ thật cho thấy hậu quả.** Chuyến `9E 3662` từ Cedar Rapids đến Minneapolis, cùng 17h00, cùng bay 75 phút, trong 5 thứ Tư liên tiếp:

| Thứ Tư tuần | Thông tin | `Delay` |
|:-:|---|:-:|
| 1 | `9E,3662,CID,MSP,3,1020,75` | **0** |
| 2 | `9E,3662,CID,MSP,3,1020,75` | **1** |
| 3 | `9E,3662,CID,MSP,3,1020,75` | **1** |
| 4 | `9E,3662,CID,MSP,3,1020,75` | **0** |
| 5 | `9E,3662,CID,MSP,3,1020,75` | **0** |

Bảy manh mối **giống hệt nhau** nhưng đáp án khác nhau. Không mô hình nào chỉ nhìn 7 cột này mà đoán đúng cả 5 lần. Vì vậy điểm của mô hình trong dự án chỉ ở mức trung bình khá (ROC-AUC khoảng 0,69), và đó **không phải do code sai**.

---

## 7. Các bước để máy học được

Máy chỉ biết tính toán với **số**, và số phải **có ý nghĩa**. Ta biến đổi dữ liệu qua 7 bước:

```text
 File CSV thô
     │
     ▼
 1. Xóa dòng sai ──► 2. Tạo cột ngày ──► 3. Tạo manh mối mới ──► 4. Chia học / thi
                                                                      │
     ┌────────────────────────────────────────────────────────────────┘
     ▼
 5. Đổi chữ thành số ──► 6. Đưa số về cùng thang đo ──► 7. Cho máy học
```

### Bước 1. Kiểm tra và xóa dòng sai

Xóa 4 chuyến bay 0 phút. Còn lại 539.379 dòng.

```python
df = df[df["Length"] > 0]
```

### Bước 2. Tạo cột ngày

Các dòng trong file được xếp theo thời gian. Mỗi khi `DayOfWeek` đổi số là sang ngày mới, nhờ đó ta đánh số được 31 ngày.

```text
 DayOfWeek:   3  3  3  4  4  5  5  5
 Ngày thứ:    1  1  1  2  2  3  3  3
```

```python
df["ngay_thu"] = (df["DayOfWeek"] != df["DayOfWeek"].shift()).cumsum()
```

Sau bước này mới được xóa dòng trùng. Nếu xóa trước, ta mất oan 40% dữ liệu.

### Bước 3. Tạo manh mối mới từ cột cũ

| Từ cột | Tạo ra | Ví dụ | Để làm gì |
|---|---|---|---|
| `Time` | Giờ đi | 15 → 0h | Dễ hiểu hơn số phút |
| `Time` | Buổi | 0h → sáng sớm | Chiều tối hay trễ hơn |
| `DayOfWeek` | Cuối tuần hay không | 3 → 0 (không) | Cuối tuần có thể khác ngày thường |
| `Time`, `Length` | Giờ đến | 15 + 205 = 220 phút → 3h | Biết lúc hạ cánh |
| Hai cột sân bay | Tuyến bay | `SFO_IAH` | Có tuyến hay trễ hơn |

### Bước 4. Chia phần học và phần thi

Giấu 6 ngày cuối làm đề thi, để biết máy học thật hay chỉ học thuộc.

```text
 [ ngày 1 ──────────────► 25 ] [ ngày 26 ──► 31 ]
        HỌC (431.915 chuyến)     THI (107.464 chuyến)
```

Phải chia **theo thời gian**, không trộn ngẫu nhiên, vì ngoài đời ta dùng quá khứ để đoán tương lai.

### Bước 5. Đổi chữ thành số

Có ba cách, dự án dùng cả ba:

| Cách | Làm thế nào | Ví dụ |
|---|---|---|
| One-hot | Mỗi giá trị thành một cột 0/1 | `CO` → cột "là CO" = 1, các cột khác = 0 |
| Đánh số | Mỗi giá trị một số | `9E` → 0, `AA` → 1, `AS` → 2 |
| Đếm tần suất | Thay bằng số chuyến trong phần học | `SFO` → 9454 |

### Bước 6. Đưa số về cùng thang đo

`Time` lên tới 1439 còn "cuối tuần" chỉ là 0 hoặc 1. Một số mô hình sẽ học khó khăn khi các cột chênh nhau như vậy. Ta đổi mỗi cột về dạng "cách trung bình bao xa":

$$z = \frac{x - \text{mean}}{\text{std}}$$

Ở đây mean là trung bình và std là độ lệch chuẩn. Ví dụ `Time` = 15 thành $(15 - 802) / 277 = -2.84$, nghĩa là sớm hơn nhiều so với trung bình.

Mô hình dạng cây không cần bước này.

### Bước 7. Cho máy học

Đưa các cột manh mối và cột `Delay` của phần học cho mô hình. Sau đó cho nó làm phần thi và chấm điểm.

### Một dòng dữ liệu trước và sau

| TRƯỚC: con người đọc | | SAU: máy đọc | |
|---|---|---|---|
| `Airline` | CO | Cột "là CO" | 1 |
| `AirportFrom` | SFO | Số chuyến đi từ SFO | 9454 |
| Tuyến | SFO → IAH | Số chuyến của tuyến | 184 |
| `DayOfWeek` | 3 | Cuối tuần | 0 |
| `Time` | 15 | Giờ đi | 0 |
| `Length` | 205 | Nhóm "dài" | 1 |
| `Delay` | 1 | Nhãn (đáp án, để riêng) | 1 |

*Bảng này hiện số trước bước 6 và chỉ nêu một số cột tiêu biểu.*

Muốn xem code đầy đủ của từng bước, đọc [GiaiThichCode.md](GiaiThichCode.md), từ Phần 3 đến Phần 6.

---

## 8. Tự kiểm tra

Thử đọc dòng này trước khi xem đáp án:

```text
DL,1768,LAX,MSP,3,30,220,0
```

<details>
<summary>Xem đáp án</summary>

Chuyến số 1768 của Delta Air Lines, bay từ Los Angeles đến Minneapolis vào thứ Tư, cất cánh lúc 0h30, bay 220 phút (3 giờ 40 phút), **đúng giờ**.

</details>
