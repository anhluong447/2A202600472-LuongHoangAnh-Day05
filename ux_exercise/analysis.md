# Bài tập UX: phân tích sản phẩm AI thật
**Sinh viên/Học viên thực hiện:** [Lương Hoàng Anh]
**Thời gian:** 40 phút | **Cá nhân** | **Sản phẩm lựa chọn:** Vietnam Airlines — Chatbot NEO

---

## Phần 1 — Khám phá

**1. Khảo sát Marketing:**
* **Hứa hẹn của sản phẩm:** Chatbot NEO tự xưng là một Trợ lý ảo thông minh phục vụ 24/7, hỗ trợ khách hàng tra cứu chuyến bay, giải đáp thắc mắc và xử lý các vấn đề liên quan đến dịch vụ của Vietnam Airlines một cách nhanh chóng, liền mạch.
* **Kỳ vọng:** Một hệ thống AI có khả năng xử lý ngôn ngữ tự nhiên tốt, hiểu được ý intent và trích xuất thông tin để rút ngắn thời gian thao tác cho người dùng.

**2. Trải nghiệm thực tế (Dùng thử):**
* **Quan sát tổng quan:** AI phản ứng theo hướng rule-based (dựa trên tập luật và từ khóa cố định) hơn là NLP. Giao diện chủ yếu trả về các khối văn bản (Wall of text) hoặc menu tùy chọn tĩnh. Khi gặp input phức tạp hoặc ngoài kịch bản, UI không có sự linh hoạt trong việc gợi ý sửa lỗi, không xuất hiện các nút chức năng hỗ trợ ngoại lệ (như kết nối nhân viên).

---

## Phần 2 — Phân tích 4 paths

Dựa trên dữ liệu test nghiệm thu thực tế, dưới đây là phân tích cấu trúc 4 paths của Chatbot NEO:

| Path | Kịch bản Test | Phân tích UX (User thấy gì? Hệ thống xử lý thế nào?) |
| :--- | :--- | :--- |
| **1. Khi AI đúng** *(Kỳ vọng AI nhận diện trọn vẹn Intent & Entity)* | *"Tìm chuyến Hà Nội - Sài Gòn sáng mai."* | **Thất bại trong việc xác nhận:** Dù người dùng cung cấp đủ 3 Entity (Điểm đi, Điểm đến, Thời gian), hệ thống không xác nhận ngầm (Implicit Confirmation) cũng không đưa ra kết quả. User chỉ thấy một menu text: *"Xin mời quý khách lựa chọn hình thức tra cứu phù hợp"*. AI không tối ưu hóa được hành trình, bắt user thao tác lại từ đầu. |
| **2. Khi AI không chắc** *(Thiếu thông tin ngữ cảnh)* | *"Muốn đổi vé."* | **Thiếu tương tác làm rõ (Clarification):** AI không im lặng, nhưng không đưa ra câu hỏi để thu hẹp phạm vi (Ví dụ: *"Bạn muốn đổi vé nội địa hay quốc tế?"*). Thay vào đó, hệ thống quăng một khối văn bản dài hướng dẫn user tự truy cập website để thực hiện. Không có "alternatives" (lựa chọn rẽ nhánh) dưới dạng UI buttons. |
| **3. Khi AI sai** *(Lỗi input từ user)* | *"Tìm vé đy tphcm ngầy mốt."* (Sai chính tả/từ lóng) | **Không có cơ chế phục hồi (Error Recovery):** User nhận ra AI sai khi hệ thống trả về menu mặc định thay vì hỏi lại. Hệ thống không có thuật toán khớp mờ (Fuzzy Matching) để gợi ý sửa lỗi. Không có nút "Undo" hay "Sửa lại". User mất ít nhất 3-4 bước (Bắt đầu lại -> Chọn menu -> Nhập lại từng trường thông tin) để khắc phục. |
| **4. Khi user mất tin** *(Khủng hoảng hội thoại)* | *"I HAVEN'T REGISTERED... YOU STUPID F***ING AI..."* | **Vắng bóng Exit Strategy:** Khách hàng thể hiện sự tức giận và dùng từ ngữ tiêu cực, nhưng AI phản hồi bằng văn mẫu tiếng Anh *"NEO gửi đến quý khách các lựa chọn..."*. **Không có exit:** Không có nút thoát. **Không có fallback:** Không có cơ chế tự động chuyển giao cho nhân viên thật (Human Handoff) dù hội thoại đã rơi vào bế tắc. |

**Tự phân tích & Đánh giá:**
* **Path xử lý tốt nhất:** Hiện tại, sản phẩm không có path nào đạt chuẩn AI hiện đại. Hệ thống hoạt động hoàn toàn như một hệ thống tổng đài IVR dạng văn bản.
* **Path yếu nhất:** Path 4 (Khi user mất tin). Việc thiếu bộ lọc Sentiment Analysis (Phân tích cảm xúc) và không có đường lùi (Fallback) gây rủi ro lớn về mặt thương hiệu và trải nghiệm khách hàng (CSKH).
* **Gap (Khoảng cách marketing vs thực tế):** Rất lớn. Sản phẩm được quảng bá là AI thông minh nhưng thực tế thiếu hụt hoàn toàn khả năng đối thoại linh hoạt, xử lý ngoại lệ và thấu cảm cơ bản.

---

## Phần 3 — Sketch "làm tốt hơn"

**Lựa chọn tối ưu hóa:** Path 4 - Thiết kế Exit Strategy khi User mất niềm tin và thể hiện cảm xúc tiêu cực.

**Phân tích As-is (Hành trình hiện tại - Bên trái):**
* **User input:** Văn bản chứa từ khóa giận dữ/chửi thề.
* **Bot UI:** Hiển thị bong bóng chat chứa văn bản điều hướng mặc định.
* **Chỗ gãy (Pain-point):** Vòng lặp vô cực. Gây ức chế tột độ cho người dùng đang gặp sự cố. Trải nghiệm CSKH thất bại.

**Phân tích To-be (Hành trình đề xuất - Bên phải):**
* **Cơ chế ngầm:** Tích hợp Rule kích hoạt khi nhận diện Sentiment = Negative hoặc chứa danh sách từ cấm (Profanity).
* **Bot UI:** Đổi icon từ Bot sang Avatar nhân viên CSKH.
* **Phản hồi văn bản:** *"NEO rất xin lỗi vì chưa thể hỗ trợ tốt yêu cầu của quý khách. Hệ thống đang tiến hành kết nối đoạn chat này đến Nhân viên CSKH để xử lý ngay lập tức."*
* **UI Components:** Hiển thị thanh tiến trình/trạng thái *"Nhân viên A đã join phòng"*.

**Đánh giá thay đổi (Thêm/Bớt/Đổi):**
* **Thêm:** Bộ lọc cảm xúc (Sentiment/Profanity Filter); Giao diện kết nối nhân viên thật (Human Handoff).
* **Bớt:** Loại bỏ việc hiển thị kịch bản Menu mặc định khi độ tin cậy của hội thoại (Confidence Score) giảm xuống mức thấp.
* **Đổi:** Chuyển đổi trạng thái từ tự động hóa 100% (Automation) sang mô hình con người can thiệp (Human-in-the-loop) tại các điểm chạm nhạy cảm.

## Phần 4 — Share + vote (5 phút)

Chia sẻ sketch với nhóm. Mỗi người trình bày ngắn (30 giây). Nhóm vote sketch hay nhất → **bonus điểm**.

---

## Nộp bài

Mỗi người nộp sketch giấy + ghi chú phân tích 4 paths. Đây là **điểm cá nhân**.

**Nice to have:** screenshot màn hình app + annotate (khoanh, ghi chú) chỗ hay / chỗ gãy. Nộp kèm sketch.

---

## Tiêu chí chấm (10 điểm + bonus)

| Tiêu chí | Điểm |
|----------|------|
| Phân tích 4 paths đủ + nhận xét path yếu nhất | 4 |
| Sketch as-is + to-be rõ ràng | 4 |
| Nhận xét gap marketing vs thực tế | 2 |
| **Bonus:** nhóm vote sketch hay nhất | +bonus |

---

*Bài tập UX — Ngày 5 — VinUni A20 — AI Thực Chiến · 2026*