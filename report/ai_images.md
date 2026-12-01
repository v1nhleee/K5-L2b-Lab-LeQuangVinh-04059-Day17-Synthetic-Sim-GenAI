# Ảnh sinh bằng AI

# Báo cáo đánh giá bộ ảnh AI (Lab 17)

## Model / công cụ
- **Model:** `stable-diffusion-v1-5/stable-diffusion-v1-5` (`diffusers`, `torch.float16`)
- **Môi trường / công cụ sinh ảnh:** Google Colab (GPU T4)
- **Công cụ gán nhãn:** `scripts/label_ai.py` (`out/label_ai.html`), xuất nhãn XML cho 3 lớp `person`, `car`, `bus`

## Prompt (ghi các prompt đã dùng)
- **G1 (Đường phố / đô thị có người đi bộ & phương tiện):** Góc nhìn camera dashcam trên đường phố, có người đi bộ và ô tô/xe buýt, ánh sáng ban ngày rõ nét.
- **G2 (Đêm / mưa / phản chiếu mặt đường):** Góc nhìn dashcam ban đêm trời mưa, mặt đường ướt phản chiếu ánh đèn, có người băng qua đường và các phương tiện giao thông.
- **G3 (Mật độ giao thông đông đúc / ùn tắc):** Góc nhìn dashcam trên tuyến đường đông phương tiện (ô tô, xe buýt, xe hai bánh và người tham gia giao thông).
- **G4 (Thời tiết xấu / sương mù / tầm nhìn hạn chế):** Góc nhìn dashcam trong điều kiện sương mù hoặc thời tiết xấu làm giảm tầm nhìn xa trên đường.
- **G5 (Góc nhìn phức tạp / vật thể bị che khuất một phần):** Góc nhìn dashcam có phương tiện hoặc người đi bộ bị che khuất một phần bởi vật thể khác hoặc chướng ngại vật.

*(Nếu có chỉnh sửa câu prompt gốc hoặc thêm nhóm nào khi chạy trên Colab, bạn ghi chi tiết từng câu prompt thực tế vào đây.)*

## Số ảnh sinh ra & Số ảnh giữ lại
- **Số ảnh sinh ra:** 30 ảnh
- **Số ảnh đã loại:** 9 ảnh (do nhòe chuyển động/ánh đèn, mất biên dạng chủ thể, sai góc nhìn dashcam hoặc kém chất lượng)
- **Số ảnh giữ lại (`ai_images/`):** `21` ảnh (`g1_01`–`g1_05`, `g2_01`, `g3_00`–`g3_02`, `g3_04`–`g3_05`, `g4_00`–`g4_05`, `g5_00`, `g5_03`–`g5_05`) — mỗi nhóm đều có ảnh hợp lệ để gán nhãn.

## Lỗi thường gặp ở ảnh AI
- **Nhòe chuyển động và nhòe sáng:** Vào ban đêm, trời mưa hoặc sương mù, vệt đèn và hiệu ứng nhòe làm mờ ranh giới ô tô, xe buýt và người đi bộ, khiến khó xác định chính xác mép bounding box hoặc buộc phải bỏ qua vật thể không nhận diện rõ.
- **Biến dạng chi tiết và góc nhìn chưa chuẩn dashcam:** Một số ảnh sinh ra có góc máy thấp hoặc thiếu sự nhất quán về tỷ lệ/hình dạng vật thể, cần lọc bỏ trước khi gán nhãn.
- **Khó phân biệt vật thể xa/nhỏ và xe hai bánh:** Các vật thể ở xa có kích thước nhỏ (dưới khoảng `20x20 px`) dễ gây nhầm lẫn; với xe máy/xe đạp cần chỉ gán `person` cho người lái chứ không gán cả phương tiện hai bánh.
- **Che khuất một phần (`occluded`):** Nhiều tình huống giao thông có người hoặc xe bị che một phần, đòi hỏi kéo box sát phần nhìn thấy và bật cờ `occluded` chính xác.

## So sánh với ảnh CARLA, ảnh AI hơn gì và kém gì
- **Điểm ảnh AI hơn CARLA:**
  - Hình ảnh có cảm giác tự nhiên, chân thực hơn về ánh sáng môi trường, phản chiếu mặt đường mưa/đêm và bối cảnh đời thường thay vì đồ họa mô phỏng 3D.
  - Dễ tạo ra các tình huống thời tiết/ánh sáng mang sắc thái nghệ thuật hoặc phức tạp đa dạng theo prompt.
- **Điểm ảnh AI kém CARLA:**
  - **Tính nhất quán và độ sắc nét biên dạng:** Ảnh AI dễ bị nhòe, mất nét hoặc biến dạng chi tiết khi gặp mưa, đêm tối, sương mù hoặc vật thể nhỏ/xa, làm tăng độ khó và sai số khi vẽ bounding box thủ công.
  - **Tính kiểm soát kịch bản và nhãn:** CARLA là môi trường giả lập có cấu trúc rõ ràng, dễ kiểm soát góc nhìn dashcam và vị trí vật thể hơn so với sinh ảnh xác suất từ text prompt.
