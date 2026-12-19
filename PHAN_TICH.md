# Phân tích lỗi: gom chuyến theo quận

## 1. Chạy tay kịch bản (mã hiện tại)

Quy ước L là list dùng chung của 3 quận theo dõi.

| Chuyến | groups sau chuyến |
|---|---|
| CX101 | L = [CX101] |
| CX102 | L = [CX101, CX102] |
| CX103 | L = [CX101, CX102, CX103] |
| CX104 | L giữ nguyên, Khác = [CX104] |
| CX105 | L = [CX101, CX102, CX103, CX105] |
| CX106 | L = [CX101, CX102, CX103, CX105, CX106] |
| CX107 | L giữ nguyên, Khác = [CX107] |

Có 2 đối tượng list khác nhau ở cuối chương trình.

Kiểm chứng:
print(id(groups["Ba Đình"]) == id(groups["Cầu Giấy"]))
# True

## 2. Vì sao các quận dùng chung list

dict.fromkeys(districts, []) tạo một list dùng chung.

Sửa thành:
groups = {district: [] for district in districts}

## 3. Lỗi của khóa "Khác"

groups["Khác"] = [code] ghi đè list cũ.

Sửa thành:
groups.setdefault("Khác", []).append(code)

Dùng setdefault hoặc if kiểm tra khóa đều có
độ phức tạp trung bình O(1) cho mỗi lần thêm.

## 4. max(groups, key=len) so sánh gì

So sánh độ dài tên quận, không phải số chuyến.
Hai Bà Trưng được chọn vì có tên dài nhất.

Sửa bằng vòng lặp:

best = None
max_count = -1
for district in groups:
    if len(groups[district]) > max_count:
        best = district
        max_count = len(groups[district])
return best

## 5. Quy tắc khi bằng nhau

Dùng > giữ quận đứng trước.
Dùng >= chọn quận đứng sau.
Quy tắc rõ ràng giúp kết quả nhất quán.

## 6. Độ phức tạp

- group_by_district: O(n+k).
- busiest: O(k).
- district in groups: O(1) trung bình.
- district in districts: O(k).
- Bộ nhớ lưu kết quả: O(n+k).

## 7. Thứ tự khóa

Ba Đình -> Cầu Giấy -> Hai Bà Trưng -> Khác.

Dict giữ thứ tự thêm khóa.
Khác được tạo sau các quận theo dõi nên đứng cuối.

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| Không có chuyến, quận A, B | A và B rỗng, đông nhất A | Đúng |
| Mọi chuyến ngoài danh sách | Gom tất cả vào Khác | Đúng |
| Danh sách quận rỗng, có chuyến | Chỉ có Khác | Đúng |
| Hai quận bằng số chuyến | Chọn quận đứng trước | Đúng |
| Quận tên dài nhất có ít chuyến | Chọn quận nhiều chuyến nhất | Đúng |