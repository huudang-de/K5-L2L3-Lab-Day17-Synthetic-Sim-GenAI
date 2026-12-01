# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Ảnh chụp lúc chập tối (khớp góc mặt trời -8°), mặt đường bóng ẩm phản chiếu đèn xe nhưng không thấy hạt mưa hay sương mù trong không khí (mưa 42, sương 12 chưa thể hiện rõ). Xe buýt Mitsubishi Fuso Rosa nằm ngang đường đúng khoảng cách S-01 (~10–12 m) và có `person #3` băng ngang phía trước; tuy nhiên bánh trước xe buýt hơi có cảm giác hở/thiếu bóng tiếp xúc mặt đường, và hoàn toàn vắng xe con phía trước cũng như xe/người chạy tự do xung quanh.
- Nhận xét nhãn: Chỉ có 2 đối tượng nhìn thấy là `bus #1` (vis=0.99) và `person #3` (vis=1.00); cả mask lẫn bounding box đều ôm rất sát vật (mask xe buýt lấy được cả gương chiếu hậu và trừ đúng phần bị người che). Không có vật thể nhìn thấy nào bị sót nhãn; các đối tượng còn lại trong `objects.json` đều có `visibility=0.0` (`bbox_xywh=null`), cần lọc bỏ khi huấn luyện.
- Cần cải thiện kịch bản: Tăng `rain` từ 42 lên 70–80 và `fog` từ 12 lên ~25 để thấy rõ hiệu ứng đêm mưa; ép sinh xe con phía trước và phương tiện/người đi bộ trong bán kính 30–50 m quanh camera; thêm người đi bộ bị che một phần sau xe buýt (visibility 0.3–0.5).

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Bối cảnh chập tối, mặt đường ướt phản chiếu ánh đèn nhưng vẫn không thấy vệt mưa rơi hay sương mù. Lỗi bố trí nghiêm trọng: thân cây trên vỉa hè bên trái mọc xuyên thẳng qua phần đuôi xe buýt và bánh sau xe buýt đè lên mép vỉa hè, trong khi đầu xe buýt sát tường chắn bên phải. Người đi bộ `person #3` đi ngang trước đầu xe buýt; không có xe khác xung quanh.
- Nhận xét nhãn: `bus #1` có `vis=0.94` do tán lá và thân cây che một phần đuôi xe, mask tách khá tốt phần lá cây đè lên xe; `person #3` (`vis=1.00`) có box và mask sát người. Tuy nhiên, do ảnh bị lỗi vật lý (cây xuyên qua xe), nên loại khỏi tập huấn luyện hoặc chỉ giữ nếu kiểm tra riêng khả năng chống che khuất.
- Cần cải thiện kịch bản: Thêm kiểm tra va chạm (collision check) với cây cối, cột đèn và vỉa hè khi đặt xe buýt ngang đường để xe không spawn đâm xuyên vật cản.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Xe buýt nằm giữa ngã tư rộng lúc chập tối, mặt đường hơi ẩm nhưng không thấy mưa rơi rõ rệt. `person #3` đi bộ ngang trước thân xe buýt, đúng bố cục S-01; tuy nhiên ngã tư hoàn toàn trống trải, không có xe con phía trước hay giao thông tự do như thiết lập tối đa 40 xe, 20 người.
- Nhận xét nhãn: Nhãn chỉ gồm `bus #1` (vis=0.99) và `person #3` (vis=1.00); cả box và mask đều chính xác, không sót vật thể nào.
- Cần cải thiện kịch bản: Tăng mật độ xe và người đi bộ hoạt động gần giao lộ (trong tầm nhìn camera) và đổi ngoại hình/trang phục người đi bộ thay vì lặp lại cùng một nhân vật áo vàng kaki.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Ảnh có thêm một xe con màu đỏ (`car #16`) chạy ở làn đường bên phải, gần khớp hơn với kịch bản S-01. Tuy nhiên xe buýt vẫn đặt lỗi: bánh sau đè lên vỉa hè bên trái và cây xanh đứng sát chắn trước góc đuôi xe; đồng thời `person #3` lại đi trên vỉa hè thay vì băng ngang lòng đường trước đầu xe buýt. Mưa và sương vẫn rất mờ nhạt.
- Nhận xét nhãn: `bus #1` (vis=0.93, bị thân/tán cây che nhẹ bên trái), `person #3` (vis=1.00) và `car #16` (vis=1.00) đều được gán mask và box rất sát, không sót vật.
- Cần cải thiện kịch bản: Dịch chuyển vị trí xe buýt vào đúng lòng đường (tránh vỉa hè và cây), đặt người đi bộ băng ngang lòng đường và bổ sung thêm người đi bộ thứ hai khuất một phần sau xe buýt.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Xe buýt ở rất gần camera (`713×316` px), đầu xe bên phải hơi lấn lên mép vỉa hè gạch có chậu hoa, bánh sau hơi thiếu bóng tiếp xúc rõ trên mặt đường. `person #3` đi bộ ngang chính giữa trước xe buýt. Có một mảng nhỏ của xe con khuất gần như hoàn toàn phía sau gầm xe buýt; không thấy mưa rơi.
- Nhận xét nhãn: `bus #1` (vis=0.99) và `person #3` (vis=1.00) gán chuẩn. Đáng chú ý có `car #4` chỉ lộ một dải rất mảnh dưới gầm xe buýt (`77×5` px, `vis=0.01`): nhãn tự động vẫn gán đúng pixel nhưng quá nhỏ/mảnh để mô hình học được, nên lọc bỏ theo ngưỡng `visibility` (ví dụ `< 0.1`) hoặc diện tích box.
- Cần cải thiện kịch bản: Lùi khoảng cách xe buýt về đúng 10–12 m để đầu/đuôi xe không tràn gần hết khung hình và tránh vỉa hè; đặt xe con phía trước lệch sang một bên để lộ ít nhất 20–50% thân xe thay vì lọt thỏm dưới gầm.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Khung cảnh ngã rẽ chập tối, có độ ẩm nhẹ trên mặt đường và một chút sương mờ phía xa bên trái, nhưng vẫn thiếu vệt mưa rơi. Xe buýt nằm ngang đường hợp lý hơn (không đâm vào cây/tường), `person #3` đi ngang trước phần đầu xe buýt. Tuy vậy đường vẫn vắng bóng xe con phía trước và người đi bộ khác.
- Nhận xét nhãn: `bus #1` (vis=0.98) và `person #3` (vis=1.00) có mask và bounding box ôm sát, sạch sẽ, không sót đối tượng nào.
- Cần cải thiện kịch bản: Thêm ít nhất 1 xe con phía trước/đối diện và 1–2 người đi bộ ở vỉa hè hoặc sau xe buýt; tăng `rain` lên ~70 để hạt mưa hiển thị trên ảnh.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Bối cảnh có sự xuất hiện của xe con màu xanh đậm (`car #12`) ở làn bên trái và một xe con khác (`car #7`) bị xe buýt che gần hết chỉ lộ phần gầm/đèn dưới thân xe. Tuy nhiên bánh sau xe buýt vẫn leo lên dải phân cách/vỉa hè bên trái. Ánh sáng đèn xe phản chiếu trên mặt đường khá tự nhiên nhưng vẫn thiếu hạt mưa.
- Nhận xét nhãn: `bus #1` (vis=0.99), `person #3` (vis=1.00) và `car #12` (vis=0.94, cắt một phần ở mép trái ảnh) đều có mask và box chuẩn. `car #7` (`82×18` px, `vis=0.18`) chỉ thấy phần cản dưới gầm xe buýt — có thể giữ làm ca che khuất nặng hoặc lọc tùy ngưỡng `vis >= 0.2`.
- Cần cải thiện kịch bản: Căn lại vị trí ngang của xe buýt để cả 4 bánh nằm trên mặt đường nhựa; giữ tình huống có xe con phía sau bị che một phần nhưng dịch góc để lộ rõ hơn phần đầu/đuôi xe.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Bối cảnh trong hầm chui: tường gạch trắng bên phải phản chiếu mạnh ánh đèn pha xe buýt, trụ bê tông lớn bên trái, mặt đường ướt bóng rất chân thực so với các ảnh ngoài trời. Tuy nhiên kịch bản S-01 mô tả trời mưa chập tối ngoài trời, còn trong hầm kín không có mưa/bầu trời; `person #3` đi sát phía sau xe buýt.
- Nhận xét nhãn: `bus #1` (vis=0.99) và `person #3` (vis=1.00) gán chuẩn. `car #2` (`38×9` px, `vis=0.03`) chỉ ló một vệt cản nhỏ dưới đuôi xe buýt — quá nhỏ và bị che gần hết, nên lọc bỏ khi huấn luyện.
- Cần cải thiện kịch bản: Loại trừ khu vực hầm chui khỏi tập điểm spawn của kịch bản S-01 (để đảm bảo đúng bối cảnh đêm mưa ngoài trời), hoặc tách thành một kịch bản hầm chui riêng với đèn pha/che khuất trụ hầm có chủ đích.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Ảnh chụp khu phố có tòa nhà trắng gắn nhiều cục nóng điều hòa bên phải. Đầu xe buýt hơi trèo lên mép vỉa hè bên phải; `person #3` đi ngang trước xe buýt. Mặt đường ẩm nhưng không có mưa rơi rõ, đường phố hoàn toàn trống xe con và người khác.
- Nhận xét nhãn: `bus #1` (vis=0.99) và `person #3` (vis=1.00) được gán mask và box rất sát, không sót nhãn nào.
- Cần cải thiện kịch bản: Thu hẹp hoặc lùi xe buýt khỏi mép vỉa hè; bổ sung xe con chạy cùng/ngược chiều và đa dạng hóa ngoại hình người đi bộ.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Đoạn đường cong khu dân cư tối và vắng; đầu xe buýt bên phải chui sát/lấn qua mép cỏ vào gần mái nhà gỗ, không hợp lý về vị trí đỗ/dừng xe. `person #3` đi ngang trước phần đuôi xe buýt; mặt đường có vân gạch/lưới lặp nhẹ ở góc dưới trái, thiếu vệt mưa.
- Nhận xét nhãn: `bus #1` (vis=0.98) và `person #3` (vis=1.00) có mask và bounding box chính xác, không có đối tượng bị sót.
- Cần cải thiện kịch bản: Chỉ cho phép spawn kịch bản tại các đoạn đường thẳng hoặc ngã tư đủ rộng thay vì đường cong hẹp khiến đầu xe buýt lấn lên lề cỏ; thêm xe con và đèn đường/mưa rõ hơn.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Đường phố có hàng rào gạch và cây bên phải; bánh trước xe buýt hơi chớm mép vỉa hè/bãi cỏ. `person #3` đi bộ ở làn giữa trước xe buýt. Mặt đường sáng đều, phản chiếu hơi phẳng và lộ ô vuông texture nhẹ ở tiền cảnh; không có xe khác và không thấy mưa rơi.
- Nhận xét nhãn: `bus #1` (vis=0.99) và `person #3` (vis=1.00) gán sát và chính xác, không có nhiễu hay sót nhãn.
- Cần cải thiện kịch bản: Cải thiện độ chi tiết vũng nước/mưa trên mặt đường, bổ sung thêm xe con và người đi bộ phụ trên vỉa hè.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Xe buýt nằm khá gần camera (`680×302` px) trước khu chung cư bên phải, bánh trước nằm sát vỉa hè. `person #3` đi ngang ngay trước bánh sau xe buýt. Không gian trống trải, thiếu xe con và người đi bộ bổ sung; trời tối nhưng không thấy hạt mưa.
- Nhận xét nhãn: `bus #1` (vis=0.98) và `person #3` (vis=1.00) có mask và box chuẩn xác, tách biệt tốt phần người chồng lên thân xe buýt.
- Cần cải thiện kịch bản: Giữ khoảng cách xe buýt ổn định ~10–12 m (tránh quá gần như khung hình này), tăng `rain` và bổ sung người đi bộ khuất sau đầu/đuôi xe buýt.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Đầu xe buýt tiến sát tường chắn bê tông bên phải với quầng đèn pha chiếu thẳng vào tường, trông giống xe sắp đâm vào tường hơn là băng qua đường. Bù lại, phía sau đuôi xe buýt bên trái có `car #17` ló một phần đầu xe với đèn pha sáng — rất sát tình huống che khuất thực tế; `person #3` đi ngang trước xe buýt.
- Nhận xét nhãn: `bus #1` (vis=0.99) và `person #3` (vis=1.00) chuẩn. `car #17` (`23×29` px, `vis=0.27`) là ca che khuất rất tốt nên giữ lại. Riêng `car #2` (`80×6` px, `vis=0.03`) chỉ là một vệt rất mỏng dưới gầm đuôi xe buýt, nên lọc bỏ.
- Cần cải thiện kịch bản: Dịch xe buýt lùi khỏi tường chắn bên phải để có khoảng trống hợp lý; lọc các box có `visibility < 0.1` khi xuất tập train.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Bối cảnh gần như trùng lặp với ảnh `04. 1ec8b76a.png` (cùng tường chắn bên phải và chiếc xe thể thao đỏ ở làn bên phải, chỉ dịch nhẹ góc máy và bỏ cây xanh bên trái). Bánh sau xe buýt vẫn đè mép vỉa hè trái; `person #3` đi ngang trên lòng đường trước xe buýt. Thiếu mưa rơi rõ rệt.
- Nhận xét nhãn: `bus #1` (vis=0.99), `person #3` (vis=1.00) và `car #14` (vis=0.97) đều có mask và box ôm sát, không sót vật thể.
- Cần cải thiện kịch bản: Đa dạng hóa vị trí spawn trên Town03 (hoặc dùng thêm bản đồ khác như Town05/Town10) để tránh lặp khung cảnh và lặp cùng một mẫu xe thể thao đỏ.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Tiếp tục lặp lại đoạn đường có tường chắn bên phải; lỗi nặng hơn là bánh sau xe buýt bị lún/cắt xuyên vào dải phân cách cao bên trái, còn đầu xe sát tường phải. `person #3` đứng ngay trước bánh trước xe buýt. Không có xe khác và không thấy mưa.
- Nhận xét nhãn: `bus #1` (vis=0.98, phần lốp sau bị dải phân cách che nhẹ nên mask khuyết đúng chỗ lún) và `person #3` (vis=1.00) đều sát. Tuy nhiên đây là ảnh lỗi va chạm địa hình, không nên dùng cho huấn luyện nếu cần độ chân thực hình học.
- Cần cải thiện kịch bản: Kiểm tra độ rộng mặt đường tại điểm spawn trước khi đặt xe buýt dài 7 m nằm ngang, tránh để bánh xe lún vào dải phân cách.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Điểm sáng hiếm hoi về mật độ người: ngoài `person #3` đi trước đầu xe buýt còn có `person #7` (nữ mặc áo xanh đứng trên vỉa hè bên phải gần ghế đá). Tuy nhiên đầu xe buýt hơi chớm lên vỉa hè phải, `person #7` đứng hơi cứng/thiếu tự nhiên và đường vẫn không có xe con hay hạt mưa rõ.
- Nhận xét nhãn: Cả 3 đối tượng `bus #1` (vis=0.98), `person #3` (vis=1.00) và `person #7` (vis=1.00) đều được gán mask và box rất chuẩn, không sót nhãn.
- Cần cải thiện kịch bản: Tiếp tục giữ các cảnh có nhiều người đi bộ với trang phục/giới tính khác nhau, đồng thời cho người phụ di chuyển hoặc đứng chờ ở vị trí tự nhiên hơn và bổ sung xe con.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Đường rộng nhiều làn có tường gạch thấp bên phải, phía xa bên trái có cầu vượt. Xe buýt nằm ngang đường (bánh trước gần mép vỉa hè), `person #3` đi ngang trước bánh sau. Mặt đường lộ rõ các ô vuông texture lặp lại và hoàn toàn vắng xe cộ xung quanh.
- Nhận xét nhãn: `bus #1` (vis=0.98) và `person #3` (vis=1.00) có box và mask sát, không có lỗi nhãn.
- Cần cải thiện kịch bản: Thêm xe chạy tự do ở các làn bên cạnh/phía trước, cải thiện hiệu ứng mưa và vũng nước để che bớt cảm giác lặp texture mặt đường.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Đường khu dân cư có hàng rào gỗ trắng bên phải; bánh sau xe buýt hơi trèo lên vỉa hè gạch bên trái. `person #3` đi bộ gần chính giữa trước xe buýt. Bầu trời tối phù hợp -8°, mặt đường ẩm nhẹ nhưng vẫn thiếu hạt mưa và hoàn toàn không có xe con.
- Nhận xét nhãn: `bus #1` (vis=0.99) và `person #3` (vis=1.00) được gán chính xác, không sót vật thể.
- Cần cải thiện kịch bản: Đẩy xe buýt lệch sang phải chút để bánh sau không đè lên vỉa hè, thêm xe con đỗ hoặc chạy ở phía đối diện.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Ngã tư có hệ thống đèn giao thông (đèn đỏ sáng rõ bên phải), tạo bối cảnh khá hợp lý cho xe buýt và người băng qua đường. `person #3` đi ngang trước xe buýt với góc nhìn nghiêng gọn (`27×126` px). Tuy nhiên ngã tư vắng tanh xe khác và vẫn chưa thấy mưa rơi.
- Nhận xét nhãn: `bus #1` (vis=0.99) và `person #3` (vis=1.00) có mask và box ôm sát, sạch sẽ.
- Cần cải thiện kịch bản: Bổ sung thêm xe dừng đèn đỏ hoặc xe con phía trước và người đi bộ chờ qua đường để tận dụng tốt bối cảnh ngã tư.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Dưới gầm cầu vượt bê tông/thép; đầu xe buýt bên phải dừng ngay sát hoặc hơi chạm cột trụ cầu, trong khi bánh sau hơi thiếu bóng tiếp xúc rõ trên mặt đường. `person #3` đi ngang trước phần đầu xe. Ánh sáng đèn vàng dưới gầm cầu khá tốt nhưng thiếu xe khác và mưa rơi.
- Nhận xét nhãn: `bus #1` (vis=0.99) và `person #3` (vis=1.00) gán sát và đúng, không sót đối tượng.
- Cần cải thiện kịch bản: Kiểm tra khoảng cách tới trụ cầu để xe buýt không nằm sát sạt cột bê tông; thêm phương tiện chạy phía dưới gầm cầu.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Khung cảnh ngã tư tối có xe con màu xanh đậm (`car #4`) bật đèn pha bị đuôi xe buýt che gần một nửa bên trái — đây là ca che khuất tự nhiên và sát kịch bản S-01 nhất. `person #3` đi ngang trước đuôi xe buýt. Vẫn thiếu hạt mưa trong không khí.
- Nhận xét nhãn: `bus #1` (vis=0.98), `person #3` (vis=1.00) và `car #4` (vis=0.58) được gán rất chuẩn (`car #4` là ca che khuất giá trị cao nên giữ). Tuy nhiên có `car #2` (`6×2` px, `vis=0.00`) chỉ là một chấm nhiễu sát bánh sau xe buýt — bắt buộc phải lọc bỏ.
- Cần cải thiện kịch bản: Áp dụng bộ lọc hậu xử lý loại bỏ các instance có `visibility < 0.05` hoặc kích thước box `< 15×15` px (như `car #2`).

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Bối cảnh trong hầm chui tương tự `08. 40394169.png`: trụ bê tông lớn bên trái che khuất một phần đuôi xe buýt, mặt đường bóng ẩm phản chiếu đèn hầm, đầu xe buýt sát tường gạch trắng bên phải. `person #3` đi trước đầu xe buýt; không có xe khác và không có mưa (do ở trong hầm).
- Nhận xét nhãn: `bus #1` (`vis=0.86`) bị cột hầm che mất ~14% phần đuôi, mask cắt theo mép cột rất chính xác; `person #3` (`vis=1.00`) chuẩn. Nên giữ ảnh này nếu muốn test che khuất bởi hạ tầng, nhưng lưu ý không khớp kịch bản trời mưa ngoài trời.
- Cần cải thiện kịch bản: Tách riêng cảnh hầm chui khỏi lô S-01 ngoài trời, hoặc thêm xe chạy phía xa bên phải trong hầm để tăng tính thực tế.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Dưới gầm cầu vượt thép rỉ sét, phía sau có tòa nhà gạch đỏ và hàng rào cây bên trái. Đầu xe buýt bên phải trèo nhẹ lên mép vỉa hè; `person #3` đi bộ ở giữa đường. Không có xe con nào xung quanh và không thấy mưa rơi.
- Nhận xét nhãn: `bus #1` (vis=0.98) và `person #3` (vis=1.00) có box và mask sát, không sót nhãn.
- Cần cải thiện kịch bản: Căn chỉnh lại vị trí xe buýt khỏi vỉa hè, tăng mật độ giao thông và thêm người đi bộ thứ hai ở bên trái hoặc sau xe buýt.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Lỗi spawn nghiêm trọng nhất trong lô: trong hầm chui, một cột trụ bê tông khổng lồ đâm xuyên cắt đôi thân xe buýt, khiến phần giữa xe biến mất hoàn toàn; `person #3` đứng sát cột trụ trong vùng rất tối, gần như hòa lẫn vào nền tối khi nhìn bằng mắt thường.
- Nhận xét nhãn: `bus #1` bị tách làm hai mảng với `vis=0.66`, nhưng bounding box vẫn kéo dài xuyên qua cột trụ; `person #3` (`vis=1.00`) có mask chuẩn nhưng ảnh không hợp lệ về mặt vật lý. Bắt buộc **loại bỏ** ảnh này khỏi tập huấn luyện.
- Cần cải thiện kịch bản: Bắt buộc kiểm tra bounding box 3D của xe buýt không giao cắt với trụ hầm/cột cầu/tường trước khi chụp frame; loại trừ đường cong có hàng cột giữa đường trong hầm.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Ảnh chụp tại vạch qua đường (crosswalk) ban đêm khá tối — ánh sáng rất thực tế cho ca thiếu sáng. `person #3` đang băng qua vạch kẻ đường trước xe buýt; phía trước đầu xe buýt bên phải có xe con màu đỏ `car #6` bị che một nửa và bật đèn pha chiếu sáng mặt đường. Thiếu hạt mưa rơi.
- Nhận xét nhãn: `bus #1` (vis=0.99), `person #3` (vis=1.00) và `car #6` (vis=0.46) được gán mask và box chuẩn (`car #6` là ca che khuất tốt nên giữ). Tuy nhiên lại xuất hiện `car #2` (`3×3` px, `vis=0.00`) là chấm nhiễu sát bánh sau xe buýt — cần lọc bỏ.
- Cần cải thiện kịch bản: Dùng ngưỡng lọc `visibility >= 0.05` và diện tích tối thiểu `>= 20×20` px để loại bỏ các nhãn rác như `car #2`.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Dưới gầm cầu vượt thép (tương tự `23. b5167bd2.png`), bánh trước xe buýt trèo lên vỉa hè bên phải, `person #3` đi ngang trước xe buýt. Phía rất xa bên trái dưới gầm cầu có một xe con nhỏ xíu (`car #4`). Mặt đường lộ ô vuông texture nhẹ và thiếu vệt mưa.
- Nhận xét nhãn: `bus #1` (vis=0.99) và `person #3` (vis=1.00) gán chuẩn. `car #4` tuy có `vis=1.00` (không bị che) nhưng kích thước chỉ `9×4` px — quá nhỏ để nhận diện đáng tin cậy, nên lọc bỏ theo kích thước box tối thiểu.
- Cần cải thiện kịch bản: Lọc các đối tượng quá xa có chiều rộng/cao `< 15–20` px; đặt xe buýt đúng làn đường và thêm xe ở cự ly gần/trung bình (15–40 m).

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Lỗi spawn nặng tại cửa hầm/dốc chui: bức tường tối lớn bên trái cắt cụt/nuốt mất khoảng 20% phần đuôi xe buýt, còn đầu xe buýt chạm sát lề bên phải. `person #3` đứng trong góc tối sát tường nên rất khó nhìn thấy trên ảnh RGB. Bối cảnh tối và không có mưa.
- Nhận xét nhãn: `bus #1` có `vis=0.80` do bị tường che/đâm xuyên, `person #3` có `vis=1.00` — mask chính xác theo pixel hiển thị nhưng ảnh bị lỗi va chạm hình học nghiêm trọng nên cần loại khỏi tập train.
- Cần cải thiện kịch bản: Cấm spawn tại các đoạn đường dốc cửa hầm hẹp; thêm kiểm tra va chạm 3D cho cả thân xe buýt.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Đoạn đường phố có tòa nhà nhiều tầng bên phải; có 2 người đi bộ gồm `person #3` trước đầu xe buýt và `person #29` (nam mặc áo caro đứng trên vỉa hè bên phải). Tuy nhiên bánh sau xe buýt hơi có cảm giác lơ lửng thiếu bóng tiếp xúc, còn bánh trước sát mép vỉa hè; không có xe con và không thấy mưa.
- Nhận xét nhãn: `bus #1` (vis=0.98), `person #3` (vis=1.00) và `person #29` (vis=1.00) đều được gán mask và box rất chuẩn, không sót nhãn nào.
- Cần cải thiện kịch bản: Giữ mật độ nhiều người đi bộ đa dạng trang phục như ảnh này, chỉnh lại tiếp xúc bánh xe buýt với mặt đường và bổ sung xe con/hạt mưa.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Tại ngã tư có đèn giao thông; bánh sau xe buýt bên trái sát mép dải phân cách, đầu xe bên phải sát cột đèn giao thông. `person #3` đi ngang trước thân xe buýt. Đường hoàn toàn trống xe con và thiếu hiệu ứng mưa rơi.
- Nhận xét nhãn: `bus #1` (vis=0.98) và `person #3` (vis=1.00) có mask và bounding box sát, sạch sẽ, không sót đối tượng.
- Cần cải thiện kịch bản: Bổ sung xe con dừng hoặc di chuyển ở ngã tư, thêm người đi bộ bị che một phần phía sau xe buýt và tăng cường độ mưa.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Lặp lại đoạn đường tường chắn bên phải như ảnh `13. 659549ba.png`; đầu xe buýt tiến sát tường với vệt đèn pha chói trên tường, trong khi một xe con khác bị che gần hết dưới gầm đuôi xe buýt. `person #3` đi trước đầu xe buýt; không thấy mưa rơi.
- Nhận xét nhãn: `bus #1` (vis=0.98) và `person #3` (vis=1.00) gán chuẩn. `car #2` (`81×11` px, `vis=0.09`) chỉ lộ phần lốp và gầm rất mỏng dưới đuôi xe buýt — quá ít thông tin thị giác, nên lọc bỏ theo ngưỡng `visibility < 0.15`.
- Cần cải thiện kịch bản: Tránh spawn xe buýt quay đầu vuông góc vào tường chắn; đẩy xe con phía sau lệch ra ngoài vùng che hoàn toàn của xe buýt.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất:
  1. **Lỗi đặt xe buýt và va chạm địa hình/vật cản:** Rất nhiều frame đặt xe buýt đè lên vỉa hè/dải phân cách (`02`, `04`, `05`, `07`, `09`, `10`, `11`, `15`, `18`, `23`, `26`), sát tường chắn (`13`, `30`), hoặc thậm chí đâm xuyên cây/cột trụ hầm/tường (`02`, `24`, `27`) do thiếu kiểm tra va chạm 3D và độ rộng mặt đường.
  2. **Không thể hiện được "đêm mưa" và thiếu mật độ giao thông của S-01:** Dù cấu hình `rain=42, fog=12`, hầu hết 30 ảnh chỉ thấy mặt đường hơi bóng ẩm chứ không thấy hạt mưa rơi hay sương mù. Mật độ xe và người quá thưa: đa số ảnh chỉ có đúng 1 xe buýt và 1 người đi bộ (`person #3` lặp lại cùng 1 model/trang phục áo vàng kaki ở cả 30/30 ảnh), hiếm khi có xe con hay người phụ.
  3. **Nhiễu nhãn tự động từ vật quá nhỏ hoặc bị che gần hết:** Trong `objects.json` và `overlay/` xuất hiện các box `car` siêu nhỏ hoặc bị gầm xe buýt che gần như hoàn toàn (`vis` từ `0.00` đến `0.09`, kích thước chỉ `3×3` đến `81×11` px như ở ảnh `05`, `08`, `13`, `21`, `25`, `26`, `30`), cộng thêm nhiều object `visibility=0.0` (`bbox_xywh=null`) cần lọc bỏ trước khi train.
- Tình huống còn thiếu:
  - Chưa có **người đi bộ bị che khuất một phần sau xe buýt** (mục tiêu quan trọng của S-01, nhưng ở cả 30 ảnh thì người chính `person #3` luôn có `visibility = 1.0` đứng hoàn toàn phía trước xe buýt).
  - Thiếu hoàn toàn **bối cảnh giao thông Việt Nam thực tế**: xe máy / người lái xe hai bánh, ngõ hẹp, xe buýt đỗ ven đường có trẻ em chạy ra, giờ tan tầm đông đúc, mưa lớn đêm có ánh đèn chói/ngược sáng hoặc sương mù dày đặc.
  - Thiếu sự đa dạng về tư thế, độ tuổi (trẻ em, người già), trang phục người đi bộ và góc đặt xe buýt tự nhiên hơn (không chỉ nằm ngang 90° chắn hết đường).
- Đề xuất kịch bản cho lần chạy sau:
  - **Thời tiết & ánh sáng:** Tăng `rain` từ `42` lên `75–85`, `fog` từ `12` lên `25–35`, bật hiệu ứng hạt mưa/nước bắn và giữ mặt trời `-6°` đến `-8°` kèm đèn đường/đèn pha để tái hiện đúng "đêm mưa".
  - **Ràng buộc vị trí & va chạm:** Bổ sung collision check 3D và kiểm tra làn đường đủ rộng khi spawn xe buýt; loại bỏ khu vực hầm chui và đường cong hẹp khỏi điểm spawn của S-01; đa dạng hóa bản đồ (Town03, Town05, Town10).
  - **Diễn viên & che khuất:** Tăng mật độ xe/người trong bán kính `30–50 m` quanh ego vehicle; random model/trang phục/chiều cao (thêm trẻ em) cho người đi bộ; bắt buộc đặt ít nhất 1 người đi bộ thứ hai ở trạng thái **bị xe buýt che một phần (`visibility` 0.25–0.65)** đang bước ra từ đầu hoặc đuôi xe buýt.
  - **Hậu xử lý nhãn:** Tự động lọc bỏ các annotation có `visibility < 0.15` hoặc `bbox_xywh` nhỏ hơn `20×20` px để tránh nhãn rác dưới gầm xe.
