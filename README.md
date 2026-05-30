# Multi-Dimensional Data Visualization

## 1. Giới thiệu

Dự án được thực hiện nhằm đáp ứng yêu cầu của bài tập môn trực quan hóa dữ liệu (Data Visualization). Mục tiêu là sử dụng các kỹ thuật trực quan hóa dữ liệu đa chiều để phân tích các bộ dữ liệu khí tượng và khí hậu thực tế, từ đó khám phá các xu hướng, mối quan hệ và đặc điểm của dữ liệu.

Các biểu đồ được xây dựng bằng Python với thư viện Pandas, Matplotlib và Seaborn.

---

## 2. Mục tiêu bài tập

Bài tập yêu cầu:

* Sử dụng dữ liệu thực tế từ các nguồn đáng tin cậy.
* Thực hiện tiền xử lý dữ liệu trước khi trực quan hóa.
* Tạo nhiều biểu đồ trực quan hóa dữ liệu đa chiều.
* Phân tích và đưa ra nhận xét khoa học dựa trên kết quả trực quan hóa.
* Lưu kết quả thành các hình ảnh để phục vụ báo cáo.

Dự án đáp ứng đầy đủ các yêu cầu trên thông qua bốn biểu đồ khác nhau.

---

## 3. Cấu trúc thư mục dự án

```text
multi-dimensional-data-visualization
│
├── data/
│   ├── weather_data.csv
│   ├── global_temp.csv
│   └── minnesota_weather.csv
│
├── output/
│   ├── weather_heatmap.png
│   ├── weather_scatter.png
│   ├── global_temp_heatmap.png
│   └── minnesota_precip_line.png
│
├── src/
│   └── create_visualizations.py
│
├── requirements.txt
└── README.md
```

### Ý nghĩa các thư mục

#### data/

Chứa các bộ dữ liệu gốc được sử dụng trong bài tập.

#### src/

Chứa mã nguồn Python thực hiện việc đọc dữ liệu, xử lý dữ liệu và tạo biểu đồ.

#### output/

Chứa các hình ảnh được sinh ra sau khi chạy chương trình.

#### requirements.txt

Liệt kê các thư viện cần thiết để chạy dự án.

#### README.md

Tài liệu mô tả dự án và giải thích kết quả.

---

## 4. Các bộ dữ liệu sử dụng

### 4.1 Weather Dataset

Nguồn:

* Rdatasets
* mosaicData package

Nội dung:

* Thành phố
* Nhiệt độ trung bình
* Độ ẩm
* Áp suất
* Tốc độ gió
* Lượng mưa

---

### 4.2 Global Temperature Dataset

Nguồn:

NASA Goddard Institute for Space Studies (GISS)

Nội dung:

* Dị thường nhiệt độ toàn cầu
* Giai đoạn từ năm 1880 đến 2025
* Dữ liệu theo từng tháng

---

### 4.3 Minnesota Weather Dataset

Nguồn:

* agridat package
* Rdatasets

Nội dung:

* Lượng mưa
* Địa điểm quan trắc
* Thời gian từ 1927 đến 1936

---

## 5. Thư viện sử dụng

```python
pandas
numpy
matplotlib
seaborn
```

### Chức năng

#### Pandas

Đọc và xử lý dữ liệu bảng.

#### NumPy

Tính toán số học và hỗ trợ xử lý dữ liệu.

#### Matplotlib

Vẽ biểu đồ cơ bản.

#### Seaborn

Tạo các biểu đồ trực quan hóa nâng cao.

---

## 6. Tiền xử lý dữ liệu

### 6.1 Weather Dataset

Các bước thực hiện:

1. Đọc dữ liệu từ file CSV.
2. Gom nhóm theo thành phố và tháng.
3. Tính nhiệt độ trung bình cho từng thành phố theo từng tháng.
4. Chuyển dữ liệu sang dạng ma trận bằng Pivot Table.
5. Sắp xếp các tháng theo đúng thứ tự thời gian.

Mục đích:

Chuẩn bị dữ liệu phù hợp cho biểu đồ Heatmap.

---

### 6.2 Global Temperature Dataset

Các bước thực hiện:

1. Đọc dữ liệu từ file CSV.
2. Loại bỏ các giá trị không hợp lệ ("***").
3. Chuyển đổi dữ liệu sang kiểu số.
4. Chuyển dữ liệu từ dạng Wide sang Long bằng hàm melt().
5. Chuyển đổi trở lại dạng ma trận bằng pivot().
6. Sắp xếp dữ liệu theo năm và tháng.

Mục đích:

Chuẩn bị dữ liệu cho Heatmap thể hiện biến đổi nhiệt độ toàn cầu.

---

### 6.3 Minnesota Weather Dataset

Các bước thực hiện:

1. Đọc dữ liệu từ file CSV.
2. Kết hợp năm và tháng thành cột Date.
3. Chuyển dữ liệu sang định dạng Datetime.
4. Chuẩn hóa dữ liệu thời gian để vẽ biểu đồ chuỗi thời gian.

Mục đích:

Theo dõi sự thay đổi lượng mưa theo thời gian.

---

## 7. Các biểu đồ được xây dựng

### 7.1 Weather Heatmap

Tên file:

```text
weather_heatmap.png
```

Mô tả:

Biểu đồ Heatmap thể hiện nhiệt độ trung bình của các thành phố theo từng tháng.

Các chiều dữ liệu:

* Thành phố (City)
* Tháng (Month)
* Nhiệt độ trung bình (Average Temperature)

#### Nhận xét khoa học

Nhiệt độ trung bình có sự thay đổi rõ rệt theo mùa.

Các tháng mùa hè có nhiệt độ cao hơn đáng kể so với mùa đông, cho thấy ảnh hưởng mạnh của chu kỳ mùa trong khí hậu New Zealand.

---

### 7.2 Weather Scatter Plot

Tên file:

```text
weather_scatter.png
```

Mô tả:

Biểu đồ Scatter Plot thể hiện mối quan hệ giữa:

* Nhiệt độ
* Độ ẩm
* Lượng mưa
* Thành phố

Trong đó:

* Trục X: Độ ẩm
* Trục Y: Nhiệt độ
* Kích thước điểm: Lượng mưa
* Màu sắc: Thành phố

#### Nhận xét khoa học

Các quan sát có lượng mưa lớn thường xuất hiện tại vùng có độ ẩm cao.

Điều này cho thấy độ ẩm là một trong những yếu tố có liên hệ chặt chẽ với hiện tượng mưa.

---

### 7.3 Global Temperature Heatmap

Tên file:

```text
global_temp_heatmap.png
```

Mô tả:

Biểu đồ Heatmap thể hiện dị thường nhiệt độ toàn cầu từ năm 1880 đến 2025.

Các chiều dữ liệu:

* Năm
* Tháng
* Dị thường nhiệt độ

#### Nhận xét khoa học

Từ khoảng năm 1980 trở đi, các giá trị dị thường nhiệt độ dương xuất hiện ngày càng nhiều.

Điều này phản ánh xu hướng nóng lên toàn cầu (Global Warming) đã được xác nhận bởi nhiều nghiên cứu khí hậu quốc tế.

---

### 7.4 Minnesota Precipitation Line Chart

Tên file:

```text
minnesota_precip_line.png
```

Mô tả:

Biểu đồ đường thể hiện lượng mưa theo thời gian tại nhiều địa điểm khác nhau ở Minnesota.

Các chiều dữ liệu:

* Thời gian
* Địa điểm
* Lượng mưa

#### Nhận xét khoa học

Lượng mưa có sự dao động đáng kể giữa các địa điểm.

Một số khu vực liên tục có lượng mưa cao hơn các khu vực khác, cho thấy sự khác biệt về điều kiện khí hậu địa phương.

---

## 8. Kết luận

Dự án đã áp dụng các kỹ thuật trực quan hóa dữ liệu đa chiều để phân tích dữ liệu khí tượng và khí hậu từ các nguồn dữ liệu thực tế.

Các biểu đồ giúp:

* Khám phá sự thay đổi nhiệt độ theo mùa.
* Phân tích mối quan hệ giữa độ ẩm và lượng mưa.
* Quan sát xu hướng nóng lên toàn cầu trong hơn một thế kỷ.
* So sánh sự thay đổi lượng mưa giữa nhiều địa điểm.

Kết quả cho thấy trực quan hóa dữ liệu là công cụ hiệu quả để hỗ trợ phân tích và diễn giải các hiện tượng khí hậu trong thực tế.
