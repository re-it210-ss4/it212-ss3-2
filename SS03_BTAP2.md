# BÀI 2: Tối ưu Prompt (Thiết kế Prompt Tóm tắt & Hệ thống hóa Tài liệu học tập)

## Prompt sau khi tối ưu

```text
Hãy đóng vai là một Giảng viên Java giàu kinh nghiệm, có phong cách giảng dạy trực quan và dễ hiểu.

Dựa trên đoạn tài liệu về Java Garbage Collection dưới đây, hãy thực hiện các yêu cầu sau:

1. Tóm tắt nội dung dưới dạng bảng so sánh giữa Young Generation và Old Generation.
2. Bảng phải có các tiêu chí:
   - Các vùng con bên trong.
   - Loại đối tượng lưu trữ.
   - Điều kiện kích hoạt Garbage Collection.
   - Tốc độ thực thi của Garbage Collection.
3. Sau bảng, hãy vẽ một sơ đồ ASCII đơn giản mô tả đường đi của một đối tượng từ khi được tạo bằng từ khóa new, đi qua Eden Space, Survivor Space và được thăng cấp lên Old Generation.
4. Giải thích ngắn gọn để người mới học Java có thể dễ nhớ.

Đây là tài liệu cần tóm tắt:

(Java Garbage Collection ... [dán toàn bộ đoạn văn của đề bài vào đây])
```

## Phản hồi của AI

````text
### Bảng so sánh Young Generation và Old Generation

| Tiêu chí | Young Generation | Old Generation |
|----------|------------------|----------------|
| Các vùng con | Eden Space, Survivor S0, Survivor S1 | Không chia thành Eden/Survivor |
| Loại đối tượng lưu trữ | Đối tượng mới tạo và có thời gian sống ngắn | Đối tượng tồn tại lâu sau nhiều lần GC |
| Điều kiện kích hoạt GC | Khi Eden Space đầy sẽ xảy ra Minor GC | Khi Old Generation đầy sẽ xảy ra Major GC hoặc Full GC |
| Tốc độ thực thi GC | Nhanh hơn do phạm vi quét nhỏ | Chậm hơn do phải quét nhiều đối tượng, có thể gây Stop-the-world |

### Sơ đồ ASCII

           new
            │
            ▼
      +-------------+
      | Eden Space  |
      +-------------+
            │
      Minor GC
            │
            ▼
 +-------------------+
 | Survivor S0 / S1  |
 +-------------------+
            │
  Sống sót nhiều lần
            │
            ▼
 +-------------------+
 | Old Generation    |
 +-------------------+
            │
   Major / Full GC
            │
            ▼
  Giải phóng bộ nhớ

### Ghi nhớ

- Đối tượng mới được tạo trong Eden Space.
- Khi Eden đầy sẽ xảy ra Minor GC.
- Đối tượng còn sống sẽ chuyển sang Survivor.
- Sau nhiều lần sống sót, đối tượng được chuyển lên Old Generation.
- Khi Old Generation đầy sẽ xảy ra Major GC hoặc Full GC, quá trình này chậm hơn và có thể làm dừng ứng dụng.