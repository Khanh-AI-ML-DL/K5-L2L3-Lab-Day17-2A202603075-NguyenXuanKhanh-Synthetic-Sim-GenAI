# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- **Hiện trạng:** Đường đêm, mặt đường ẩm bóng nhưng không thấy hạt mưa và sương mờ (chưa đạt mưa 42, sương 12 của S-01). Thấy `bus #1` nằm ngang đường (bánh trước hơi hẫng) và `person #3` đi trước buýt, không bị che khuất, thiếu xe khác.
- **Nhận xét nhãn:** Box và mask của `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) sát vật, không thiếu nhãn hay nhãn quá nhỏ; giữ cả hai.
- **Cần cải thiện kịch bản:** Tăng `mưa` lên `70–80`, `sương` lên `25–30`; thêm xe con chạy ở làn đối diện và cho người đi bộ ló ra từ sau buýt để có ca che khuất.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- **Hiện trạng:** Cảnh đêm thiếu hạt mưa rõ; thấy `bus #1` và `person #3`. Sai S-01 vì thiếu xe khác và lỗi nặng: buýt leo vỉa hè trái, thân xe đâm xuyên qua thân cây.
- **Nhận xét nhãn:** Mask `bus #1` (`vis=0.94`) trừ đúng tán cây đè lên, `person #3` (`vis=1.00`) sát vật, không thiếu nhãn; nên lọc bỏ cả ảnh do lỗi xuyên cây phi thực tế.
- **Cần cải thiện kịch bản:** Bật kiểm tra va chạm để buýt không spawn đè vỉa hè/cây xanh; phân bổ lại 40 xe/20 người vào tầm nhìn camera thay vì bị khuất hết.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- **Hiện trạng:** Ngã tư đêm có đèn tín hiệu đỏ, mặt đường ẩm nhưng không rõ mưa rơi. Thấy `bus #1` chắn ngang giữa ngã tư và `person #3` lộ hoàn toàn trước thân xe; sai S-01 ở chỗ không có xe khác và thiếu người khuất sau buýt.
- **Nhận xét nhãn:** Box và mask của `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) ôm sát vật, không sót nhãn; giữ cả hai.
- **Cần cải thiện kịch bản:** Tăng `mật độ xe` thực tế tại ngã tư (thêm xe dừng đèn đỏ), đổi model nhân vật người đi bộ và đặt thêm người bước từ sau buýt.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- **Hiện trạng:** Đường cong ban đêm thiếu hạt mưa; thấy `bus #1`, `person #3` và `car #16` ở làn phải (đạt yêu cầu có xe khác của S-01). Tuy nhiên đuôi buýt bị cây bên trái đâm xuyên nhẹ và bánh sau chạm lề.
- **Nhận xét nhãn:** Box/mask cho `bus #1` (`vis=0.93`), `person #3` (`vis=1.00`) và `car #16` (`vis=1.00`) sát vật, không thiếu nhãn; giữ được `car #16` và `person #3`, cân nhắc lọc ảnh vì buýt chạm cây.
- **Cần cải thiện kịch bản:** Dịch vị trí spawn buýt vào giữa lòng đường (cách lề trái thêm 1,5–2 m) và tăng `mưa` lên `70–80`.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- **Hiện trạng:** Quảng trường đêm thiếu hạt mưa, buýt đặt hơi gần (đầu xe sát chậu hoa phải), bánh sau hơi hẫng. Thấy `bus #1`, `person #3` và một vệt gầm xe `car #4` bị buýt che gần hết; đúng S-01 về bố cục buýt chắn xe nhưng thiếu mưa.
- **Nhận xét nhãn:** Box/mask `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) sát; riêng `car #4` chỉ cao 5 px (`vis=0.01`) dưới gầm buýt nên lọc bỏ để tránh nhiễu; không thiếu nhãn.
- **Cần cải thiện kịch bản:** Lùi khoảng cách buýt ra đúng `10–12 m`, thêm ngưỡng lọc `visibility >= 0.15` (hoặc chiều cao box `>= 15 px`) và tăng `mưa` lên `70`.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- **Hiện trạng:** Đường đêm thiếu hạt mưa, buýt quay ngang 90° với đầu xe dí sát rào/nhà bên phải, `person #3` đi trước đầu xe. Sai S-01 vì vắng bóng xe khác và chưa có ca người bị che khuất.
- **Nhận xét nhãn:** Box và mask của `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) sát vật, không sót nhãn hay nhãn quá nhỏ; giữ cả hai.
- **Cần cải thiện kịch bản:** Chỉnh góc đặt buýt chếch `15–30°` theo làn thay vì vuông góc sát nhà; thêm xe con ở làn đối diện và tăng `mưa` lên `70`.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- **Hiện trạng:** Ngã tư đêm thiếu hạt mưa rõ; thấy `bus #1` chắn ngang, `person #3`, `car #12` ở mép trái và `car #7` lộ gầm/lốp dưới bụng buýt. Đạt ý tưởng xe bị buýt che của S-01 nhưng chưa có người khuất sau buýt.
- **Nhận xét nhãn:** Box/mask `bus #1` (`vis=0.99`), `person #3` (`vis=1.00`) và `car #12` (`vis=0.94`) sát; `car #7` (`vis=0.18`, chỉ thấy gầm/bánh dưới buýt) nên lọc nếu train detection 2D thuần hoặc giữ nếu cần ca che khuất nặng; không thiếu nhãn.
- **Cần cải thiện kịch bản:** Dịch `car #7` ra mép buýt để lộ `30–50%` thân xe; thêm người đi bộ thứ hai ở phía sau buýt và tăng `mưa` lên `70`.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- **Hiện trạng:** Cảnh **trong đường hầm** (không có mưa/sương, ánh sáng đèn hầm), buýt quay ngang lấp kín giữa cột trái và tường phải — sai hoàn toàn bối cảnh S-01 và phi thực tế. Thấy `bus #1`, `person #3` và vệt `car #2` dưới gầm buýt.
- **Nhận xét nhãn:** Box/mask `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) sát; `car #2` (`vis=0.03`, cao 9 px) quá mảnh nên lọc bỏ; nên loại cả ảnh vì bối cảnh hầm quay ngang phi lý.
- **Cần cải thiện kịch bản:** Loại trừ các điểm spawn trong đường hầm khỏi Town03 cho kịch bản S-01 và lọc nhãn `visibility < 0.15`.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- **Hiện trạng:** Khu phố đêm thiếu mưa rơi; buýt đặt vuông góc với bánh trước leo lên vỉa hè phải sát tòa nhà. Chỉ thấy `bus #1` và `person #3` lộ 100%, thiếu xe khác so với S-01.
- **Nhận xét nhãn:** Box và mask của `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) sát vật, không sót nhãn; giữ được nhưng tư thế buýt leo vỉa hè kém tự nhiên.
- **Cần cải thiện kịch bản:** Ràng buộc buýt spawn hoàn toàn trên mặt đường nhựa (không leo vỉa hè); bổ sung xe con lưu thông và người bước từ sau buýt.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- **Hiện trạng:** Đoạn cua khu dân cư rất tối, thiếu hạt mưa; mũi xe buýt đâm lên vỉa hè cỏ bên phải sát nhà dân. Chỉ có `bus #1` và `person #3`, thiếu xe khác theo S-01.
- **Nhận xét nhãn:** Box/mask `bus #1` (`vis=0.98`, mép lốp trước bị cỏ che nhẹ) và `person #3` (`vis=1.00`) sát vật, không thiếu nhãn; cân nhắc lọc ảnh do buýt lao lên bãi cỏ.
- **Cần cải thiện kịch bản:** Không spawn buýt ở khúc cua hẹp sát nhà; xoay hướng buýt bám theo trục đường và tăng `mật độ xe` xung quanh.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- **Hiện trạng:** Đường đêm rộng, mặt đường hơi bóng nhưng thiếu hạt mưa và sương; chỉ có `bus #1` chắn ngang và `person #3` trước đầu xe. Sai S-01 vì vắng xe con và người đi bộ không bị che khuất.
- **Nhận xét nhãn:** Box và mask của `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) sát vật, không sót nhãn hay nhãn quá nhỏ; giữ cả hai.
- **Cần cải thiện kịch bản:** Thêm xe con ở làn đường phía trước/đối diện, cho người đi bộ xuất hiện một phần sau đầu buýt và nâng `mưa` lên `70–80`.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- **Hiện trạng:** Đường phố đêm cạnh tòa nhà có cửa cuốn, thiếu mưa rơi; buýt đặt hơi gần camera (mũi sát lề phải), `person #3` đi trước bánh sau. Thiếu xe con xuất hiện trong khung hình dù có 34 actor ẩn.
- **Nhận xét nhãn:** Box và mask `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`) bám sát, rõ ràng, không thiếu nhãn; giữ cả hai.
- **Cần cải thiện kịch bản:** Giữ khoảng cách camera–buýt đúng `10–12 m` và phân bố xe con vào vùng nhìn thay vì để bị buýt che sạch.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- **Hiện trạng:** Đường đêm cạnh tường xám cao, thiếu mưa rơi; buýt quay ngang dí mũi sát tường làm đèn pha rọi gắt lên tường (không thật). Thấy `bus #1`, `person #3`, đầu `car #17` ló sau đuôi buýt và vệt gầm `car #2`.
- **Nhận xét nhãn:** `bus #1` (`vis=0.99`), `person #3` (`vis=1.00`) và `car #17` (`vis=0.27`, 23×29 px, giữ làm ca che khuất) có box/mask sát; riêng `car #2` (`vis=0.03`, cao 6 px) quá mảnh nên lọc bỏ; không thiếu nhãn.
- **Cần cải thiện kịch bản:** Cấm đặt buýt vuông góc hướng thẳng vào tường chắn; lọc bỏ nhãn có `visibility < 0.15`.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- **Hiện trạng:** Đường cong ban đêm có mặt đường ẩm nhẹ nhưng thiếu hạt mưa; thấy `bus #1`, `person #3` và `car #14` chạy rõ ở làn phải. Khớp S-01 về mặt có đủ `bus`, `person`, `car`, chỉ thiếu mưa rõ và người khuất sau buýt.
- **Nhận xét nhãn:** Box và mask của `bus #1` (`vis=0.99`), `person #3` (`vis=1.00`) và `car #14` (`vis=0.97`) đều rất sát, sạch, không thiếu nhãn; giữ cả 3.
- **Cần cải thiện kịch bản:** Tăng `mưa` lên `70`, đổi ngoại hình `person #3` và thêm người đi bộ ló ra từ phía sau buýt.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- **Hiện trạng:** Đoạn đường dọc tường xám bên phải (lặp nền với #02, #13), trời tối, thiếu mưa rơi. Buýt chắn ngang với bánh sau leo lên vỉa hè trái, `person #3` trước đầu buýt; sai S-01 vì không thấy xe khác dù có 41 actor ẩn.
- **Nhận xét nhãn:** Box/mask `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`) sát vật, không sót nhãn hay nhãn nhỏ; giữ được nhưng dáng buýt leo lề hơi gượng.
- **Cần cải thiện kịch bản:** Giảm lặp lại vị trí spawn cạnh tường xám, giữ buýt nằm gọn trên mặt đường và phân tán 41 actor vào khung hình.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- **Hiện trạng:** Khu dân cư đêm thiếu hạt mưa; có `bus #1` (bánh trước leo vỉa hè phải), `person #3` và thêm `person #7` đứng trên vỉa hè phải. Tốt hơn ở độ đa dạng người đi bộ, nhưng vẫn thiếu xe con và người bị che khuất theo S-01.
- **Nhận xét nhãn:** Box và mask của `bus #1` (`vis=0.98`), `person #3` (`vis=1.00`) và `person #7` (`vis=1.00`) sát vật, không sót nhãn; giữ cả 3.
- **Cần cải thiện kịch bản:** Cho `person #7` di chuyển xuống đường hoặc khuất một phần sau buýt thay vì đứng yên; hạ buýt khỏi vỉa hè và thêm xe con.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- **Hiện trạng:** Đường rộng ban đêm, sương nhẹ nhưng không rõ mưa rơi mức 42; thấy `bus #1` chắn ngang (mũi chạm lề phải) và `person #3` đi trước đuôi xe. Sai S-01 vì không có xe con và không có ca che khuất.
- **Nhận xét nhãn:** Box và mask `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`) sát vật, không thiếu nhãn; giữ cả hai.
- **Cần cải thiện kịch bản:** Thêm xe con ở làn bên trái, đặt thêm người bước từ sau đuôi buýt và tăng `mưa` lên `70–80`.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- **Hiện trạng:** Đường đêm thiếu hạt mưa; buýt đặt gần camera (chiếm 726×292 px) chắn sát hai lề, `person #3` đi trước đầu xe. Thiếu xe khác và người khuất sau buýt so với S-01.
- **Nhận xét nhãn:** Box và mask `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) sát vật, không sót nhãn; giữ cả hai.
- **Cần cải thiện kịch bản:** Giữ khoảng cách camera–buýt đúng `10–12 m` theo S-01, thêm xe con và người đi bộ thứ hai sau buýt.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- **Hiện trạng:** Ngã tư đèn tín hiệu đỏ ban đêm, mặt đường phản chiếu nhẹ nhưng thiếu mưa rơi; `bus #1` chắn giữa giao lộ và `person #3` đi trước thân buýt. Sai S-01 vì cả ngã tư đèn đỏ không có xe nào khác.
- **Nhận xét nhãn:** Box/mask `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) sát vật, không thiếu nhãn; giữ cả hai.
- **Cần cải thiện kịch bản:** Thêm xe con dừng chờ đèn đỏ ở các nhánh ngã tư, đổi trang phục người đi bộ và tăng `mưa` lên `70`.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- **Hiện trạng:** Dưới gầm cầu vượt ban đêm, thiếu mưa rơi; thấy `bus #1` và `person #3`. Lỗi nặng: đầu xe buýt bên phải đâm xuyên vào trụ cầu bê tông trên vỉa hè, đồng thời thiếu xe khác theo S-01.
- **Nhận xét nhãn:** Box/mask `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) sát biên thực tế, không sót nhãn; nên lọc bỏ ảnh vì lỗi buýt đâm trụ cầu phi lý.
- **Cần cải thiện kịch bản:** Bật kiểm tra va chạm với trụ cầu vượt khi spawn buýt và bổ sung xe con chạy dưới gầm cầu.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- **Hiện trạng:** Đường dưới cầu vượt ban đêm, ít mưa; thấy `bus #1`, `person #3`, xe con `car #4` bật đèn bị đuôi buýt che một nửa (ca che khuất hợp lý theo S-01) và `car #2` bị che gần hết dưới gầm buýt.
- **Nhận xét nhãn:** Box/mask `bus #1` (`vis=0.98`), `person #3` (`vis=1.00`) và `car #4` (`vis=0.58`) sát vật; riêng `car #2` (`vis=0.00`, chỉ 9 pixel) phải lọc bỏ; không thiếu nhãn.
- **Cần cải thiện kịch bản:** Áp dụng lọc tự động `visibility >= 0.15` và `bbox >= 20×20 px`; thêm người đi bộ khuất một phần sau buýt.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- **Hiện trạng:** Cảnh **trong đường hầm** (sai bối cảnh ngoài trời chập tối/mưa của S-01), đuôi `bus #1` đâm xuyên vào cột bê tông bên trái, `person #3` đi trước đầu buýt, không có xe khác.
- **Nhận xét nhãn:** Mask `bus #1` (`vis=0.86`) cắt theo mép cột, `person #3` (`vis=1.00`) sát vật; nên lọc bỏ ảnh do lỗi buýt xuyên cột hầm và sai môi trường.
- **Cần cải thiện kịch bản:** Cấm spawn kịch bản S-01 trong các đoạn đường hầm (tunnel) của Town03.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- **Hiện trạng:** Dưới cầu vượt thép ban đêm (lặp nền với #20, #21), thiếu mưa rơi; `bus #1` leo bánh trước lên vỉa hè phải sát tòa nhà, `person #3` đi trước thân buýt. Sai S-01 vì thiếu xe khác và người bị che.
- **Nhận xét nhãn:** Box và mask `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`) sát vật, không sót nhãn; giữ được nhưng tư thế buýt leo lề xấu.
- **Cần cải thiện kịch bản:** Chỉnh buýt không leo lề phải, giảm tần suất spawn dưới cầu vượt và thêm xe con lưu thông.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- **Hiện trạng:** Cảnh **trong đường hầm** rất tối bên trái và mắc lỗi nặng nhất lô: `bus #1` bị cột bê tông hầm cắt xuyên thẳng qua giữa thân xe; `person #3` đứng ngay vùng tối đen trước cột gần như lẫn vào nền. Sai hoàn toàn S-01.
- **Nhận xét nhãn:** Mask `bus #1` (`vis=0.66`) tách 2 mảnh hai bên cột, `person #3` (`vis=1.00`) sát ground-truth nhưng rất tối; bắt buộc lọc bỏ cả ảnh khỏi tập train.
- **Cần cải thiện kịch bản:** Loại bỏ đường hầm khỏi danh sách spawn và bắt buộc chạy collision check trước khi lưu frame.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- **Hiện trạng:** Ngã tư đêm có vạch qua đường rõ nét, thiếu hạt mưa; thấy `bus #1`, `person #3` đi trên vạch qua đường, đầu `car #6` ló sau mũi buýt và `car #2` khuất dưới gầm. Khớp S-01 về tương tác buýt–xe–người, chỉ thiếu người bị che và mưa.
- **Nhận xét nhãn:** `bus #1` (`vis=0.99`), `person #3` (`vis=1.00`) và `car #6` (`vis=0.46`) có box/mask sát (giữ `car #6` làm ca che khuất); riêng `car #2` (`vis=0.00`, 7 pixel) phải lọc bỏ; không thiếu nhãn.
- **Cần cải thiện kịch bản:** Lọc bỏ nhãn có `visibility < 0.15` hoặc `bbox < 20×20 px`; cho người đi bộ lùi gần đầu/đuôi buýt hơn và tăng `mưa` lên `70`.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- **Hiện trạng:** Dưới cầu vượt thép ban đêm (lặp nền với #20, #23), thiếu mưa rơi; `bus #1` leo bánh trước lên vỉa hè phải, `person #3` đi giữa thân xe và có `car #4` cực nhỏ ở rất xa bên trái.
- **Nhận xét nhãn:** `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) sát vật; riêng `car #4` ở quá xa chỉ rộng `9×4 px` (`vis=1.00`) dưới ngưỡng 20×20 px nên lọc bỏ; không thiếu nhãn.
- **Cần cải thiện kịch bản:** Lọc bỏ nhãn có kích thước `< 20×20 px`, đưa xe con lại gần hơn trong tầm `15–35 m` và tránh buýt leo lề.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- **Hiện trạng:** Đường dốc/cửa hầm tối có khối tường lớn chiếm 1/3 bên trái; đuôi `bus #1` đâm xuyên vào tường trái, `person #3` đứng sát vùng tối khó thấy và không có xe khác. Sai bối cảnh S-01.
- **Nhận xét nhãn:** Mask `bus #1` (`vis=0.80`) bị tường cắt cụt, `person #3` (`vis=1.00`) sát vật nhưng rất tối; nên lọc bỏ cả ảnh do buýt xuyên tường.
- **Cần cải thiện kịch bản:** Loại khu vực đường dốc tường chắn hẹp này khỏi vùng spawn S-01.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- **Hiện trạng:** Đường phố đêm thiếu hạt mưa; thấy `bus #1` (bánh trước sát lề phải), `person #3` trước đầu buýt và thêm `person #29` đứng quay lưng trên vỉa hè phải. Thiếu xe con và ca người khuất sau buýt theo S-01.
- **Nhận xét nhãn:** Box/mask `bus #1` (`vis=0.98`), `person #3` (`vis=1.00`) và `person #29` (`vis=1.00`) sát vật, không thiếu nhãn; giữ cả 3.
- **Cần cải thiện kịch bản:** Cho `person #29` di chuyển qua đường thay vì đứng quay lưng sát mép, đồng thời phân tán xe con vào khung hình.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- **Hiện trạng:** Ngã tư đèn đỏ ban đêm thiếu mưa rơi; `bus #1` chắn ngang với mũi xe sát cột đèn tín hiệu phải và bánh trước chớm lên lề, `person #3` đi trước thân buýt. Sai S-01 vì ngã tư trống không có xe con.
- **Nhận xét nhãn:** Box và mask `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`) sát vật, tách đúng gương buýt sát cột, không thiếu nhãn; giữ cả hai.
- **Cần cải thiện kịch bản:** Thêm xe con dừng đèn đỏ ở các làn giao cắt và xoay góc buýt để không dí sát cột đèn tín hiệu.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- **Hiện trạng:** Đường dọc tường xám bên phải (lặp nền với #02, #13, #15), thiếu mưa rơi; buýt quay ngang dí mũi vào tường làm đèn pha rọi gắt. Thấy `bus #1`, `person #3` và dải gầm `car #2` dưới đuôi buýt.
- **Nhận xét nhãn:** `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) sát vật; riêng `car #2` (`vis=0.09`, cao 11 px) chỉ là dải gầm dưới đuôi buýt nên lọc bỏ; không thiếu nhãn.
- **Cần cải thiện kịch bản:** Không đặt buýt hướng mũi vào tường chắn, áp dụng lọc `visibility >= 0.15` và đổi vị trí spawn cho đỡ lặp nền.

## Tổng kết cả lô
- **3 vấn đề lặp lại nhiều nhất:**
  1. Xe buýt luôn đặt vuông góc 90° chắn ngang đường mà thiếu kiểm tra va chạm, dẫn đến xuyên cây (`097fbf54.png`), xuyên cột hầm/cầu (`ba18d40f.png`, `aa16401a.png`, `a126bc19.png`), chìm vào tường (`dc597ecd.png`) và leo vỉa hè/dí đèn sát tường (`4cdef839.png`, `506e3c94.png`, `659549ba.png`, `f49a4e3a.png`).
  2. Người đi bộ đơn điệu tuyệt đối (30/30 ảnh cùng 1 nhân vật `person #3` mặc đồ nâu, luôn `vis ≈ 1.0`), không có người khuất sau buýt; chỉ 2/30 ảnh có thêm 1 người đứng yên trên vỉa hè (`8a6f0943.png`, `e04b23dc.png`).
  3. Thời tiết và mật độ thực tế không đạt S-01 (trời tối nhưng thiếu hạt mưa rơi và sương rõ; đường rất vắng dù có tới 1–41 actor ẩn), kèm các nhãn `car` siêu nhỏ hoặc bị che dưới gầm buýt (`vis` `0.00–0.09` ở #05, #08, #13, #21, #25, #30; #26).
- **Tình huống còn thiếu:** Người đi bộ bị xe buýt che khuất một phần (`vis` `0.25–0.75`) mới ló ra từ đầu/đuôi xe; đa dạng người đi bộ (trẻ em, áo mưa, đồ tối màu); xe buýt dừng/chạy đúng làn cùng nhiều xe con lưu thông xung quanh; mưa đêm dày hạt, sương rõ và bối cảnh đường phố Việt Nam đông đúc (sẽ bù bằng ảnh AI).
- **Đề xuất kịch bản cho lần chạy sau:** Đặt buýt chếch `15°–45°` hoặc sát lề đúng làn kèm collision check và loại bỏ đường hầm (`tunnel`) khỏi Town03; dùng 5–10 blueprint người đi bộ băng qua từ sau đầu/đuôi buýt; tăng `mưa` lên `70–85`, `sương` lên `25–35`, chỉnh mặt trời `-2°` đến `-5°` nếu muốn rõ chập tối; phân tán 40 xe/20 người vào trong tầm nhìn camera (`15–50 m`); thêm bộ lọc tự động bỏ nhãn `visibility < 0.15` hoặc `bbox < 20×20 px` và loại frame có buýt xuyên vật thể (`bus vis < 0.90`).
