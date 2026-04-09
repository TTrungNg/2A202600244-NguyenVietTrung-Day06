# Individual reflection — Nguyễn Việt Trung (2A202600244)

## 1. Role

Tham gia brainstorm workflow + xây dựng UI prototype + code UI.

## 2. Đóng góp cụ thể

- Brainstorm cùng nhóm để xác định 3 nhánh workflow chính: tư vấn thông tin, hỗ trợ đặt lịch, tư vấn quy trình — bao gồm các vòng lặp satisfaction và correction loop
- Xây dựng UI prototype tương tác mô phỏng đầy đủ 4 paths (Happy / Low-confidence / Failure / Correction) và flow đặt lịch với address correction loop
- Code UI từ HTML/CSS/JS thuần, xuất thành file standalone chạy được trực tiếp trên trình duyệt không cần server
- Phụ trách phần ROI 3 kịch bản trong SPEC, ước tính cost-benefit và xác định kill criteria cho dự án

## 3. SPEC mạnh/yếu

- **Mạnh nhất:** Phần ROI có kill criteria rõ ràng — "dừng dự án nếu bệnh nhân đánh giá tiêu cực > 40%" là một ngưỡng cụ thể, đo được, giúp team không bị sunk-cost fallacy. Nhiều hackathon project thiếu tiêu chí dừng rõ ràng, dẫn đến tiếp tục dù product không hoạt động.
- **Yếu nhất:** Ba kịch bản ROI thực ra chỉ thay đổi số lượng user (100 / 500 / toàn bộ Vinmec), nhưng assumption nền gần như giống nhau. Đây là điểm yếu vì conservative và optimistic nên khác nhau về *tính chất*, không chỉ về *quy mô*. Cụ thể hơn: conservative nên giả định chỉ triển khai tại 1 chi nhánh với user ít kinh nghiệm digital, còn optimistic nên giả định tích hợp đầy đủ vào app Vinmec kèm onboarding campaign. Như vậy các kịch bản mới thực sự kiểm tra các rủi ro khác nhau.

## 4. Đóng góp khác

- Tham gia review và góp ý cho các phần SPEC của các thành viên khác, đặc biệt là phần failure modes và eval metrics để đảm bảo nhất quán với UI flow đã xây dựng
- Xuất prototype thành file HTML để nhóm có thể demo offline và nộp bài không phụ thuộc internet

## 5. Điều học được

Trước hackathon nghĩ ROI chỉ là bài toán tài chính đơn giản: ước số user, tính cost, tính benefit. Sau khi làm SPEC mới hiểu: ROI thực sự là công cụ để *kiểm tra assumption*, không phải để *chứng minh project tốt*. Ba kịch bản nên đặt câu hỏi "assumption nào có thể sai và nếu sai thì tệ đến đâu?" — không phải chỉ "nếu dùng nhiều hơn thì lợi hơn bao nhiêu?". Kill criteria cũng là phần của ROI: nếu không có ngưỡng dừng rõ ràng, team sẽ tiếp tục tối ưu một product mà user thực sự không muốn dùng.

## 6. Nếu làm lại

Sẽ xây dựng UI prototype sớm hơn từ ngày đầu song song với SPEC, thay vì chờ SPEC hoàn thiện mới bắt đầu code. Prototype sớm giúp phát hiện ngay các điểm mâu thuẫn trong workflow — ví dụ khi code phần address correction loop mới nhận ra SPEC chưa mô tả rõ trường hợp user từ chối địa chỉ gợi ý nhiều lần liên tiếp. Nếu prototype có sớm hơn, nhóm có thêm 1-2 vòng iterate để hoàn thiện các edge case trong flow.

## 7. AI giúp gì / AI sai gì

- **Giúp:** Dùng Claude để brainstorm các nhánh workflow và xác định edge case trong booking flow — đặc biệt gợi ý thêm vòng lặp "AI đọc sai địa chỉ → user sửa → fetch lại" mà nhóm chưa nghĩ đến. Dùng Claude để gen và iterate code UI prototype nhanh, giúp rút ngắn đáng kể thời gian từ wireframe đến interactive demo.
- **Sai/mislead:** Khi hỏi về ROI, Claude đề xuất thêm kịch bản thứ tư "pessimistic" với nhiều biến số phức tạp — nghe có vẻ rigorous nhưng thực tế sẽ làm phần SPEC quá dài và khó trình bày trong thời gian hackathon. Cũng gợi ý tích hợp thêm payment flow vào booking — đúng về mặt product nhưng hoàn toàn ngoài scope demo. Bài học: AI không có context về giới hạn thời gian và mục tiêu của hackathon, nên cần filter output của AI theo scope thực tế trước khi áp dụng.
