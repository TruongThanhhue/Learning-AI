# Data Structure - String & List and Their Applications
## Data Structure
- Khi ta code một dự án, nếu các file không được nhóm lại, sắp xếp lại thì chúng ta sẽ mất rất nhiều thời gian để tìm kiếm. Cấu trúc dữ liệu là cách sắp xếp dữ liệu trên máy tính sao cho việc truy xuất (access) và cập nhật (update) diễn ra hiệu quả nhất.
**Ý nghĩa thực tế:** Trong lập trình, việc chọn đúng cấu trúc dữ liệu quyết định trực tiếp đến tốc độ xử lý của thuật toán (độ phức tạp thời gian) và lượng RAM tiêu thụ (độ phức tạp không gian).
![alt text](image-24.png)

**Nhóm A: Built-in Data Structures (Cấu trúc dữ liệu tích hợp sẵn)**

Đây là những cấu trúc được xây dựng sẵn trong nhân của Python, bạn có thể khai báo và sử dụng trực tiếp ngay lập tức:

**List (Danh sách):** Lưu trữ một chuỗi các phần tử có thứ tự, cho phép trùng lặp và **có thể thay đổi** giá trị (mutable) sau khi tạo (ví dụ: `[10, 20, 30]`).

**Tuple (Bộ):** Tương tự List nhưng **không thể thay đổi** (immutable) sau khi khởi tạo. Tuple nhẹ hơn List và thường dùng để bảo vệ dữ liệu cố định (ví dụ: `(10, 20, 30)`).

**Dictionary (Từ điển):** Lưu trữ dữ liệu theo từng cặp **Khóa – Giá trị** (`key: value`). Nhờ cơ chế băm (Hash Table), Dictionary cho phép tìm kiếm giá trị cực nhanh thông qua `key`.

**Set (Tập hợp):** Tập hợp các phần tử **duy nhất** (tự động loại bỏ giá trị trùng) và không theo thứ tự cố định, rất mạnh khi thực hiện các phép toán tập hợp như giao, hợp, hiệu.

**Nhóm B: User-Defined Data Structures (Cấu trúc dữ liệu tự định nghĩa)**

Đây là các cấu trúc dữ liệu nền tảng trong Khoa học máy tính mà Python không cung cấp sẵn dưới dạng kiểu dữ liệu nguyên thủy. Lập trình viên cần tự cài đặt thông qua `class` (hoặc kết hợp từ `List` và các thư viện chuyên dụng):

**Stack (Ngăn xếp):** Hoạt động theo nguyên lý **LIFO** (Last In, First Out – Vào sau, ra trước), tương tự như việc xếp và lấy đĩa từ trên đỉnh chồng đĩa xuống.

**Queue (Hàng đợi):** Hoạt động theo nguyên lý **FIFO** (First In, First Out – Vào trước, ra trước), giống như dòng người xếp hàng mua vé.

**Linked List (Danh sách liên kết):** Gồm chuỗi các nút (Node), mỗi nút chứa dữ liệu và con trỏ trỏ tới nút tiếp theo. Cấu trúc này giúp chèn hoặc xóa phần tử linh hoạt mà không cần vùng nhớ liền kề.

**Tree (Cây):** Cấu trúc phân cấp gồm nút gốc (Root) phân nhánh xuống các nút con (Child), ứng dụng rộng rãi trong hệ thống thư mục, cây quyết định hoặc tối ưu tìm kiếm (như cây nhị phân).

**Graph (Đồ thị):** Gồm tập hợp các đỉnh (Vertices) nối với nhau bằng các cạnh (Edges), dùng để mô hình hóa mạng lưới giao thông, mạng xã hội hoặc các bài toán tìm đường đi ngắn nhất.
## Common Data Structure for Machine Learning
![alt text](image-25.png)
### 1. Linear Data Structure (Cấu trúc dữ liệu tuyến tính)
Các phần tử được sắp xếp tuần tự nối tiếp nhau theo một chiều duy nhất; mỗi phần tử thường gắn với phần tử đứng liền trước và liền sau nó. Nhóm này gồm 4 đại diện tiêu biểu:

**Array (Mảng):** Lưu trữ tập hợp các phần tử cùng kiểu tại các vùng nhớ liền kề. Trong Machine Learning, mảng nhiều chiều (như NumPy Array hay Tensor) là cấu trúc nền tảng để biểu diễn vector đặc trưng, ma trận trọng số, dữ liệu ảnh và thực hiện các phép tính đại số tuyến tính.

**Stack (Ngăn xếp):** Hoạt động theo nguyên lý LIFO (Last In, First Out – Vào sau, ra trước). Thường dùng để quản lý trạng thái trong thuật toán tìm kiếm theo chiều sâu (DFS) hoặc phân tích cú pháp.

**Queue (Hàng đợi):** Hoạt động theo nguyên lý FIFO (First In, First Out – Vào trước, ra trước). Ứng dụng trong tìm kiếm theo chiều rộng (BFS), điều phối luồng nạp dữ liệu huấn luyện (data pipeline) hoặc xử lý dữ liệu luồng thời gian thực.

**Linked List (Danh sách liên kết):** Gồm chuỗi các nút (Node) nối với nhau qua con trỏ, cho phép thêm hoặc xóa phần tử linh hoạt mà không cần cấp phát lại vùng nhớ liên tục.   

### 2. Non-Linear Data Structure (Cấu trúc dữ liệu phi tuyến tính)
Các phần tử không xếp theo một đường thẳng tuần tự mà tổ chức theo dạng phân cấp hoặc mạng lưới đa chiều, trong đó một phần tử có thể liên kết với nhiều phần tử khác. Nhóm này gồm 2 cấu trúc cốt lõi:

**Graphs (Đồ thị):** Gồm tập hợp các đỉnh (Nodes) và cạnh (Edges) mô tả mối quan hệ phức tạp giữa các thực thể. Đồ thị là nền tảng của Mạng nơ-ron đồ thị (Graph Neural Networks – GNN), hệ thống gợi ý (Recommendation Systems) và đồ thị tính toán (Computation Graph) bên trong các framework như PyTorch hay TensorFlow.

**Trees (Cây):** Tổ chức dữ liệu phân cấp từ nút gốc (Root) phân nhánh xuống các nút lá (Leaf). Đây là xương sống của nhiều thuật toán ML phổ biến như Cây quyết định (Decision Tree), Rừng ngẫu nhiên (Random Forest), Gradient Boosting (XGBoost, LightGBM), cũng như cây tìm kiếm không gian (KD-Tree) dùng để tăng tốc thuật toán KNN.   

Sự khác biệt lớn nhất giữa hai nhánh nằm ở cách duyệt và biểu diễn dữ liệu: cấu trúc tuyến tính đơn giản, dễ truy xuất tuần tự theo một chiều, còn cấu trúc phi tuyến tính tối ưu cho việc mô hình hóa các mối quan hệ phân cấp hoặc liên kết đa chiều phức tạp trong bài toán thực tế.
## find() method của string
- Cấu trúc `str.find(sub[, start[, end]])`

Trong đó:
- sub (bắt buộc): Chuỗi con cần tìm.
- start (tùy chọn): Vị trí bắt đầu tìm (mặc định là 0).
- end (tùy chọn): Vị trí kết thúc tìm (mặc định là chiều dài
chuỗi).

![alt text](image-26.png)
Dòng 1: Khai báo biến `str`
Dòng 2: Tìm index của ký tự `@` rồi gán index cho biến atpos
Dòng 3: Tìm khoảng trắng đầu tiên sau index đã được gán cho atpos. Sau đó gán cho sppos
Dòng 4: Lấy giá trị của atpos+1 đến sppos -> eiu.edu.vn
## Data Pre-processing using List
### Data processing steps in ML
![alt text](image-28.png)
#### Phần 1: Tổng quan & Vòng đời chuyển hóa dữ liệu

Trong thực tế, dữ liệu thu thập được hiếm khi sạch sẽ và sẵn sàng để đưa ngay vào thuật toán Machine Learning. Chúng thường chứa giá trị khuyết thiếu, nhiễu (*noise*), ngoại lai (*outliers*) hoặc sai lệch định dạng. Theo nguyên tắc *"Garbage In, Garbage Out"* (Rác vào thì rác ra), chất lượng của khâu tiền xử lý quyết định trực tiếp đến độ chính xác của mô hình.

Để hiểu vị trí của **Data Preprocessing** trong bức tranh toàn cảnh khoa học dữ liệu, hãy nhìn vào quy trình 5 bước chuyển hóa dữ liệu sau:

```text
[1. Raw Data] ──▶ [2. Structure Data] ──▶ [3. Data Preprocessing] ──▶ [4. EDA] ──▶ [5. Insight, Reports, Visual Graphs]
```

1. **Raw Data (Dữ liệu thô):** Dữ liệu nguyên bản thu thập từ nhiều nguồn khác nhau (cảm biến, log hệ thống, nhập liệu thủ công), còn lộn xộn và chứa nhiều lỗi.
2. **Structure Data (Dữ liệu có cấu trúc):** Sắp xếp dữ liệu thô vào các định dạng bảng có hàng và cột rõ ràng (như CSV, Excel, SQL).
3. **Data Preprocessing (Tiền xử lý dữ liệu):** Giai đoạn làm sạch, lấp đầy dữ liệu thiếu, loại bỏ nhiễu và biến đổi thang đo để dữ liệu đạt chuẩn.
4. **Exploration Data Analysis — EDA (Phân tích khám phá dữ liệu):** Thống kê mô tả, vẽ biểu đồ để tìm quy luật, phân phối và mối tương quan giữa các biến sau khi dữ liệu đã sạch.
5. **Insight, Reports, Visual Graphs (Tri thức, Báo cáo, Biểu đồ trực quan):** Trích xuất giá trị cốt lõi phục vụ ra quyết định hoặc làm đầu vào chuẩn xác cho các mô hình AI/ML.

---

#### Phần 2: Ví dụ thực tế — Xử lý dữ liệu nhiễu bằng Python

Hãy xem xét một luồng xử lý dữ liệu điển hình từ tệp văn bản (`TXT`) thông qua chương trình Python:

```text
[data.txt (Data with noise)] ──(Read data from file)──▶ [Python Pre-processing Program] ──(Write data to file)──▶ [result.txt (Data without noise)]
```

##### Phân tích từng bước trong ví dụ:

* **Bước 1 — Đầu vào (`data.txt` — Dữ liệu có nhiễu):**
  Chương trình đọc dữ liệu từ tệp `data.txt` (*Read data from file*). Nội dung gốc bên trong tệp là:
  ```text
  1, ,2,3,4,5,6,7,8,9
  ```
  *Vấn đề phát hiện:* Giữa số `1` và số `2` có một khoảng trắng bị bỏ trống (`1, ,2`). Đây chính là **giá trị khuyết thiếu (Missing Value)** hoặc nhiễu định dạng. Nếu đưa trực tiếp chuỗi này vào tính toán, chương trình sẽ báo lỗi kiểu dữ liệu hoặc làm sai lệch kết quả.

* **Bước 2 — Xử lý (`Python Pre-processing Program`):**
  Chương trình Python đọc từng phần tử, nhận diện vị trí bị khuyết thiếu và áp dụng kỹ thuật **điền khuyết bằng giá trị trung bình (Mean Imputation)**. Giá trị thay thế được tính từ trung bình cộng của $9$ con số hợp lệ hiện có:
  $$\text{Mean} = \frac{1 + 2 + 3 + 4 + 5 + 6 + 7 + 8 + 9}{9} = \frac{45}{9} = 5.0$$

* **Bước 3 — Đầu ra (`result.txt` — Dữ liệu sạch):**
  Chương trình ghi dữ liệu đã làm sạch ra tệp mới (*Write data to file*). Nội dung tệp `result.txt` trở thành:
  ```text
  1,5.0,2,3,4,5,6,7,8,9
  ```
  Khoảng trống gây lỗi ban đầu đã được lấp đầy bằng giá trị **`5.0`**, giúp tập dữ liệu hoàn chỉnh để tiếp tục thực hiện EDA hoặc huấn luyện mô hình.

---

#### Phần 3: Quy trình 7 bước tiền xử lý dữ liệu chuẩn trong Machine Learning

Khi làm việc với các bộ dữ liệu lớn và phức tạp hơn ví dụ trên, bạn cần tuân thủ quy trình 7 bước dưới đây.

> **Nguyên tắc vàng chống Data Leakage:** Trình tự thực hiện các bước cực kỳ quan trọng. Nếu bạn tính toán các tham số thống kê (như giá trị trung bình `5.0` ở ví dụ trên, hoặc giá trị lớn nhất/nhỏ nhất) **trước** khi chia tập dữ liệu, thông tin từ tập kiểm tra sẽ bị rò rỉ vào quá trình huấn luyện (**Data Leakage**), khiến kết quả đánh giá mô hình bị ảo.

##### Bước 1: Thu thập và khám phá dữ liệu sơ bộ (Data Collection & Initial EDA)
Gộp dữ liệu từ các nguồn liên quan (CSV, SQL, API) thành một bảng thống nhất và kiểm tra tổng quan:
* Xem số lượng mẫu, số lượng đặc trưng (*features*) và kiểu dữ liệu (`int`, `float`, `object`, `datetime`).
* Kiểm tra phân phối biến mục tiêu (*target*) để phát hiện sớm bài toán mất cân bằng lớp (*class imbalance*).
* Dùng các lệnh như `df.info()`, `df.describe()` và biểu đồ (Histogram, Boxplot) để nhận diện vùng dữ liệu bất thường.

##### Bước 2: Làm sạch cấu trúc dữ liệu (Data Cleaning)
Loại bỏ các lỗi cơ học và nhiễu rõ ràng trên toàn bộ tập dữ liệu trước khi chia tách:
* **Xóa bản ghi trùng lặp:** Dùng `df.drop_duplicates()` để tránh mô hình học lặp lại cùng một mẫu nhiều lần.
* **Chuẩn hóa định dạng văn bản:** Đồng nhất cách viết hoa/thường và lỗi chính tả (ví dụ: gộp `"Ha Noi"`, `"hà nội"` thành `"Hanoi"`).
* **Loại bỏ cột vô nghĩa và giá trị phi lý:** Xóa các cột định danh như `ID`, `STT`; lọc hoặc sửa các giá trị sai logic thực tế (ví dụ: tuổi âm hoặc chiều cao bằng `0`).

##### Bước 3: Phân chia tập dữ liệu (Train / Validation / Test Split)
*(Bắt buộc thực hiện trước bước Impute, Encode hoặc Scale để tránh Data Leakage)*

Tách dữ liệu thành các tập độc lập để đánh giá khách quan khả năng tổng quát hóa của mô hình:
* **Tập Train (70% – 80%):** Dùng để huấn luyện mô hình và tính toán các tham số tiền xử lý (`fit`).
* **Tập Validation (10% – 15%):** Dùng để tinh chỉnh siêu tham số (*hyperparameters*) và lựa chọn mô hình.
* **Tập Test (10% – 15%):** Giữ kín hoàn toàn cho đến bước đánh giá cuối cùng (`transform` bằng tham số đã học từ tập Train).
* Với bài toán phân loại, luôn bật tham số `stratify=y` để giữ nguyên tỷ lệ các lớp ở cả ba tập.

##### Bước 4: Xử lý giá trị khuyết thiếu (Handling Missing Values)
Xử lý các ô trống (`NaN`, `Null`) bằng hai chiến lược chính:
* **Xóa bỏ (Deletion):** Xóa hàng chứa `NaN` nếu số lượng rất ít, hoặc xóa cả cột nếu tỷ lệ khuyết thiếu quá lớn (thường lớn hơn $60\% - 70\%$) và đặc trưng đó không mang nhiều thông tin.
* **Điền khuyết (Imputation):**
  * **Dữ liệu số:** Điền bằng giá trị trung bình (**Mean**) nếu phân phối đối xứng, hoặc trung vị (**Median**) nếu dữ liệu có nhiều giá trị ngoại lai (*outliers*).
  * **Dữ liệu phân loại:** Điền bằng giá trị xuất hiện nhiều nhất (**Mode**) hoặc một nhãn mới như `"Unknown"`.
  * **Nâng cao:** Dùng `KNNImputer` hoặc mô hình hồi quy để ước lượng giá trị khuyết dựa trên các cột tương quan.

##### Bước 5: Mã hóa dữ liệu phân loại (Categorical Encoding)
Hầu hết thuật toán ML chỉ tính toán trên số thực, nên các cột dạng chữ (*categorical*) cần được chuyển đổi:
* **Ordinal / Label Encoding:** Gán số nguyên tăng dần (`0, 1, 2...`) cho các biến có thứ tự tự nhiên (ví dụ: mức độ `"Thấp"`, `"Trung bình"`, `"Cao"`).
* **One-Hot Encoding:** Tạo các cột nhị phân (`0` hoặc `1`) cho từng giá trị của biến danh định không có thứ tự (ví dụ: `"Đỏ"`, `"Xanh"`, `"Vàng"`). Nên đặt `drop="first"` khi dùng hồi quy tuyến tính để tránh đa cộng tuyến.
* **Target / Frequency Encoding:** Thay thế nhãn bằng tần suất xuất hiện hoặc trung bình biến mục tiêu, phù hợp khi cột có hàng trăm/nghìn nhãn khác nhau (*high cardinality*).

##### Bước 6: Chuẩn hóa thang đo đặc trưng (Feature Scaling)
*(Cần thiết cho thuật toán dùng khoảng cách hoặc Gradient Descent như KNN, SVM, Neural Networks)*

Đưa các đặc trưng số về cùng một phạm vi giá trị để tránh cột có biên độ lớn (ví dụ: *Thu nhập: 10.000.000 – 50.000.000*) lấn át cột có biên độ nhỏ (ví dụ: *Tuổi: 18 – 65*):
* **Standardization (Z-score Scaling):** Biến đổi dữ liệu về trung bình $\mu = 0$ và độ lệch chuẩn $\sigma = 1$:
  $$z = \frac{x - \mu}{\sigma}$$
  Phương pháp này ít bị ảnh hưởng bởi ngoại lai hơn Min-Max.
* **Normalization (Min-Max Scaling):** Co giãn dữ liệu về đoạn $[0, 1]$:
  $$x' = \frac{x - x_{\min}}{x_{\max} - x_{\min}}$$
  Thường dùng trong xử lý ảnh (chia giá trị pixel `0–255` cho `255`) và mạng nơ-ron.
* **Lưu ý:** Các mô hình dạng cây (Decision Tree, Random Forest, XGBoost, LightGBM) chia nhánh theo ngưỡng nên không bị ảnh hưởng bởi thang đo.

### Bước 7: Kỹ thuật đặc trưng và cân bằng dữ liệu (Feature Engineering & Selection)
Tối ưu hóa tập đầu vào trước khi đưa vào huấn luyện chính thức:
* **Tạo đặc trưng mới (Feature Creation):** Kết hợp kiến thức nghiệp vụ để tạo biến giàu thông tin hơn (ví dụ: tách `thứ trong tuần`, `giờ cao điểm` từ cột `timestamp`, hoặc tính chỉ số `BMI` từ chiều cao và cân nặng).
* **Chọn lọc và giảm chiều (Feature Selection / PCA):** Loại bỏ các đặc trưng dư thừa, tương quan tuyến tính quá cao hoặc dùng **PCA** (*Principal Component Analysis*) để nén số chiều dữ liệu.
* **Xử lý mất cân bằng lớp (Imbalanced Data):** Nếu một lớp chiếm quá ít mẫu (ví dụ: gian lận thẻ tín dụng chỉ chiếm $1\%$), có thể dùng kỹ thuật sinh mẫu tổng hợp (**SMOTE**) hoặc chỉnh tham số `class_weight="balanced"` (chỉ áp dụng trên tập Train).

---

#### Phần 4: Bảng tra cứu nhanh phương pháp Scaling & Encoding

| Tình huống dữ liệu | Phương pháp khuyên dùng | Công cụ trong Scikit-learn |
| :--- | :--- | :--- |
| Dữ liệu số phân phối gần chuẩn, có ít outliers | Standardization (Z-score) | `StandardScaler()` |
| Dữ liệu số cần giới hạn chặt trong $[0, 1]$, ít outliers | Min-Max Normalization | `MinMaxScaler()` |
| Dữ liệu số có nhiều outliers mạnh | Robust Scaling (dùng trung vị và IQR) | `RobustScaler()` |
| Biến phân loại không có thứ tự (ít hơn 15 nhãn) | One-Hot Encoding | `OneHotEncoder(handle_unknown="ignore")` |
| Biến phân loại có thứ bậc rõ ràng | Ordinal Encoding | `OrdinalEncoder()` |

---

#### Phần 5: Thực hành mã nguồn chuẩn

##### 1. Code Python minh họa ví dụ xử lý tệp `data.txt` $\rightarrow$ `result.txt`

```python
# Đọc dữ liệu thô từ tệp data.txt
with open("data.txt", "r", encoding="utf-8") as f:
    raw_items = f.read().strip().split(",")

# Lọc các giá trị hợp lệ để tính trung bình cộng (Mean)
valid_numbers = [float(x) for x in raw_items if x.strip() != ""]
mean_val = sum(valid_numbers) / len(valid_numbers)  # Kết quả: 5.0

# Thay thế vị trí trống bằng giá trị trung bình
cleaned_items = [
    str(mean_val) if x.strip() == "" else x.strip()
    for x in raw_items
]

# Ghi dữ liệu sạch ra tệp result.txt
with open("result.txt", "w", encoding="utf-8") as f:
    f.write(",".join(cleaned_items))
```

##### 2. Triển khai chuẩn chống Data Leakage bằng `Pipeline` (Scikit-learn)

```python
import pandas as pd
from sklearn.model_selection import train_test_split
from sklearn.compose import ColumnTransformer
from sklearn.pipeline import Pipeline
from sklearn.impute import SimpleImputer
from sklearn.preprocessing import StandardScaler, OneHotEncoder
from sklearn.ensemble import RandomForestClassifier

# 1. Giả sử df là DataFrame đã qua bước Data Cleaning cơ bản
X = df.drop(columns=["target"])
y = df["target"]

# 2. Chia tập dữ liệu TRƯỚC khi xử lý thống kê
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, random_state=42, stratify=y
)

# 3. Phân nhóm cột số và cột phân loại
num_cols = ["age", "income"]
cat_cols = ["city", "gender"]

# 4. Xây dựng nhánh xử lý cho từng nhóm cột
num_pipeline = Pipeline([
    ("imputer", SimpleImputer(strategy="median")),
    ("scaler", StandardScaler())
])

cat_pipeline = Pipeline([
    ("imputer", SimpleImputer(strategy="most_frequent")),
    ("encoder", OneHotEncoder(handle_unknown="ignore"))
])

preprocessor = ColumnTransformer([
    ("num", num_pipeline, num_cols),
    ("cat", cat_pipeline, cat_cols)
])

# 5. Ghép tiền xử lý với mô hình thành Pipeline hoàn chỉnh
model_pipeline = Pipeline([
    ("prep", preprocessor),
    ("clf", RandomForestClassifier(random_state=42))
])

# Chỉ fit trên X_train; X_test tự động được transform bằng tham số của X_train
model_pipeline.fit(X_train, y_train)
accuracy = model_pipeline.score(X_test, y_test)
print(f"Test Accuracy: {accuracy:.4f}")
```