# Kế hoạch tổng đài SIM bằng mã nguồn mở

## Mục tiêu thử nghiệm
- 1 SIM trong điện thoại Android thừa làm gateway.
- 1 cuộc gọi đồng thời.
- Tổng đài FreePBX/Asterisk trên VPS.
- Nhân viên nghe bằng softphone trên iPhone/Android/máy tính.
- IVR: phím 1 vé máy bay, phím 2 thẻ tín dụng, phím 3 hỗ trợ thanh toán.
- Ghi âm, lịch sử cuộc gọi, gọi lại từ số SIM.

## Kiến trúc
Khách hàng -> SIM -> Android gateway -> Internet/VPN/TLS -> FreePBX/Asterisk trên VPS -> máy nhánh nhân viên

## Phần mềm mã nguồn mở
- FreePBX + Asterisk: tổng đài, máy nhánh, IVR, hàng chờ, ghi âm.
- Android Voice SIP Agent hoặc gsm2sip: cầu nối SIM Android với SIP/FreePBX. Phải kiểm tra tương thích theo model máy và phiên bản Android trước khi cài.
- Linphone/Zoiper: softphone cho nhân viên.
- WireGuard: VPN giữa Android gateway, nhân viên và VPS nếu cần.
- Fail2ban + firewall: chống quét SIP và gọi lậu.

## Cấu hình máy nhánh đề xuất
- 101: Aloo
- 102: Tư vấn vé máy bay
- 103: Tư vấn thẻ tín dụng
- 104: Hỗ trợ thanh toán
- 900: Nhóm đổ chuông tất cả

## Luồng gọi vào
1. Phát lời chào.
2. Phím 1: nhóm vé máy bay.
3. Phím 2: nhóm thẻ tín dụng.
4. Phím 3: nhóm hỗ trợ thanh toán.
5. Không bấm phím: đổ chuông nhóm 900.
6. Không ai nghe sau thời gian chờ: phát thông báo bận, lưu cuộc gọi nhỡ.

## Bảo mật bắt buộc
- Không mở trang quản trị FreePBX công khai; chỉ vào qua VPN hoặc IP được phép.
- Mật khẩu SIP dài, riêng từng máy nhánh.
- Chặn gọi quốc tế và số cước cao nếu không cần.
- Giới hạn số cuộc gọi đồng thời của trunk SIM = 1.
- Bật TLS/SRTP nếu gateway và softphone hỗ trợ ổn định; nếu không, dùng WireGuard.
- Sao lưu cấu hình và ghi âm; đặt thời hạn lưu ghi âm rõ ràng.
- Chỉ dùng SIM chính chủ và gọi khách có nhu cầu/đồng ý liên hệ; không gọi spam/robocall.

## Kiểm thử trước khi dùng thật
1. Gọi vào SIM, nghe đúng lời chào.
2. Bấm phím 1/2/3, đổ đúng máy nhánh.
3. Âm thanh hai chiều rõ, không vọng, không mất tiếng.
4. Gọi ra từ máy nhánh, hiện đúng số SIM.
5. Chuyển máy, giữ máy, ghi âm và xem lịch sử.
6. Tắt/mở Wi-Fi Android gateway, kiểm tra tự kết nối lại.
7. Chạy thử ít nhất 3 ngày trước khi công khai số.

## Giới hạn
- Android gateway là giải pháp thử nghiệm, phụ thuộc model máy, ROM và bản cập nhật Android.
- 1 SIM = 1 cuộc gọi đồng thời.
- Khi dùng thật ổn định, nên chuyển sang gateway LTE chuyên dụng hoặc SIP trunk nhà mạng, giữ nguyên FreePBX và cấu hình máy nhánh.

## AI nghe cuộc gọi vào và gọi ra (Aloo chọn 29/12/2026)

### AI nghe vào
- Khách gọi SIM -> Android gateway -> FreePBX -> AI voice agent.
- AI chào, thông báo cuộc gọi có thể được ghi âm, hỏi nhu cầu.
- Vé máy bay: thu chặng, ngày đi/về, số khách, hành lý, số điện thoại/Zalo.
- Thẻ tín dụng: thu nhu cầu, loại thu nhập, giấy tờ cơ bản; không hỏi OTP, mật khẩu, số thẻ đầy đủ, CVV.
- Khách yêu cầu người thật, khiếu nại, tranh chấp hoặc AI không chắc chắn: chuyển nhân viên ngay.
- Sau cuộc gọi: lưu bản ghi, transcript, tóm tắt và việc cần làm.

### AI gọi ra
- Chỉ gọi khách đã để lại số, yêu cầu tư vấn/gọi lại hoặc có quan hệ giao dịch và chưa từ chối liên hệ.
- Giới hạn giờ gọi, số lần gọi lại, tốc độ gọi theo từng SIM; dừng ngay khi khách từ chối.
- AI giới thiệu rõ là trợ lý AI, nêu mục đích, xin phép tiếp tục và có lựa chọn gặp nhân viên/từ chối.
- Không gọi spam, không giả danh ngân hàng/VNPay/hãng bay, không hứa duyệt thẻ, giá vé, giữ chỗ hoặc hoàn tiền khi chưa kiểm tra.
- Mỗi SIM chỉ 1 cuộc gọi đồng thời; nhiều Android/SIM mới tăng số kênh.

### Thành phần kỹ thuật
- Asterisk/FreePBX kết nối AI qua SIP/ARI/AudioSocket hoặc cầu nối WebSocket tùy nền tảng AI.
- Nhận dạng giọng nói tiếng Việt, mô hình ngôn ngữ có kịch bản/giới hạn quyền, tổng hợp giọng nói tiếng Việt.
- Cơ sở dữ liệu khách hàng, hàng đợi gọi ra, danh sách không gọi lại, nhật ký đồng ý liên hệ.
- Dashboard theo dõi cuộc gọi, transcript, bản ghi, kết quả và chuyển nhân viên.

### Triển khai theo giai đoạn
1. Thử 1 Android + 1 SIM + FreePBX + AI nghe vào.
2. Kiểm thử âm thanh, độ trễ, chuyển nhân viên, ghi âm, tóm tắt trong 3 ngày.
3. Thêm gọi ra cho danh sách khách đã đồng ý, giới hạn thấp.
4. Chỉ mở rộng nhiều SIM khi tỷ lệ nghe máy, chất lượng hội thoại và tuân thủ ổn định.

## Stack mã nguồn mở tự chạy (Aloo chọn 29/12/2026)
- Tổng đài: FreePBX/Asterisk.
- Cầu nối AI cuộc gọi: Asterisk AI Voice Agent qua ARI/AudioSocket/RTP.
- Nghe tiếng Việt: PhoWhisper hoặc faster-whisper, ưu tiên bản tinh chỉnh tiếng Việt và kiểm thử giọng vùng miền/tiếng ồn qua SIM.
- Não AI: Qwen/Llama chạy bằng Ollama hoặc llama.cpp, giới hạn kịch bản vé/thẻ và công cụ được phép.
- Đọc tiếng Việt: VieNeu-TTS hoặc Piper; phải kiểm tra giấy phép model/giọng cho dùng thương mại trước khi công khai.
- Điều khiển từ xa: Tailscale/WireGuard + RustDesk.
- Máy chủ AI nên tách khỏi VPS tổng đài nếu tải cao: tối thiểu 8GB RAM cho mô hình nhỏ, 16GB trở lên dễ chịu hơn; GPU rời giúp giảm độ trễ STT/LLM/TTS.
- Chạy CPU thuần được cho thử nghiệm 1 kênh nhưng cần đo độ trễ thực tế; mục tiêu AI bắt đầu trả lời trong khoảng 1-2 giây sau khi khách nói xong.

## Phương án AI cloud (Aloo chuyển hướng 29/12/2026)
- Giữ Android SIM gateway + FreePBX để kiểm soát số SIM, máy nhánh, ghi âm và chuyển nhân viên.
- Nối FreePBX qua SIP tới nền tảng AI voice cloud như Retell AI, Vapi hoặc ElevenLabs Agents.
- Ưu điểm: triển khai nhanh, giọng tự nhiên, độ trễ thấp, không cần GPU.
- Nhược điểm: trả theo phút, dữ liệu cuộc gọi đi qua nhà cung cấp cloud, phụ thuộc Internet/API.
- Phải kiểm thử tiếng Việt, giọng vùng miền, số điện thoại, ngày tháng, mã chuyến và khả năng ngắt lời trước khi dùng thật.
- Ước tính tham khảo cuối 2026: tổng chi phí AI khoảng 0,08-0,13 USD/phút tùy nền tảng/model/giọng, chưa gồm VPS, SIM và cước nhà mạng.
