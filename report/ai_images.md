# Ảnh sinh bằng AI

- **Model / công cụ:**
  - `gemini-3.1-flash-image`: sinh 12 ảnh chính độ phân giải cao (`g1_01`–`g1_03`, `g2_01`–`g2_02`, `g3_01`–`g3_03`, `g4_01`–`g4_03`, `g5_01`), sau đó chuyển/chuẩn hóa về PNG `960×540`.
  - `stabilityai/sd-turbo` (chạy cục bộ qua thư viện `diffusers`, 4 bước suy luận, `guidance_scale=0.0`, `768×432` resize `960×540`): sinh bổ sung 9 ảnh (`g1_04`, `g2_03`–`g2_04`, `g3_04`, `g4_04`–`g4_05`, `g5_02`–`g5_04`) sau khi model online hết quota.
  - Gán nhãn bằng `Faster R-CNN ResNet50-FPN v2` hỗ trợ dựng box ban đầu, sau đó kiểm tra trực quan toàn bộ 21 ảnh, lọc bỏ false positive (taplo/nắp capo xe mình, chói đèn pha, box trùng) và xuất/kiểm tra hợp lệ qua `scripts/label_ai.py` (`simkit.cvat`) thành `ai_images/boxes.xml` (tổng 195 box thuộc 3 lớp `person`, `car`, `bus`).

- **Prompt (các prompt đã dùng):**
  - **Nhóm G1 (Trẻ em xuất hiện từ sau xe buýt đang đỗ — 4 ảnh):**
    - `g1_01`–`g1_03` (`gemini-3.1-flash-image`): *"Wide-angle front-facing car dashcam photograph looking forward down a sunny/overcast urban street in Hanoi / Ho Chi Minh City, Vietnam... On the right curb, a red-and-yellow / green-and-white / blue-and-white Vietnamese city bus is parked... Stepping out from behind the rear corner of the parked bus into the active traffic lane is a young Vietnamese schoolboy/schoolgirl wearing a school uniform/casual clothes and backpack."*
    - `g1_04` (`sd-turbo`): *"dashcam photo, Vietnamese city street, orange parked bus on right, child with backpack stepping out from behind the bus, daytime, realistic photography"*
  - **Nhóm G2 (Đêm mưa, người băng qua đường — 4 ảnh):**
    - `g2_01`–`g2_02` (`gemini-3.1-flash-image`): *"Realistic car dashcam photograph from inside a car looking forward through a rain-streaked windshield on a Hanoi / Ho Chi Minh City street at night during heavy rain. Pedestrian(s) wearing raincoat / poncho and holding umbrella crossing a zebra crosswalk amid motorbikes, city bus, and wet asphalt reflections."*
    - `g2_03`–`g2_04` (`sd-turbo`): *"dashcam photo, Hanoi / Vietnamese street at night, heavy rain, wet road reflections, pedestrian with umbrella / raincoat crossing crosswalk/street, oncoming car headlights / bus taillights, realistic photography"*
  - **Nhóm G3 (Ngõ hẹp ban ngày, nhiều người và xe đỗ — 4 ảnh):**
    - `g3_01`–`g3_03` (`gemini-3.1-flash-image`): *"Realistic wide-angle car dashcam photograph looking forward down a narrow Vietnamese residential alley (ngo/hem) in Hanoi / Ho Chi Minh City during daytime. Multi-story tube houses, overhead power lines, sedans/SUVs/MPVs parked closely along the side, pedestrians walking and motorbike riders navigating the lane."*
    - `g3_04` (`sd-turbo`): *"dashcam photo, narrow Vietnamese alley, daytime, parked cars along the side, people walking, motorbike rider ahead, realistic photography"*
  - **Nhóm G4 (Sương mù hoặc ngược sáng — 5 ảnh):**
    - `g4_01`–`g4_03` (`gemini-3.1-flash-image` — 3 ảnh sương mù): *"Realistic photojournalistic car dashcam photo looking forward on a Vietnamese highway / provincial / peri-urban road in dense morning fog, intercity/transit bus and sedans ahead with glowing red taillights, motorbike with headlight, pedestrian standing on the roadside shoulder."*
    - `g4_04`–`g4_05` (`sd-turbo` — 2 ảnh ngược sáng): *"dashcam photo, Vietnamese road/highway at sunset/sunrise, strong blinding backlighting and low sun glare directly ahead, lens flare, silhouettes of bus and cars, person on roadside, realistic photography"*
  - **Nhóm G5 (Giờ tan tầm đông đúc — 4 ảnh):**
    - `g5_01` (`gemini-3.1-flash-image`): *"Realistic wide-angle car dashcam photograph looking straight forward along a crowded Ho Chi Minh City boulevard during late afternoon rush hour. All traffic in our lanes moving forward away from the camera: white compact sedan, green-and-white Saigon city bus, motorbike riders in helmets, oncoming cars across median, pedestrians on sidewalk."*
    - `g5_02`–`g5_04` (`sd-turbo`): *"dashcam photo, crowded Vietnamese / Ho Chi Minh City intersection/street at rush hour, city bus, cars, motorbike riders, pedestrians on crosswalk/sidewalk, realistic photography"*

- **Số ảnh sinh ra:** 23 ảnh (gồm 13 ảnh `gemini-3.1-flash-image`, 1 ảnh thử nghiệm Pollinations và 9 ảnh `sd-turbo`). **Số ảnh giữ lại:** 21 ảnh (đã loại 2 ảnh: `g5_01` bản đầu tiên do xe tiền cảnh chạy ngược chiều sai quy tắc giao thông, và 1 ảnh thử nghiệm Pollinations do không có trẻ em bước ra sau xe buýt).

- **Lỗi thường gặp ở ảnh AI:**
  - Chữ trên biển hiệu cửa hàng, bảng tuyến xe buýt và biển số xe bị sai chính tả, dính ký tự hoặc biến dạng nhẹ.
  - Một số ảnh tự chèn dòng timestamp/tốc độ giả ở góc dưới (`g1_02`, `g3_03`, `g4_03`) hoặc dính phần taplo/cục dashcam ở mép dưới dù đã yêu cầu góc nhìn qua kính lái.
  - Với `sd-turbo` (4 bước suy luận), các đối tượng ở xa hoặc cảnh đông đúc (`g5_02`–`g5_04`) có xu hướng nhòe chi tiết, một số chi tiết nhỏ (như người đi bộ ở `g2_04` hoặc xe đỗ ở `g3_04`) không hiện rõ như mô tả trong prompt.

- **So với ảnh CARLA, ảnh AI hơn gì và kém gì:**
  - **Ảnh AI hơn CARLA:**
    - Bối cảnh Việt Nam rất chân thực: nhà ống, mạng nhện dây điện, biển hiệu tiếng Việt, xe buýt đặc trưng Hà Nội/TP.HCM, người mặc áo mưa đi xe máy.
    - Tái hiện tốt các điều kiện thời tiết/ánh sáng khắc nghiệt (mưa đêm nặng hạt phản chiếu đèn neon, sương mù dày đặc làm mờ hậu cảnh, ngược sáng mặt trời gây lóa ống kính) và đúng tình huống nguy hiểm mục tiêu (trẻ em bất ngờ bước ra từ sau xe buýt đang đỗ).
  - **Ảnh AI kém CARLA:**
    - Không có nhãn ground-truth tự động (không có bounding box chuẩn, không có instance/semantic segmentation mask hay visibility chính xác), phải tự gán nhãn và kiểm tra thủ công cho từng vật thể trong `boxes.xml`.
    - Khó kiểm soát tuyệt đối bố cục vật lý: đôi khi sinh sai chiều lưu thông hoặc thiếu một đối tượng phụ trong prompt, và dễ lẫn chi tiết biến dạng ở vật thể nhỏ.
