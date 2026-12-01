# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Xe buýt chắn ngang đường. Một người đi bộ ở nửa phải ảnh, thấy rõ từ đầu đến chân trước thân xe buýt. Trời tối, mặt đường có vài vệt phản sáng nhưng khó thấy hạt mưa. Không thấy xe con trong khung hình.
- Nhận xét nhãn: Box đỏ `person` ôm sát người từ đầu đến chân, visibility 1,00. Box vàng `bus` bao cả gương bên phải nên có khoảng trống ở góc trên phải. Mask vàng bám theo thân và bánh xe, mask đỏ tách được người khỏi thân xe. Các nhãn `car` có visibility 0 và không có box, phù hợp với việc không thấy xe con trong ảnh.
- Cần cải thiện kịch bản: Thử tăng mức mưa từ 42 lên 60 để dấu hiệu mưa rõ hơn. Bổ sung khung hình lúc người vừa ló ra từ sau mép xe buýt và đặt một xe con lệch sang làn bên cạnh để xe xuất hiện trong khung hình.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Cành cây bên trái che một phần đuôi và cửa kính xe buýt. Người đi bộ lộ toàn thân gần bánh trước, cạnh bức tường sáng. Ánh đèn phản chiếu trên đường nhưng hạt mưa khó thấy.
- Nhận xét nhãn: Mask vàng chừa phần cành lá, dù box chữ nhật bao qua vùng cành che. Visibility của xe buýt khoảng 0,94. Box và mask đỏ bám sát người, visibility 1,00.
- Cần cải thiện kịch bản: Dời vị trí xe buýt khoảng 1–2 m dọc lề để tạo hai mức che bởi tán cây. Chụp thêm lúc người đi từ mép vỉa hè bên phải vào lòng đường.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Xe buýt chắn ngang ngã tư có đèn tín hiệu. Người ở gần vạch vàng giữa đường và nhìn thấy trọn dáng. Nền trời tối, mặt đường sáng dưới đèn, ít dấu hiệu mưa rõ.
- Nhận xét nhãn: Mask đỏ giữ được phần chân nằm dưới mép thân xe. Box vàng bao cả gương nên rộng hơn thân xe về bên phải. Không thấy xe con ngoài đường và ảnh nhãn chỉ có hai box.
- Cần cải thiện kịch bản: Giữ ngã tư này và đổi pha đèn giữa các lượt. Cho một xe con dừng sau vạch dừng và lấy ảnh khi người bắt đầu rời vỉa hè.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Thân cây che mép trái xe buýt. Người đi bộ được thấy trọn dáng gần bánh sau, sát lề trái. Xe con đỏ nằm trên nhánh đường bên phải, nổi lên dưới đèn chiếu tường.
- Nhận xét nhãn: Mask vàng dừng ở biên thân cây, visibility xe buýt khoảng 0,93. Box xanh ôm chiếc xe đỏ, tránh phần vệt đèn kéo dài phía sau. Nhãn người tách khỏi bánh xe buýt dù hai vật chồng lên nhau trong ảnh.
- Cần cải thiện kịch bản: Thêm lượt cho xe đỏ chạy từ nhánh phải ra ngã rẽ. Lấy khung hình trước và sau khi người rời lề để thấy hai đối tượng tiến gần nhau.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Xe buýt ở gần camera, chiếm gần hết chiều ngang, với bánh trước sát lề có chậu hoa bên phải. Người đi bộ đứng gần vạch vàng. Chỉ thấy một phần rất mỏng của xe con dưới gầm xe buýt.
- Nhận xét nhãn: Box người và mask đỏ bao trọn dáng. Nhãn xe con là dải xanh 77 × 5 px, visibility khoảng 0,01. Phần lộ ra quá ít để nhận diện bằng mắt, nên cân nhắc bỏ box này khỏi tập huấn luyện phát hiện vật thể thông thường.
- Cần cải thiện kịch bản: Kiểm tra vị trí và độ cao đặt xe buýt để bánh tiếp xúc đúng mặt đường, tránh cảm giác xe vắt ngang lề. Dịch xe con sang phải nửa làn để thu được các khung lộ từ một góc đầu xe đến gần toàn thân xe.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Xe buýt chắn ngang đoạn đường cong cạnh hàng rào và nhà mái đỏ. Người đi bộ nằm bên phải giữa ảnh, nổi trước dải sơn tối trên thân xe. Mặt đường chỉ phản sáng nhẹ.
- Nhận xét nhãn: Box đỏ bao hết tay chân. Mask vàng bám vào bánh và thân xe, còn phần góc quanh gương nằm trong box lớn. Hai nhãn rõ, không thấy xe con trong khung.
- Cần cải thiện kịch bản: Xoay hướng xe buýt khoảng 15° theo đoạn cua và lấy thêm góc camera theo làn. So sánh lúc người đứng trước thân xe với lúc bước ra từ sát đầu xe.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Xe con tối màu bị cắt nhẹ ở mép trái. Dưới gầm xe buýt còn lộ một phần xe khác. Người đi bộ ở giữa hai vạch làn, mặt đường có vệt phản sáng đỏ gần chân người.
- Nhận xét nhãn: Box xanh sát mép trái bao phần thấy được của xe thứ nhất, visibility khoảng 0,94. Dải xanh dưới gầm thuộc xe thứ hai, visibility 0,18. Giữ xe thứ hai làm ca che khuất nếu phần lộ đủ nhận diện, đồng thời giữ nhãn người và xe buýt rõ ràng.
- Cần cải thiện kịch bản: Dịch đường chạy của xe bên trái vào trong khung một chút, rồi lấy chuỗi khung khi xe dưới gầm dần lộ ra giữa hai phương tiện.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Trong hầm, cột lớn ở mép trái làm tối lối vào, còn đèn tường bên phải chiếu sáng thân xe và mặt đường ẩm. Người đi bộ nằm gần bánh sau xe buýt. Bối cảnh có mái nên không quan sát được mưa rơi.
- Nhận xét nhãn: Mask đỏ tách người khỏi bánh xe. Dưới đuôi xe buýt chỉ có box xe con 38 × 9 px, visibility khoảng 0,03. Có thể giữ làm mẫu kiểm tra che khuất nặng hoặc loại khỏi tập phát hiện chuẩn.
- Cần cải thiện kịch bản: Chụp thêm từ trong hầm hướng ra đoạn đường ngoài trời. Giữ mặt đường ướt và đặt thêm một xe con ở vùng chuyển sáng để thử độ khó khi ra khỏi hầm.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Thân xe buýt sáng và nằm ngang trước dãy nhà trắng. Người đi bộ đang bước qua vạch làn bên phải. Mặt đường có chút phản chiếu, hạt mưa khó thấy.
- Nhận xét nhãn: Mask đỏ theo được dáng bước và giữ hai chân riêng khỏi nền. Vùng vàng bám thân và bánh, box vẫn chứa khoảng trống dưới gầm. Không thấy xe con trên đoạn đường trống.
- Cần cải thiện kịch bản: Dời người đi bộ từ vạch làn sát vỉa hè sang một vị trí xuất phát ngoài bóng xe, rồi lấy thêm khung khi họ vừa đi vào bóng xe để so độ tương phản.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Đường cong vòng qua dải cỏ và hàng cây. Người đứng ngay trước bánh sau xe buýt nên phần thân dưới hòa vào vùng tối. Bối cảnh chập tối nhưng mặt đường chỉ phản sáng nhẹ.
- Nhận xét nhãn: Mask đỏ vẫn tách chân người khỏi bánh xe, visibility 1,00 cho thấy người không bị che hình học. Mask vàng giữ đúng mép bánh, dù hai box giao nhau ở vị trí người đứng.
- Cần cải thiện kịch bản: Chụp thêm từ trước khúc cua và ở điểm vào cua, với khoảng cách camera–xe buýt 12 m và 18 m, để xe buýt và người thay đổi kích thước trong khung.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Người nằm hơi lệch phải, giữa hai vạch làn. Mặt đường có mảng phản chiếu lớn ở tiền cảnh, bên phải có hàng đèn và tường gạch. Không thấy xe con hay người thứ hai.
- Nhận xét nhãn: Box đỏ bao toàn thân và phần nền nhỏ quanh tay chân. Mask vàng theo đường viền thân và bánh, chừa phần đường bên dưới. Mảng phản chiếu trên đường không mang nhãn vật thể.
- Cần cải thiện kịch bản: Giữ ca phản chiếu mạnh, rồi thử mưa ở hai mức 42 và 65 trên cùng đoạn đường để so dấu hiệu mưa trong các vùng có và thiếu đèn.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Xe buýt chiếm gần trọn bề ngang trước dãy cửa cuốn. Người ở nửa trái, chồng lên bánh sau trong góc nhìn camera. Nóc xe sáng rõ, khung hình không thấy xe con.
- Nhận xét nhãn: Mask vàng và đỏ tách được bánh sau khỏi tay, chân người. Box người chứa vừa phần dáng nhìn thấy dù nền phía sau có hoa văn và bánh xe.
- Cần cải thiện kịch bản: Tăng khoảng cách camera từ khoảng thiết kế 10–12 m lên 16 m ở một lượt. Thu thêm ảnh người vừa đi qua mép đuôi để kiểm tra trường hợp người nhỏ hơn và lộ một phần.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Mảng sáng mạnh trên tường phải, trong khi người giữa đường khá tối. Ở bên trái và dưới đuôi xe buýt có hai mẩu xe con khó phân biệt bằng mắt.
- Nhận xét nhãn: Box xe con cạnh đuôi chỉ rộng 23 px, visibility khoảng 0,27. Box còn lại là dải dưới thân, visibility khoảng 0,03. Giữ mẩu cạnh đuôi làm ca khó nếu còn đủ hình dạng và ưu tiên lọc dải dưới gầm. Nhãn đỏ vẫn bao trọn người.
- Cần cải thiện kịch bản: Cho hai xe con chạy lệch nhau, một xe lộ ra cạnh đuôi và một xe lộ cạnh đầu xe buýt. Giảm hoặc lệch hướng đèn chiếu tường trong một lượt để so độ tương phản của người.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Người đi bộ ở nửa trái trước thân xe buýt. Xe con đỏ trên nhánh phải chạm mép ảnh. Tường và mặt đường nhận ánh đèn, còn hạt mưa khó nhận ra.
- Nhận xét nhãn: Box xanh chạm đúng biên phải ảnh và bao phần xe đỏ còn nhìn thấy, visibility khoảng 0,97. Mask đỏ tách được hai chân người khỏi nền và khỏi bánh sau xe buýt.
- Cần cải thiện kịch bản: Lấy khung sớm hơn khi xe đỏ còn trọn trong ảnh, rồi thêm khung xe bị cắt ở mép phải để có hai mức cắt khung của cùng một vật.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Người đi sát đầu xe buýt phía phải, chân hiện trên nền đường tối. Bức tường đá sáng và một vệt phản chiếu ở giữa đường làm nền sáng hơn người.
- Nhận xét nhãn: Mask đỏ bám tay và chân, tách rõ người trước bánh trước. Box vàng bao đến gương xe sát tường, visibility khoảng 0,98. Không thấy xe con.
- Cần cải thiện kịch bản: Bắt đầu đường đi của người từ sau đầu xe và lấy ảnh khi mới lộ vai, khi lộ nửa thân và khi bước hẳn vào làn, giữ nguyên nền tường sáng.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Ngoài người băng đường cạnh bánh trước, còn có một người áo xanh đứng trên vỉa hè cạnh ghế và hàng rào. Hai người đều khá rõ dưới đèn và mặt đường có nhiều điểm phản chiếu.
- Nhận xét nhãn: Hai box đỏ tách riêng người đi dưới đường và người trên vỉa hè, cả hai có visibility 1,00. Mask vàng của xe buýt để chừa phần người chồng lên bánh trước.
- Cần cải thiện kịch bản: Giữ người áo xanh trên lề ở vài khung đầu, sau đó cho họ đi song song rồi bước xuống đường sau người chính, tạo chuỗi có hai người ở độ sâu và mức che khác nhau.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Người đi bên trái, ngay trước cụm bánh sau xe buýt. Tường gạch chạy dọc bên phải, nền trời tối và mặt đường bên trái có vài mảng phản sáng. Không thấy xe con.
- Nhận xét nhãn: Mask đỏ theo chân người ở sát vạch vàng và tách khỏi bánh xe. Box vàng rộng tới gương, mask chừa phần đường dưới gầm.
- Cần cải thiện kịch bản: Giữ hướng băng qua bên trái và thêm lượt đi chiều ngược lại từ lề cạnh tường gạch. Chọn mỗi lượt ảnh khi người ở gần mép đường, giữa làn và ra khỏi vùng thân xe.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Xe buýt rất lớn trong khung và chắn đoạn có mũi tên rẽ. Người ở giữa làn trước nửa thân phải của xe. Đèn tạo mảng sáng rõ trên mặt đường gần camera.
- Nhận xét nhãn: Box đỏ cao 163 px, chứa cả dáng và bàn chân. Mask vàng phân được mép xe với nền hàng rào bên phải. Đây là ca người lớn, thấy rõ để đối chiếu với các ca ở xa hoặc thiếu sáng.
- Cần cải thiện kịch bản: Tăng khoảng cách camera–xe buýt lên khoảng 18–20 m trong một lượt và đặt một xe con ở làn rẽ, để có thêm ca kích thước nhỏ với nhiều đối tượng.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Xe buýt chắn ngang ngã tư có đèn đỏ và vạch dừng. Người nhìn nghiêng, đứng hơi lệch phải trên nền thân xe. Vài vùng mặt đường phản chiếu đèn.
- Nhận xét nhãn: Box người hẹp, rộng 27 px, phù hợp với dáng nhìn nghiêng. Mask đỏ tách khỏi nền dù quần và giày tối. Box vàng bao trọn phần xe hiện ra.
- Cần cải thiện kịch bản: Tạo thêm chuỗi qua đường có xe con xếp hàng sau vạch dừng và ghi ảnh ở hai pha đèn. Thay đổi góc đi của người từ ngang sang chéo để có thêm dáng ngoài nhìn nghiêng.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Cảnh dưới cầu có dầm sáng phía trên và cột ngay bên phải đầu xe. Người đi bộ ở gần bánh trước, thấy được cả hai chân. Đường dưới cầu phản sáng nhẹ.
- Nhận xét nhãn: Box vàng kéo tới gương nên phủ cả một khoảng nền cột, nhưng mask chỉ tô phần xe. Box đỏ ôm dáng người và chừa phần bóng trên đường.
- Cần cải thiện kịch bản: Lấy một chuỗi từ chỗ có mái ra mép cầu. Đặt đường đi của người sát cột ở vài khung để có ca vừa bị che vừa đổi ánh sáng.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Xe con màu tối bật đèn, ló từ bên trái đuôi xe buýt ở ngã tư. Người đứng gần vạch vàng trước bánh sau. Ánh đèn xe phản chiếu mạnh trên đường bên trái.
- Nhận xét nhãn: Box xanh của xe con ló ra có visibility 0,58 và mask theo phần đầu xe thấy được. Xe con khác chỉ còn box 6 × 2 px với visibility 0,001, nên cân nhắc lọc khỏi tập phát hiện chuẩn. Mask đỏ vẫn bao rõ người.
- Cần cải thiện kịch bản: Lấy một chuỗi khi xe bên trái lộ khoảng một phần tư, một nửa và gần hết. Thử cả đèn chiếu gần và đèn tắt trong mô phỏng để so ảnh hưởng của vùng chói.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Cột hầm ở tiền cảnh che phần đuôi xe buýt. Ánh sáng tập trung trên tường phải, còn khu vực bên trái rất tối. Người đi qua phần đường sáng hơn gần bánh trước.
- Nhận xét nhãn: Box xe buýt bắt đầu gần mép cột, visibility 0,86. Mask vàng chừa phần bị cột che. Mask đỏ tách được người khỏi bánh trước, visibility 1,00.
- Cần cải thiện kịch bản: Lấy thêm ảnh khi camera lệch 0,5–1 m sang hai phía của làn để đổi mức cột che xe. Cho người đi qua vùng bóng cột để có cả ca đổi độ sáng trên cùng tuyến.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Xe buýt chắn ngang dưới kết cấu cầu, sát dãy cửa xanh bên phải. Người đi bộ ở giữa khung gần vạch làn phải, lộ rõ toàn thân. Vùng đường bên trái có chút phản sáng.
- Nhận xét nhãn: Mask đỏ theo cánh tay đưa về trước và không tô phần bóng đổ. Mask vàng bám thân và hai bánh. Không thấy xe con trên đoạn đường này.
- Cần cải thiện kịch bản: Dời xe buýt về sát lề bên phải ngoài khu vực cửa ra vào, sau đó đặt một xe con chạy trong làn còn trống. Lấy ảnh khi người bắt đầu bước ra từ cạnh vỉa hè.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Cột hầm giữa ảnh che một mảng lớn thân xe buýt. Người ở trước nền cột, rất tối và khó nhận ra trong ảnh gốc. Vạch đường và đèn hầm vẫn nhìn rõ.
- Nhận xét nhãn: Box vàng bao hai phần xe còn lộ ở hai bên cột, nên có khoảng trống lớn ở giữa. Mask vàng không tô cột, visibility xe khoảng 0,66. Người có visibility 1,00 nhưng độ tương phản thấp, nên giữ làm ca thiếu sáng.
- Cần cải thiện kịch bản: Thu ba khung ở vị trí trước, ngang và qua cột. Giữ một lượt ánh sáng như hiện tại và thêm một lượt đèn hầm sáng hơn để so ảnh hưởng của bóng tối với mức che khuất.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Cảnh tối có vạch sang đường rõ ở tiền cảnh. Người ở gần vạch, trước bánh trước xe buýt. Một phần xe con đỏ ló bên phải đầu xe buýt và đèn phản sáng trên mặt đường.
- Nhận xét nhãn: Mask đỏ vẫn tách được người tối khỏi thân xe. Xe ở đầu buýt có visibility khoảng 0,46 và box theo phần còn thấy. Box xe thứ hai chỉ 3 × 3 px, visibility 0,002, khó dùng làm mẫu phát hiện thông thường.
- Cần cải thiện kịch bản: Cho người đi đúng dọc vạch sang đường từ lề phải và đặt xe con dừng phía sau vạch. Thử tăng mưa từ 42 lên 60 để xem phản chiếu đèn trên vạch ướt thay đổi thế nào.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Dầm cầu kéo sâu về bên trái, mặt đường có nhiều mảng phản sáng ở tiền cảnh. Người đi giữa hai vạch làn. Xe con rất xa ở khúc cong bên trái chỉ hiện như một đốm nhỏ.
- Nhận xét nhãn: Xe con có visibility 1,00 nhưng box chỉ 9 × 4 px. Nhãn đầy đủ về phần nhìn thấy nhưng đối tượng quá nhỏ để phân lớp chắc chắn ở độ phân giải này. Hai mask lớn vẫn bám rõ người và xe buýt.
- Cần cải thiện kịch bản: Chụp xe con khi còn xa rồi khi đến gần dần theo khúc cua. Chọn thêm khung xe đủ lớn để nhận dạng và giữ khung 9 × 4 px cho đánh giá vật thể rất xa.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Mảng tường tối ở tiền cảnh trái chiếm phần lớn ảnh và che đuôi xe buýt. Người cạnh mép tường chìm trong bóng tối, còn mặt đường phía dưới phản chiếu ánh đèn.
- Nhận xét nhãn: Mask vàng dừng theo mép tường, visibility xe khoảng 0,80. Box đỏ hẹp ôm được dáng người. Visibility 1,00 nói lên rằng người lộ toàn bộ hình dạng theo mô phỏng, dù rất khó nhận ra trong ảnh gốc.
- Cần cải thiện kịch bản: Lấy ảnh khi camera vừa qua mép tường, rồi lặp với đèn chiếu vào vùng người đi bộ. Thêm khung người mới ló một phần để kiểm tra trường hợp vừa tối vừa bị che.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Người chính gần đầu xe buýt ở bên phải. Một người khác đứng xa trên vỉa hè sát mép phải ảnh, trước dãy nhà nhiều tầng. Cả hai tách nhau rõ về khoảng cách.
- Nhận xét nhãn: Có hai box và hai mask đỏ riêng. Người ở vỉa hè nhỏ hơn, box cao 92 px so với 152 px của người chính, cả hai có visibility 1,00. Gương xe buýt được tính trong box vàng.
- Cần cải thiện kịch bản: Cho người ở vỉa hè tiến tới đầu xe rồi bước xuống đường sau người chính. Giữ thêm khung hai người nhìn chồng lên nhau từ camera để kiểm tra tách từng cá thể.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Người đi bộ nằm ngay trước bánh sau. Cột đèn trắng sát đầu xe buýt và có đèn tín hiệu ở phía xa. Mặt đường sáng bên phải nhưng không có dấu hiệu mưa rõ.
- Nhận xét nhãn: Mask đỏ tách người ra khỏi bánh sau, visibility 1,00. Box vàng đến gần cột vì bao cả gương, còn mask dừng ở đường viền xe. Không thấy xe con trong ảnh.
- Cần cải thiện kịch bản: Thu hai lượt với đèn đường bật và tắt trên cùng góc, giữ mưa cố định. Thêm xe con ở phía sau vạch dừng để có đối tượng ngoài vùng đèn chiếu trực tiếp.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Xe buýt nằm ngang sát tường đá bên phải, có một đốm sáng gắt trên tường. Người đi qua vạch trắng gần bánh trước. Dưới đuôi xe buýt chỉ thấy một dải mỏng của xe con.
- Nhận xét nhãn: Box xanh của xe con chỉ cao 11 px, visibility khoảng 0,09. Dải này khó nhận dạng độc lập, nên cân nhắc lọc khỏi tập phát hiện chuẩn. Mask đỏ bao đủ người, mask vàng chừa phần nền dưới thân xe.
- Cần cải thiện kịch bản: Dời xe con sang trái khoảng nửa làn để lộ dần ở mép đuôi. Thử hướng đèn lệch khỏi tường trong một lượt để giảm vùng chói và giữ người đủ sáng.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất: **Bố cục lặp lại.** Cả 30 ảnh đều có một xe buýt nằm gần ngang đường và người chính hiện trọn dáng (`person #3`, visibility 1,00). Chỉ ảnh 16 và 28 có thêm người với box. **Dấu hiệu mưa yếu.** Nhiều ảnh có mặt đường phản sáng nhưng khó thấy mưa rơi, nhất là ảnh 08, 22 và 24 ở trong hầm. **Xe con ít và thường chỉ lộ một phần nhỏ.** Có box `car` trong 10/30 ảnh (14 box), trong đó 6 box có visibility dưới 0,10. Ảnh 26 cho thấy cần xét cả kích thước box, vì xe có visibility 1,00 nhưng chỉ 9 × 4 px.
- Tình huống còn thiếu: Người vừa ló ra từ đầu hoặc đuôi xe buýt và bị che một phần. Nhiều người băng qua cùng lúc hoặc chồng hình nhau. Cảnh ngoài trời có mưa nhìn rõ dưới đèn xe. Nhiều xe con cùng xuất hiện, với đủ ca nhìn rõ, bị che một phần và bị cắt ở mép ảnh. Ảnh 24 và 27 đã có người khó nhìn vì tối, nên bổ sung ca kết hợp thiếu sáng với che khuất thật sự.
- Đề xuất kịch bản cho lần chạy sau: Dùng Town03 và giữ seed 1729 cho lượt đối chứng. Trên đường ngoài trời, thử mức mưa 42 và 60 ở cùng góc camera để so mức phản chiếu và dấu hiệu mưa. Chạy thêm lượt xe buýt chếch khoảng 15°, camera cách xe 10–12 m hoặc 18–20 m. Với mỗi lượt, lấy khung lúc người chưa ló, vừa ló, lộ nửa thân và bước hẳn ra làn. Cho 2–3 xe con chạy hoặc dừng lệch làn để tạo đủ mức che. Khi chọn tập huấn luyện, kiểm tra cả visibility lẫn kích thước box và giữ các ca khó nhận diện trong nhóm đánh giá riêng.
