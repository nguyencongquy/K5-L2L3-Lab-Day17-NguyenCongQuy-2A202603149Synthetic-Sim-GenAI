# Ảnh sinh bằng AI

## Công cụ và số lượng

| Công cụ | Ảnh dùng cho bài | Kích thước | Số giữ lại |
|---|---|---|---:|
| Google Antigravity, Gemini 4 Hydrogen Medium điều phối công cụ Image Generator tích hợp | `g1_01`–`g1_05`, `g2_01` | 1376 × 768 | 6 |
| OpenAI ImageGen tích hợp trong Codex | `g2_02`–`g2_05`, G3, G4, G5 | 1672 × 941 | 19 |

Hai lượt dùng cho bài tạo được 25 ảnh đạt và giữ đủ 25 ảnh, mỗi nhóm 5 ảnh. Antigravity dừng sau 6 ảnh do hạn mức. Lô thử riêng gồm 19 ảnh từ Google Flow với Nano Banana 2.1 được loại khỏi bộ nộp vì xuất hiện chữ ghi hình hoặc thiếu bản chỉnh đã kiểm tra. Các lượt chỉnh thử của Flow nằm ngoài số liệu 25 ảnh giữ lại.

## Prompt

Yêu cầu chung cho cả hai công cụ là một ảnh độc lập, chân thực, khung ngang 16:9, nhìn qua kính trước ô tô trên đường Việt Nam. Giữ phối cảnh, tỉ lệ người và phương tiện tự nhiên. Chừa đường viền đủ rõ để gán box `person`, `car`, `bus` và giữ che khuất theo kịch bản. Với ImageGen, prompt loại rõ HUD, chữ `REC`, ngày giờ, tốc độ, GPS, viền ghi hình, box và chú thích. Riêng `g2_05` yêu cầu hai cần gạt nằm dưới vùng nhìn người đi bộ.

| Ảnh | Nội dung đưa vào prompt |
|---|---|
| `g1_01.png` | Đường dân cư ban ngày. Em nhỏ ló đầu và vai sau đuôi xe buýt đỗ bên phải. |
| `g1_02.png` | Gần trạm xe buýt. Em nhỏ lộ nửa thân từ sau đuôi xe, một chân vừa bước xuống đường. |
| `g1_03.png` | Phố nhà thấp tầng. Camera xa hơn, em nhỏ bước ra khỏi đuôi xe và một ô tô đỗ bên đối diện. |
| `g1_04.png` | Chiều muộn ở khu dân cư. Xe buýt đỗ bên trái, em nhỏ đeo ba lô ló ra phía sau. |
| `g1_05.png` | Đường hai làn, trời nhiều mây. Em nhỏ xuất hiện cạnh đuôi xe buýt, ô tô ở làn đối diện. |
| `g2_01.png` | Đường Hà Nội ban đêm, mưa lớn. Người cầm ô qua vạch sang đường, mặt đường phản chiếu đèn xe. |
| `g2_02.png` | Ngã tư đèn đỏ đêm mưa. Một người mặc áo mưa đang qua đường, hai ô tô chờ sau vạch. |
| `g2_03.png` | Đường hai làn đêm mưa dưới đèn vàng. Người vừa rời vỉa hè trái, một ô tô xa chiếu đèn lên đường ướt. |
| `g2_04.png` | Phố đêm mưa có cửa hàng sáng đèn. Hai người qua đường ở hai khoảng cách, mưa rõ dưới đèn. |
| `g2_05.png` | Gần trạm xe buýt đêm mưa. Người mặc áo mưa băng qua làn, xe buýt và ô tô ở xa, không bị cần gạt che. |
| `g3_01.png` | Ngõ nhà ống ban ngày. Ô tô đỗ sát tường phải, hai người đi bộ ở hai khoảng cách. |
| `g3_02.png` | Ngõ cạnh chợ nhỏ, một xe van đỗ bên trái. Người đi ở giữa và hai bên ngõ. |
| `g3_03.png` | Ngõ có khúc cua và bóng cây. Hai ô tô đỗ nối đuôi, xe gần camera che một phần người đi bộ. |
| `g3_04.png` | Ngõ dân cư nắng trưa. Một ô tô đỗ sát cổng, ba người đi bộ ở ba vị trí. |
| `g3_05.png` | Ngõ hẹp lúc chiều. Ô tô và xe van đỗ so le, một người ở tiền cảnh và một người ở cuối ngõ. |
| `g4_01.png` | Đường ngoại ô sáng sớm có sương. Xe buýt và ô tô phía trước, người đi dọc lề phải. |
| `g4_02.png` | Đường cong có sương dày. Ô tô gần, xe buýt mờ ở xa và người đi bộ ở lề trái. |
| `g4_03.png` | Mặt trời thấp chiếu thẳng vào camera. Xe buýt và ô tô còn nhận ra qua bóng ngược sáng, một người qua đường. |
| `g4_04.png` | Đường gần cầu lúc bình minh, sương nhẹ. Hai ô tô ở hai khoảng cách, người đi gần lan can. |
| `g4_05.png` | Phố hoàng hôn ngược sáng. Xe buýt dừng sát lề, ô tô chờ sau xe và người đứng gần trạm. |
| `g5_01.png` | Ngã tư giờ tan tầm. Hàng ô tô chờ đèn đỏ, xe buýt làn phải, nhiều người trên vạch qua đường. |
| `g5_02.png` | Phố đông gần trạm xe buýt. Xe buýt tấp lề, có người đợi trên vỉa hè và ô tô nối hàng ở làn kế bên. |
| `g5_03.png` | Phố thương mại giờ tan tầm. Hai xe buýt ở hai khoảng cách, nhiều ô tô và người đi bộ, vài vật thể che nhau. |
| `g5_04.png` | Giao lộ lúc chập tối. Xe buýt ở làn đối diện, ô tô đang rẽ và nhiều người qua vạch sang đường. |
| `g5_05.png` | Khu văn phòng lúc tan tầm. Xe buýt và hàng ô tô chờ, nhiều người vừa bước xuống vạch qua đường. |

## Lỗi và cách xử lý

- Ảnh thử Flow tự chèn chữ `REC`, giờ và tọa độ như video dashcam. Ở một ảnh thử gần trạm, cần gạt cắt ngang người qua đường. Bản nộp dùng ảnh ImageGen với cảnh `g2_05` nhìn rõ người từ đầu đến chân.
- Sương và ngược sáng làm biên vật thể xa khó phân biệt. Ở `g4_02`, xe buýt mờ trong sương phía trước. Chỉ gán phần nhìn thấy đủ nhận diện, tránh suy đoán kích thước ngoài ảnh.
- Ở G5, người đi bộ, người lái xe máy và phương tiện chồng lên nhau. Khi rà nhãn, dùng lớp `person` cho người lái, giữ cờ che khuất cho vật thể chỉ lộ một phần và bỏ qua xe hai bánh.

## Gán nhãn

Dùng YOLO26x, YOLO11x và YOLO26n-seg để lấy box đề xuất. Rà ảnh và box chồng lên từng khung, bỏ các đề xuất nhận nhầm nắp ca-pô, bóng phản chiếu, biển trạm hoặc xe hai bánh. Gộp `truck` vào `car` theo hướng dẫn, bổ sung người điều khiển xe hai bánh khi thấy rõ và đánh dấu che khuất trên phần nhìn thấy. Vật thể có chiều rộng hoặc chiều cao dưới khoảng 20 px được bỏ qua.

[Tệp XML CVAT 1.1](../ai_images/boxes.xml) chứa 244 box trên 25 ảnh, gồm 166 `person`, 62 `car` và 16 `bus`. Có 131 box được đánh dấu `occluded`. Vật thể rất xa, bị che nặng hoặc chỉ còn đốm đèn là các ca khó xác định nên có thể còn thiếu nhãn.

## So sánh với CARLA

Ảnh AI bổ sung cảnh quan đường Việt Nam, mưa thấy rõ dưới đèn, đường ngõ hẹp, sương mù, ngược sáng và đám đông giờ tan tầm. G1 và G3 có thêm tình huống người bị che ở mép xe. Trong lô CARLA S-01, cấu hình và nhãn mô phỏng cho phép đối chiếu box, mask và visibility theo từng vật. Bộ ảnh AI gồm 25 khung hình độc lập với box 2D gán từ pixel quan sát được. Phối cảnh, hướng xe, độ che khuất và nhận dạng vật ở xa có thể thiếu nhất quán.
