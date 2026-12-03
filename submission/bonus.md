# Bonus Day 19 · Track 4

**Họ và tên:** Lê Thành Nguyên · **MSSV:** 2A202603733

Mọi số liệu lấy từ lần chạy trong `lab_day19_student.ipynb` (Colab T4, 15 epoch, imgsz 640, seed 0, cùng test niêm phong).

## 1. "Đêm giả" có thay được đêm thật không?

C = D19-v1 + 60 ảnh `lam_toi` sinh từ khung train thuộc phiên sáng. Số ảnh thêm bằng đúng số khung pool của B, nhưng không tốn suất gán nhãn.

| Mô hình | Dữ liệu thêm vào v1 | Suất | mAP50 toàn test | mAP50 tối | Recall tối | Recall người tối |
|---|---|---:|---:|---:|---:|---:|
| A | không | 0 | 0,291 | 0,281 | 0,331 | 0,288 |
| B | 60 khung pool, 34 khung từ 9 phiên tối | 60 | 0,299 | 0,301 | 0,341 | 0,282 |
| C | 60 ảnh đêm giả | 0 | 0,294 | 0,276 | 0,335 | 0,285 |

**Kết luận: lần chạy này không cho thấy đêm giả thay được đêm thật.**

- **mAP50 tối:** C (0,276) không hơn A (0,281), còn B đạt 0,301. Đêm thật là bản duy nhất nhích lên ở chỉ số này.
- **Recall người tối:** ba bản gần như bằng nhau (0,288 / 0,282 / 0,285). Cả đêm thật lẫn đêm giả đều chưa cải thiện được chỉ số mà bài toán cần.

**Vì sao đêm giả khó thay đêm thật.** `lam_toi` giảm sáng đều toàn khung, ám xanh và thêm nhiễu. Ảnh đêm thật trong test (T0012, T0018) có đèn đường vàng, đèn pha, vùng cháy sáng nằm cạnh vùng gần như đen. Người chìm trong bóng hoặc ngược sáng là tình huống mà ảnh ngày bị làm tối không tạo ra. Đêm giả cũng không thêm cảnh mới: 60 ảnh sinh ra vẫn là nơi chốn, góc bay và con người đã có trong train.

**Giới hạn.** Mỗi bản chỉ train một seed. Lát tối có 42 khung, 847 người, 10 phiên. Chênh lệch vài phần nghìn giữa A, B, C có thể chỉ là dao động khi train, nên tôi không xếp hạng ba bản theo recall người.

## 2. Bài tập về nhà 2: hàng chờ dùng độ sáng thay cho độ bất định

**Câu hỏi.** Thay `bat_dinh` bằng một tín hiệu không phụ thuộc hộp dự đoán của M0 thì độ phủ phiên tối thay đổi thế nào so với chính sách K, ở cùng 60 suất?

**Cách làm.** Chính sách S dùng lại đúng hàm `chon_ket_hop` (trần 4 khung mỗi phiên, 30 % ngẫu nhiên, seed 0), chỉ thay điểm xếp hạng bằng `-độ sáng`, tức khung càng tối càng được ưu tiên. Code nằm ở ô xem trước của Phần 5.

| Chính sách | Khung | Phiên | Khung thuộc phiên tối | Phiên tối | Khung M0 không đề xuất người | Tối đa khung/phiên |
|---|---:|---:|---:|---:|---:|---:|
| H: chỉ bất định | 60 | 15 | 12 | 5 | 0 | 10 |
| K: kết hợp | 60 | 19 | 22 | 8 | 5 | 4 |
| **S: độ sáng** | 60 | 18 | **34** | **9** | **17** | 4 |
| K*: K theo tầng, tối trước (đã gửi) | 60 | 19 | 34 | 9 | 14 | 4 |

**Nhận xét.**

- S phủ đủ 9 phiên tối của pool với 34 khung; K phủ 8 phiên với 22 khung.
- S chọn 17 khung M0 không đề xuất người, K chỉ 5. Độ bất định chỉ tính được khi M0 đã đề xuất hộp, nên nó mù ở đúng nơi M0 mù. Khung U0031 là ví dụ: M0 đề xuất 0 người, nhãn có 23 người.
- Đổi lại, S phủ ít phiên hơn K (18 so với 19) và bỏ qua thông tin về khung nào M0 đang phân vân.
- Tôi gửi K* vì nó có cùng độ phủ tối như S, đồng thời vẫn dùng độ bất định để xếp hạng trong từng tầng.

**Giới hạn.** Độ phủ tốt hơn chưa có nghĩa mô hình tốt hơn. B train với danh sách K* vẫn có recall người tối là 0,282 so với 0,288 của A. Tôi chưa train riêng với danh sách của K hoặc S, nên chưa kết luận được hàng chờ nào cho mô hình tốt hơn.
