# Auto Call AI

Hệ thống **tự động hóa Telesales và chăm sóc khách hàng** bằng AI Callbot — không chỉ là phần mềm gọi điện VoIP thông thường.

Hệ thống phục vụ hai luồng chính:

1. **AI gọi hàng loạt (AI Callbot):** tự động gọi theo danh sách số điện thoại, dùng giọng nói AI giao tiếp với khách hàng, tư vấn theo kịch bản thiết lập trước, thu thập và phân loại nhu cầu khách hàng, giảm sự phụ thuộc vào nhân viên gọi điện.
2. **Auto Dialer – quay số Telesales tự động:** tự động quay số cho nhân viên Telesales, phân bổ danh sách khách hàng, quản lý chiến dịch gọi điện, theo dõi hiệu suất nhân viên và thống kê kết quả cuộc gọi.

Ứng dụng đầu tiên: tư vấn vé máy bay và tư vấn mở thẻ tín dụng.

## Trạng thái hiện tại

> Cập nhật: 30/12/2026

**Đã có (bản quản trị + mô phỏng):**

- Giao diện quản trị: dashboard AI Callbot Management (KPI tính từ dữ liệu thật), khách hàng, chiến dịch, kịch bản AI, kênh SIM, cuộc gọi, trang hệ thống.
- Quản lý khách hàng: nhập danh sách, trạng thái đồng ý nhận cuộc gọi (consent), danh sách không gọi lại (do-not-call).
- Chiến dịch Callbot và chiến dịch Telesales: xếp hàng cuộc gọi, khung giờ gọi, số lần thử lại, giãn cách quay số.
- Auto Dialer: phân bổ khách cho nhân viên, hàng đợi quay số theo nhân viên, ghi kết quả/phân loại nhu cầu, hiệu suất nhân viên, thống kê theo chiến dịch.
- Conversation Flow Builder: kịch bản rẽ nhánh **Có nhu cầu / Đang bận / Từ chối**.
- Mô phỏng cuộc gọi AI bằng chữ và giọng nói tiếng Việt trong giao diện (chọn giọng/tốc độ, nói bằng micro), AI tóm tắt và phân loại khách sau cuộc gọi mô phỏng.
- Hàng đợi đã có kiểm tra an toàn trước khi phát gọi: tách hàng đợi AI/Telesales, kiểm tra lại consent/do-not-call, khung giờ, giờ hẹn gọi lại, giãn cách, trạng thái chiến dịch/nhân viên; chống ghi kết quả trùng và dữ liệu mồ côi; KPI tính trên toàn bộ dữ liệu.
- Báo cáo từ dữ liệu thật. Số liệu minh họa (nếu hiển thị) luôn tách riêng và ghi rõ "Dữ liệu giả lập minh họa".

**Chưa nối (phần triển khai gọi thật):**

- Gọi thật qua **Android + SIM vật lý / FreePBX (Asterisk) / SIP Trunk** — hiện cuộc gọi mới xếp hàng và đánh dấu trạng thái trong hệ thống, chưa quay số thật.
- **STT/TTS cloud** cho cuộc gọi thật (mô phỏng trong giao diện dùng giọng của trình duyệt).
- Ghi âm và transcription cuộc gọi thật.
- API & Webhook ra hệ thống ngoài; tích hợp OpenAI / Telegram / Larksuite (xem mục Tích hợp bên dưới — đều ở trạng thái **chưa kết nối**).

Định hướng phần cứng: **điện thoại Android + SIM vật lý thay thế thiết bị tổng đài** — mỗi máy + 1 SIM = 1 kênh gọi đồng thời, nhiều máy chạy song song để tăng số cuộc gọi đồng thời. SIP Trunk là phương án kết nối điện thoại còn lại khi mở rộng.

## Tính năng chính

- **AI gọi hàng loạt** theo danh sách số, kịch bản sẵn, thu thập + phân loại nhu cầu (khách nóng / quan tâm / hẹn gọi lại / không nhu cầu / từ chối / không nghe máy).
- **Auto Dialer cho Telesales:** phân bổ khách đều theo nhân viên, quay số tiếp theo đúng hàng đợi của nhân viên, ghi kết quả từng cuộc, bảng hiệu suất nhân viên.
- **Quản lý chiến dịch:** chế độ AI hoặc Telesales, kịch bản, nhóm khách, khung giờ gọi, số lần thử, giãn cách quay số, tạm dừng/chạy tiếp/kết thúc.
- **Kịch bản AI (Script Builder):** lời chào, mục tiêu, câu hỏi thu thập, giới hạn cấm, quy tắc chuyển nhân viên, cấu hình giọng.
- **Conversation Flow Builder:** luồng hội thoại rẽ nhánh theo tình huống. Ví dụ chiến dịch vé máy bay:
  - Bắt đầu cuộc gọi → Robot AI: "Xin chào quý khách, em gọi từ đại lý vé máy bay Thiên Lộc Travel. Quý khách có nhu cầu đặt vé máy bay trong thời gian tới không ạ?"
  - **Có nhu cầu:** hỏi điểm đi, điểm đến, ngày bay, số khách (tiếp tục thu hành lý/giờ bay mong muốn/kênh nhận báo giá; không tự bịa giá vé).
  - **Đang bận:** xin phép hẹn giờ gọi lại.
  - **Từ chối:** kết thúc lịch sự, ghi nhận từ chối liên hệ (do-not-call).
- **Dashboard & báo cáo:** tổng cuộc gọi, khách nghe máy, khách tiềm năng, tỷ lệ nghe máy, kết quả chiến dịch — tính từ dữ liệu thật.
- **Kênh SIM:** khai báo kênh điện thoại Android + SIM theo nhà mạng, trạng thái sẵn sàng/bận/lỗi/ngoại tuyến.
- **Lịch sử cuộc gọi:** tóm tắt, transcript (mô phỏng), phân loại kết quả, bước tiếp theo cho nhân viên.

## Kiến trúc AI Callbot — 7 bước

| Bước | Thành phần | Vai trò |
|---|---|---|
| 01 | Customer Database | Tiếp nhận danh sách khách hàng và số điện thoại |
| 02 | Telephony Engine | Khởi tạo cuộc gọi qua hệ thống viễn thông |
| 03 | Speech to Text (STT) | Nhận diện giọng nói khách hàng thành văn bản |
| 04 | AI Conversation Engine | Phân tích nội dung, ý định và lựa chọn câu trả lời |
| 05 | Text to Speech (TTS) | Chuyển câu trả lời thành giọng nói |
| 06 | Conversation Loop | Tiếp tục tương tác với khách hàng (STT → AI → TTS → khách trả lời → STT…) |
| 07 | Reporting & Integration | Lưu kết quả và chuyển dữ liệu sang hệ thống quản lý |

Vòng lặp hội thoại (bước 03–06) chạy liên tục cho tới khi cuộc gọi kết thúc, sau đó chuyển sang báo cáo/tích hợp (bước 07).

Trạng thái thật: giao diện quản trị, dữ liệu, hàng đợi và mô phỏng hội thoại đã có; Telephony Engine qua Android + SIM/FreePBX hoặc SIP Trunk và STT/TTS cloud là phần nối khi triển khai phần máy.

## 12 module chức năng

| Module | Vai trò | Trạng thái |
|---|---|---|
| Voice Engine | Xử lý giọng nói robot | Cấu hình giọng + mô phỏng trong giao diện; TTS cuộc gọi thật chờ nối |
| Speech Recognition | Nhận diện lời nói khách hàng | Mô phỏng bằng micro trình duyệt; STT cuộc gọi thật chờ nối |
| Conversation Engine | Điều khiển luồng hội thoại | Đã có trong mô phỏng + Flow Builder |
| AI Intent Recognition | Nhận diện ý định khách hàng | Đã có trong mô phỏng (phân loại nhu cầu/kết quả) |
| Script Builder | Xây dựng kịch bản cuộc gọi | Đã có |
| Call Scheduler | Lập lịch gọi điện | Đã có (khung giờ, hẹn gọi lại, thử lại) |
| Auto Dialer | Tự động quay số | Đã có hàng đợi Telesales; quay số thật chờ nối kênh |
| Customer Database | Quản lý dữ liệu khách hàng | Đã có (consent, do-not-call) |
| Call Recording | Ghi âm cuộc gọi | Chờ nối kênh gọi thật |
| Call Transcription | Chuyển hội thoại thành văn bản | Đã có với mô phỏng; cuộc gọi thật chờ STT |
| Call Analytics | Phân tích kết quả cuộc gọi | Đã có (dashboard, báo cáo, hiệu suất nhân viên) |
| API & Webhook | Kết nối hệ thống bên ngoài | Chưa kết nối — xem mục Tích hợp |

## Công nghệ xử lý cuộc gọi

- **STT – Speech to Text:** chuyển giọng nói thành văn bản.
- **TTS – Text to Speech:** tạo giọng nói AI.
- **LLM – Large Language Model:** hiểu nội dung và tạo câu trả lời.
- **NLP – Natural Language Processing:** xử lý ngôn ngữ tự nhiên.
- **VAD – Voice Activity Detection:** phát hiện người đang nói (ngắt lời).
- **SIP/VoIP:** kết nối cuộc gọi điện thoại.
- **WebSocket:** truyền dữ liệu thời gian thực.
- **RAG:** tra cứu kiến thức doanh nghiệp để trả lời — chỉ dùng kiến thức đã nạp, không bịa giá vé hay thông tin không có nguồn.

Trọng tâm khi triển khai thật: hội thoại AI thời gian thực, độ trễ phản hồi thấp, giọng tiếng Việt tự nhiên, nhiều cuộc gọi đồng thời.

## Cấp độ phát triển AI Callbot (Level 1–5)

- **Level 1** — Gọi điện và phát nội dung ghi âm.
- **Level 2** — Hội thoại theo kịch bản phân nhánh.
- **Level 3** — Nhận diện ý định khách hàng.
- **Level 4** — Hội thoại linh hoạt bằng LLM.
- **Level 5** — AI Agent có khả năng truy vấn dữ liệu và thực hiện tác vụ.

**Vị trí hiện tại:** nền tảng Level 2–4 ở mức **mô phỏng** (quản trị, kịch bản phân nhánh, nhận diện ý định/phân loại, hội thoại LLM trong mô phỏng). Chưa phải Level 4 trên cuộc gọi thật cho tới khi nối Android + SIM/FreePBX (hoặc SIP Trunk) với STT/TTS. Level 5 là mục tiêu phát triển: truy vấn dữ liệu thật (nguồn giá vé/chỗ, CRM) và thực hiện tác vụ có kiểm soát/phê duyệt — không tự bịa giá, không tự giữ chỗ/thanh toán khi chưa có kết nối và thẩm quyền thật.

## Kiến trúc kỹ thuật đề xuất (khi triển khai thật)

| Thành phần | Công nghệ đề xuất |
|---|---|
| Frontend | Next.js, React, Tailwind CSS |
| Backend | Python FastAPI hoặc Node.js |
| Tổng đài | Asterisk hoặc FreeSWITCH (FreePBX là lớp quản trị trên Asterisk) |
| Kết nối điện thoại | SIP Trunk **hoặc** Android + SIM vật lý làm gateway |
| AI hội thoại | OpenAI, Qwen, DeepSeek (hoặc Muse API) — chưa chọn nhà cung cấp |
| Nhận diện giọng nói | Whisper (hoặc STT cloud tiếng Việt) |
| Tổng hợp giọng nói | TTS hỗ trợ tiếng Việt |
| Cơ sở dữ liệu | PostgreSQL |
| Hàng đợi cuộc gọi | Redis |
| Triển khai | Docker, VPS Linux |
| Thông báo | Telegram Bot |
| Quản trị | Dashboard, RBAC, API |

Định hướng SaaS: hỗ trợ nhiều doanh nghiệp, nhiều nhân viên, nhiều chiến dịch, tính phí theo thời lượng gọi thật. Dữ liệu từng doanh nghiệp/nhân viên phải cách ly; không ghi nhận doanh thu khi chưa có cuộc gọi thật.

## Tích hợp OpenAI / Telegram / Larksuite

> Trạng thái: **chưa kết nối** cả ba. Mục này là hướng dẫn tích hợp dự kiến; không có API key/token/endpoint thật nào trong repo. Biến môi trường mẫu nằm ở `.env.example` (chỉ có tên biến, giá trị trống).

### OpenAI (AI hội thoại)

- **Mục đích:** LLM hiểu hội thoại và tạo câu trả lời theo kịch bản/giới hạn đã thiết lập (phương án thay thế: Qwen, DeepSeek, Muse API — chưa chọn).
- **Điều kiện:** tài khoản nhà cung cấp, API key, hạn mức/thanh toán, kiểm tra khu vực hỗ trợ.
- **Bảo mật key:** chỉ lưu trong biến môi trường phía server (`.env`, không commit) hoặc kho bí mật; không đưa key xuống giao diện trình duyệt.
- **Sự kiện dự kiến:** gửi lượt hội thoại (transcript từng lượt) → nhận câu trả lời + ý định/phân loại; kết thúc cuộc gọi → tóm tắt.
- **Kiểm thử:** chạy mô phỏng kịch bản vé máy bay/thẻ tín dụng, kiểm tra AI không bịa giá vé, không hứa duyệt thẻ, chuyển nhân viên đúng lúc.

### Telegram Bot (thông báo)

- **Mục đích:** báo ngay cho nhân viên khi có khách nóng, hẹn gọi lại, khách từ chối, hoặc chiến dịch kết thúc/lỗi kênh.
- **Điều kiện:** tạo bot qua BotFather, lấy bot token, xác định chat/group nhận thông báo.
- **Bảo mật token:** chỉ lưu trong biến môi trường phía server; không commit token vào repo.
- **Sự kiện dự kiến (webhook/thông báo):** `call.ended`, `lead.hot`, `callback.scheduled`, `lead.do_not_call`, `campaign.finished`, `channel.error`.
- **Kiểm thử:** gửi thông báo thử từ môi trường test, kiểm tra đúng chat nhận và nội dung không chứa dữ liệu nhạy cảm thừa.

### Larksuite / Lark (thông báo + đồng bộ việc)

- **Mục đích:** gửi thông báo khách nóng/hẹn gọi lại vào Lark, đồng bộ việc cần làm cho nhân viên (nếu dùng Lark làm nơi quản lý công việc).
- **Điều kiện:** ứng dụng Lark (app ID/secret) hoặc webhook của nhóm Lark, quyền gửi tin nhắn theo phạm vi được cấp.
- **Bảo mật:** app secret/webhook URL chỉ lưu trong biến môi trường phía server; không commit vào repo.
- **Sự kiện dự kiến:** cùng bộ sự kiện như Telegram (`call.ended`, `lead.hot`, `callback.scheduled`, `lead.do_not_call`).
- **Kiểm thử:** gửi tin thử vào nhóm test, kiểm tra định dạng và quyền truy cập.

### API & Webhook (tổng quát)

- API quản trị dự kiến: khách hàng, chiến dịch, kịch bản, kênh gọi, cuộc gọi, báo cáo — có xác thực và phân quyền RBAC.
- Webhook ra ngoài dự kiến cho các sự kiện cuộc gọi kết thúc, khách tiềm năng, hẹn gọi lại, từ chối liên hệ.
- Mọi webhook phải ký xác thực (secret riêng), có cơ chế thử lại và nhật ký gửi.

## Quy tắc consent, do-not-call và bảo mật dữ liệu

- **Chỉ gọi** khách đã để lại số điện thoại, yêu cầu tư vấn/gọi lại, hoặc có quan hệ giao dịch và chưa từ chối liên hệ. Không gọi danh sách spam/mua ngoài khi chưa rõ nguồn và sự đồng ý.
- AI giới thiệu rõ là **trợ lý AI**, nêu mục đích cuộc gọi, xin phép tiếp tục và có lựa chọn gặp nhân viên/từ chối. Không giả danh ngân hàng, hãng bay, VNPay hay tổ chức khác.
- Khách từ chối hoặc nói không gọi nữa: kết thúc lịch sự ngay và đưa vào **danh sách không gọi lại (do-not-call)** dùng chung mọi chiến dịch. Hệ thống kiểm tra lại consent/do-not-call ngay trước khi phát gọi.
- Giới hạn khung giờ gọi, số lần gọi lại, giãn cách và tốc độ gọi theo từng SIM để giảm nguy cơ nhà mạng khóa số.
- Không hỏi OTP, mật khẩu, số thẻ đầy đủ, CVV, mã PIN — kể cả khi khách tự nói cũng không lưu.
- Không hứa duyệt thẻ, hạn mức, giá vé, giữ chỗ, đặt vé hay hoàn tiền khi chưa có dữ liệu/thẩm quyền thật. AI không tự bịa giá vé, chuyến bay, chỗ trống hay mã đặt chỗ.
- **Bảo mật dữ liệu khách hàng:** phân quyền theo vai trò (chủ sở hữu/nhân viên được cấp quyền mới xem được số điện thoại và lịch sử gọi), nhật ký truy cập, thời hạn lưu ghi âm/transcript và quy trình xóa theo yêu cầu, sao lưu cơ sở dữ liệu.
- **Bảo mật bí mật hệ thống:** API key/token/mật khẩu chỉ nằm trong biến môi trường hoặc kho bí mật phía server, tuyệt đối không commit vào repo (xem `.gitignore` và `.env.example`).

## Tài liệu trong repo

- `docs/thiet-ke-cong-cu-auto-call-ai.md` — thiết kế công cụ Auto Call AI: mục tiêu, kiến trúc, chức năng, màn hình quản trị, dữ liệu cốt lõi, an toàn/tuân thủ, lộ trình, phương án điện thoại + SIM vật lý.
- `docs/ke-hoach-tong-dai-ma-nguon-mo.md` — kế hoạch tổng đài SIM mã nguồn mở: FreePBX/Asterisk, Android gateway, IVR, bảo mật, stack AI tự chạy và phương án AI cloud.
- `docs/kich-ban-ai-tong-dai.md` — kịch bản/prompt AI tổng đài bản thử 1 SIM, dữ liệu phải lưu sau cuộc gọi, 10 cuộc gọi test trước khi dùng thật.

## Lộ trình tiếp theo

1. Chọn và mua/test 1 điện thoại Android làm kênh SIM đầu tiên (kiểm thử âm thanh hai chiều, tự kết nối lại, chạy 24 giờ).
2. Dựng FreePBX/Asterisk trên VPS, nối kênh Android + SIM, cấu hình máy nhánh/chuyển nhân viên/ghi âm.
3. Nối STT/TTS tiếng Việt + nhà cung cấp LLM đã chọn; chốt giọng đọc.
4. Nối hàng đợi Auto Call AI với tổng đài để phát gọi thật và nhận kết quả/ghi âm/transcript/phân loại về hệ thống.
5. Test trên số nội bộ trước, sau đó mới gọi khách đã đồng ý; đo độ trễ, độ chính xác tiếng Việt, tỷ lệ thu đủ thông tin.
6. Nối thông báo Telegram/Larksuite và API/Webhook khi vận hành ổn định.

---

*Repo riêng tư — không chứa dữ liệu khách hàng thật, số điện thoại thật, mật khẩu, API key hay token.*
