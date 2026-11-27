# Báo cáo Day 13 — Mai Văn Phong, 2A202603256

## 1. Kết luận trước

MSSV `2A202603256`, task `D13-2A202603256`. Mười frame: `s01f19`, `s01f45`, `s02f05`, `s02f23`, `s03f03`, `s03f25`, `s04f37`, `s04f53`, `s05f18`, `s05f42`. Bảng A hiện có 80 cuboid; ít nhất là `s01f45` với 7 cuboid, nhưng hồ sơ không ghi lý do số lượng khác các frame còn lại. Phiếu tự kiểm có cảnh báo ở 9/80 cuboid. Hồ sơ hiện tại không ghi tự đánh giá phần chắc nhất/yếu nhất.

Máy chạy bài là Windows/PowerShell; cấu hình lưu CVAT tại `http://localhost:8080`, username `phongmai`. Trình duyệt, phiên bản CVAT và MSSV bạn ngồi cạnh không được lưu trong repo nên chưa xác nhận được.

Repo có bảng A, phiếu tự kiểm và 10 ảnh preview sinh từ lệnh `preview`; không có lịch sử thao tác giao diện để xác nhận từng bước Top/Side/Front. Bảng xuất hiện không báo cuboid Track.

## 2. Đọc frame (Bước 2)

Ảnh T1 không có trong thư mục minh chứng hiện tại; theo thông tin của học viên, Coach đã miễn các ảnh còn thiếu. Ghi chép quan sát riêng cho hai frame đọc kỹ không có trong repo.

| Frame | Hướng trên ảnh Top; +x, +y | Mặt đường | Vật xa nhất đọc được | Loại vật | Phía sau/hai bên | Cụm chưa đọc được |
|---|---|---|---|---|---|---|
| `s01f19` | Chưa ghi nhận | Chưa ghi nhận | Chưa ghi nhận | Chưa ghi nhận | Chưa ghi nhận | Chưa ghi nhận |
| `s01f45` | Chưa ghi nhận | Chưa ghi nhận | Chưa ghi nhận | Chưa ghi nhận | Chưa ghi nhận | Chưa ghi nhận |

Khái quát, camera cho biết màu sắc và dấu hiệu nhận dạng loại vật; LiDAR cho vị trí, khoảng cách và hình học 3D theo mét. Không có ghi chép nào trong repo nối các nhận xét này với hai frame trên.

| Frame lướt | Hướng phía trước trên ảnh Top | Điều lạ |
|---|---|---|
| `s02f05` | Chưa ghi nhận | Chưa ghi nhận |
| `s02f23` | Chưa ghi nhận | Chưa ghi nhận |
| `s03f03` | Chưa ghi nhận | Chưa ghi nhận |
| `s03f25` | Chưa ghi nhận | Chưa ghi nhận |
| `s04f37` | Chưa ghi nhận | Chưa ghi nhận |
| `s04f53` | Chưa ghi nhận | Chưa ghi nhận |
| `s05f18` | Chưa ghi nhận | Chưa ghi nhận |
| `s05f42` | Chưa ghi nhận | Chưa ghi nhận |

## 3. Ba cuboid có hướng dẫn (Bước 3)

Ba ảnh T2 hiện có trong ZIP: `t2-a-car.png`, `t2-b-bus-truck.png`, `t2-c-ped-cyclist.png`. Bảng dưới chọn ví dụ theo class từ Bảng A hiện tại; repo không ghi quan hệ chính xác giữa từng ảnh chụp và frame/idx.

| Ví dụ trong Bảng A | Class, kích thước (dài × rộng × cao) | Yaw | Đáy theo phiếu tự kiểm | Đã kiểm trực quan Top/Side/Front và ảnh? | So với Bảng 4.3 |
|---|---|---:|---|---|---|
| `s03f03 #1` | Car, 4.017 × 1.564 × 1.464 m | 269.9°; đúng đầu/đuôi chưa xác minh bằng ảnh | `ground_gap_m` +0.02 m, sát mặt đường ước tính | Không có nhật ký kiểm tra | So dải sedan: rộng 1.564 m, thấp hơn mốc 1.70 m; dài/cao trong dải sedan |
| `s05f42 #3` | Bus, 12.016 × 2.841 × 3.351 m | 269.2°; đúng đầu/đuôi chưa xác minh bằng ảnh | `ground_gap_m` +0.02 m, sát mặt đường ước tính | Không có nhật ký kiểm tra | Dài/cao trong dải xe buýt thường; rộng vượt mốc 2.60 m |
| `s04f37 #5` | Cyclist, 1.967 × 0.747 × 1.630 m | 272.6°; đúng hướng chưa xác minh bằng ảnh | `ground_gap_m` +0.06 m, sát mặt đường ước tính | Không có nhật ký kiểm tra | Nếu là xe máy có người: trong dải tham chiếu; nếu là xe đạp có người: dài và rộng vượt nhẹ dải. Bảng A không xác định loại xe cụ thể hơn |

Không có ghi chép vòng hiệu chuẩn về điểm khác nhau với bạn học. Repo cũng không lưu danh sách vật bị bỏ qua vì thiếu cơ sở, nên không thể xác nhận trường hợp nào đã bị bỏ qua.

## 4. Bốn hiện tượng chất lượng (Bước 4)

Các ảnh T4 không có trong ZIP theo ngoại lệ Coach đã cho phép. Hai ví dụ dưới đây lấy từ tài liệu hiện tượng của lab; chúng là frame gợi ý ở task chung, không phải ảnh chụp T4 của học viên. Hiện tượng thưa ở xa lấy từ số liệu task cá nhân.

| Hiện tượng | Frame / nguồn hiện có | Nguyên nhân (giả thuyết) | Bằng chứng được ghi lại | Hệ quả theo guideline |
|---|---|---|---|---|
| Bóng che | `s02f00`, task chung `D13-HC485087` (frame gợi ý trong tài liệu lab) | Xe buýt có thể chắn tia LiDAR | Tài liệu mô tả vùng phía sau xe buýt gần như không có điểm; không có ảnh T4 cá nhân trong repo | Vùng khuất không đồng nghĩa đường trống; bật occluded khi vật bị che và chỉ suy luận phần khuất có cơ sở |
| Thưa ở xa | `s01f19 #8`, task cá nhân | Mật độ điểm giảm theo khoảng cách là một khả năng | Car cách 49.83 m; `points_in` 64 | Chỉ vẽ khi thấy khoảng 15–20% thể tích hoặc suy luận được; nếu không đủ bằng chứng thì bỏ qua/ghi LOW_VISIBILITY |
| Phản xạ thấp/ít điểm | `s04f02`/`s02f00` là frame đối chiếu gợi ý trong tài liệu, task chung | Sơn tối hoặc kính có thể cho phản xạ yếu hơn | Hồ sơ cá nhân không ghi cụm cụ thể đã quan sát; không có ảnh T4 | Xem camera cùng hình học point cloud; không nới cuboid theo quầng intensity và không khẳng định nguyên nhân khi chưa kiểm chứng |
| Điểm lạ | `s02f35`, task chung (frame gợi ý trong tài liệu lab) | Nguyên nhân chưa rõ; lỗi đo hoặc điểm nhiễu chỉ là giả thuyết | Tài liệu mô tả cụm điểm dưới mặt đường; không có ảnh T4 cá nhân | Không gán cụm điểm lạ thành một vật khi không có hình học/vật thể hỗ trợ |

## 5. Số từ cuboid của tôi (Bước 5)

Ba ví dụ từ Bảng A và phiếu tự kiểm. `r = √(x²+y²+z²)`; đáy bằng `z − h/2`.

| Cuboid (frame, idx, class) | z (m) | h (m) | z đáy (m) | dist_m (m) | r (m) | yaw (°) | Nhận xét theo ground gap |
|---|---:|---:|---:|---:|---:|---:|---|
| `s03f03 #1 Car` | −1.027 | 1.464 | −1.759 | 3.64 | 3.78 | 269.9 | gap +0.02 m, gần mặt đường ước tính |
| `s05f42 #3 Bus` | −0.019 | 3.351 | −1.694 | 20.72 | 20.72 | 269.2 | gap +0.02 m, gần mặt đường ước tính |
| `s04f37 #5 Cyclist` | −0.843 | 1.630 | −1.658 | 13.29 | 13.31 | 272.6 | gap +0.06 m, gần mặt đường ước tính |

Cuboid gần nhất hiện tại là `s03f03 #1 Car`: `dist_m` 3.64 m, `r` 3.78 m. Xa nhất là `s01f19 #8 Car`: `dist_m` 49.83 m, `r` 49.83 m.

Đối chiếu kích thước: Car `s03f03 #1` có kích thước 4.017 × 1.564 × 1.464 m; so với dải sedan, chiều rộng thấp hơn cận 1.70 m khoảng 0.136 m. Cyclist `s04f37 #5` có kích thước 1.967 × 0.747 × 1.630 m; nếu là xe máy có người thì nằm trong dải tham chiếu, còn nếu là xe đạp có người thì dài hơn cận trên 0.067 m và rộng hơn 0.047 m. Bảng A không cho biết subtype nên không kết luận thêm.

Ví dụ yaw trong Bảng A: `s01f19 #2 Car` là 270.0°; `s04f37 #6 Car` là 88.9°. Hai giá trị nằm gần các hướng 270° và 90° nêu trong lab; hồ sơ không có ảnh ghép để xác nhận chiều xe thực tế.

| Cuboid Car | dist_m (m) | points_in |
|---|---:|---:|
| `s03f03 #2` | 5.07 | 2456 |
| `s04f53 #7` | 15.30 | 598 |
| `s05f18 #3` | 25.17 | 302 |
| `s02f05 #6` | 39.40 | 145 |

Trong bốn ví dụ này, khoảng cách tăng từ 5.07 m lên 39.40 m (khoảng 7.8 lần), còn số điểm giảm từ 2456 xuống 145 (còn khoảng 5.9%, tức ít hơn khoảng 17 lần). So với đường cong slide (1968, 718, 214, 72 điểm lần lượt ở 0–10, 10–20, 20–30, 30–40 m), các mẫu này có cùng xu hướng giảm nhưng không trùng số; đây là các cuboid khác nhau, không phải phép đo cùng một vật.

Phiếu tự kiểm hiện có 9 cảnh báo: `s01f19 #6 Car` (cao ngoài dải), `s01f45 #6 Car` (dài ngắn và nhiều điểm sát mép), `s03f03 #6 Car` (rộng ngoài dải), cùng `s03f25 #3–#8 Cyclist` (cao ngoài dải và có điểm sát mép). Repo không lưu lịch sử chỉnh sửa, nên không xác định được đã sửa hai cuboid nào hay đã giữ cờ nào vì lý do gì.

MSSV bạn đổi kiểm và hai giá trị đã đối chiếu không có trong hồ sơ hiện tại.

## 6. Ý nghĩa của nhãn, cách dùng AI và điều còn chưa chắc

Nhãn 3D dùng mét để biểu diễn vị trí và kích thước trong không gian, không phụ thuộc góc nhìn hay độ phân giải camera. Với vật thưa điểm, guideline yêu cầu khoảng 15–20% thể tích nhìn thấy hoặc có đủ cơ sở suy luận; nếu không thì bỏ qua thay vì đoán hộp.

**Dùng AI:** ChatGPT/Codex. Câu hỏi: hỗ trợ hoàn thiện báo cáo từ các tệp CSV hiện có và hiểu lỗi checker. Kết quả được dùng để tính các giá trị trong mục 5, điền metadata, phân biệt phần có dữ liệu với phần chưa được ghi nhận; không dùng AI để đọc ảnh T2/T4.

Điều chưa xác nhận được từ repo: phiên bản trình duyệt/CVAT, ghi chép quan sát trực tiếp ở T1/T4, các cuboid đã sửa sau preview, lý do giữ cờ, và việc đổi kiểm với bạn học. Không có ghi chép lỗi phát hiện sau hạn.

**Ngoại lệ minh chứng ảnh:** theo thông tin học viên cung cấp, Lab Coach đã miễn 8 ảnh còn thiếu. ZIP LMS hiện có 3 ảnh T2.
