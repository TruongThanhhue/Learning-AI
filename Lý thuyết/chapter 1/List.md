# List
## Cấu trúc:
```python
list_name = [element-1,...element-n]
```
element ở trong [] và các element được ngăn cách bởi dấu ,
Ví dụ:
![alt text](image-7.png)
## Slicing
Truy cập theo phạm vi
### Cú pháp
```python
list[start:end:step]
```
### append() method
Dùng để thêm giá trị vào cuối danh sách
![alt text](image-8.png)
### insert() method 
Dùng để thêm giá trị vào một index cụ thể trong danh sách
![alt text](image-9.png)
### extend() method
Dùng để mở rộng danh sách cũ bằng cách thêm danh sách mới vào cuối list cũ
![alt text](image-10.png)
### Updating
Có thể cập nhật giá trị mới của chỉ mục thông qua toán tử =
![alt text](image-11.png)
### Xóa element khỏi list
- Sử dụng remove() và pop()
![alt text](image-12.png)
- Sử dụng từ khóa `del` để xóa đối tượng hoặc clear() để xóa tất cả thành phần, trả về danh sách rỗng
![alt text](image-13.png)
- Sử dụng index() để trả về vị trí đầu tiên có giá trị mà mình truyền vào
- reverse() dùng để đảo ngược chuỗi
![alt text](image-14.png)
- Hàm count(): Truyền vào 1 phần tử. Hàm count sẽ đếm xem phần tử đó xuất hiện mấy lần trong danh sách.
- Hàm copy(): Dùng để sao chép các giá trị danh sách này vào trong danh sách mới.
![alt text](image-15.png)
- Hàm sort(): Giúp sắp xếp giá trị trong danh sách theo tăng dần hoặc giảm dần.
![alt text](image-16.png)
### Toán tử +,*
Phép +: Dùng để nối danh sách
Phép *: Dùng để lặp lại danh sách
![alt text](image-17.png)
## Built-in Function for list
- Hàm len(): Trả về độ dài danh sách, có bao nhiêu phần tử ?
- Hàm min(): Trả về phần tử có giá trị nhỏ nhất trong danh sách
- Hàm max(): Trả về phần tử có giá trị lớn nhất trong danh sách
![alt text](image-18.png)
- Hàm sum(): Trả về tổng
    - Cấu trúc: `sum(iterable, start)` (sau khi tính sum của list + thêm giá trị start nếu có)
![alt text](image-19.png)
- Hàm zip(): Các danh sách ánh xạ index với nhau và trả về kết quả
    - Cấu trúc: `zip(*iterators)`
Ví dụ: list1= [1,2,3]
       list2= [4,5,6]
Trả về kết quả [list1[0], list2[0]] = 1,4
               [list1[1], list2[1]] = 2,5
               [list1[2], list2[2]] = 3,6
![alt text](image-20.png)
Nếu độ dài khác nhau. Nó sẽ lấy ánh xạ theo danh sách có độ dài nhỏ hơn.
![alt text](image-21.png)
- Hàm reverse():
    - Cấu trúc `reversed(iterable)`
![alt text](image-22.png)
- Hàm enumerate(): Tiến hành nén các giá trị tương ứng của index với giá trị của index ấy
    - Cấu trúc: `enumerate(iterable, start)`
![alt text](image-23.png)
Link web giúp dễ hiểu hơn các câu lệnh: https://ducnd58233.github.io/python-viz/#/list
### List Comprehension 
Syntax: `newlist = [expression for item in iterable if condition == True]`
![alt text](image-27.png)
## Kiến thức về 2D List trong Python

**2D List** (danh sách 2 chiều) trong Python thực chất là một **list chứa các list con bên trong**, thường dùng để biểu diễn dữ liệu dạng bảng, lưới (grid) hoặc ma trận gồm hàng và cột. Khác với mảng tĩnh trong C++ hay Java, Python không có kiểu mảng 2 chiều riêng biệt ở thư viện chuẩn; các list con bên trong thậm chí có thể có độ dài khác nhau (mảng răng cưa) nếu bạn không cố định kích thước.

---

### 1. Khởi tạo 2D List

#### Cách 1: Khai báo trực tiếp
Mỗi list con đóng vai trò là một hàng, các phần tử bên trong list con là các cột:

```python
matrix = [
    [1, 2, 3],   # Hàng 0
    [4, 5, 6],   # Hàng 1
    [7, 8, 9]    # Hàng 2
]
```

#### Cách 2: Khởi tạo kích thước lớn bằng List Comprehension
Khi cần tạo ma trận kích thước `rows x cols` chứa giá trị mặc định (ví dụ số `0`), hãy dùng vòng lặp hoặc List Comprehension để mỗi hàng là một đối tượng list độc lập:

```python
rows, cols = 3, 4

# ✅ ĐÚNG: Tạo 3 hàng độc lập trong bộ nhớ
grid = [[0 for _ in range(cols)] for _ in range(rows)]
# Hoặc viết gọn: grid = [[0] * cols for _ in range(rows)]

grid[0][0] = 99
print(grid)
# Kết quả: [[99, 0, 0, 0], [0, 0, 0, 0], [0, 0, 0, 0]]
```

> **Cảnh báo bẫy tham chiếu (Shallow Copy Trap):** Tuyệt đối tránh cú pháp `[[0] * cols] * rows`. Phép nhân list bên ngoài chỉ sao chép **tham chiếu** đến cùng một list con duy nhất, khiến việc sửa 1 ô làm thay đổi toàn bộ các hàng còn lại:
> ```python
> # ❌ SAI: Cả 3 hàng trỏ chung vào 1 vùng nhớ
> bad_grid = [[0] * 4] * 3
> bad_grid[0][0] = 99
> print(bad_grid)
> # Kết quả: [[99, 0, 0, 0], [99, 0, 0, 0], [99, 0, 0, 0]]
> ```

#### Cách 3: Nhập 2D List từ bàn phím
Khi giải bài tập thuật toán, bạn thường đọc từng dòng dữ liệu và tách các số bằng `.split()`:

```python
rows = int(input("Nhập số hàng: "))
matrix = []

for _ in range(rows):
    row = list(map(int, input().split()))
    matrix.append(row)
```

---

### 2. Truy xuất và cập nhật phần tử

Python đánh chỉ số (index) bắt đầu từ `0`. Bạn dùng hai cặp ngoặc vuông theo thứ tự `matrix[hàng][cột]`:

```python
matrix = [
    [10, 20, 30],
    [40, 50, 60]
]

# Truy xuất
print(matrix[0])       # [10, 20, 30] -> Lấy toàn bộ hàng 0
print(matrix[1][2])    # 60 -> Hàng 1, cột 2
print(matrix[-1][-1])  # 60 -> Hỗ trợ chỉ số âm (hàng cuối, cột cuối)

# Cập nhật giá trị
matrix[0][1] = 99      # Đổi số 20 thành 99
```

---

### 3. Duyệt qua 2D List

Tùy mục đích bài toán, bạn có hai cách dùng vòng lặp `for` lồng nhau:

```python
matrix = [
    [1, 2, 3],
    [4, 5, 6]
]

# Cách 1: Duyệt trực tiếp theo giá trị (gọn, dễ đọc khi chỉ cần đọc dữ liệu)
for row in matrix:
    for val in row:
        print(val, end=" ")
    print()  # Xuống dòng sau mỗi hàng

# Cách 2: Duyệt theo chỉ số (dùng khi cần tọa độ (i, j) hoặc sửa giá trị tại chỗ)
for i in range(len(matrix)):
    for j in range(len(matrix[i])):
        matrix[i][j] *= 2  # Nhân đôi mọi phần tử
```

---

### 4. Các thao tác xử lý phổ biến

#### Thêm và xóa hàng / phần tử
Vì bản chất vẫn là list, mọi phương thức của 1D list đều áp dụng được cho list ngoài (thao tác trên hàng) hoặc từng list con (thao tác trên cột):

```python
matrix = [
    [1, 2],
    [3, 4]
]

matrix.append([5, 6])        # Thêm 1 hàng mới vào cuối -> [[1, 2], [3, 4], [5, 6]]
matrix.insert(1, [9, 9])     # Chèn hàng [9, 9] vào vị trí chỉ số 1
removed_row = matrix.pop(0)  # Xóa và lấy ra hàng đầu tiên

# Thêm một phần tử (cột mới) vào cuối mỗi hàng
for row in matrix:
    row.append(0)
```

#### Làm phẳng (Flatten) 2D List thành 1D List
Dùng List Comprehension lồng nhau để gộp toàn bộ phần tử thành một danh sách phẳng:

```python
matrix = [[1, 2, 3], [4, 5, 6]]
flat = [val for row in matrix for val in row]
print(flat)  # [1, 2, 3, 4, 5, 6]
```

#### Chuyển vị ma trận (Transpose — đổi hàng thành cột)
Kết hợp hàm `zip(*matrix)` để gom các phần tử cùng cột lại với nhau:

```python
matrix = [
    [1, 2, 3],
    [4, 5, 6]
]

transposed = [list(col) for col in zip(*matrix)]
print(transposed)
# Kết quả: [[1, 4], [2, 5], [3, 6]]
```

---

### 5. Khi nào dùng 2D List vs. NumPy?

| Tiêu chí | 2D List thuần Python | Thư viện NumPy (`np.ndarray`) |
| :--- | :--- | :--- |
| **Cài đặt** | Có sẵn trong Python, không cần cài thêm | Cần cài đặt (`pip install numpy`) |
| **Kiểu dữ liệu** | Chứa hỗn hợp nhiều kiểu (số, chuỗi, bool...) | Đồng nhất một kiểu dữ liệu trên toàn mảng |
| **Độ dài hàng** | Linh hoạt, các hàng có thể dài ngắn khác nhau | Bắt buộc hình chữ nhật / khối đồng đều |
| **Hiệu năng tính toán** | Chậm hơn với dữ liệu lớn (dùng vòng lặp Python) | Rất nhanh, tối ưu cho tính toán ma trận và khoa học dữ liệu |

---

### 6. Bài tập thực hành nhanh

Cho ma trận vuông $n \times n$:

```python
mat = [
    [1, 2, 3],
    [4, 5, 6],
    [7, 8, 9]
]
```

**Đề bài:** Tính tổng các phần tử nằm trên **đường chéo chính** (các ô có chỉ số hàng bằng chỉ số cột: `mat[0][0] + mat[1][1] + mat[2][2]`).

**Gợi ý lời giải:**
```python
tong_cheo_chinh = sum(mat[i][i] for i in range(len(mat)))
print(tong_cheo_chinh)  # 1 + 5 + 9 = 15
```
## Tích Hadamard (Hadamard Product) với 2D List trong Python

**Hadamard Product** (còn gọi là *element-wise product* hay *nhân từng phần tử*) là phép toán lấy hai ma trận có **cùng kích thước** $m \times n$ và tạo ra một ma trận mới cùng kích thước $m \times n$, trong đó mỗi phần tử ở vị trí $(i, j)$ là tích của hai phần tử tương ứng ở vị trí $(i, j)$ của hai ma trận ban đầu.

> **Lưu ý quan trọng:** Đừng nhầm lẫn **Hadamard Product** ($\odot$) với phép **nhân ma trận thông thường** (Matrix Multiplication / Dot Product). Nhân ma trận thông thường nhân hàng với cột, trong khi Hadamard Product nhân trực tiếp từng cặp ô có cùng tọa độ.

---

### 1. Công thức toán học

Cho hai ma trận $A$ và $B$ có cùng kích thước $m \times n$. Tích Hadamard được ký hiệu là $A \odot B$ (hoặc $A \circ B$), được định nghĩa như sau:

$$(A \odot B)_{i,j} = A_{i,j} \times B_{i,j}$$

#### Ví dụ minh họa:
Cho hai ma trận kích thước $2 \times 3$:

$$A = \begin{bmatrix} 1 & 2 & 3 \\ 4 & 5 & 6 \end{bmatrix}, \quad B = \begin{bmatrix} 2 & 0 & 1 \\ 3 & 2 & 4 \end{bmatrix}$$

Kết quả $C = A \odot B$:

$$C = \begin{bmatrix} 1 \times 2 & 2 \times 0 & 3 \times 1 \\ 4 \times 3 & 5 \times 2 & 6 \times 4 \end{bmatrix} = \begin{bmatrix} 2 & 0 & 3 \\ 12 & 10 & 24 \end{bmatrix}$$

---

### 2. Các cách triển khai trên 2D List thuần Python

Vì Python không hỗ trợ phép nhân trực tiếp `A * B` giữa hai list, chúng ta có 3 cách phổ biến để thực hiện phép toán này:

#### Cách 1: Dùng vòng lặp `for` lồng nhau (Trực quan, dễ hiểu nhất)
Cách này duyệt qua từng chỉ số hàng `i` và cột `j`, phù hợp khi bạn mới làm quen với 2D List hoặc cần kiểm soát logic phức tạp bên trong vòng lặp.

```python
A = [
    [1, 2, 3],
    [4, 5, 6]
]

B = [
    [2, 0, 1],
    [3, 2, 4]
]

rows = len(A)
cols = len(A[0])

# Khởi tạo ma trận kết quả C chứa toàn số 0
C = [[0 for _ in range(cols)] for _ in range(rows)]

for i in range(rows):
    for j in range(cols):
        C[i][j] = A[i][j] * B[i][j]

print(C)
# Kết quả: [[2, 0, 3], [12, 10, 24]]
```

#### Cách 2: Dùng List Comprehension kết hợp `zip()` (Chuẩn "Pythonic")
Sử dụng hàm `zip()` giúp ghép cặp từng hàng của `A` và `B`, sau đó tiếp tục ghép cặp từng phần tử trong hai hàng đó mà không cần dùng đến biến chỉ số `i, j`.

```python
A = [[1, 2, 3], [4, 5, 6]]
B = [[2, 0, 1], [3, 2, 4]]

C = [[x * y for x, y in zip(row_a, row_b)] for row_a, row_b in zip(A, B)]

print(C)
# Kết quả: [[2, 0, 3], [12, 10, 24]]
```

#### Cách 3: Viết thành hàm hoàn chỉnh có kiểm tra điều kiện
Trong thực tế, nếu hai 2D List khác kích thước, phép tính sẽ bị sai lệch hoặc gây lỗi. Bạn nên đóng gói thành một hàm có bước kiểm tra kích thước:

```python
def hadamard_product(mat1, mat2):
    # Kiểm tra ma trận rỗng
    if not mat1 or not mat2:
        raise ValueError("Ma trận không được để trống.")
    
    # Kiểm tra số hàng
    if len(mat1) != len(mat2):
        raise ValueError("Hai ma trận phải có cùng số hàng.")
    
    # Kiểm tra số cột của từng hàng
    for r1, r2 in zip(mat1, mat2):
        if len(r1) != len(r2):
            raise ValueError("Hai ma trận phải có cùng số cột ở mọi hàng.")
            
    return [[a * b for a, b in zip(r1, r2)] for r1, r2 in zip(mat1, mat2)]

# Chạy thử
A = [[1, 2], [3, 4]]
B = [[5, 6], [7, 8]]
print(hadamard_product(A, B))  # [[5, 12], [21, 32]]
```

---

### 3. Mở rộng: Sử dụng thư viện NumPy

Nếu bạn làm việc với dữ liệu lớn (xử lý ảnh, học máy, mạng nơ-ron), việc dùng vòng lặp Python sẽ khá chậm. Với thư viện **NumPy**, toán tử `*` mặc định chính là **Hadamard Product**:

```python
import numpy as np

A = np.array([[1, 2, 3], [4, 5, 6]])
B = np.array([[2, 0, 1], [3, 2, 4]])

# Toán tử * thực hiện Hadamard Product trực tiếp
C = A * B

print(C)
# Kết quả:
# [[ 2  0  3]
#  [12 10 24]]
```

---

### 4. Ứng dụng thực tế của Hadamard Product

1. **Mặt nạ dữ liệu (Masking):** Nhân ma trận dữ liệu với một ma trận nhị phân (chỉ chứa `0` và `1`). Những vị trí nhân với `1` được giữ nguyên, vị trí nhân với `0` bị triệt tiêu (thường dùng trong xử lý ảnh để cắt vùng quan tâm hoặc trong NLP/Transformer để che từ khóa).
2. **Học sâu (Deep Learning):** Dùng trong các cổng điều tiết (gates) của mạng **LSTM** và **GRU** để quyết định lượng thông tin nào được giữ lại hoặc loại bỏ qua từng bước thời gian.
3. **Điều chỉnh độ sáng / bộ lọc ảnh:** Nhân ma trận điểm ảnh (pixel) với một ma trận hệ số để tăng/giảm độ tương phản theo từng vùng.

---

### 5. Bài tập thực hành (Ứng dụng Masking)

Cho một bảng điểm học sinh (2D List) kích thước $3 \times 3$ và một ma trận mặt nạ `mask` đánh dấu những bài kiểm tra hợp lệ (`1` là hợp lệ, `0` là bài bị hủy do vi phạm quy chế):

```python
scores = [
    [8.5, 9.0, 7.5],
    [6.0, 10.0, 8.0],
    [9.5, 8.0, 7.0]
]

mask = [
    [1, 1, 0],
    [1, 0, 1],
    [0, 1, 1]
]
```

**Đề bài:** Dùng Hadamard Product để tính bảng điểm cuối cùng sau khi áp dụng `mask`.

**Gợi ý lời giải:**
```python
final_scores = [[s * m for s, m in zip(r_s, r_m)] for r_s, r_m in zip(scores, mask)]
for row in final_scores:
    print(row)
# Kết quả:
# [8.5, 9.0, 0.0]
# [6.0, 0.0, 8.0]
# [0.0, 8.0, 7.0]
```