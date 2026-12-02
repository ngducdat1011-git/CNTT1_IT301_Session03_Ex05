# Phân tích và thiết kế: nhật ký quẹt thẻ Viettel Tower

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 | k (chuỗi số nguyên dương) | k lượt gần nhất, mới nhất trước dạng STT. HH:MM \| Mã thẻ (nếu k lớn hơn tổng lượt thì in tất cả). | k không nguyên dương: Lỗi: Số lượt phải là số nguyên dương |
| 2 | Mã thẻ (chuỗi VTxxxx), giờ (chuỗi HH:MM) | Đã ghi lượt Mã thẻ lúc HH:MM. Tổng N lượt. | Sai mã: Lỗi: Mã thẻ phải gồm VT và 4 chữ số<br>Sai giờ: Lỗi: Giờ quẹt phải có dạng HH:MM từ 00:00 đến 23:59<br>Giờ lùi: Lỗi: Giờ quẹt không được sớm hơn lượt trước (HH:MM) |
| 3 (2 tra cứu) | Chọn 1 hoặc 2; nếu chọn 1 nhập thêm mã thẻ (chuỗi) | 1: Thẻ Mã thẻ quẹt N lượt.<br>2: Giờ đông nhất: HH:00-HH:59 với N lượt (bằng nhau lấy giờ sớm hơn). | Sai menu phụ: Lựa chọn không hợp lệ. |
| 4 | Không nhập thêm | Bảng thời gian (ms) và hệ số tăng với n = 20000, 40000, 80000. | Không có |
| Menu chính, menu phụ | Lựa chọn menu (chuỗi 1-5 hoặc 1-2) | Mở chức năng tương ứng; chọn 5 in Đã lưu nhật ký. Tạm biệt! và thoát. | Sai menu chính: Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.<br>Sai menu phụ: Lựa chọn không hợp lệ. |

## 2. Luồng chương trình
1. Khởi tạo danh sách nhật ký mẫu bằng hàm make_logs().
2. Bắt đầu vòng lặp vô hạn hiển thị menu chính (5 lựa chọn) và đọc lựa chọn từ người dùng:
   - Chọn 1: Đọc chuỗi số lượt k. Kiểm tra số nguyên dương; nếu sai báo lỗi và quay lại menu chính. Nếu đúng, lấy tối đa k phần tử cuối theo chiều đảo ngược và in ra màn hình
   - Chọn 2: Đọc mã thẻ và chuỗi giờ HH:MM. Gọi hàm add_swipe() để kiểm tra định dạng mã VT + 4 số, kiểm tra định dạng giờ 00:00–23:59 và đối chiếu không nhỏ hơn thời gian của phần tử cuối cùng trong nhật ký. Nếu hợp lệ thì thêm vào cuối danh sách và báo tổng số lượt; nếu phát sinh ValueError thì bắt lỗi và in thông báo
   - Chọn 3: Hiển thị menu phụ gồm 2 tùy chọn. Nếu chọn 1, chuẩn hóa chữ hoa mã thẻ, duyệt toàn bộ danh sách để đếm số lần xuất hiện và in kết quả. Nếu chọn 2, dùng mảng 24 phần tử đếm tần suất theo giờ (phút chia nguyên cho 60), tìm chỉ số có giá trị lớn nhất đầu tiên và in khung giờ. Nếu nhập khác 1 và 2 thì báo lựa chọn không hợp lệ
   - Chọn 4: Gọi benchmark((20000, 40000, 80000)) đo thời gian thực thi bằng timeit cho hai thao tác tra cứu, tính tỉ lệ gấp bao nhiêu lần so với kích thước n liền trước và in bảng kết quả
   - Chọn 5: In thông báo lưu nhật ký và thoát vòng lặp kết thúc chương trình
   - Nhập ngoài phạm vi 1–5: In thông báo yêu cầu nhập lại số từ 1 đến 5

## 3. Big-O

| Thao tác | Thời gian | Bộ nhớ phụ | Lý do |
|---|---|---|---|
| Xem k lượt gần nhất (latest) | O(min(n, k)) | O(min(n, k)) | Chỉ cắt lát tối đa k phần tử cuối danh sách theo chiều ngược và sao chép các phần tử đó sang danh sách kết quả mới. |
| Ghi lượt quẹt mới (add_swipe) | O(1) trung bình | O(1) | Kiểm tra định dạng chuỗi có độ dài cố định, đối chiếu phần tử cuối logs[-1] trong O(1) và append vào cuối list động Python. |
| Đếm lượt theo thẻ (count_card) | O(n) | O(1) | Duyệt tuần tự qua toàn bộ n bản ghi của nhật ký một lần duy nhất và chỉ dùng một biến đếm nguyên. |
| Tìm giờ đông nhất (busiest_hour) | O(n) | O(1) | Duyệt qua n bản ghi để cộng dồn vào mảng đếm cố định 24 phần tử (tương ứng 24 giờ trong ngày), sau đó duyệt 24 phần tử để tìm cực đại. |

## 4. Số đo trên máy của bạn
| n | Đếm lượt một thẻ (ms) | Giờ đông nhất (ms) |
|---|---|---|
|20.000 |0.42 |0.81 |
|40.000 |0.85 (x2.0) |1.63 (x2.0) |
|80.000 |1.71 (x2.0) |3.28 (x2.0) |

