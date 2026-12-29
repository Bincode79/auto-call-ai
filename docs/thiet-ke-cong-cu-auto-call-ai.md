# Thiết kế công cụ Auto Call AI tư vấn khách hàng

## 1. Mục tiêu
Xây dựng công cụ gọi điện bằng AI cho SEN VÀNG Travel, Thiên Lộc Travel và tư vấn thẻ tín dụng:
- AI nghe cuộc gọi vào qua SIM.
- AI gọi ra cho khách đã để lại số/yêu cầu tư vấn.
- Thu thập nhu cầu, phân loại khách, hẹn nhân viên xử lý.
- Chuyển cuộc gọi cho nhân viên khi khách yêu cầu hoặc tình huống vượt quyền.
- Lưu ghi âm, transcript, tóm tắt và kết quả sau mỗi cuộc gọi.

Không dùng để gọi spam, giả danh ngân hàng/hãng bay/VNPay, hứa duyệt thẻ, bịa giá vé, giữ chỗ hoặc yêu cầu OTP/mật khẩu/số thẻ đầy đủ.

## 2. Kiến trúc tổng thể

Khách hàng
  <-> SIM trong Android gateway / gateway LTE
  <-> FreePBX/Asterisk trên VPS
  <-> AI Voice Cloud (nghe + đọc tiếng Việt)
  <-> API Muse Spark (bộ não hội thoại)
  <-> Hệ thống quản lý Auto Call
        - Danh sách khách
        - Chiến dịch gọi
        - Kịch bản AI
        - Hàng đợi cuộc gọi
        - Ghi âm/transcript/tóm tắt
        - Báo cáo
  <-> Nhân viên qua softphone/web

### Thành phần
1. Android gateway: mỗi máy + 1 SIM = 1 kênh gọi đồng thời.
2. FreePBX/Asterisk: định tuyến, máy nhánh, ghi âm, chuyển nhân viên, giới hạn gọi.
3. AI Voice Cloud: nhận dạng giọng nói, đọc tiếng Việt, xử lý ngắt lời.
4. API Muse Spark: hiểu hội thoại, hỏi theo kịch bản, gọi công cụ nội bộ.
5. Web quản trị: chiến dịch, khách hàng, kịch bản, lịch gọi, báo cáo.
6. Cơ sở dữ liệu: PostgreSQL.
7. Hàng đợi: Redis + worker lập lịch gọi.
8. Lưu trữ ghi âm: object storage hoặc thư mục VPS có sao lưu.
9. Điều khiển từ xa: Tailscale/WireGuard + RustDesk.

## 3. Chức năng chính

### 3.1 Quản lý khách hàng
- Nhập Excel/CSV: họ tên, số điện thoại, nguồn khách, nhu cầu, trạng thái đồng ý liên hệ.
- Chuẩn hóa số điện thoại, loại trùng, kiểm tra định dạng.
- Gắn thẻ: vé máy bay, thẻ tín dụng, khách cũ, khách nóng, không gọi lại.
- Lịch sử cuộc gọi, ghi chú, nhân viên phụ trách.
- Danh sách không gọi lại (DNC) dùng chung mọi chiến dịch.

### 3.2 Chiến dịch gọi ra
- Chọn danh sách khách, kịch bản, SIM gọi, giờ bắt đầu/kết thúc.
- Giới hạn: số cuộc gọi đồng thời, số lần gọi lại, khoảng cách giữa hai lần gọi.
- Chỉ gọi trong khung giờ cho phép, tránh giờ nghỉ.
- Tự dừng khi SIM lỗi, tỷ lệ nghe máy thấp bất thường hoặc khách phản ứng tiêu cực tăng.
- Ưu tiên khách nóng và khách vừa để lại yêu cầu.

### 3.3 AI nghe cuộc gọi vào
- Chào theo thương hiệu số SIM: SEN VÀNG, Thiên Lộc hoặc tư vấn thẻ.
- Thông báo trợ lý AI và cuộc gọi có thể được ghi âm.
- Hỏi nhu cầu, thu thông tin, xác nhận lại trước khi kết thúc.
- Chuyển nhân viên khi khách yêu cầu, khiếu nại, tranh chấp, thanh toán hoặc AI không chắc chắn.

### 3.4 Kịch bản vé máy bay
Thu thập:
- Điểm đi, điểm đến
- Ngày đi, ngày về
- Số người lớn/trẻ em/em bé
- Hành lý ký gửi
- Khung giờ mong muốn
- Số điện thoại/Zalo nhận báo giá

Quy tắc:
- AI không tự bịa giá/chuyến/chỗ.
- Chỉ báo giá khi hệ thống tra cứu thật và có dữ liệu còn hiệu lực.
- Nếu chưa nối tra cứu giá, hẹn nhân viên kiểm tra và gửi báo giá.
- Không hứa giữ chỗ/đặt vé/thanh toán.

### 3.5 Kịch bản thẻ tín dụng
Thu thập:
- Nhu cầu mở thẻ
- Hình thức thu nhập: lương chuyển khoản, kinh doanh, tự do
- Khu vực sinh sống/làm việc
- Giấy tờ cơ bản đang có
- Thời gian thuận tiện để nhân viên gọi lại

Quy tắc:
- Không hỏi OTP, mật khẩu, số thẻ đầy đủ, CVV, mã PIN.
- Không hứa duyệt thẻ, hạn mức hoặc thời gian trả kết quả.
- Nói rõ ngân hàng xét duyệt và trả kết quả trực tiếp.

### 3.6 Chuyển nhân viên
- Khách nói “gặp nhân viên”, “gặp người thật”, khiếu nại hoặc bức xúc: chuyển ngay.
- AI tóm tắt nhanh cho nhân viên: tên, nhu cầu, thông tin đã thu, điểm cần xử lý.
- Nếu nhân viên bận: hẹn gọi lại và tạo việc cần làm.

### 3.7 Sau cuộc gọi
- Lưu ghi âm, transcript, thời lượng, SIM sử dụng, chi phí AI/cước.
- AI tóm tắt 3-5 dòng.
- Phân loại kết quả: quan tâm, cần báo giá, hẹn gọi lại, không nhu cầu, sai số, không nghe máy, từ chối liên hệ.
- Tạo việc cho nhân viên và thời hạn xử lý.
- Đồng bộ khách nóng sang Zalo/CRM nếu được cấp quyền.

## 4. Màn hình quản trị
1. Tổng quan: cuộc gọi hôm nay, nghe máy, khách quan tâm, hẹn gọi lại, chi phí.
2. Khách hàng: tìm kiếm, lọc, nhập file, trạng thái đồng ý, DNC.
3. Chiến dịch: tạo, chạy, tạm dừng, kết quả theo từng khách.
4. Kịch bản AI: lời chào, câu hỏi, quy tắc cấm, điều kiện chuyển nhân viên.
5. SIM/kênh gọi: trạng thái Android, sóng, pin, SIM, cuộc gọi đang diễn ra.
6. Cuộc gọi: ghi âm, transcript, tóm tắt, kết quả, nhân viên phụ trách.
7. Việc cần làm: khách nóng, hẹn gọi lại, báo giá chờ gửi.
8. Báo cáo: hiệu quả theo chiến dịch, SIM, kịch bản, nhân viên.
9. Cài đặt: giờ gọi, giới hạn gọi lại, API, phân quyền, thời gian lưu ghi âm.

## 5. Dữ liệu cốt lõi
- customers: khách hàng, nguồn, đồng ý liên hệ, DNC.
- campaigns: chiến dịch, kịch bản, lịch, giới hạn.
- campaign_contacts: khách trong chiến dịch, trạng thái, số lần thử.
- calls: hướng gọi, SIM, thời gian, thời lượng, kết quả, chi phí.
- transcripts: nội dung hội thoại theo lượt nói.
- recordings: đường dẫn ghi âm, thời hạn lưu.
- tasks: việc nhân viên cần xử lý.
- sim_channels: Android gateway, SIM, nhà mạng, trạng thái.
- scripts: phiên bản kịch bản AI.
- audit_logs: ai thay đổi dữ liệu/cấu hình.

## 6. An toàn và tuân thủ
- Chỉ gọi khách đã để lại số, yêu cầu tư vấn/gọi lại hoặc có quan hệ giao dịch và chưa từ chối.
- AI giới thiệu rõ là trợ lý AI, nêu mục đích và xin phép tiếp tục.
- Khách từ chối: kết thúc lịch sự, đưa vào DNC.
- Giới hạn tốc độ gọi theo SIM để giảm nguy cơ khóa số.
- Không gọi số khẩn cấp, số cước cao, quốc tế nếu không được cấu hình riêng.
- Mã hóa API key, phân quyền quản trị/nhân viên, nhật ký truy cập ghi âm.
- Đặt thời hạn lưu ghi âm/transcript và quy trình xóa theo yêu cầu khách.
- Sao lưu cơ sở dữ liệu hằng ngày.

## 7. Chi phí vận hành tham khảo
- VPS tổng đài + web quản trị.
- AI voice cloud theo phút.
- API Muse theo token.
- SIM/gói cước gọi.
- Android gateway có sẵn hoặc gateway LTE chuyên dụng khi mở rộng.
- Ước tính AI cho cuộc 3 phút: khoảng 6.000-10.500đ, chưa gồm VPS/SIM/cước.

## 8. Lộ trình triển khai
### Giai đoạn 1: Thử nghiệm 1 SIM
- 1 Android + 1 SIM + FreePBX + AI cloud + API Muse.
- AI nghe vào và gọi ra danh sách nội bộ/khách đã đồng ý.
- Kiểm thử 10 kịch bản: vé, thẻ, ngắt lời, số sai, từ chối, khiếu nại, chuyển nhân viên.
- Đo độ trễ, độ chính xác tiếng Việt, tỷ lệ thu đủ thông tin.

### Giai đoạn 2: Vận hành nhỏ
- Web quản trị khách/chiến dịch/báo cáo.
- 2-3 SIM, phân bổ theo nhà mạng/thương hiệu.
- Nhân viên nhận khách nóng và việc cần làm.

### Giai đoạn 3: Mở rộng
- Gateway LTE chuyên dụng hoặc SIP trunk nhà mạng.
- Nối CRM/Zalo OA/tra cứu giá vé thật.
- Tối ưu kịch bản theo tỷ lệ chuyển đổi.

## 9. Tiêu chí nghiệm thu bản thử
- Gọi vào nghe rõ, AI trả lời tự nhiên, không nói chồng quá mức.
- Thu đúng chặng/ngày/số khách/SĐT trong đa số cuộc thử.
- Chuyển nhân viên thành công.
- Ghi âm, transcript, tóm tắt và kết quả lưu đúng.
- Khách từ chối được đưa vào DNC.
- Không tự bịa giá, hứa duyệt thẻ hoặc hỏi thông tin nhạy cảm.

## 10. Thông tin cần để bắt đầu
- Model Android thừa và phiên bản Android.
- Số SIM dự kiến và nhà mạng.
- VPS có sẵn hay thuê mới.
- Tài khoản AI voice cloud và API Muse.
- Kịch bản ưu tiên: vé máy bay, thẻ tín dụng hay cả hai.
- Danh sách khách mẫu đã đồng ý liên hệ để kiểm thử.

## 11. Điện thoại + SIM vật lý thay thiết bị tổng đài (Aloo chốt 29/12/2026)
- Không mua gateway LTE, không dùng điện thoại bàn/tổng đài vật lý.
- Mỗi điện thoại Android gắn 1 SIM vật lý là 1 kênh gọi độc lập.
- Nhiều điện thoại chạy song song để tăng số cuộc gọi đồng thời và chia theo nhà mạng/thương hiệu.
- Điện thoại kết nối Internet/VPN tới hệ thống quản trị và AI cloud; web quản trị điều phối chiến dịch, lịch gọi, kịch bản, ghi âm, transcript và báo cáo.
- Nhân viên nhận chuyển máy qua app softphone/web hoặc số điện thoại được cấu hình.
- Yêu cầu máy: Android tương thích gateway/app gọi, sóng ổn định, cắm điện liên tục, tắt tối ưu pin cho app, khóa cập nhật tự động gây gián đoạn, có điều khiển từ xa.
- Rủi ro: Android giới hạn truy cập âm thanh cuộc gọi tùy hãng/ROM/phiên bản; phải kiểm thử từng model trước khi triển khai hàng loạt. Máy không tương thích chỉ dùng làm máy nhánh, không làm kênh SIM.
- Kiến trúc ưu tiên vẫn giữ FreePBX/Asterisk trên VPS làm phần mềm định tuyến để chuyển nhân viên, ghi âm và quản lý nhiều SIM ổn định; điện thoại + SIM thay phần cứng tổng đài/gateway, không thay toàn bộ phần mềm điều phối.
- Phương án bỏ FreePBX: app Android tự gọi và nối thẳng AI cloud. Đơn giản hơn cho 1 máy thử nghiệm nhưng khó chuyển nhân viên, đồng bộ ghi âm, quản lý nhiều máy và phụ thuộc mạnh vào quyền âm thanh của từng ROM.
