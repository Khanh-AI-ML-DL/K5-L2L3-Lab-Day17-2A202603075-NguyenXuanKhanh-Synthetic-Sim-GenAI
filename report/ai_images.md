# Ảnh sinh bằng AI

- Model / công cụ: - Model / công cụ: Stable Diffusion v1.5 (stable-diffusion-v1-5/stable-diffusion-v1-5), thư viện diffusers, chạy trên Google Colab (T4 GPU), độ phân giải 768×432, tắt safety checker
- Prompt : 
  - g1: dashcam photo, Vietnamese residential street, child stepping out from behind a parked bus
  - g2: dashcam photo, Hanoi street at night, heavy rain, pedestrian crossing, wet road reflections
  - g3: dashcam photo, narrow Vietnamese alley, parked cars, people walking, daytime
  - g4: dashcam photo, Vietnamese road in dense fog, bus and cars ahead, person on roadside
  - g5: dashcam photo, crowded Vietnamese city street at rush hour, buses, cars, pedestrians


- Số ảnh sinh ra: (chưa có thông tin)            Số ảnh giữ lại: 25 ảnh (`g1_00.png`–`g1_04.png`, `g2_00.png`–`g2_04.png`, `g3_00.png`–`g3_04.png`, `g4_00.png`–`g4_04.png`, `g5_00.png`–`g5_04.png`, kích thước `768×432`)


- Lỗi thường gặp ở ảnh AI:
  - Biến dạng hình học người và phương tiện: người dính chồng lên nhau hoặc lên xe máy (`g1_01`, `g3_01`), thân xe van/ô tô méo mó, cửa/đèn/lưới tản nhiệt biến dạng (`g1_00`, `g1_04`, `g3_02`, `g4_02`, `g4_03`), nhiều xe dính liền hoặc lai tạp giữa ô tô và xe hai bánh/ba bánh (`g5_00`–`g5_04`).
  - Sai góc nhìn dashcam: toàn bộ nhóm `g5` (`g5_00`–`g5_04`) và `g4_01` có góc máy từ trên cao nhìn xuống (như trên cầu vượt); `g2_03`, `g2_04` góc máy quá thấp sát mặt đường.
  - Nhòe chuyển động và lóa sáng quá mức: toàn bộ nhóm `g2` (`g2_00`–`g2_04`) bị nhòe và phản chiếu đèn mạnh đến mức không nhìn rõ người đi bộ băng qua đường.
  - Thiếu đối tượng theo kịch bản hoặc lẫn vật thể lạ: `g1_03` không có xe buýt; `g2_00`–`g2_04` không thấy rõ người đi bộ; `g3_00`, `g3_03`, `g3_04` không có ô tô đỗ; `g4_00`, `g4_04` đường gần như trống không có xe buýt và người bên lề (`g4_04` còn có mảnh gương/biển báo lơ lửng ở góc phải trên).
  - Chữ trên biển hiệu và biển số xe bị méo thành ký tự vô nghĩa (`g1_01`, `g1_02`, `g3_04`, `g5_00`–`g5_04`).


- So với ảnh CARLA, ảnh AI hơn gì và kém gì:
  - Hơn CARLA: Bối cảnh mang nét đường phố Việt Nam tự nhiên hơn (ngõ hẹp, dây điện, nhà phố, biển hiệu, xe máy ở `g1`, `g3`, `g5`); đa dạng hình dáng/trang phục người và chủng loại xe thay vì lặp lại 1 nhân vật và 1 mẫu buýt như CARLA; thể hiện hiệu ứng sương mù dày (`g4`) và phản chiếu đèn đêm trên đường ướt (`g2`) chân thực hơn về mặt ánh sáng/không khí.
  - Kém CARLA: Hình dạng vật thể thiếu ổn định (dễ biến dạng, dính nhau, méo kết cấu); khó kiểm soát đúng góc nhìn dashcam và sự có mặt của đúng đối tượng mục tiêu; không có nhãn tự động (bounding box, segmentation mask, `visibility`), phải gán tay thủ công (`ai_images/genai.xml` chỉ gán được 74 box trên 16/25 ảnh, còn 9 ảnh `g2_00`–`g2_04`, `g3_00`, `g3_03`, `g4_00`, `g4_04` không có box nào) vì ảnh quá nhèo mà ảnh trống , thêm trường hợp vật thể quá xa không xác định được .
