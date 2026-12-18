# Phân tích lỗi: gom chuyến theo quận

## 1. Chạy tay kịch bản (mã hiện tại)

| Chuyến | groups sau chuyến |
CX101 (Ba Đình) | Ba Đình, Cầu Giấy, Hai Bà Trưng đều = [CX101]
CX102 (Cầu Giấy) | cả 3 quận đều = [CX101, CX102]
CX103 (Ba Đình) | cả 3 quận đều = [CX101, CX102, CX103]
CX104 (Long Biên) | 3 quận như trên; Khác = [CX104]
CX105 (Cầu Giấy) | cả 3 quận đều thêm CX105; Khác = [CX104]
CX106 (Ba Đình) | cả 3 quận đều thêm CX106; Khác = [CX104]
CX107 (Gia Lâm) | 3 quận đều = [CX101, CX102, CX103, CX105, CX106]; Khác = [CX107] (CX104 mất)

## 2. Vì sao các quận dùng chung list

dict.fromkeys(districts, []) tạo đúng một list rỗng rồi gán cùng đối tượng đó cho mọi khóa. groups[district].append(...) sửa chính list này, nên quận nào thêm chuyến thì quận khác cũng thấy. Sửa bằng dict comprehension {d: [] for d in districts}, mỗi vòng tạo một list mới.

## 3. Lỗi của khóa "Khác"

Nhánh else gán groups["Khác"] = [code], nên mỗi chuyến ngoài danh sách tạo list mới thay list cũ. Chỉ chuyến cuối còn lại (CX107), CX104 bị mất. Sửa bằng groups.setdefault("Khác", []).append(code): tạo khóa khi chưa có (nên "Khác" chỉ xuất hiện khi có ít nhất một chuyến) và thêm vào list hiện có.

## 4. max(groups, key=len) so sánh gì

Duyệt groups cho ra các khóa, tức tên quận, nên len đo độ dài chuỗi tên. "Hai Bà Trưng" (12 ký tự) dài nhất nên được chọn, dù thật ra Ba Đình có nhiều chuyến nhất. Sửa bằng key=lambda d: len(groups[d]).

## 5. Quy tắc khi bằng nhau

max trả về phần tử đầu tiên đạt giá trị lớn nhất. Vì dict giữ thứ tự chèn, quận đứng trước trong dict được chọn, đúng yêu cầu. Ví dụ Tây Hồ và Hoàn Kiếm đều 1 chuyến thì ra Tây Hồ. groups rỗng thì trả None bằng dòng if not groups ở đầu.

## 6. Độ phức tạp

Dựng dict ban đầu: O(D), với D là số quận.
Duyệt trips: O(T), mỗi chuyến tra dict và append đều O(1) trung bình.
group_by_district tổng cộng O(D + T).
busiest: O(D+1), vì len của list là O(1).
Test 60000 chuyến chạy nhanh.

## 7. Thứ tự khóa

Dict giữ thứ tự chèn. Các quận được chèn trước, đúng thứ tự trong districts, kể cả quận chưa có chuyến. "Khác" chỉ được chèn khi gặp chuyến ngoài danh sách, tức sau mọi quận, nên luôn đứng cuối.

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
TRIPS với [Ba Đình, Cầu Giấy, Hai Bà Trưng] | Ba Đình [101,103,106], Cầu Giấy [102,105], Hai Bà Trưng [] | đúng
TRIPS với [Ba Đình, Cầu Giấy] | Khác = [CX104, CX107], khóa theo thứ tự Ba Đình, Cầu Giấy, Khác | đúng
[("CX1","Ba Đình")] với [Ba Đình] | {"Ba Đình": ["CX1"]}, không có "Khác" | đúng
busiest của kết quả trên | "Ba Đình" | "Ba Đình"
busiest({"Tây Hồ":["A"],"Hoàn Kiếm":["B"],"Bắc Từ Liêm":[]}) | "Tây Hồ" (hòa, đứng trước) | "Tây Hồ"
busiest({}) | None | None
60000 chuyến, 20 quận trong danh sách | len(Q0) = 2000, len(Khác) = 20000 | đúng