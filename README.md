# Mảng một chiều – Truy cập phần tử (Cách 2 – Tăng giảm địa chỉ con trỏ)

## Thông tin bài tập

- **Trường:** UIT – Đại học Công nghệ Thông tin.
- **Học kỳ:** HK1.
- **Môn học:** Nhập môn lập trình.
- **Ngày thực hành:** 02/12/2026.
- **Ngôn ngữ:** C.

## Yêu cầu bài toán

- Khai báo và khởi tạo mảng một chiều gồm 4 phần tử số nguyên.
- Truy cập phần tử trong mảng bằng phép toán số học con trỏ.
- Xuất giá trị phần tử tại vị trí có chỉ số 2 ra màn hình.

## Kiến thức áp dụng

- Mảng một chiều (One-Dimensional Array).
- Khai báo và khởi tạo mảng (Array Initialization).
- Con trỏ (Pointer).
- Phép toán số học con trỏ (Pointer Arithmetic).
- Toán tử giải tham chiếu (*).
- Mối quan hệ giữa mảng và con trỏ.
- Hàm xuất dữ liệu printf().

## Thuật toán truy cập phần tử

```c
int a[] = {3, 21, 11, 88};

printf("%d", *(a + 2));
```

## Kết quả chương trình

```text
11
```

## Độ phức tạp thuật toán

- Thời gian truy cập: O(1).
- Số lần truy cập: 1 lần.
- Không cần sử dụng vòng lặp để tìm phần tử.

## Lưu ý

- Chỉ số mảng bắt đầu từ 0.
- Mảng a gồm 4 phần tử, có chỉ số từ 0 đến 3.
- Trong biểu thức này, a được chuyển thành con trỏ trỏ đến phần tử đầu tiên của mảng.
- a + 2 là địa chỉ của phần tử thứ 3 trong mảng.
- *(a + 2) là giá trị tại địa chỉ đó, bằng 11.
- Hai cách truy cập a[i] và *(a + i) tương đương nhau.
- Phép toán a + 2 không làm thay đổi địa chỉ ban đầu của mảng.
- Không được truy cập phần tử vượt quá giới hạn của mảng.
