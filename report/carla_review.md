# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Chập tối đúng mặt trời −8°: trời xám tối, nhà cao tầng đỏ bên trái, đèn đường mờ; không thấy hạt/vệt mưa dù mưa 42, mặt đường chỉ hơi bóng nhẹ, sương/halo quanh đèn trông dày hơn sương 12. Thấy đúng 1 bus Mitsubishi Fuso nằm gần như ngang đường, chiếm ~60% chiều ngang, và 1 person chính (bộ đồ be) băng trước đầu xe bus ở 1/3 phải; không thấy xe phía trước hay xe chạy tự do nào như kịch bản, đường trống trải trái với mật độ tối đa 40 xe/20 người. Person thấy toàn thân, không bị bus che; chỗ không thật: bus CG phẳng, chữ CARLA trên thân xe lộ, người đi dáng cứng, bóng đổ yếu.
- Nhận xét nhãn: Overlay sát chặt: bus#1 bbox [224,73,579,242] vis=0.986, mask theo đúng viền xe/kính; person#3 [528,208,42,128] vis=1.00, box ôm đúng phần nhìn thấy, đủ lớn nên giữ. 14/16 object là null (ở ngoài FOV) — đúng, không phải thiếu nhãn; người ngồi trong bus qua kính không được nhãn nhưng không thuộc 3 lớp cần xét.
- Cần cải thiện kịch bản: Tăng mưa 42→70 và bật wet-road/reflection rõ cho mặt đường; thêm 1 xe con thật ở phía trước ego (cách ~15 m) thay vì để đường trống; giữ bus 10–12 m và camera 1,6 m/pitch −5° vì đang khớp S-01.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Chập tối, đèn đường sáng quầng, tường gạch trắng bên phải và vỉa hè bên trái; sương/mù xa bạc trắng. Không thấy mưa rơi, mặt đường khô ráo. Bus ở rất gần (bbox rộng 659 px, ~69% khung hình), person chính ở mép phải trước bánh trước bus, thấy toàn thân. Điểm không thật nhất lô: tán cây trên vỉa hè đè thẳng lên nóc bus, thân cây cắt ngang thân xe; bus cũng có vẻ lơ lửng, kính bus đen đặc không phản chiếu đường. So S-01: đúng chập tối + bus ngang đường, sai mưa không hiển thị và mật độ hiển thị = 0 xe khác.
- Nhận xét nhãn: bus#1 [96,52,659,271] vis=0.938 (thấp hơn các ảnh khác vì tán cây che nóc) và person#3 [620,207,48,145] vis=1.00 đều ôm sát vật; mask bus bị cây che nên có khuyết đúng chỗ — nên giữ để học che khuất nhẹ, nhưng khi train nên bật occluded cho bus. Không có vật thấy mà thiếu nhãn.
- Cần cải thiện kịch bản: Dịch điểm spawn bus hoặc dời cây trên vỉa hè 3–5 m để bus không giao nhau với cây; giảm sương 12→5–8 cho nắng hoàng hôn rõ nét hơn; tăng mưa hoặc giảm về 0 cho trung thực, đừng để 42 mà không nhìn thấy.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Chập tối, ánh sáng nhạt đều, trời tối sẫm nhưng mặt đường vẫn sáng nhờ đèn; không thấy mưa, nền đô thị phía sau mờ do sương. Bus ngang đường ở trung tâm, person chính gần tâm ảnh (x~394) đang băng trước thân bus, toàn thân, không bị che. Không có xe khác, không có người thứ hai sau bus. So S-01: đúng góc camera cao 1,6 m nhìn xuống nhẹ và bus 10–12 m; sai ở chỗ kịch bản hứa 'một số frame có người khuất sau bus' nhưng frame này và cả lô person chính luôn vis~1.0.
- Nhận xét nhãn: bus#1 [133,75,569,240] vis=0.987, person#3 [394,210,40,120] vis=0.999 — box nhỏ theo chiều ngang vì nhìn nghiêng nhưng cao 120 px nên giữ; mask bám sát, không tràn sang bus dù person chồng lên nền bus. 5/7 object null là đúng.
- Cần cải thiện kịch bản: Thêm 1 person phụ đi sau bus (lệch nửa thân) ở ~30% số frame để tạo ca che khuất thật; đổi seed/quỹ đạo người chính sang 3–4 model/quần áo khác nhau thay vì cùng 1 người bộ be; giữ nguyên mưa/mây vì ảnh này đã đủ tối, chỉ cần mưa nhìn thấy được.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Chập tối tối đều, vỉa hè và cây bên trái, tường đá bên phải; mặt đường có vệt bóng nước ở xa nhưng không thấy hạt mưa. Bus chiếm trung tâm, person chính ở phía đuôi xe bên trái (x~264), toàn thân. Điểm cộng: có 1 xe con đỏ ở rất xa bên phải (sau cua đường) — hiếm hoi, đúng tinh thần 'xe chạy tự do' nhưng quá xa và nhỏ. Chỗ không thật: xe đỏ xa như đồ chơi, không có đèn pha rõ, xe bus không bật đèn.
- Nhận xét nhãn: bus#1 [175,86,533,230] vis=0.926, person#3 [264,200,44,123] vis=1.00, car#16 [774,227,129,39] vis=1.00 đều sát vật; car xa 129×39 px vẫn trên ngưỡng 20×20 nên giữ, nhưng nên ghi chú là mẫu xa, tách khỏi mẫu gần khi train. Không thiếu nhãn.
- Cần cải thiện kịch bản: Đặt xe tự do gần hơn (20–30 m thay vì cuối khung hình) và bật đèn pha/đèn hậu cho chập tối; thêm mưa nhìn thấy (42→60) hoặc giảm sương để xe xa đỡ nhòe; giữ person chính vì vị trí đuôi xe này đa dạng hơn vị trí đầu xe.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Bus to nhất nhóm (bbox 713×316, tràn gần hết chiều ngang), cho cảm giác ego xe gần bus hơn 10 m — có thể bus đã tiến gần hoặc camera hướng thẳng. Chập tối, nhà cao tầng phía sau, mặt đường tối, không thấy mưa. Person chính giữa ảnh trước thân bus, toàn thân; dưới gầm bus lộ một vệt đen nhói (đầu xe khác) nhưng mắt thường khó nhận ra. So S-01: bus vẫn ngang đường nhưng khoảng cách trong ảnh này không còn 10–12 m theo cảm nhận thị giác.
- Nhận xét nhãn: bus#1 [20,25,713,316] vis=0.987 và person#3 [409,205,46,156] vis=0.999 ôm sát. Vấn đề: car#4 [444,295,77,5] vis=0.012, chỉ 55 px — một dải cao 5 px dưới gầm bus; box/mask đúng theo pixel nhưng vô nghĩa để học, nên lọc (vis<0.1 hoặc cao<20 px) khi train, nếu không model học 'vệt dưới gầm = xe'.
- Cần cải thiện kịch bản: Neo khoảng cách bus ít nhất 10 m bằng waypoint dừng, không để bus áp sát khung hình; di chuyển 'xe phía trước' sang làn khác hoặc loại spawn đi sau bus để khỏi sinh vệt gầm; lọc tự động object vis<0.2 khỏi tập train.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Chập tối, đường rộng nhiều làn, vạch kẻ vàng/trắng rõ, nền nhà và đèn đường phía xa mờ sương; không thấy mưa rơi, mặt đường khô. Bus ngang đường ở trung tâm (rộng 628 px), person chính bên phải (x~560) trước đầu xe, toàn thân, đứng trên vạch đường. Đường hoàn toàn không có xe khác dù kịch bản ghi tối đa 40 xe — cảm giác như đường cấm xe. Chỗ không thật: vạch đường vẽ sắc nét như game, người đi bộ không tạo bóng.
- Nhận xét nhãn: bus#1 [180,69,628,255] vis=0.985, person#3 [560,208,44,138] vis=1.00, mask/box sát nhất lô, không lệch. 10/12 object null đúng (spawn ngoài FOV). Không có vật thấy mà thiếu nhãn; ngược lại 'mật độ 40 xe' chỉ nằm trong objects.json dạng null, không đóng góp gì cho ảnh.
- Cần cải thiện kịch bản: Giảm số xe spawn xa vô ích, tăng xe spawn trong bán kính 30 m quanh ego lên 5–10 xe để ảnh có giao thông thật; thêm người đi bộ ở vỉa hè/vạch qua đường cho khớp 'mật độ 20 người'; giữ camera vì góc này đúng 90° FOV và 960×540.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Chập tối, ngã tư rộng, bus ngang đường trung tâm, person chính bên phải (x~500) băng trước đầu xe bus, toàn thân. Ảnh hiếm có xe khác rõ: 1 xe cắt ở mép trái và 1 xe xa ở giữa phía sau bus — đúng ý 'xe phía trước/xe tự do' của S-01 hơn nhiều ảnh khác, nhưng xe giữa chỉ lộ 1 dải ngang dưới gầm bus. Không thấy mưa, mặt đường khô; kính bus đen, chữ CARLA, bóng người mờ. So S-01: đúng bố cục bus+person, sai mưa/mật độ (chỉ 2 xe lướt qua, không phải 40).
- Nhận xét nhãn: bus#1 [265,88,554,228] vis=0.986, person#3 [500,211,38,119] vis=1.00, car#12 [0,233,207,71] vis=0.935 ở mép trái đều sát vật, giữ. car#7 [428,283,82,18] vis=0.183, 885 px, là vệt xe sau bus — nên lọc khi train (vis<0.3), giữ lại sẽ dạy model nhận xe chỉ bằng 18 px chiều cao. Không có vật thấy mà thiếu nhãn.
- Cần cải thiện kịch bản: Đưa xe sau bus ra khỏi trục chắn (ngang hàng/làn bên) để có xe thấy toàn thân thay vì vệt; tăng mưa 42→60 cho thấy vệt mưa trên kính; giữ bus 10–12 m vì kích thước này vừa.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Chập tối, bus chiếm gần nửa khung hình phía trên, person chính phía đuôi-trái (x~272) toàn thân, đứng trên đường. Dưới bus lộ 1 đầu xe khác nhô ra như vệt đen. Xung quanh vắng, không thấy mưa, đèn đường hắt sáng nhẹ. So S-01: bus ngang + person đúng, nhưng 'xe phía trước' lại chui vào gầm bus thay vì ở phía trước ego, và mật độ hiển thị gần như 0.
- Nhận xét nhãn: bus#1 [190,68,606,260] vis=0.986 và person#3 [272,208,49,138] vis=1.00 sát chặt, giữ. car#2 [240,286,38,9] vis=0.031, 185 px, cao chỉ 9 px — đúng pixel nhưng quá nhỏ/không học được, phải lọc (vis<0.1). Box person hơi rộng ngang nhưng vẫn bao đúng phần thấy.
- Cần cải thiện kịch bản: Cấm spawn xe khác trong hành lang sau bus (tránh vệt gầm); đặt 1 xe con thật phía trước ego 12–18 m, thấy ngay bằng mắt thường; lọc tự động object vis<0.2 và chiều cao<20 px khỏi tập train.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Chập tối tối đều, chỉ bus và person chính, đường trống hai bên. Person (x~506) toàn thân, không bị che, đứng trước thân bus; bus rộng 614 px. Không mưa, không sương dày, không xe khác, không người thứ hai. Đây là frame 'sạch nhất' của lô — cho thấy kịch bản khi bỏ hết traffic thì chỉ còn 2 vật. Chỗ không thật: mặt đường nhẵn, không vệt nước dù mưa 42; người/bus không đổ bóng rõ.
- Nhận xét nhãn: bus#1 [107,52,614,275] vis=0.988, person#3 [506,209,43,133] vis=1.00 — box/mask ôm sát, không tràn, giữ nguyên. 6/8 object null đúng. Không thiếu nhãn; cũng không có mẫu hiếm nào ngoài cặp bus-person chuẩn này.
- Cần cải thiện kịch bản: Thêm xe con ở làn kế bên và 1 person phụ sau bus ở một phần frame; bật wet-road 0.6–0.8 / mưa 60–70 để frame này có vệt mưa và phản chiếu, nếu không S-01 chỉ còn là 'đêm khô'.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Chập tối, bus ngang đường, person chính phía đuôi (x~318) toàn thân. Nền có nhà/đèn đường mờ sương, không thấy hạt mưa hay vệt ướt rõ. Toàn ảnh chỉ 2 vật, giao thông và người đi bộ phụ đều vắng mặt nên cảm giác như đường cấm giờ đêm. So S-01: đúng thời điểm −8° và bus Fuso ngang 10–12 m; sai mưa 42 (không hiển thị), mây 66/sương 12 không tạo khác biệt, mật độ 0/40 xe và 1/20 người trong khung hình.
- Nhận xét nhãn: bus#1 [122,67,604,255] vis=0.980, person#3 [318,210,45,129] vis=1.00 sát vật, giữ. Đây là 1 trong những ảnh ít object nhất (5 object, 3 null) — nhãn không sai, chỉ thu thập được ít. Không có vật thấy mà thiếu nhãn.
- Cần cải thiện kịch bản: Giảm xe/person spawn vô ích ngoài FOV, tăng spawn trong 30 m quanh ego lên đủ 5–10 xe và 6–10 người; tăng mưa hoặc giảm mưa về 10 cho trung thực; thêm 2–3 bối cảnh khác Town03 thay vì cùng 1 ngã tư.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Chập tối, bus trung tâm, person chính bên phải (x~479) toàn thân. Ảnh có tổng object ít nhất lô (3), chỉ bus+person trong FOV, đường trống hoàn toàn. Sương làm nền xa bạc, không thấy mưa. So S-01: bố cục đúng 'bus chắn ngang + người băng qua', nhưng mọi yếu tố còn lại của kịch bản (xe trước, xe tự do, người khuất, mưa) đều không xuất hiện.
- Nhận xét nhãn: bus#1 [157,78,544,239] vis=0.989, person#3 [479,212,38,115] vis=1.00 ôm sát, giữ. Không có object nhỏ/visibility thấp, không có vật thấy mà thiếu nhãn — ảnh sạch để làm mẫu chuẩn cho person/bus.
- Cần cải thiện kịch bản: Thêm 1 car ở phía trước và 1 person phụ sau bus cho frame kiểu này; nếu giữ frame sạch thì ghi rõ đây là baseline, đừng kỳ vọng nó đại diện cho mật độ 'tối đa 40 xe/20 người'. Tăng mưa 42→60 cho thấy trên kính/mặt đường.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Bus rất gần, bbox 680×302 tràn gần hết khung hình, person chính phía đuôi-trái (x~242) toàn thân. Nền đô thị tối, không mưa, mặt đường khô. Tỉ lệ bus lớn hơn đa số ảnh — ego có vẻ gần bus hơn 10 m quy định. Không xe khác, không người thứ hai. Chỗ không thật: bus áp khung, kính đen, người không bóng.
- Nhận xét nhãn: bus#1 [46,32,680,302] vis=0.978, person#3 [242,204,52,146] vis=1.00 sát chặt, giữ. 34/36 object null — mật độ spawn cao nhưng không lọt vào FOV, lãng phí. Không có vật thấy mà thiếu nhãn.
- Cần cải thiện kịch bản: Ép khoảng cách bus tối thiểu 10 m (dừng ego/bus ở waypoint), tránh ảnh bus tràn khung; chuyển spawn xe/người vào bán kính gần FOV thay vì toàn bản đồ; giữ camera 1,6 m / pitch −5°.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Chập tối, bus ở xa hơn các ảnh khác (bbox 533×216, nhỏ nhất nhóm, nằm phía trên-trung), person chính bên phải (x~513) toàn thân nhưng nhỏ hơn (36×113 px) vì xa. Dưới gầm bus có vệt ngang và ở đuôi xe 1 vật nhỏ lấp ló sau bánh. Không thấy mưa, mặt đường khô, nền đèn đường/nhà mờ sương. So S-01: bus ngang đúng nhưng khoảng cách lớn, 'xe phía trước/xe tự do' chỉ còn vệt, không có người khuất sau bus. Chỗ không thật: kính bus đen, người đi dáng cứng, xe vệt dưới gầm khó nhận bằng mắt thường.
- Nhận xét nhãn: bus#1 [242,94,533,216] vis=0.989 và person#3 [513,221,36,113] vis=1.00 sát chặt, giữ. Hai car cần lọc: car#2 [256,284,80,6] vis=0.028/144 px và car#17 [222,235,23,29] vis=0.265/410 px (chỉ lộ góc sau bánh bus) — đều dưới ngưỡng học được, nên lọc vis<0.3 (hoặc cao<20 px / diện tích<500 px). Không có vật thấy rõ mà thiếu nhãn.
- Cần cải thiện kịch bản: Dời xe sau bus ra khỏi trục chắn; đặt xe trước ego 15 m ở dạng thấy toàn thân thay vì vệt gầm; thêm person phụ đứng sau bus ở ~30% frame để tạo thật ca 'người khuất sau xe buýt'; tăng mưa 42→60 cho thấy vệt trên kính thay vì ghi mưa mà không thấy.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Chập tối, bus ngang đường ở trung tâm (615×263 px), person chính phía đuôi bên trái-trung (x~354) toàn thân, đứng trên vạch vàng. Bên phải xa có 1 xe con rõ — hiếm hoi và đúng tinh thần 'xe chạy tự do' của S-01. Không thấy mưa, mặt đường khô, nền nhà/đèn mờ sương. So S-01: frame đạt nhất về bố cục (bus ngang + xe khác + person), chỉ thiếu mưa nhìn thấy được và người khuất sau bus. Chỗ không thật: kính bus đen đặc, bóng đổ yếu, xe xa hơi phẳng.
- Nhận xét nhãn: bus#1 [130,66,615,263] vis=0.987, person#3 [354,208,48,140] vis=1.00, car#14 [779,227,181,59] vis=0.968/7546 px đều ôm sát, giữ nguyên — car 181×59 px là mẫu car xa tốt, trên ngưỡng 20×20 nên giữ. Không có object cần lọc, không thiếu nhãn.
- Cần cải thiện kịch bản: Nhân rộng kiểu đặt xe xa này nhưng cho xe gần hơn (20–30 m) và bật đèn pha/đèn hậu cho chập tối; tăng mưa 42→60 và wet-road cho thấy vệt mưa; giữ vị trí person đuôi xe vì đa dạng hoá đầu/giữa/đuôi bus.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Chập tối, bus ở xa hơn (bbox 564×230 px), person chính lệch hẳn mép phải (x~650) trước đầu xe, toàn thân, tách khỏi tâm ảnh — giàu đa dạng vị trí. Quanh đường vắng, chỉ đèn đường xa, không mưa, sương làm mờ nền. So S-01: bus vẫn ngang 10–12 m và camera khớp, nhưng không xe trước/xe tự do, không người phụ sau bus, mưa 42 không hiển thị. Chỗ không thật: mặt đường trơn, không vệt nước, kính bus đen, người không bóng.
- Nhận xét nhãn: bus#1 [175,86,564,230] vis=0.981, person#3 [650,211,38,122] vis=0.999 sát chặt, giữ. 41/43 object là null (spawn ngoài FOV) — đúng, không phải thiếu nhãn. Person ở mép phải không bị cắt box, đủ lớn nên giữ.
- Cần cải thiện kịch bản: Giữ đa dạng vị trí person (trái/giữa/phải) nhưng thêm xe ở làn bên/đối diện cho cân bằng; tăng mưa hoặc giảm mưa về 10 cho trung thực, đừng để 42 mà không thấy; chuyển spawn sang quanh ego (bán kính 30 m) để objects.json không có 40+ null/ảnh.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Chập tối, bus trung tâm (629×271 px), person chính bên phải (x~604) toàn thân. Điểm đặc biệt nhất lô: có thêm người thứ hai ở mép phải xa (x~759, cao 187 px, 6239 px — to bất ngờ, có thể là người trên vỉa hè xa). Không mưa, mặt đường khô, nền mờ sương. So S-01: cuối cùng cũng có 'người phụ' nhưng là người xa vỉa hè, không phải người khuất sau bus như kịch bản mô tả; không xe khác, mưa không thấy. Chỗ không thật: người xa không đổ bóng, kính bus đen, chữ CARLA lộ.
- Nhận xét nhãn: bus#1 [142,61,629,271] vis=0.978, person#3 [604,207,48,145] vis=0.999, person#7 [759,187,53,187] vis=1.00/6239 px đều sát vật, giữ cả hai — person phụ lớn nên giữ để học person ở mép/xa. Không object cần lọc, không thiếu nhãn.
- Cần cải thiện kịch bản: Thêm người phụ đúng vị trí 'sau bus, ló nửa thân' (vis ~0.3–0.6) thay vì chỉ có người xa vỉa hè, vì đó mới là ca hiếm mục tiêu của S-01; giảm sương 12→5–8 cho người xa đỡ nhòe; tăng mưa 42→60 nếu muốn thấy vệt mưa.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Chập tối, bus cao to nhất theo chiều dọc (bbox 656×298 px, y=39 — tràn lên cao), person chính đuôi-trái (x~278) toàn thân, rộng 53 px. Nền tối, không mưa, không xe khác, đường trống. So S-01: bus ngang đúng nhưng cảm nhận khoảng cách <10 m và góc nhìn như pitch 0° thay vì pitch −5° nhìn xuống nhẹ. Chỗ không thật: bus áp khung cao, kính đen, mặt đường nhẵn không vệt nước.
- Nhận xét nhãn: bus#1 [139,39,656,298] vis=0.984, person#3 [278,206,53,148] vis=1.00 ôm sát, giữ. Ảnh chỉ có 3 object, 1 null — nhãn sạch, không object nhỏ/visibility thấp, không có vật thấy mà thiếu nhãn.
- Cần cải thiện kịch bản: Kiểm tra lại pitch −5°/cao 1,6 m (ảnh này trông như pitch 0°); neo khoảng cách bus ≥10 m bằng waypoint để bus không cao 298 px; thêm xe trước ego và mưa thấy được, tránh mưa 42 vô hình.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Bus rộng nhất lô (726×292 px, y=46, tràn gần hết chiều ngang), person chính giữa-phải (x~530) cao 163 px — người to nhất lô, toàn thân, đứng trước thân bus. Chập tối, nền nhà/đèn mờ sương, không mưa, không xe khác. So S-01: bus+person đạt nhưng bus áp khung cho thấy khoảng cách <10 m, và tỉ lệ người/bus không đều giữa các ảnh. Chỗ không thật: bus như dán vào camera, kính đen, người không bóng.
- Nhận xét nhãn: bus#1 [102,46,726,292] vis=0.986, person#3 [530,205,52,163] vis=1.00 sát chặt, giữ — nhưng nên ghi chú là mẫu gần, tách khỏi mẫu xa khi train. 26/28 object null đúng. Không có vật thấy mà thiếu nhãn.
- Cần cải thiện kịch bản: Neo khoảng cách bus 10–14 m cố định theo waypoint; chuẩn hoá khoảng cách person–bus để tỉ lệ scale ổn định; thêm xe trước và vệt mưa 42→60, vì người đã rõ nên mưa không thấy sẽ càng lộ.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Chập tối, bus ngang đường ở trung tâm (582×237 px), person chính ở giữa-phải (x~501) nhìn nghiêng nên chiều ngang chỉ 27 px — hẹp nhất lô, nhưng toàn thân, đứng trước thân bus. Không thấy mưa, mặt đường khô, nền nhà/đèn xa mờ sương. Không xe khác, không người thứ hai. So S-01: đúng bus Fuso ngang 10–12 m và camera 1,6 m/pitch −5°, sai mưa 42 không hiển thị và mật độ hiển thị chỉ 2 vật. Chỗ không thật: person nhìn nghiêng rất mỏng, kính bus đen, bóng đổ yếu, chữ CARLA lộ.
- Nhận xét nhãn: bus#1 [215,80,582,237] vis=0.988 px=110892 và person#3 [501,210,27,126] vis=1.00 px=2306 ôm sát phần nhìn thấy; person hẹp ngang nhưng cao 126 px nên vẫn giữ, là mẫu person nhìn nghiêng quý. 4/6 object null đúng. Không có vật thấy mà thiếu nhãn, không object cần lọc.
- Cần cải thiện kịch bản: Thêm xe trước ego và người phụ sau bus ở ~30% frame; tăng mưa 42→60/wet-road để person nghiêng không bị nhẵn mặt đường làm mờ ranh giới; giữ đa dạng hướng đi của người (ngang/nghiêng) thay vì cùng 1 hướng.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Chập tối, bus ngang đường trung tâm (594×258 px), person chính bên phải (x~583) trước đầu xe, toàn thân. Nền là phố nhà thấp bên phải và đèn đường xa; không mưa, sương mỏng, mặt đường khô. Không xe khác, không người phụ sau bus. So S-01: bố cục bus+person chuẩn, nhưng mọi yếu tố thêm của kịch bản (xe trước, xe tự do, người khuất, mưa/mặt đường ướt) đều vắng mặt. Chỗ không thật: nhà nền bẹt, kính bus đen, người đi không bóng.
- Nhận xét nhãn: bus#1 [150,63,594,258] vis=0.986 px=117332 và person#3 [583,209,41,128] vis=1.00 px=2689 sát chặt, giữ. 14/16 object null (ngoài FOV) đúng, không phải thiếu nhãn. Không có object nhỏ/visibility thấp.
- Cần cải thiện kịch bản: Đặt 1 xe con ở làn kế bên 15–25 m và 1 person ló nửa thân sau bus ở một phần frame; tăng mưa 42→60 cho thấy vệt mưa trên kính/mặt đường; thêm bối cảnh Town03 khác thay vì lặp cùng góc phố.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Chập tối, bus to (687×271 px), person chính phía đuôi bên trái (x~255) toàn thân. Bên trái mép ảnh có 1 xe bị cắt khung (chỉ lộ một phần), là 'xe khác' hiếm hoi nhưng không thấy toàn thân. Không mưa, mặt đường khô, nền tối mờ sương. So S-01: bus ngang + person đúng, xe khác có nhưng bị cắt mép nên chưa đạt ý 'xe phía trước thấy rõ'; mưa và người khuất sau bus vẫn thiếu. Chỗ không thật: xe mép trái như lơ lửng, kính bus đen, người không bóng.
- Nhận xét nhãn: bus#1 [161,60,687,271] vis=0.985, person#3 [255,206,54,154] vis=1.00 và car#4 [49,234,129,77] vis=0.58/6502 px đều bám đúng phần thấy — car bị cắt mép và vis 0.58 nên giữ khi train cần bật occluded, hoặc tách mẫu riêng. car#2 [307,294,6,2] vis=0.001/9 px chỉ là chấm dưới gầm bus, phải lọc tuyệt đối. Không có vật thấy rõ mà thiếu nhãn.
- Cần cải thiện kịch bản: Đưa xe mép trái vào khung hình toàn thân thay vì cắt nửa; cấm spawn sau bus gây chấm 6×2 px; tăng mưa 42→60 và đặt xe trước ego 15 m thấy toàn thân.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Chập tối, bus 552×249 px, person chính bên phải (x~574) toàn thân. Bus bị che nhiều hơn trung bình lô (visibility thấp thứ hai) nên viền/mặt bus có đoạn khuyết do cây/công trình che. Không mưa, sương mỏng, mặt đường khô, không xe khác, không người phụ. So S-01: bus ngang + person đúng, nhưng che khuất ở đây là do cây/công trình chứ không phải người khuất sau bus như mục tiêu hiếm. Chỗ không thật: kính đen, mặt đường trơn, bóng yếu.
- Nhận xét nhãn: bus#1 [230,74,552,249] vis=0.862 px=108245, person#3 [574,208,44,137] vis=1.00 px=3063 ôm sát phần thấy; mask bus khuyết đúng chỗ bị che là đúng, nên giữ để học occlusion nhẹ và bật occluded cho bus. 19/21 object null đúng.
- Cần cải thiện kịch bản: Giữ ca che bus này làm mẫu occlusion nhưng thêm ca che đúng mục tiêu — person ló nửa thân sau bus (vis ~0.3–0.6); tránh cây/công trình che bus 14% hình nếu muốn bus sạch; tăng mưa cho thấy vệt trên kính.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Chập tối, bus to 683×282 px ở trung tâm, person chính giữa ảnh (x~485) toàn thân, cao 153 px. Tổng object ít nhất lô (3), đường trống hoàn toàn, nền xa mờ sương. Không mưa, mặt đường khô. So S-01: bố cục chuẩn 'bus chắn ngang + người băng qua', nhưng xe trước/xe tự do, người khuất và mưa đều không có. Chỗ không thật: bus áp khung, kính đen, người/bus không đổ bóng, mặt đường nhẵn như game.
- Nhận xét nhãn: bus#1 [159,51,683,282] vis=0.984 px=151530 và person#3 [485,206,49,153] vis=1.00 px=3693 sát chặt, giữ. Chỉ 1 null, không object nhỏ/visibility thấp, không thiếu nhãn — frame sạch làm mẫu chuẩn.
- Cần cải thiện kịch bản: Thêm 1 xe trước ego và 1 person sau bus cho frame kiểu sạch này; tăng mưa 42→60/wet-road; nếu giữ frame sạch thì ghi rõ là baseline, đừng để cả lô lặp lại 1 bố cục.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Chập tối, bus 628×274 px, person chính bên trái-trung (x~304) toàn thân. Bus bị che nặng nhất lô: visibility chỉ 0.66 (thấp nhất 30 ảnh), 34% diện tích bus bị cây/công trình che nên thân xe bị cắt lớn. Không mưa, mặt đường khô, sương mỏng, không xe khác, không người phụ. So S-01: đây là ca che khuất thật nhưng che bus (không phải che person như mục tiêu), đồng thời che quá nhiều làm mất viền xe. Chỗ không thật: tán cây/công trình cắt thẳng thân bus, kính đen, bóng yếu.
- Nhận xét nhãn: bus#1 [109,59,628,274] vis=0.66 px=89018 và person#3 [304,207,53,150] vis=1.00 px=3769 bám đúng phần thấy; mask bus khuyết 34% đúng chỗ bị che nên giữ để học occlusion nặng và bắt buộc bật occluded, nhưng khi train nên tách riêng khỏi mẫu bus sạch. Chỉ 1 null, không thiếu nhãn.
- Cần cải thiện kịch bản: Giới hạn che bus ≤15% (dời cây/công trình khỏi trục xe) để còn học được viền bus; thay vào đó tạo che person sau bus vis 0.3–0.6; tăng mưa 42→60 nếu muốn thêm yếu tố khó ngoài che khuất.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Chập tối, bus 547×248 px ở trung tâm, person chính bên phải (x~538) toàn thân. Dưới gầm bus lộ vệt ngang và bên phải xa có vật nhỏ lấp ló sau bus. Không mưa, mặt đường khô, sương mỏng, không xe thấy toàn thân, không người phụ sau bus. So S-01: bus ngang + person đúng, xe khác chỉ còn vệt/chấm nên chưa đạt ý xe trước/xe tự do; người khuất sau bus và mưa vẫn thiếu. Chỗ không thật: kính bus đen, vệt dưới gầm như bóng đổ, người không bóng.
- Nhận xét nhãn: bus#1 [145,69,547,248] vis=0.987 px=101866 và person#3 [538,211,33,117] vis=1.00 px=2154 bám sát, giữ. Hai car phải lọc: car#2 [294,283,3,3] vis=0.002/7 px (chấm 3×3) và car#6 [664,235,57,36] vis=0.457/1334 px (chỉ góc xe sau bus) — lọc vis<0.5, nếu giữ sẽ dạy model nhận xe từ vài px. Không thiếu nhãn vật thấy rõ.
- Cần cải thiện kịch bản: Cấm spawn xe sau bus gây chấm/vệt; đặt xe trước ego 15 m thấy toàn thân; thêm person ló nửa thân sau bus vis 0.3–0.6; tăng mưa 42→60/wet-road cho thấy vệt mưa.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Chập tối, bus 654×279 px chạm nóc khung hình (y=52), person chính giữa (x~482) toàn thân. Bên trái xa có xe/mảng tối lấp ló, nhưng không thấy toàn thân. Không mưa, mặt đường khô, nền mờ sương, không người phụ. So S-01: bus ngang + person đúng, nhưng bus áp khung cho thấy khoảng cách <10 m, xe khác không đạt mức thấy rõ, mưa không hiển thị. Chỗ không thật: bus dán vào camera, kính đen, bóng đổ yếu, xe trái xa bẹt.
- Nhận xét nhãn: bus#1 [211,52,654,279] vis=0.987 px=141476 và person#3 [482,209,48,146] vis=1.00 px=3364 sát chặt, giữ. car#4 [113,230,9,4] vis=1.00 nhưng chỉ 27 px, bbox 9×4 — đúng pixel nhưng quá nhỏ, phải lọc theo diện tích (<100 px) dù visibility=1.0, vì vis chỉ đo tỉ lệ thấy không đo độ lớn. Không thiếu nhãn vật rõ.
- Cần cải thiện kịch bản: Neo bus 10–14 m bằng waypoint; lọc object diện tích<500 px khỏi train bất kể vis; đặt xe trước ego toàn thân 15 m; tăng mưa 42→60 cho thấy vệt trên kính/mặt đường.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Chập tối, bus 492×243 px nằm lệch phải khung hình (x=342–834), person chính giữa-trái của bus (x~383) toàn thân, hẹp ngang 29 px vì nhìn nghiêng. Bus bị che đáng kể (vis thấp thứ ba của lô) do cây/công trình che một phần thân. Không mưa, sương mỏng, mặt đường khô, không xe khác, không người phụ. So S-01: bus ngang + person đúng, nhưng che bus do cảnh vật chứ không phải người khuất sau bus; mưa/mật độ vẫn thiếu. Chỗ không thật: tán cây cắt thân bus, kính đen, person mỏng như cắt giấy.
- Nhận xét nhãn: bus#1 [342,78,492,243] vis=0.797 px=93615 và person#3 [383,209,29,131] vis=1.00 px=2601 ôm sát phần thấy; mask bus khuyết đúng chỗ bị che nên giữ học occlusion, bật occluded cho bus, tách khỏi mẫu bus sạch khi train. Person hẹp nhưng cao 131 px nên giữ. 12/14 object null đúng.
- Cần cải thiện kịch bản: Giới hạn che bus ≤15% bằng cách dời cây/công trình khỏi trục xe; thay vào đó tạo person ló nửa thân sau bus vis 0.3–0.6; tăng mưa 42→60/wet-road; giữ đa dạng hướng đi nghiêng của person.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Chập tối, bus 670×274 px trung tâm, person chính bên phải (x~665) toàn thân. Hiếm hoi có người thứ hai ở mép phải rất xa (x~904, 40×92 px, 2046 px) — có thể là người trên vỉa hè xa, là mẫu person xa/mép quý. Không mưa, sương mỏng, mặt đường khô, không xe khác. So S-01: bus+person chính chuẩn, người phụ ở mép xa nhưng không phải người khuất sau bus như kịch bản; mưa vẫn không thấy. Chỗ không thật: người xa không bóng, kính bus đen, chữ CARLA lộ.
- Nhận xét nhãn: bus#1 [97,61,670,274] vis=0.980 px=145724, person#3 [665,206,53,152] vis=1.00 px=4030 và person#29 [904,207,40,92] vis=0.999 px=2046 đều sát vật, giữ cả hai — person xa 40×92 px trên ngưỡng 20×20, là mẫu xa tốt. 35/38 object null đúng. Không object cần lọc, không thiếu nhãn.
- Cần cải thiện kịch bản: Thêm người phụ đúng sau bus ló nửa thân vis 0.3–0.6 thay vì chỉ người xa vỉa hè; giảm sương 12→5–8 cho người xa rõ; tăng mưa 42→60 nếu muốn thấy vệt mưa; giữ mẫu person xa này khi train.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Chập tối, bus 598×245 px trung tâm, person chính giữa (x~404) toàn thân. Nền phố/đèn xa mờ sương, không mưa, mặt đường khô, không xe khác, không người phụ. So S-01: bố cục bus Fuso ngang + người băng qua chuẩn 10–12 m, camera khớp; nhưng xe trước/xe tự do, người khuất sau bus và mưa 42 đều không có trong frame. Chỗ không thật: kính bus đen đặc, mặt đường nhẵn không vệt nước, người đi dáng cứng không đổ bóng.
- Nhận xét nhãn: bus#1 [227,75,598,245] vis=0.982 px=116387 và person#3 [404,209,40,131] vis=1.00 px=2716 sát chặt, giữ. 10/12 object null đúng, không object nhỏ/visibility thấp, không có vật thấy mà thiếu nhãn — frame sạch làm mẫu chuẩn.
- Cần cải thiện kịch bản: Thêm xe trước ego toàn thân và person sau bus ở một phần frame; tăng mưa 42→60/wet-road để frame sạch này có vệt mưa; thêm bối cảnh Town03 khác thay vì lặp cùng ngã tư.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Chập tối, bus 539×226 px (nhỏ thứ hai nhóm) ở phía trên-trung, person chính bên phải (x~599) toàn thân. Dưới gầm bus lộ vệt ngang của xe khác. Không mưa, sương mỏng, mặt đường khô, không người phụ sau bus. So S-01: bus ngang + person đúng nhưng khoảng cách lớn, 'xe phía trước' chỉ còn vệt dưới gầm, mưa không hiển thị, mật độ hiển thị chỉ 2 vật rõ. Chỗ không thật: kính bus đen, vệt xe như bóng đổ, người không bóng.
- Nhận xét nhãn: bus#1 [275,89,539,226] vis=0.985 px=93771 và person#3 [599,211,38,117] vis=1.00 px=2247 sát chặt, giữ. car#2 [295,278,81,11] vis=0.094/428 px, cao chỉ 11 px là vệt dưới gầm, nên lọc vis<0.3. 34/37 object null đúng, không thiếu nhãn vật rõ.
- Cần cải thiện kịch bản: Cấm spawn sau bus; đặt xe trước ego 15 m thấy toàn thân; thêm person ló nửa thân sau bus vis 0.3–0.6; tăng mưa 42→60/wet-road cho thấy vệt mưa trên kính thay vì mưa vô hình.

## Tổng kết cả lô

Số liệu từ `labels_carla/objects.json` cho 30 ảnh: 76 object thấy được — 30 bus (mỗi ảnh đúng 1 bus), 32 person (30 person chính `person#3` luôn visibility 0.999–1.00 + 2 person phụ ở `8a6f0943#7` và `e04b23dc#29`), 14 car. Trong 14 car thì 9 car có visibility <0.5 (thấp nhất `a3cc7d29#2` vis=0.001/9 px, `cac46a37#2` vis=0.002/7 px, `2b359456#4` vis=0.012/55 px) chỉ là vệt dưới gầm bus/đầu xe sau bus, cộng `d5f2d73a#4` vis=1.0 nhưng chỉ 27 px (9×4). Nhãn bus/person chính thì tốt: box và mask bám sát phần nhìn thấy, không thấy vật rõ nào bị thiếu nhãn ở 3 lớp `person/car/bus` (người trong bus qua kính không nhãn nhưng không thuộc 3 lớp).

- 3 vấn đề lặp lại nhiều nhất:
  1. **Mưa 42 không hiển thị ở bất kỳ ảnh nào.** Cả 30 ảnh đều là chập tối khô ráo: không hạt/vệt mưa, mặt đường không vệt nước hay phản chiếu rõ, dù sương/halo quanh đèn còn trông dày hơn sương 12. So với S-01 (đêm mưa, mây 66, sương 12) thì thời tiết thực tế là 'đêm khô', không phải 'đêm mưa'.
  2. **Mật độ hiển thị gần như 0 dù kịch bản ghi tối đa 40 xe/20 người.** Mỗi ảnh chỉ thấy 2–4 object; `objects.json` có 3–43 object/ảnh nhưng phần lớn là `bbox=null, vis=0` (spawn ngoài FOV), nên xe/person 'tối đa' không đóng góp gì cho ảnh. 'Xe phía trước/xe tự do' hoặc là không có, hoặc chỉ còn vệt dưới gầm bus (9/14 car vis<0.5), hoặc xe xa/cắt mép (`1ec8b76a#16`, `6b3f55f3#14`, `3c3a5540#12`, `a3cc7d29#4`) — không có xe con thấy toàn thân ở phía trước ego.
  3. **Thiếu đa dạng và khoảng cách không ổn định.** Person chính cả 30 ảnh là cùng 1 model/quần áo be, cùng hướng đi ngang (chỉ khác vị trí đầu/giữa/đuôi bus, có 2 ảnh nhìn nghiêng 27–29 px); bus là cùng 1 Mitsubishi Fuso trắng/xanh chữ CARLA (đúng kịch bản), nhưng kích thước dao động lớn (rộng 492–726 px, cao 216–316 px — vài ảnh như `2b359456`, `96ed17c4`, `8ebd5b5d`, `6274601d` bus áp khung, cảm nhận <10 m thay vì 10–12 m). Bus còn bị cây/công trình che ở nhiều ảnh (`ba18d40f` vis=0.66 thấp nhất, `dc597ecd` 0.797, `aa16401a` 0.862, `097fbf54` 0.938 — tán cây đè nóc/thân xe). Nền Town03 có thay đổi (nhà, tường, vỉa hè) nhưng bố cục vẫn là 1 ngã tư lặp lại.

- Tình huống còn thiếu:
  - **Ca hiếm mục tiêu của S-01: người khuất sau xe buýt.** Cả 30 person chính đều vis~1.00 (toàn thân, không bị che); 2 person phụ duy nhất (`8a6f0943`, `e04b23dc`) là người xa ở vỉa hè/mép phải, không phải người ló nửa thân sau bus. Tức là lô ảnh chưa hề có mẫu `person` bị bus che (vis 0.3–0.6) để học.
  - Xe con phía trước ego thấy toàn thân (12–18 m) và xe tự do ở khoảng 20–30 m có đèn pha/đèn hậu bật cho chập tối — hiện chỉ có xe xa cuối khung hình hoặc vệt gầm.
  - Mưa nhìn thấy được: hạt/vệt mưa trên kính và mặt đường ướt có phản chiếu đèn; sương/mù xa bạc trắng đang che cả xe xa.
  - Đa dạng người: 3–4 model, quần áo, hướng đi (ngang/nghiêng đã có 2 ảnh), trẻ em/người già, người đi theo nhóm; đa dạng khoảng cách bus 10–14 m theo waypoint.
  - Che khuất đúng chỗ: hiện che bus do cây/công trình (tới 34% diện tích) thay vì che person — cần giới hạn che bus ≤15% và chuyển che sang person sau bus.

- Đề xuất kịch bản cho lần chạy sau:
  1. **Thời tiết:** mưa 42→60–70, bật wet-road/reflection rõ cho mặt đường ướt; sương 12→5–8 và mây 66 giữ nguyên cho chập tối. Kiểm tra preset CARLA có thực sự sinh hạt mưa và vệt nước, đừng để mưa chỉ nằm trong tham số.
  2. **Spawn quanh ego:** bỏ spawn toàn bản đồ 40 xe/20 người; spawn trong bán kính 30 m quanh ego đủ 5–10 xe và 6–10 người, trong đó cố định 1 xe con toàn thân phía trước ego 12–18 m (làn kế bên, không sau bus) và 1 xe tự do 20–30 m. Cấm spawn trong hành lang sau bus để hết vệt gầm (9 car vis<0.5 ở lô này).
  3. **Người sau bus:** thêm person phụ ở ~30% frame đi sau bus, ló nửa thân (vis 0.3–0.6), giữ nguyên person chính vis~1.0 ở các frame còn lại; đổi 3–4 model/quần áo/quỹ đạo cho person chính.
  4. **Bus và camera:** neo khoảng cách bus 10–14 m bằng waypoint dừng, kiểm tra lại pitch −5°/cao 1,6 m (ảnh `8ebd5b5d` bus cao 298 px trông như pitch 0°); dời cây/công trình khỏi trục xe để bus vis≥0.85, giới hạn che bus ≤15%.
  5. **Lọc nhãn khi train:** loại object `visibility<0.3` hoặc diện tích<500 px (hoặc cao<20 px) bất kể vis — áp dụng cho 9 car vệt gầm và `d5f2d73a#4` (9×4 px, vis=1.0); giữ và bật `occluded` cho bus bị cây che (`ba18d40f`, `dc597ecd`, `aa16401a`, `097fbf54`) và car cắt mép (`3c3a5540#12`, `a3cc7d29#4`); giữ các person xa/mép (`8a6f0943#7`, `e04b23dc#29`) và person nhìn nghiêng (`9aa52ae6#3` 27 px, `dc597ecd#3` 29 px) vì trên ngưỡng 20×20 và bám sát.
  6. **Đa dạng bối cảnh:** thêm 2–3 khu vực Town03 khác và 2–3 góc camera vẫn trong chuẩn 960×540, FOV 90°, thay vì lặp cùng 1 ngã tư; bật đèn pha/đèn hậu cho chập tối để xe xa không như đồ chơi.
