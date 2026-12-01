# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Trời tối chập tối đúng S-01, mặt đường ướt phản chiếu đèn nhưng hạt mưa và sương gần như không thấy rõ. Thấy 1 xe buýt đỗ chắn ngang đường và 1 người đi bộ (`person #3`) đi ngang phía trước xe buýt; không thấy xe con hay người khuất sau xe buýt như kịch bản yêu cầu, bánh sau xe buýt hơi chạm/cắt vào vạch vàng giữa đường.
- Nhận xét nhãn: Box và mask của `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) ôm sát viền vật thể; trong `objects.json` có 14 object bị che hoàn toàn (`vis=0.0`, `bbox_xywh: null`) nên không vẽ lên ảnh là hợp lý.
- Cần cải thiện kịch bản: Tăng lượng mưa (`precipitation` từ 42 lên ~75) để thấy rõ vệt mưa, thêm xe con chạy phía trước/xung quanh trong tầm nhìn camera thay vì bị che hết, và đặt xe buýt lệch góc tự nhiên hơn thay vì chắn ngang 90°.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Trời tối, mặt đường ướt bóng đèn, mưa rất mờ. Lỗi vật lý nặng: thân xe buýt đâm xuyên thẳng qua một cây xanh trên vỉa hè bên trái và bánh sau leo lên vỉa hè, đầu xe sát tường chắn bê tông bên phải. Người đi bộ (`person #3`) đi phía trước đầu xe buýt; không có xe khác trong khung hình.
- Nhận xét nhãn: Mask của `bus #1` (`vis=0.94`) đã trừ phần tán lá cây che phía trước nên khá chính xác theo pixel nhìn thấy, `person #3` (`vis=1.00`) sát viền; tuy nhiên ảnh bị lỗi xuyên vật thể nên không đạt chất lượng làm dữ liệu sạch.
- Cần cải thiện kịch bản: Bổ sung kiểm tra va chạm (collision/clearance check) khi spawn xe buýt để không đè lên vỉa hè hay xuyên qua cây, và loại bỏ các frame bị clipping nặng như ảnh này.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Ngã tư rộng vào ban đêm, mặt đường ướt phản chiếu ánh đèn đường, mưa và sương rất mờ. Thấy 1 xe buýt chắn ngang ngã tư và `person #3` đi ngang trước thân xe buýt; không có xe con hay người đi bộ nào khác xuất hiện trong tầm nhìn (sai lệch về mật độ giao thông so với S-01).
- Nhận xét nhãn: Nhãn `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) có box và mask rất chuẩn, không bỏ sót vật thể nhìn thấy nào; 5 object `vis=0.0` đã được ẩn đúng.
- Cần cải thiện kịch bản: Tăng mật độ xe và người xuất hiện thực tế trong vùng FOV 90° của camera (nhất là ở ngã tư rộng), đồng thời thay đổi ngoại hình/trang phục người đi bộ thay vì lặp lại `person #3`.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Đường cong có tường chắn bê tông phía sau, trời tối, mặt đường ướt, mưa hầu như không thấy. Xe buýt đỗ chắn ngang đường với phần đuôi leo hẳn lên vỉa hè bên trái; thân cây trên vỉa hè che một phần góc trên-trái xe buýt; `person #3` đi bộ ngay trên mép vỉa hè trước đuôi xe buýt; bên phải phía xa có 1 xe con màu đỏ (`car #16`).
- Nhận xét nhãn: Cả 3 nhãn `bus #1` (`vis=0.93`), `person #3` (`vis=1.00`) và `car #16` (`vis=1.00`) đều có box và mask sát vật, phần lá cây che góc xe buýt được loại trừ chính xác khỏi mask.
- Cần cải thiện kịch bản: Giảm chiều dài/điều chỉnh vị trí spawn xe buýt để không leo lên vỉa hè bên trái, và đặt người đi bộ băng ngang lòng đường rõ ràng hơn thay vì đi sát vỉa hè.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Cảnh phố đêm trước quảng trường lát gạch, đường ướt. Xe buýt ở rất gần camera, đầu xe leo lên vỉa hè lát gạch và sát bồn hoa bên phải. `person #3` đi ngay giữa lòng đường trước xe buýt; phía sau gầm xe buýt có lấp ló một phần rất nhỏ gầm/bánh xe con nhưng mắt thường gần như không nhận ra.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) chuẩn; nhưng `car #4` (`vis=0.01`, kích thước 77×5 px, 55 px) chỉ là một vệt mỏng dưới gầm xe buýt — độ che khuất quá cao, nên lọc bỏ để tránh làm nhiễu mô hình detection.
- Cần cải thiện kịch bản: Thiết lập ngưỡng lọc `visibility >= 0.20` và chiều cao tối thiểu cho bbox khi xuất nhãn, đồng thời lùi vị trí spawn xe buýt ra khỏi lề đường bên phải để không chạm bồn hoa.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Ngã tư đêm có nhà dân bên phải và tường chắn bên trái, mặt đường ướt nhưng không thấy rõ hạt mưa hay sương mù. Xe buýt nằm ngang đường, bánh trước chạm sát mép vỉa hè phải; `person #3` đi ngang trước đầu xe buýt; không thấy xe con nào khác trong khung hình.
- Nhận xét nhãn: Box và mask của `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`) bám sát biên vật thể, không có vật thể nhìn thấy bị thiếu nhãn.
- Cần cải thiện kịch bản: Bổ sung thêm xe con ở làn đối diện hoặc rẽ vào ngã tư, và tăng thông số mưa/sương (`fog_density` từ 12 lên ~30) để thể hiện đúng điều kiện thời tiết xấu của S-01.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Ngã tư đêm, đường ướt phản chiếu đèn đỏ phía dưới gầm xe. Xe buýt chắn ngang đường, bánh sau chạm mép dải phân cách bên trái; `person #3` đi trước thân xe buýt. Bên trái có 1 xe con màu xanh đen (`car #12`) nhưng vị trí hơi sát/trên phần lề đường phẳng; dưới gầm xe buýt có 1 xe con khác (`car #7`) bị che gần hết, chỉ thấy phần bánh/gầm và ánh đèn hậu.
- Nhận xét nhãn: `bus #1` (`vis=0.99`), `person #3` (`vis=1.00`) và `car #12` (`vis=0.94`) gán nhãn tốt; riêng `car #7` (`vis=0.18`, bbox 82×18 px) bị che khuất tới 82% dưới gầm xe buýt, nên cân nhắc lọc bỏ nếu áp dụng ngưỡng `visibility >= 0.20` (hoặc chỉ giữ nếu bài toán cần học ca cực khó).
- Cần cải thiện kịch bản: Cho `car #7` xuất hiện ở vị trí ló đầu/đuôi ra khỏi xe buýt (visibility 0.4–0.7) thay vì kẹt hoàn toàn dưới gầm, và kiểm tra làn đường cho xe bên trái.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Ảnh chụp bên trong hầm chui có tường gạch trắng và cột bê tông lớn bên trái. Ánh sáng đèn hầm rất sáng, không có trời tối chập tối, mưa hay sương mù như S-01 (chỉ có mặt đường hơi ẩm bóng). Xe buýt chắn gần kín chiều ngang hầm, `person #3` đi gần đuôi xe buýt.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) sát viền; nhưng `car #2` (`vis=0.03`, bbox 38×9 px, 185 px) chỉ là một mẩu gầm xe lấp ló dưới đuôi xe buýt sau chân người đi bộ — cần lọc bỏ.
- Cần cải thiện kịch bản: Loại bỏ các điểm spawn trong hầm kín (tunnel) khỏi kịch bản S-01 vì làm mất hoàn toàn yếu tố thời tiết đêm mưa và ánh sáng mặt trời −8°, đồng thời lọc các nhãn `vis < 0.15`.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Đường phố đêm cạnh dãy nhà trắng có cục nóng điều hòa bên phải, mặt đường ướt nhẹ, hạt mưa gần như không thấy. Xe buýt đỗ ngang đường với bánh trước leo lên hẳn vỉa hè bên phải; `person #3` đi ngang trước đầu xe buýt; không thấy xe con hay người đi bộ nào khác.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) có box và mask rất khớp; không có nhãn thừa hoặc thiếu.
- Cần cải thiện kịch bản: Dịch chuyển vị trí xe buýt lùi sang trái hoặc xoay góc hợp lý để bánh trước không leo lên vỉa hè, và thêm người đi bộ thứ hai xuất hiện từ phía sau/trước đầu xe buýt.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Đoạn đường cong khu dân cư ban đêm, có dải cỏ và nhà gỗ hai bên. Xe buýt chắn ngang khúc cua, bánh trước hơi lấn vào mép cỏ bên phải; `person #3` đi bộ ngay trước bánh sau xe buýt; không có xe khác xuất hiện. Mặt đường hơi ẩm nhưng hiệu ứng mưa/sương rất yếu.
- Nhận xét nhãn: Nhãn `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`) chính xác, box ôm gọn phần nhìn thấy.
- Cần cải thiện kịch bản: Đặt xe buýt theo hướng lưu thông trên đường cong thay vì chắn ngang tại khúc cua khuất tầm nhìn, thêm xe đi ngược chiều và tăng cường độ mưa (`precipitation` ~80).

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Đường phố đêm có tường gạch và hàng cây bên phải, mặt đường ướt nhưng mưa rất mờ. Xe buýt chắn ngang lòng đường, bánh trước sát mép cỏ bên phải; `person #3` đi ngang qua khoảng giữa xe buýt; khung hình trống trải, không có xe con nào khác.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) có box và mask chuẩn xác; chỉ có 1 object `vis=0.0` trong `objects.json` nên mật độ giao thông thực tế rất thấp.
- Cần cải thiện kịch bản: Tăng số lượng xe và người đi bộ spawn gần khu vực camera (ví dụ bán kính 30–50 m) để đảm bảo mật độ đúng như mục tiêu S-01.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Đường đêm cạnh tòa nhà cao tầng có cửa cuốn bên phải. Xe buýt ở cự ly khá gần (chiếm hơn nửa khung hình), chắn ngang đường; `person #3` đi ngay trước bánh sau xe buýt; không có xe con hay người khác. Hiệu ứng mưa trên ảnh gần như không nhận ra.
- Nhận xét nhãn: `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`) được gán box và mask chính xác; trong `objects.json` có tới 34 object `vis=0.0` bị xe buýt che hoặc ngoài khung hình.
- Cần cải thiện kịch bản: Thay đổi khoảng cách và góc đặt xe buýt (ví dụ lùi xa hơn hoặc chếch góc) để không che mất toàn bộ bối cảnh phía sau, giúp các xe khác vẫn lọt vào khung hình.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Đường đêm có tường chắn bê tông cao bên phải. Đầu xe buýt đỗ sát sạt vào tường bê tông (đèn pha chiếu thẳng vào tường, trông thiếu tự nhiên), đuôi xe lấn qua vạch vàng. `person #3` đi trước thân xe; phía sau đuôi xe buýt bên trái có một góc xe con (`car #17`) lấp ló, và dưới gầm đuôi xe có một vệt mảnh của `car #2`.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) chuẩn; `car #17` (`vis=0.27`, 23×29 px) bị che phần lớn sau đuôi xe buýt nhưng vẫn nhận diện được phần đầu xe nên có thể giữ làm ca che khuất; `car #2` (`vis=0.03`, 80×6 px) quá mảnh dưới gầm, cần lọc bỏ.
- Cần cải thiện kịch bản: Kiểm tra khoảng cách mũi xe buýt tới tường chắn (tối thiểu 2–3 m) để không cắm đầu vào tường, và lọc nhãn `vis < 0.15`.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Ngã ba đêm có tường chắn bê tông bên phải, mặt đường ướt bóng đèn. Xe buýt chắn ngang đường với bánh sau chạm/lấn mép vỉa hè trái; `person #3` đi ngang trước xe buýt; bên phải có 1 xe con thể thao màu đỏ (`car #14`) đang chạy rõ nét. Ảnh này có bố cục gần với kịch bản S-01 nhất trong nhóm có xe con, dù mưa vẫn rất mờ.
- Nhận xét nhãn: Cả 3 đối tượng `bus #1` (`vis=0.99`), `person #3` (`vis=1.00`) và `car #14` (`vis=0.97`) đều có box và mask rất sát và sạch.
- Cần cải thiện kịch bản: Tăng thêm hiệu ứng mưa/sương để rõ nét thời tiết xấu, và bổ sung thêm tình huống người đi bộ bắt đầu bước ra từ phía sau đầu/đuôi xe buýt thay vì luôn đi ở khoảng giữa.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Đường đêm cạnh tường chắn bê tông bên phải (bối cảnh lặp lại tương tự ảnh 02, 13). Bánh sau xe buýt leo hẳn lên dải phân cách/vỉa hè bên trái và hơi lún nhẹ vào mặt vỉa hè; `person #3` đi gần đầu xe buýt; không thấy xe con nào khác.
- Nhận xét nhãn: `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`) có box và mask chính xác; 41 object `vis=0.0` đều nằm ngoài tầm nhìn hoặc bị che hoàn toàn.
- Cần cải thiện kịch bản: Tránh lặp lại vị trí spawn sát tường bê tông trên bản đồ Town03, và sửa độ cao/vị trí spawn để bánh xe buýt không leo và lún vào vỉa hè.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Đường phố đêm có nhà ở bên trái, ghế đá và hàng rào cây bên phải. Xe buýt chắn ngang đường, bánh trước chạm mép vỉa hè phải. Ngoài `person #3` đi bộ ngay trước bánh trước xe buýt, có thêm một người đi bộ thứ hai (`person #7`, nữ mặc áo xanh) đứng trên vỉa hè bên phải. Không có xe con nào khác.
- Nhận xét nhãn: `bus #1` (`vis=0.98`), `person #3` (`vis=1.00`) và `person #7` (`vis=1.00`) đều được gán box và mask rất chuẩn xác, không bị sót người trên vỉa hè.
- Cần cải thiện kịch bản: Cho người đi bộ thứ hai di chuyển băng qua đường hoặc ló ra từ sau xe buýt thay vì đứng yên trên vỉa hè, và đa dạng hóa ngoại hình của `person #3`.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Đường rộng ban đêm có tường gạch bên phải và cầu vượt ở xa bên trái, mặt đường ướt nhưng mưa gần như không thấy. Xe buýt chắn ngang đường, `person #3` đi ngang trước bánh sau xe buýt; không có xe con nào khác trong khung hình.
- Nhận xét nhãn: `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`) có box và mask sát vật; không có vật thể bị bỏ sót.
- Cần cải thiện kịch bản: Bổ sung thêm xe con lưu thông trên các làn bên cạnh hoặc phía sau xe buýt, đồng thời tăng `precipitation` và `fog_density` để đúng chất lượng đêm mưa.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Đường đêm có hàng rào gỗ trắng bên phải và vỉa hè cao bên trái. Xe buýt ở khá gần camera, phần đuôi xe vươn qua hẳn trên vỉa hè bên trái và bánh sau sát mép bó vỉa; `person #3` đi trước giữa thân xe buýt; không thấy xe khác.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) được gán nhãn chuẩn xác; 26 object `vis=0.0` bị che khuất hoàn toàn.
- Cần cải thiện kịch bản: Thu hẹp hoặc dịch vị trí đỗ xe buýt vào đúng lòng đường để đuôi xe không tràn lên vỉa hè, và thêm người đi bộ bị che một phần phía sau xe buýt.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Ngã tư lớn ban đêm có hệ thống đèn tín hiệu giao thông (đèn đỏ). Xe buýt đỗ chắn ngang giữa ngã tư, `person #3` đi ngang trước thân xe theo hướng hơi chếch; mặt đường ướt phản chiếu đèn nhưng không thấy rõ mưa, và không có xe con nào khác tại ngã tư.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`, bbox 27×126 px) đều có box và mask ôm sát chính xác.
- Cần cải thiện kịch bản: Cho thêm xe con dừng chờ đèn đỏ hoặc di chuyển qua ngã tư để cảnh ngã tư không bị trống vắng phi thực tế.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Đoạn đường đêm bên dưới cầu sắt/đường sắt trên cao. Đầu xe buýt đỗ sát sạt và hơi chạm vào trụ cầu bê tông bên phải; `person #3` đi ngang trước bánh trước xe buýt; không có xe con nào khác xuất hiện.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) có box và mask chuẩn xác, không bị trụ cầu che mất nhiều.
- Cần cải thiện kịch bản: Thêm kiểm tra khoảng cách tới trụ cầu để xe buýt không va chạm trụ cầu, và bổ sung xe cộ đi dưới gầm cầu.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Ngã tư đêm có cầu sắt trên cao phía sau. Xe buýt chắn ngang đường, `person #3` đi trước đuôi xe buýt. Bên trái phía sau đuôi xe buýt có 1 xe con màu xanh đen (`car #4`) bật đèn pha sáng rõ; ngoài ra dưới gầm xe buýt có một chấm rất nhỏ của `car #2`.
- Nhận xét nhãn: `bus #1` (`vis=0.98`), `person #3` (`vis=1.00`) và `car #4` (`vis=0.58`, ca che khuất một phần rất tốt) đều chính xác; riêng `car #2` (`vis=0.001`, kích thước 6×2 px, 9 px) là nhãn rác hoàn toàn, bắt buộc phải lọc bỏ.
- Cần cải thiện kịch bản: Áp dụng bộ lọc `visible_pixels >= 300` hoặc `visibility >= 0.15` để loại bỏ các chấm 6×2 px như `car #2`, đồng thời tăng hiệu ứng mưa đêm.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Bên trong hầm chui sáng đèn (tương tự ảnh 08), hoàn toàn không có mưa, sương hay ánh sáng chập tối. Trụ bê tông lớn bên trái che khuất một phần đuôi xe buýt và phần đuôi xe hơi chạm/lẹm vào chân trụ; `person #3` đi trước bánh trước xe buýt.
- Nhận xét nhãn: Mask của `bus #1` (`vis=0.86`) cắt theo đường viền trụ bê tông khá chuẩn, `person #3` (`vis=1.00`) sát người.
- Cần cải thiện kịch bản: Loại bỏ vị trí hầm chui khỏi vùng spawn của kịch bản S-01 (vì sai điều kiện thời tiết và dễ gây va chạm trụ hầm).

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Đường đêm dưới gầm cầu sắt trên cao, bên trái có ghế đá và hàng rào cây. Xe buýt chắn ngang đường với bánh trước leo lên vỉa hè bên phải; `person #3` đi trước giữa thân xe buýt; không thấy xe con hay người đi bộ khác.
- Nhận xét nhãn: `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`) có box và mask ôm sát chính xác.
- Cần cải thiện kịch bản: Giữ xe buýt hoàn toàn trong lòng đường thay vì leo vỉa hè phải, tăng mật độ xe lưu thông và tăng hạt mưa rõ hơn.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Bên trong hầm chui sáng đèn, không có mưa/sương. Lỗi vật lý nghiêm trọng nhất cả lô: một trụ bê tông lớn đâm xuyên thẳng qua giữa thân xe buýt, cắt đôi chiếc xe buýt một cách phi thực tế; `person #3` đứng ngay sát phần tối của trụ bê tông nên độ tương phản rất thấp, khó nhìn bằng mắt thường.
- Nhận xét nhãn: `bus #1` (`vis=0.66`) có 1 bbox trùm cả hai nửa xe bị trụ cắt đôi (mask tách thành 2 mảnh rời), `person #3` (`vis=1.00`) đúng vị trí. Do lỗi xuyên trụ nặng, ảnh này cần bị loại bỏ khỏi tập dữ liệu.
- Cần cải thiện kịch bản: Cấm spawn trong hầm và bắt buộc kiểm tra va chạm 3D (bounding box collision check) giữa xe buýt với toàn bộ vật cản tĩnh (trụ, tường, cây) trước khi chụp frame.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Ngã tư đêm tối hơn các ảnh khác, có vạch kẻ đường cho người đi bộ (zebra crosswalk) rõ ràng ở tiền cảnh. Xe buýt đỗ chắn ngang ngay sau vạch sang đường, `person #3` đi đúng trên vạch sang đường trước đầu xe buýt; phía sau đầu xe buýt bên phải có 1 xe con màu đỏ (`car #6`) ló đầu ra, rất sát với tình huống S-01.
- Nhận xét nhãn: `bus #1` (`vis=0.99`), `person #3` (`vis=1.00`) và `car #6` (`vis=0.46`, ca che khuất tốt) đều chuẩn; tuy nhiên xuất hiện nhãn rác `car #2` (`vis=0.002`, kích thước 3×3 px, 7 px) ngay gần bánh sau xe buýt, cần lọc bỏ.
- Cần cải thiện kịch bản: Lọc bỏ các nhãn có diện tích < 20×20 px hoặc `vis < 0.15`, và tăng thêm vài frame có người đi bộ xuất hiện từ phía đầu/đuôi xe buýt tại vạch sang đường như bối cảnh này.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Đường đêm cạnh cầu sắt trên cao bên trái và nhà gạch bên phải. Xe buýt chắn ngang đường, bánh trước leo lên vỉa hè bên phải; `person #3` đi trước thân xe; phía rất xa dưới gầm cầu bên trái có 1 chấm xe con (`car #4`) gần như không nhìn rõ bằng mắt thường.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) chuẩn; nhưng `car #4` (`vis=1.00`, kích thước 9×4 px, 27 px) quá nhỏ ở tít xa, dưới ngưỡng gán nhãn chuẩn (20×20 px), nên lọc bỏ.
- Cần cải thiện kịch bản: Áp dụng bộ lọc kích thước bbox tối thiểu (ví dụ `min(w, h) >= 15` hoặc `area >= 400 px`) khi xuất nhãn, đồng thời sửa lỗi bánh trước xe buýt leo vỉa hè.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Lối vào hầm/tường bê tông tối lớn bên trái che khuất khoảng 1/3 đuôi xe buýt, đầu xe sát tường chắn bên phải. `person #3` đứng sát mảng tường tối bên trái nên gần như chìm vào bóng tối, rất khó quan sát; không có xe khác, mưa không thấy rõ.
- Nhận xét nhãn: `bus #1` (`vis=0.80`) và `person #3` (`vis=1.00`) có mask và box bám sát phần nhìn thấy; tuy nhiên `person #3` quá tối so với nền dù `vis=1.00`.
- Cần cải thiện kịch bản: Tránh đặt camera/xe ngay sát cửa hầm tối có tường chắn lớn che góc trái, và đảm bảo có nguồn sáng hợp lý (đèn pha xe ego hoặc đèn đường) chiếu tới người đi bộ.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Đường phố đêm cạnh tòa nhà cao tầng bên phải, mặt đường ướt bóng đèn. Xe buýt đỗ ngang đường, bánh trước chạm mép vỉa hè phải; `person #3` đi trước đầu xe buýt và có thêm `person #29` (nam mặc áo kẻ) đứng trên vỉa hè bên phải quay lưng lại. Không thấy xe con nào khác.
- Nhận xét nhãn: `bus #1` (`vis=0.98`), `person #3` (`vis=1.00`) và `person #29` (`vis=1.00`) đều có box và mask chính xác, không bỏ sót người ở rìa phải ảnh.
- Cần cải thiện kịch bản: Cho thêm người đi bộ di chuyển ở vùng khuất sau xe buýt hoặc từ vỉa hè bước xuống đường, và bổ sung xe con trong tầm nhìn.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Ngã tư đêm có đèn giao thông (đèn xanh bên trái, đèn đỏ phía trên xe buýt). Xe buýt đỗ chắn ngang ngã tư, đầu xe sát cột đèn trên vỉa hè phải và bánh trước chạm mép vỉa hè; `person #3` đi ngang trước bánh sau xe buýt; không có xe con nào khác.
- Nhận xét nhãn: `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`) được gán nhãn sát viền và chính xác.
- Cần cải thiện kịch bản: Thêm xe con đi qua ngã tư theo tín hiệu đèn xanh bên trái để tăng tính chân thực giao thông, và tăng mật độ hạt mưa.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Đường đêm cạnh tường chắn bê tông bên phải (bối cảnh lặp lại với ảnh 02, 13, 15). Đầu xe buýt đỗ sát tường chắn với đèn pha rọi thẳng vào tường; `person #3` đi trước đầu xe buýt; dưới gầm đuôi xe buýt lấp ló phần bánh/gầm của một xe con (`car #2`).
- Nhận xét nhãn: `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`) chuẩn; nhưng `car #2` (`vis=0.09`, kích thước 81×11 px, 428 px) bị xe buýt che tới 91%, chỉ lộ phần gầm rất mảnh dưới đuôi xe nên cần lọc bỏ.
- Cần cải thiện kịch bản: Giảm số lần spawn tại đoạn đường có tường chắn bê tông lặp lại, giữ khoảng cách an toàn với tường và lọc nhãn `vis < 0.15`.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất:
  1. **Đặt xe buýt thiếu kiểm tra va chạm và lề đường (placement & clipping):** Xe buýt luôn đặt gần như vuông góc 90° chắn ngang đường, thường xuyên leo bánh lên vỉa hè/dải phân cách (`097fbf54`, `1ec8b76a`, `2b359456`, `4cdef839`, `506e3c94`, `72f550e0`, `96ed17c4`, `b5167bd2`, `d5f2d73a`, `e04b23dc`), húc sát tường bê tông (`659549ba`, `f49a4e3a`), hoặc xuyên thẳng qua cây xanh (`097fbf54`) và cột hầm (`ba18d40f`, `aa16401a`).
  2. **Thiếu đa dạng đối tượng và sai lệch thời tiết/mật độ so với S-01:** Toàn bộ 30/30 ảnh chỉ lặp lại đúng 1 người đi bộ chính (`person #3` mặc đồ vàng nâu) đi trước mặt xe buýt; không có ảnh nào có người khuất sau xe buýt như kịch bản yêu cầu, mật độ xe xung quanh rất thưa (đa số ảnh không thấy xe con nào trong khung hình), và mưa 42 / sương 12 gần như không nhìn thấy hạt mưa hay màn sương (thậm chí các ảnh trong hầm như `40394169`, `aa16401a`, `ba18d40f` còn sáng đèn và khô ráo).
  3. **Nhiễu nhãn từ đối tượng bị che khuất nặng hoặc quá nhỏ:** Nhiều ảnh (`2b359456`, `3c3a5540`, `40394169`, `659549ba`, `a3cc7d29`, `cac46a37`, `f49a4e3a`) giữ lại nhãn `car` có `visibility` cực thấp (0.001–0.183), chỉ là vệt bánh/gầm xe cao 2–18 px dưới gầm xe buýt, hoặc xe ở quá xa như `d5f2d73a` (9×4 px).
- Tình huống còn thiếu:
  - Người đi bộ thực sự bị xe buýt che khuất một phần (bước ra từ phía trước hoặc phía sau xe buýt với chuỗi frame `visibility` tăng dần), hoặc nhiều người cùng băng qua đường.
  - Đa dạng người đi bộ (trẻ em, người mặc áo tối màu/áo mưa) và tư thế/hướng đỗ xe buýt tự nhiên hơn (đỗ dọc làn hoặc hơi chếch góc thay vì luôn chắn ngang 90°).
  - Mưa lớn thấy rõ vệt mưa, sương mù dày làm giảm tầm nhìn, ánh sáng đèn pha ngược chiều và giao thông đông đúc hơn (nhiều `car` thấy rõ trong FOV).
  - Bối cảnh đường phố Việt Nam (ngõ hẹp, xe máy, vỉa hè thực tế) mà bản đồ Town03 của CARLA không có.
- Đề xuất kịch bản cho lần chạy sau:
  - **Vị trí & va chạm:** Bật kiểm tra va chạm 3D trước khi chụp, giữ xe buýt trong lòng đường (cách vỉa hè/tường/trụ tối thiểu 1,5–2 m), đa dạng góc xoay xe buýt (0°–45° hoặc dọc lề đường), và loại trừ spawn trong hầm kín (`tunnel`).
  - **Nhân vật & che khuất:** Random hóa blueprint người đi bộ (nhiều trang phục, độ tuổi), tạo chuỗi frame khi người đi bộ bước từ vùng khuất sau xe buýt ra ngoài (`vis` từ 0.2 → 1.0), và spawn thêm xe con trong vùng nhìn thấy của camera thay vì để bị xe buýt che hết.
  - **Thời tiết & ánh sáng:** Tăng `precipitation` lên 75–90, `precipitation_deposits` lên 70–85, `fog_density` lên 25–40 để thể hiện rõ đêm mưa sương mù ở góc mặt trời −8°.
  - **Lọc hậu kỳ nhãn:** Lọc bỏ các object trong `objects.json` có `visibility < 0.20` hoặc kích thước nhỏ hơn 15×15 px (`visible_pixels < 300`), đồng thời loại bỏ các frame lỗi vật lý nặng như `ba18d40f.png`.
