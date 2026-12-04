# KẾ HOẠCH THỰC HIỆN BÀI TẬP NHÓM
# Chủ đề 11: Thời khóa biểu và lớp học phần

1. Thông tin chung
- Chủ đề: 11 – Thời khóa biểu và lớp học phần
- Ngôn ngữ lập trình: C++
- Kiến thức áp dụng: Lập trình hướng đối tượng (OOP)
- Hình thức: Làm việc nhóm
2. Mục tiêu dự án

Xây dựng chương trình quản lý thời khóa biểu và lớp học phần, hỗ trợ quản lý phòng học, giảng viên, lớp học phần và kiểm tra các xung đột trong quá trình xếp lịch.

Chương trình sử dụng các kiến thức lập trình hướng đối tượng như kế thừa, đa hình, hàm ảo, nạp chồng toán tử.

3. Phạm vi chức năng

3.1. Chức năng cơ bản
- Thêm và quản lý phòng học.
- Thêm và quản lý lớp học phần.
- Thêm và quản lý giảng viên.
- Xếp lớp học phần vào phòng học.
- Kiểm tra xung đột phòng học.
- Kiểm tra xung đột giảng viên.
- Kiểm tra sức chứa phòng học.
- Xem thời khóa biểu theo phòng.
- Xem thời khóa biểu theo giảng viên.
- Thay đổi chiến lược xếp lịch.

3.2. Chức năng nâng cao
- Ưu tiên phòng học phù hợp nhất.
- Ưu tiên lịch giảng viên.
- Hỗ trợ tìm kiếm phương án xếp lịch hợp lý.
4. Kế hoạch thực hiện trong 2 tuần
Thời gian	Công việc	Kết quả
- Phân tích đề bài, thiết kế class, tạo GitHub	Hoàn thành kế hoạch
-	Xây dựng nhóm class PhongHoc	Hoàn thành quản lý phòng
-	Xây dựng nhóm class LopHocPhan	Hoàn thành quản lý lớp
-	Xây dựng class TietHoc	Hoàn thành xử lý thời gian
-	Xây dựng class GiangVien	Hoàn thành quản lý giảng viên
-	Xây dựng class QuanLyLich	Hoàn thành quản lý lịch và phát hiện xung đột
-	Xây dựng chức năng xếp lớp vào phòng	Hoàn thành xếp lịch cơ bản
-	Xây dựng Strategy Pattern	Hoàn thành hai chiến lược
-	Xây dựng menu chương trình	Hoàn thành giao diện console
-	Kiểm thử và sửa lỗi	Chương trình hoạt động ổn định
-	Hoàn thiện tài liệu và GitHub	Hoàn thành dự án
5. Phân công công việc
- Thành viên 1	Xây dựng nhóm class PhongHoc
- Thành viên 2	Xây dựng nhóm class LopHocPhan
- Thành viên 3	Xây dựng class TietHoc và GiangVien
- Thành viên 4	Xây dựng QuanLyLich
- Thành viên 5  Xây dựng XepLich và tích hợp chương trình

Lưu ý: Điều chỉnh phân công theo số lượng thành viên thực tế của nhóm.

6. Kiến thức OOP và Design Pattern áp dụng
- Đóng gói (Encapsulation): Quản lý dữ liệu thông qua các thuộc tính và phương thức.
- Kế thừa (Inheritance): Xây dựng các loại phòng học và lớp học phần từ class cha.
- Đa hình (Polymorphism): Sử dụng hàm ảo sucChua() và phuHopVoi().
- Nạp chồng toán tử (Operator Overloading): Xây dựng operator== và operator< cho TietHoc.
- Template Method Pattern: Áp dụng trong LopHocPhan::kiemTraXep().
- Strategy Pattern: Áp dụng trong XepLich với hai chiến lược xếp lịch.

7. Kết quả dự kiến

- Chương trình quản lý thời khóa biểu bằng C++.
- Đầy đủ các class theo yêu cầu đề bài.
- Các chức năng quản lý và kiểm tra xung đột.
- Hai chiến lược xếp lịch.
- Menu hoạt động lặp lại và xử lý dữ liệu nhập sai.
