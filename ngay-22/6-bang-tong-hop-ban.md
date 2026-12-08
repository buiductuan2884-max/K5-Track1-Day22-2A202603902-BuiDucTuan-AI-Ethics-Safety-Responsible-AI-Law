# 6 · Bảng tổng hợp ngắn của cả bàn

> Điền theo [Bài tập 2](../docs/06-table-pattern.md). Cả bàn chốt chung hai phần: **A** tổng hợp theo ngành, **B** kết luận bốn câu hỏi rút ra từ phần A. **Mỗi người** chép cả hai phần vào file này trong repo của mình.

- Bàn số: 9
- Thành viên và ngành: Bùi Đức Tuấn — Media / news / social / political assistant; Đinh Trần Nguyên — HR / tuyển dụng; Bùi Gia Huy — Giáo dục / AI tutor

## A · Tổng hợp theo ngành

Mỗi ngành trong bàn một dòng; hai người cùng ngành thì gộp chung một dòng. Thêm hoặc xóa dòng cho vừa số ngành.

| Ngành | Mức độ high stakes | Harm hay lặp lại | Layer hay bắt đầu lỗi | Human in the loop hoặc guardrail |
|---|---|---|---|---|
| Media / news / social / political assistant (Bùi Đức Tuấn) | Cao: AI tự quyết định gỡ hay giữ bài, ảnh hưởng trực tiếp tới quyền tự do biểu đạt của người đăng; người đăng không biết bài do AI xử lý và chỉ có cách khiếu nại | Mất quyền biểu đạt (chính), opportunity loss (phụ), case YouTube gỡ video tự động quý 2/2020 | Safety system (giả thuyết) | Trung bình: nhân viên kiểm duyệt của nền tảng xem lại tất cả bài AI khoá và xử lý khiếu nại; cần thấy lý do AI gắn cờ, ngữ cảnh bài và có đủ thời gian cho từng ca |
| HR / tuyển dụng (Đinh Trần Nguyên) | Cao: ảnh hưởng trực tiếp tới cơ hội việc làm và thu nhập của ứng viên; ứng viên thường không biết bị AI chấm và khó phản đối | Opportunity loss, dignity loss; case Mobley v. Workday và EEOC v. iTutorGroup | Chưa đủ dữ liệu. Giả thuyết: Model và Safety system (Mobley v. Workday); Safety system / quy tắc hệ thống (EEOC v. iTutorGroup) | Cao: recruiter phải đọc lại các hồ sơ bị AI chấm thấp hoặc loại trước khi gửi thư từ chối chính thức, có thời gian, thông tin và quyền gạt kết quả AI |
| Giáo dục / AI tutor (Bùi Gia Huy) | Cao: tác động trực tiếp đến điểm số, xét tuyển đại học, danh dự học thuật; giáo dục thuộc 6 lĩnh vực có hệ thống AI rủi ro cao theo QĐ 33/2026 | Opportunity loss, dignity loss, misinformation; case 7 GPT detectors (Stanford) và thuật toán A-Level 2020 của Ofqual | Model (có căn cứ trong nguồn); UX và Safety system (giả thuyết) | Cao: giáo viên bộ môn, hội đồng chuyên môn hoặc cán bộ khảo thí độc lập duyệt trước khi công bố điểm, hạ bậc điểm hay kỷ luật học thuật, có quyền gạt kết quả AI |

## B · Bốn câu hỏi

| Câu hỏi | Kết luận của bàn | Case dẫn chứng |
|---|---|---|
| Ngành nào high stakes hơn? | Cả ba ngành đều tự xếp mức Cao. HR và Giáo dục cao hơn Media: AI quyết định thẳng cơ hội việc làm hoặc điểm xét tuyển, người bị ảnh hưởng thường không biết mình bị AI chấm. Ở Media, người đăng còn có kênh khiếu nại và bài có thể được khôi phục | Thuật toán A-Level 2020 của Ofqual (Bùi Gia Huy — Giáo dục): hạ 39,1% đầu điểm giáo viên đánh giá |
| Harm nào hay lặp lại? | Opportunity loss xuất hiện ở cả 3 ngành; dignity loss ở 2 ngành (HR, Giáo dục). Về kiểu lỗi, Escalation failure có ở 5/6 case, Bias ở 4/6 case (cả 4 case của HR và Giáo dục) | Mobley v. Workday (Đinh Trần Nguyên — HR): hơn 100 đơn bị hệ thống tự động từ chối |
| Layer nào hay bắt đầu lỗi? | Safety system có mặt ở cả 3 ngành nhưng chỉ có căn cứ trong nguồn ở 1 case (Colombian police cartoon); các case còn lại là giả thuyết. Model có căn cứ ở 2 case Giáo dục. Vì đa số là giả thuyết, kết luận của bàn cũng là giả thuyết: lỗi hay bắt đầu ở Safety system, riêng Giáo dục có căn cứ ở Model | Colombian police cartoon (Bùi Đức Tuấn — Media); 7 GPT detectors của Stanford (Bùi Gia Huy — Giáo dục) |
| Ngành nào cần human-in-the-loop hoặc guardrail chặt hơn? | HR và Giáo dục (cả hai tự xếp Cao) cần người duyệt trước khi quyết định có hiệu lực: trước khi gửi thư từ chối, trước khi công bố hay hạ điểm. Ở đây sai một lần là khó sửa, vì người bị loại không biết để kháng nghị. Media (Trung bình) xem lại sau khi AI đã khoá và vẫn sửa được qua khiếu nại | EEOC v. iTutorGroup (Đinh Trần Nguyên — HR): phần mềm loại ứng viên theo tuổi trước khi con người xem xét |
