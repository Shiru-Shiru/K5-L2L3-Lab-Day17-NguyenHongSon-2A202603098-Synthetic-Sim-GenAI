# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Trời tối, mặt đường hơi ướt và phản chiếu ánh đèn pha nhưng nhìn kỹ không thấy hạt mưa rơi như mức mưa 42 trong S-01. Xe buýt đỗ chắn ngang vạch vàng kép giữa đường; người đi bộ (`person #3`, mặc bộ đồ màu be) đi ngay phía trước thân xe nên lộ rõ hoàn toàn, chưa đúng tình huống "bất ngờ bước ra" hoặc bị khuất sau xe buýt; xung quanh cũng không có chiếc ô tô nào khác.
- Nhận xét nhãn: Box và mask của `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) ôm sát vật, không sót đối tượng nào nhìn thấy. Trong `objects.json` có 14 vật thể ẩn (`vis=0.0`, `bbox=null`) nằm khuất hẳn hoặc ngoài khung hình nên không ảnh hưởng đến ảnh nhãn.
- Cần cải thiện kịch bản: Đặt xe buýt đỗ lệch sang một bên làn hoặc chếch góc 30–45° thay vì chắn ngang 100% mặt đường; cho người đi bộ xuất hiện từ phía sau hoặc mép đầu/đuôi xe buýt để có ca che khuất một phần, đồng thời thêm xe chạy tự do ở các làn bên.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Đèn đường và đèn pha chiếu khá sáng, mặt đường bóng ướt nhưng vẫn thiếu mưa và sương mù. Xe buýt bị spawn lỗi rất nặng: đuôi xe đâm xuyên qua thân cây trên vỉa hè trái, bánh sau leo lên lề, còn đầu xe dí sát tường gạch bên phải; `person #3` đi ngay trước bánh trước xe buýt và không có xe nào khác.
- Nhận xét nhãn: Điểm tốt là mask của `bus #1` (`vis=0.94`) tách chuẩn phần thân cây và tán lá che phía trước, còn box vẫn bao trọn chiều dài xe; `person #3` (`vis=1.00`) sát người. Có tới 39 vật thể `vis=0.0` bị khuất hoàn toàn trong file JSON.
- Cần cải thiện kịch bản: Bật kiểm tra va chạm với cây, vỉa hè và tường khi đặt xe buýt; dịch xe ra đúng lòng đường và bổ sung thêm xe con ở làn đối diện.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Ảnh chụp tại ngã tư ban đêm, có thấy lất phất vài vệt mưa và mặt đường phản sáng khá thật. Tuy nhiên xe buýt vẫn nằm ngang ngay giữa giao lộ, `person #3` đi bình thản phía trước thân xe không hề bị che, và cả ngã tư rộng không có thêm xe cộ hay người đi đường nào khác.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) được gán box và mask rất gọn, ăn cả phần gương chiếu hậu xe buýt, không bị thiếu hay thừa nhãn.
- Cần cải thiện kịch bản: Tăng thông số `rain` lên tầm 60–75 để mưa đêm rõ hơn; thêm vài xe con đang dừng đèn đỏ hoặc rẽ qua ngã tư và đổi nhiều mẫu người đi bộ khác nhau thay vì dùng mãi một nhân vật.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Góc trái có cây lớn che một phần góc trên đuôi xe buýt, bánh sau xe buýt vẫn hơi đè lên vỉa hè, còn `person #3` đứng ngay mép vỉa hè trước đuôi xe. Bù lại ở nhánh đường bên phải có một chiếc sedan đỏ sẫm (`car #16`) đang chạy, đúng ý đồ có xe khác trên bản đồ của S-01.
- Nhận xét nhãn: Mask của `bus #1` (`vis=0.93`) trừ phần thân và tán cây khá sạch; `person #3` (`vis=1.00`) và `car #16` (`vis=1.00`, `129×39 px`) đều khớp sát.
- Cần cải thiện kịch bản: Giữ góc quay có cây che khuất một phần như ảnh này để làm ca khó, nhưng kéo xe buýt xuống hẳn lòng đường và cho người đi bộ bước ra từ sau đuôi xe buýt.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Xe buýt đứng quá gần camera (`713×316 px`, gần hơn mức 10–12 m của S-01), bánh trước chạm lên mép vỉa hè lát gạch có chậu hoa; `person #3` đi ngay trước mặt. Dưới gầm xe buýt có ánh đèn đỏ hắt ra từ một chiếc xe đang bị chắn gần hết phía sau (`car #4`).
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) ổn. Riêng `car #4` chỉ lộ một dải gầm mỏng dính `77×5 px` (`vis=0.012`) — giữ lại nhãn này sẽ gây nhiễu cho model khi học, nên lọc bỏ.
- Cần cải thiện kịch bản: Lọc tự động các box có `visibility < 0.15` hoặc cao/rộng dưới `20 px`; chỉnh lại khoảng cách đặt xe buýt về 10–12 m và không để bánh xe chạm vỉa hè.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Đường hai làn ban đêm, mặt đường ướt bóng nhẹ nhưng hầu như không thấy mưa. Xe buýt nằm chắn hết bề ngang lòng đường từ vạch đứt đến sát vỉa hè phải; `person #3` đi trước phần đầu xe và xung quanh không có xe nào khác.
- Nhận xét nhãn: `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`) có box và mask bám sát đường viền, không bỏ sót vật nào.
- Cần cải thiện kịch bản: Đổi góc xe buýt sang đỗ dọc lề hoặc hơi chếch để không bịt kín đường một cách vô lý; thêm 2–3 xe chạy qua lại và người đi bộ trên vỉa hè.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Đuôi xe buýt leo lên hẳn dải phân cách bên trái; `person #3` đi ngang trước giữa xe. Có thêm một chiếc sedan xanh đậm (`car #12`) ở làn bên trái và một xe khác (`car #7`) bị che sau xe buýt, chỉ thấy bánh xe dưới gầm và vệt đèn phanh đỏ phản trên mặt đường.
- Nhận xét nhãn: `bus #1` (`vis=0.99`), `person #3` (`vis=1.00`) và `car #12` (`vis=0.94`) đều chuẩn. Với `car #7` (`vis=0.183`, `82×18 px`), do chỉ lộ phần gầm và lốp cao 18 px nên nếu áp ngưỡng `20 px` thì nên lọc bỏ, còn nếu giữ để học ca che khuất nặng thì cần đánh dấu rõ.
- Cần cải thiện kịch bản: Căn lại tọa độ spawn để đuôi xe buýt không đè dải phân cách; cho `car #7` ló ra một phần thân hoặc đèn hậu bên mép xe buýt để dễ nhận diện hơn.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Cảnh trong đường hầm lát gạch trắng, đèn hầm sáng trưng nên không có mưa gió hay cảm giác đêm tối của S-01. Xe buýt nằm ngang choán gần hết bề ngang hầm từ trụ bê tông trái sang tường phải nhìn khá phi lý; `person #3` đi sát đuôi xe và có một xe phía sau lộ gầm rất nhỏ (`car #2`).
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) sát vật. `car #2` (`vis=0.031`, `38×9 px`) chỉ lộ vệt gầm cao 9 px dưới đuôi xe buýt, chắc chắn nên lọc bỏ.
- Cần cải thiện kịch bản: Hạn chế hoặc bỏ hẳn việc spawn xe buýt quay ngang trong hầm hẹp; đặt ngưỡng lọc bỏ `vis < 0.15`.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Đường phố ban đêm trước tòa nhà trắng có dàn nóng điều hòa; bánh trước xe buýt leo lên mép vỉa hè phải; `person #3` đi ngang trước nửa đầu xe; gần như không thấy mưa rơi và không có xe con nào.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) được gán box và mask chính xác, không thiếu nhãn.
- Cần cải thiện kịch bản: Cho xe buýt đỗ song song lề phải thay vì chĩa đầu lên vỉa hè; tăng hiệu ứng mưa và bố trí thêm người đi bộ bước ra từ đầu xe buýt.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Đoạn đường cong khu dân cư, đầu xe buýt lấn hẳn lên thảm cỏ bên phải. Mặt đường ở góc dưới bên trái bị lỗi bóng đổ/phản xạ thành từng mảng đa giác vuông vức trông rất giả; `person #3` đi trước phần đuôi xe và đường không có thêm xe nào.
- Nhận xét nhãn: `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`) đều bám sát, không có lỗi nhãn.
- Cần cải thiện kịch bản: Tránh đặt xe buýt quay ngang ở đoạn cua hẹp khiến đầu xe trèo lên cỏ; kiểm tra lại vật liệu mặt đường ướt của Town03 để giảm lỗi phản xạ đa giác và thêm xe chạy ngược chiều.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Đoạn đường thẳng có tường gạch và hàng cây bên phải; mặt đường vẫn bị vết phản xạ loang thành ô vuông; đầu xe buýt chạm sát mép cỏ vỉa hè; `person #3` đi trước giữa thân xe và đường hoàn toàn vắng.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) chính xác, mask ôm gọn người và xe.
- Cần cải thiện kịch bản: Cho xe buýt chạy hoặc đỗ đúng làn thay vì chắn ngang; thêm xe cộ và người đi bộ bị che một phần phía sau xe buýt.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Xe buýt nằm rất gần camera (`680×302 px`), choán hết chiều ngang khung hình; đèn pha xe mình rọi thẳng làm thân xe buýt sáng gắt, không có cảm giác tối trời mưa; `person #3` đi trước bánh sau. Dù trong scene có tới 34 vật thể ẩn nhưng không chiếc xe con nào lọt vào tầm nhìn.
- Nhận xét nhãn: `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`) khớp hoàn toàn.
- Cần cải thiện kịch bản: Giữ khoảng cách camera tới xe buýt đúng 10–12 m theo S-01; giảm độ gắt của đèn pha hoặc tăng mưa/sương mù để tạo điều kiện thiếu sáng thực tế hơn.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Lặp lại đoạn đường có tường chắn lát gạch giống ảnh `097fbf54.png`. Đầu xe buýt dí sát vào tường tạo vệt đèn pha tròn gắt trên mặt tường; `person #3` đi trước xe. Phía sau đuôi xe buýt bên trái có một ô tô con ló đầu ra (`car #17`) và một xe nữa lộ gầm (`car #2`).
- Nhận xét nhãn: `bus #1` (`vis=0.99`), `person #3` (`vis=1.00`) và `car #17` (`vis=0.27`, `23×29 px`) gán đúng — `car #17` là ca bị che khuất hợp lệ nên giữ lại. Còn `car #2` (`vis=0.028`, `80×6 px`) chỉ là vệt gầm mỏng 6 px dưới đuôi xe buýt, nên lọc bỏ.
- Cần cải thiện kịch bản: Không đặt xe buýt đâm sát vào tường chắn; đổi điểm spawn để đỡ lặp đoạn tường gạch này và lọc bỏ nhãn `vis < 0.15`.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Vẫn là đoạn đường cạnh tường chắn lát gạch; đuôi xe buýt vắt lên vỉa hè trái; `person #3` đi trước thân xe; bên phải có một chiếc coupe đỏ (`car #14`) chạy trên nhánh đường bên cạnh. Mặt đường ẩm nhẹ nhưng chưa thấy rõ mưa rơi.
- Nhận xét nhãn: Cả 3 đối tượng `bus #1` (`vis=0.99`), `person #3` (`vis=1.00`) và `car #14` (`vis=0.97`, `181×59 px`) đều có box và mask rất chuẩn.
- Cần cải thiện kịch bản: Đưa đuôi xe buýt xuống khỏi vỉa hè; đổi trang phục người đi bộ sang màu tối hơn để tăng độ khó nhận diện ban đêm.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Tiếp tục lặp lại đoạn tường gạch phải và dải phân cách trái; bánh sau xe buýt đè lên dải phân cách; `person #3` đi sát ngay trước bánh trước xe buýt; không thấy chiếc xe nào khác dù scene có tới 41 vật thể bị khuất.
- Nhận xét nhãn: `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`) gán đúng, không sót đối tượng nhìn thấy.
- Cần cải thiện kịch bản: Tránh spawn lặp đi lặp lại tại đoạn đường tường gạch này (có thể đổi sang khu phố khác trên Town03 hoặc dùng thêm Town05/Town10); sửa lỗi bánh xe đè dải phân cách.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Khu phố nhỏ có ghế băng và thùng rác bên phải; xe buýt vẫn chắn ngang đường; `person #3` đi trước bánh trước. Điểm sáng là có thêm một người đi bộ thứ hai (`person #7`, nữ mặc áo xanh đứng trên vỉa hè phải), nhưng vẫn vắng bóng ô tô khác.
- Nhận xét nhãn: `bus #1` (`vis=0.98`), `person #3` (`vis=1.00`) và `person #7` (`vis=1.00`) đều có box và mask tách bạch, không bị dính nhãn giữa hai người.
- Cần cải thiện kịch bản: Cho `person #7` đi bộ về phía lòng đường hoặc ló ra từ đầu xe buýt thay vì đứng yên trên vỉa hè; bổ sung thêm xe cộ di chuyển phía sau.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Đường rộng ban đêm, mặt đường phản chiếu hơi loang ô vuông; xe buýt nằm ngang sát mép tường gạch phải; `person #3` đi trước phần đuôi xe; không có xe khác.
- Nhận xét nhãn: `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`) chuẩn xác, không sót nhãn.
- Cần cải thiện kịch bản: Bổ sung thêm xe đỗ hoặc xe chạy ở làn đối diện; tăng lượng mưa rơi và giảm bớt độ sáng đèn pha.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Khu vực ngã ba có vỉa hè bên trái; phần đuôi xe buýt vươn qua vạch liền trùm lên vỉa hè trái; `person #3` đi trước giữa xe; mặt đường bóng nhưng ít thấy mưa và không có xe con.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) có box và mask rất khớp.
- Cần cải thiện kịch bản: Đặt xe buýt gọn trong làn xe chạy theo góc nghiêng tự nhiên hơn; thêm người đi bộ khuất một phần sau đầu hoặc đuôi xe buýt đúng như S-01.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Ngã tư có đèn giao thông đang báo đỏ ở hai phía; mặt đường ướt phản chiếu ánh đèn khá đẹp; xe buýt nằm chắn ngang vạch dừng; `person #3` đi trước thân xe nhưng cả ngã tư hoàn toàn không có xe nào khác.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) gán chuẩn, không có lỗi nhãn.
- Cần cải thiện kịch bản: Cho thêm vài xe dừng chờ đèn đỏ hoặc rẽ ở ngã tư; đặt người đi bộ băng qua đúng phần vạch kẻ đường phía trước/sau xe buýt.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Đường bên dưới cầu vượt/đường sắt trên cao; đầu xe buýt chạm sát vào trụ bê tông cầu vượt bên phải; `person #3` đi trước đầu xe; không có xe cộ nào khác.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) có mask và box ôm sát vật thể.
- Cần cải thiện kịch bản: Dịch xe buýt ra xa trụ cầu để tránh cảm giác bị đâm vào cột; tăng thêm xe chạy dưới gầm cầu vượt.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Ngã tư gần cầu vượt có đèn đỏ bên phải; xe buýt nằm chắn ngang; `person #3` đi trước phần đuôi xe. Điểm hay là phía sau đuôi xe buýt có một chiếc sedan xanh đậm (`car #4`) bật đèn pha bị che mất một nửa — tình huống che khuất này rất thực tế.
- Nhận xét nhãn: `bus #1` (`vis=0.98`), `person #3` (`vis=1.00`) và `car #4` (`vis=0.58`, `129×77 px`) đều chuẩn. Tuy nhiên `car #2` (`vis=0.001`, `6×2 px`) chỉ là một chấm siêu nhỏ cạnh bánh sau xe buýt, hoàn toàn là nhãn rác cần lọc bỏ.
- Cần cải thiện kịch bản: Giữ các ca xe phía sau bị che một phần như `car #4`, nhưng nhớ lọc bỏ triệt để những box có `vis < 0.15` hoặc nhỏ hơn `20×20 px`.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Trong đường hầm, có trụ bê tông lớn ở góc trái che mất một phần đuôi xe buýt; đèn hầm sáng rõ nên không có mưa; `person #3` đi trước phần đầu xe và không có xe nào khác.
- Nhận xét nhãn: `bus #1` (`vis=0.86`) được tách mask gọn theo mép trụ bê tông che khuất, box vẫn bao phần xe nhìn thấy; `person #3` (`vis=1.00`) chính xác.
- Cần cải thiện kịch bản: Có thể giữ 1–2 frame dạng này để test ca bị cột che khuất, nhưng không nên chụp nhiều trong hầm vì lệch bối cảnh "đêm mưa" của S-01; nếu có thì cho xe buýt chạy dọc theo làn hầm.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Đường dưới cầu vượt khung thép vàng, bánh trước xe buýt leo lên mép vỉa hè phải; `person #3` đi trước giữa thân xe; đường vắng tanh không có thêm xe cộ nào và cũng không thấy mưa.
- Nhận xét nhãn: `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`) có box và mask khớp sát.
- Cần cải thiện kịch bản: Chỉnh xe buýt xuống hẳn lòng đường; thêm xe chạy ở làn ngược chiều và người đi bộ bị xe buýt che một phần.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Lỗi hình học rất nặng trong đường hầm: xe buýt đâm xuyên thẳng qua giữa trụ bê tông lớn khiến thân xe bị cắt làm đôi một cách phi lý; `person #3` lại đứng ngay vùng bóng tối chân cột nên tối om, nhìn bằng mắt thường gần như không thấy rõ; không có mưa.
- Nhận xét nhãn: Dù mask của `bus #1` (`vis=0.66`) có trừ phần cột ở giữa, việc xe xuyên cột khiến một bounding box phải trùm qua cả khối bê tông, dữ liệu này sai vật lý hoàn toàn; `person #3` (`vis=1.00`) ôm sát người nhưng vùng ảnh quá tối.
- Cần cải thiện kịch bản: Loại bỏ frame lỗi xuyên vật thể này khỏi tập dữ liệu; thêm bước kiểm tra va chạm bounding box với tĩnh vật (trụ cầu, tường, cây) trước khi lưu ảnh.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Có vạch kẻ sang đường cho người đi bộ khá rõ, rất hợp với kịch bản; trời tối, mặt đường ướt; xe buýt nằm ngang phía sau vạch; `person #3` đi ngay sát mép vạch kẻ và phía trước đầu xe buýt có một chiếc xe đỏ (`car #6`) bật đèn pha ló ra.
- Nhận xét nhãn: `bus #1` (`vis=0.99`), `person #3` (`vis=1.00`) và `car #6` (`vis=0.46`, `57×36 px`) đều ổn. Riêng `car #2` (`vis=0.002`, `3×3 px`) chỉ là một chấm 3×3 px cạnh bánh sau xe buýt, cần lọc bỏ.
- Cần cải thiện kịch bản: Cho người đi bộ bước đúng trên vạch kẻ trắng hoặc đi ra từ sau xe buýt; lọc bỏ các nhãn nhiễu kích thước vài pixel như `car #2`.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Dưới cầu vượt thép vàng, bánh trước xe buýt leo lên vỉa hè phải; `person #3` đi trước giữa xe; xa tít phía sau dưới gầm cầu có một chấm xe nhỏ xíu (`car #4`). Mặt đường vẫn có vết phản xạ ô vuông nhẹ.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) chuẩn. `car #4` (`vis=1.00`, `9×4 px`) quá xa và quá nhỏ, nên lọc bỏ vì dưới ngưỡng `20×20 px`.
- Cần cải thiện kịch bản: Thêm bộ lọc kích thước tối thiểu `20×20 px` cho nhãn; đặt xe buýt đúng lòng đường và tăng xe lưu thông ở cự ly gần–trung bình.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Đoạn dốc cửa hầm có tường chắn hai bên, bức tường tối bên trái che mất khoảng 20% đuôi xe buýt còn đầu xe dí sát tường gạch bên phải; `person #3` đứng ngay vùng tối sát mép tường trái nên phần thân trên gần như chìm vào nền tối, rất khó quan sát; không có xe khác.
- Nhận xét nhãn: `bus #1` (`vis=0.80`) và `person #3` (`vis=1.00`) gán đúng phần nhìn thấy. Tuy người đi bộ rất tối nhưng đây lại là một ca ánh sáng yếu thực tế khá giá trị để test model, nên có thể giữ lại.
- Cần cải thiện kịch bản: Không đặt đầu xe buýt dí sát tường gạch bên phải; bố trí thêm chút ánh sáng đèn đường hắt nhẹ để không bị mất chi tiết hoàn toàn ở vùng tối.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Đường phố ban đêm trước tòa nhà nhiều tầng; xe buýt chắn ngang đường; `person #3` đi trước bánh trước, đồng thời có thêm `person #29` (nam mặc áo sơ mi kẻ đứng quay lưng trên vỉa hè phải). Mặt đường ướt nhưng không thấy mưa, không có ô tô khác.
- Nhận xét nhãn: Cả `bus #1` (`vis=0.98`), `person #3` (`vis=1.00`) và `person #29` (`vis=1.00`, `40×92 px`) đều có box và mask sát vật, không sót ai.
- Cần cải thiện kịch bản: Cho `person #29` di chuyển thay vì đứng quay lưng cố định; bổ sung xe chạy hai chiều và tăng cường hiệu ứng hạt mưa.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Ngã tư ban đêm có đèn tín hiệu xanh bên trái và đỏ bên phải; bánh trước xe buýt chạm lên vỉa hè phải ngay sát cột đèn; `person #3` đi trước phần đuôi xe và không có xe nào khác.
- Nhận xét nhãn: `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`) gán chuẩn, tách tốt phần người phía trước thân xe buýt.
- Cần cải thiện kịch bản: Kéo xe buýt ra khỏi vỉa hè và cột đèn; thêm xe đi qua ngã tư và tạo ca người đi bộ bị xe buýt che khuất một nửa.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Tiếp tục lặp lại đoạn tường chắn lát gạch bên phải; đầu xe buýt dí sát tường tạo vệt sáng đèn pha loang trắng; `person #3` đi trước đầu xe. Dưới gầm đuôi xe buýt lộ phần lốp và gầm của một xe phía sau (`car #2`).
- Nhận xét nhãn: `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`) ổn. Còn `car #2` (`vis=0.094`, `81×11 px`) chỉ thấy dải gầm cao 11 px, bị che quá nhiều (`vis < 0.15`) nên cần lọc bỏ.
- Cần cải thiện kịch bản: Lọc bỏ box có `vis < 0.15` hoặc cao dưới `20 px`; giảm số lần spawn tại đoạn tường gạch này và sửa lỗi xe buýt đâm sát tường.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất:
  1. **Đặt xe buýt thiếu tự nhiên và hay đâm va tĩnh vật:** Hầu hết 30 ảnh đều đặt xe buýt chắn vuông góc ngang đường, thường xuyên leo lên vỉa hè/dải phân cách (`02`, `05`, `07`, `09`, `10`, `14`, `15`, `23`, `26`, `29`, `30`), dí sát tường (`08`, `13`, `27`, `30`) hoặc đâm xuyên cây và trụ cầu (`02`, `24`).
  2. **Thiếu ca người đi bộ bị che khuất & lặp nhân vật:** Toàn bộ 30 ảnh chỉ dùng đi dùng lại đúng một nhân vật `person #3` mặc đồ màu be đi ngang *phía trước* xe buýt (`vis=1.00`), hoàn toàn chưa có cảnh người bất ngờ ló ra từ *phía sau* xe buýt như mục tiêu của kịch bản S-01.
  3. **Giao thông quá vắng và còn nhãn nhiễu `visibility` thấp:** Có tới 21/30 ảnh không thấy chiếc ô tô nào khác trong khung hình dù JSON ghi nhận nhiều xe ẩn `vis=0.0`; bối cảnh Town03 bị lặp nhiều ở đoạn tường gạch, đường hầm và cầu vượt. Ngoài ra, các xe phía sau xe buýt thường chỉ lộ vệt gầm cao 2–18 px (`vis=0.001–0.183` ở `05`, `07`, `08`, `13`, `21`, `25`, `30`) hoặc đốm xa `9×4 px` (`26`), rất dễ gây nhiễu khi huấn luyện.
- Tình huống còn thiếu:
  - Người đi bộ (đặc biệt là trẻ em) ló ra một phần từ sau đầu hoặc đuôi xe buýt đang đỗ.
  - Mưa to nhìn rõ hạt, sương mù dày và tình huống ngược sáng/lóa đèn pha (lô hiện tại chủ yếu chỉ làm mặt đường ướt bóng kèm vài lỗi ô vuông phản xạ, chưa thấy rõ mưa).
  - Bối cảnh đường phố Việt Nam thực tế: ngõ hẹp nhiều xe đỗ, xe máy đi dày đặc, giờ tan tầm đông đúc và đa dạng kiểu dáng xe buýt/trang phục người đi đường.
- Đề xuất kịch bản cho lần chạy sau:
  - **Vị trí & va chạm:** Đặt xe buýt đỗ song song hoặc chếch góc 15–45° ở làn sát lề, bật kiểm tra collision với vỉa hè, cây, trụ và tường; cho người đi bộ cắt ngang từ *phía sau* xe buýt để thu được các frame có `visibility` khoảng 0.3–0.8.
  - **Thời tiết & đa dạng cảnh:** Tăng `rain` lên 65–85 và `fog` lên 25–40; xoay vòng nhiều điểm spawn trên nhiều bản đồ khác nhau, random ngoại hình người đi bộ và đảm bảo có 10–25 xe chạy thực sự trong tầm nhìn camera.
  - **Lọc nhãn hậu kỳ:** Tự động bỏ các bounding box có `visibility < 0.15` hoặc kích thước nhỏ hơn `20×20 px` trước khi đóng gói dữ liệu.
