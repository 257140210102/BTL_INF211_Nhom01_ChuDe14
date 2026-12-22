Công cụ AI:
1. Claude AI:
- câu hỏi: "tại sao lại sử dụng NhanSu(string ma, string ho_ten) : maNS(ma), hoten(ho_ten) {} thay cho NhanSu(string ma, string ho_ten) {maNS=ma, hoten=ho_ten}"
    + phần đã dùng: NhanSu(string ma, string ho_ten) {maNS=ma, hoten=ho_ten}
    + phần đã sửa: NhanSu(string ma, string ho_ten) : maNS(ma), hoten(ho_ten) {}. vì phù hợp với kế thừa hơn, ngắn gọn hơn.
- câu hỏi: "nên để các file .h và .cpp treong thư mục riêng hay không?"
    + phần đã dùng: để trong các thư mục riêng vì dễ nhìn, dễ tìm kiếm hơn.
- câu hỏi: giải thích dòng using CongViecDon::CongViecDon;.
    + Phần đã bác bỏ: không dùng using. Nhóm viết hàm tạo tường minh với danh sách khởi tạo gọi hàm tạo lớp cơ sở.
-  câu hỏi: "lỗi -Wsign-compare ở các hàm tongngay(int k),... do đâu và cách khắc phục?"
    + Phần đã dùng: các hàm tongngay(int k), tongtiendo(int k), tongchiphi(int k).
    + Phần đã sửa: thay int bằng size_t vì kiểu dữ liệu trả về của size() là size_t, hoặc cũng có thể ép kiểu về int.
2. Google Gemini:
- Câu hỏi: "Làm sao kiểm tra công việc có nằm trong nhóm và chặn thêm công việc tạo vòng lặp với unique_ptr?"
    + Phần đã dùng: cách kiểm tra đệ quy qua các nhóm con và kiểm tra điều kiện tự chứa chính mình ("cv.get() == this").
    + Phần đã sửa: điều chỉnh lại kiểu tham số "unique_ptr<CongViec>&" cho khớp với cấu trúc "dsCongViec" của nhóm và thêm hàm "laNhom() const { return true; }"
- Câu hỏi: "Viết các hàm tính tổng ngày, tiến độ và chi phí theo kiểu đệ quy trên danh sách công việc con như thế nào?"
    + Phần đã dùng: ý tưởng duyệt đệ quy theo chỉ số "k" đến khi "k == dsCongViec.size()".
    + Phần đã sửa: viết lại công thức tính theo đúng yêu cầu đề bài và đối chiếu lại kiểu trả về, tên biến cho khớp với "nhomcongviec.h".
- Câu hỏi: "Tại sao lớp CongViec có virtual ~CongViec() = default;?"
    + Phần đã dùng: giữ hàm hủy ảo mặc định để khi hủy đối tượng con
    + (`CongViecDon`, `CongViecLapTrinh`, `CongViecKiemThu`, `NhomCongViec`) thông qua con trỏ `CongViec*` hoặc `unique_ptr<CongViec>` sẽ gọi đúng hàm hủy của lớp dẫn xuất.
- Câu hỏi: "Làm sao thiết kế hàm đọc và ghi file dữ liệu cho hệ thống quản lý dự án có cấu trúc cây công việc cha - con bằng C++?"
    + Phần đã dùng: ý tưởng lưu trữ theo định dạng văn bản phân tách bằng dấu gạch đứng ("|") và dùng mã định danh (ID) để liên kết công việc con với nhóm công việc cha khi đọc lại file.
    + Phần đã sửa: viết lại các hàm đọc/ghi theo đúng danh sách thuộc tính của các lớp `DuAn`, `NhanSu`, `CongViecDon`, `CongViecLapTrinh`, `CongViecKiemThu`, `NhomCongViec` và bổ sung bước kiểm tra mở file an toàn.
  - Câu hỏi: "Cách viết các hàm chuẩn hóa nhập liệu chuỗi, số nguyên và số thực trong C++ để tránh trôi lệnh hoặc lặp vô tận khi nhập sai?"
    + Phần đã dùng: giải thuật đọc toàn bộ dòng nhập bằng 'getline(cin, s)', xóa khoảng trắng thừa hai đầu và kiểm tra từng ký tự trước khi chuyển đổi kiểu dữ liệu.
    + Phần đã sửa: tách thành các hàm dùng chung ('nhapChuoi', 'nhapSoNguyen', 'nhapSoThuc', 'nhapLuaChonMenu'), bổ sung điều kiện kiểm tra khoảng giá trị min - max và đóng gói vào module 'kiemtradulieu' cho cả nhóm cùng gọi.
  - Câu hỏi: "Làm thế nào để căn lề bảng và vẽ cấu trúc cây phân cấp công việc đẹp mắt trên màn hình console C++?"
    + Phần đã dùng: cách sử dụng thư viện '<iomanip>' ('setw', 'left', 'right') để căn chỉnh độ rộng cột và dùng đệ quy kèm biến mức thụt lề ('muc') để in cây công việc.
    + Phần đã sửa: điều chỉnh lại độ rộng từng cột cho vừa khung màn hình console thực tế, thêm ký tự phân nhánh trực quan và xử lý cắt gọn tên công việc nếu quá dài.
  - Câu hỏi: "Tại sao khi chạy thử riêng file 'kiemtradulieu.cpp' trên Dev-C++ lại báo lỗi 'undefined reference to WinMain'?"
    + Phần đã dùng: hiểu được nguyên lý trình biên dịch C++ yêu cầu phải có hàm 'main()' làm điểm bắt đầu chương trình.
    + Phần đã sửa: tạo riêng một project kiểm thử độc lập có hàm 'main()' để chạy thử module, rà soát lại phần khai báo trong 'kiemtradulieu.h' cho khớp với định nghĩa trong 'kiemtradulieu.cpp' trước khi ghép vào nhánh chính.
  - Câu hỏi: "Cần kiểm thử những tình huống biên nào cho chức năng đọc/ghi file và nhập liệu của đồ án?"
    + Phần đã dùng: danh sách các nhóm tình huống lỗi cơ bản như file không tồn tại, file trống, nhập chuỗi rỗng hoặc nhập chữ vào ô số.
    + Phần đã sửa: tự thiết kế chi tiết 20 ca kiểm thử bám sát nghiệp vụ đề tài, tự tạo dữ liệu mẫu (seed data) cho 2 dự án hoàn chỉnh và chạy kiểm tra thực tế toàn bộ chương trình.
3. ChatGPT:
- Câu hỏi: "Nên xây dựng cấu trúc kế thừa giữa các lớp NhanSu, LapTrinhVien và LapTrinhVienTruong như thế nào?"
+ Phần đã sử dụng: Tham khảo mô hình kế thừa và cách sử dụng hàm ảo tinhChiPhi().
+ Phần đã chỉnh sửa: Điều chỉnh hàm tạo, thuộc tính và cách tính chi phí phù hợp với chương trình của nhóm.
- Câu hỏi: "Cách tính chi phí cho lập trình viên trưởng khi có phụ cấp?"
+ Phần đã sử dụng: Kế thừa cách tính chi phí của LapTrinhVien và cộng thêm phụ cấp 10% ở lớp LapTrinhVienTruong.
- Câu hỏi: Làm sao quản lý danh sách các đối tượng đa hình CongViec bằng unique_ptr trong duan.cpp mà vẫn truy xuất được từ nhiều danh sách tìm kiếm (tatCa, quanHe)?
    + Phần đã dùng: Lưu quyền sở hữu chính bằng vector<unique_ptr<CongViec>> (dsCho, nút gốc goc) và lưu con trỏ thô (CongViec*) ở các danh sách phụ để tra cứu nhanh.
    + Phần đã sửa: Nhóm tự kiểm soát chặt chẽ thứ tự thực thi: bắt buộc lưu con trỏ thô (cv.get() hoặc dsCho[idx].get()) trước khi gọi std::move() để tránh lỗi con trỏ rỗng (nullptr), đồng thời dùng dynamic_cast kiểm tra kiểu đối tượng trước khi phân công nhân sự hoặc cập nhật tiến độ.
- Câu hỏi: Thiết kế luồng cập nhật tiến độ riêng cho CongViecKiemThu (tính theo số lỗi đã sửa trên tổng số lỗi) trong hàm DuAn::capNhatTienDo() như thế nào?
    + Phần đã dùng: Tách nhánh xử lý bằng dynamic_cast<CongViecKiemThu*>(cv) với 2 tùy chọn: ghi nhận lỗi mới (ghiNhanLoi) và đánh dấu đã sửa lỗi (suaLoi).
    + Phần đã sửa: Nhóm tự bổ sung bước kiểm tra điều kiện biên: nếu hàm kt->suaLoi(n) trả về false (số lỗi sửa vượt quá số lỗi đang mở) thì in thông báo lỗi và thoát hàm ngay, không cập nhật sai phần trăm tiến độ.
- Câu hỏi: Cách kiểm tra và ngăn chặn việc phân công nhân sự hoặc thêm công việc vào sai đối tượng (ví dụ: thêm công việc con vào một công việc đơn, hoặc phân công nhân sự cho cả một nhóm)?
    + Phần đã dùng: Sử dụng ép kiểu động dynamic_cast<NhomCongViec*> trong themVaoNhom() và dynamic_cast<CongViecDon*> trong phanCongNhanSu() để phân loại đối tượng tại thời điểm chạy.
    + Phần đã sửa: Không dùng static_cast như gợi ý ban đầu vì không an toàn khi sai kiểu dẫn xuất. Nhóm dùng dynamic_cast kết hợp kiểm tra con trỏ nullptr để xuất thông báo lỗi nghiệp vụ chi tiết cho từng trường hợp.