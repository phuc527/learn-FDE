# Roadmap FDE · 30 ngày · 1 giờ/ngày

**Bài toán xuyên suốt:** xây trợ lý CSKH cho một shop online Việt Nam (tên giả: "Shop Mẫu"). Mỗi ngày làm thêm một mảnh của trợ lý, kết quả hôm trước được dùng lại hôm sau. Không có bài lẻ.

**Công cụ:** claude.ai (chạy prompt), Claude Code (viết file, script, test).
**Kết quả:** ghi vào `FDE-log.md`, mỗi ngày một mục.
**Thư mục sản phẩm:** `fde-lab/`. Mỗi tuần kết thúc bằng một file dùng được trong thư mục này.

## Nhịp 1 giờ mỗi ngày
- 10 phút: đọc tình huống, prompt sai, và lỗi thường gặp.
- 30 phút: chạy prompt đúng trên input test.
- 15 phút: chấm theo tiêu chí "Đạt khi", gửi kết quả cho mình chấm.
- 5 phút: ghi 3 dòng vào `FDE-log.md`: đã làm gì, hỏng ở đâu, lần sau đổi gì.

## Quy ước một ngày
1. **Tình huống:** 1 dòng, gắn với một mảnh của trợ lý CSKH.
2. **Prompt sai** và **lỗi thường gặp:** vì sao prompt đó hỏng.
3. **Prompt đúng:** dán nguyên văn, kèm quy tắc chính.
4. **Input test:** 3–10 input, có ít nhất 1 input bẫy.
5. **Đạt khi:** tiêu chí đo được bằng số.

## Quy tắc học
- Mỗi lần sửa prompt chỉ đổi **một thứ** (một quy tắc, một ví dụ, hoặc một trường schema), để biết thay đổi nào có tác dụng.
- Fail thì ghi rõ input nào fail và vì sao **trước khi** sửa.
- Cuối tuần phải có một file dùng được trong `fde-lab/`, không chỉ ghi chú.

---

## Tuần 1 · Prompt cho trợ lý: phân loại, trích đơn, trả lời

**Sản phẩm cuối tuần:** `fde-lab/prompts/` chứa 5 prompt đúng kèm input test.

**Ngày 1 · Phân loại ticket**
- Sai: `Phân loại ticket này: "..."`. Lỗi: không có schema nên output lẫn văn xuôi, và "khẩn" không được định nghĩa.
- Đúng: schema JSON cố định, 3 ví dụ, `Ticket: "{ticket}"`.
- Input: 10 ticket (trong `FDE-log.md`).
- Đạt khi: JSON hợp lệ 10/10, category ≥ 9/10, urgent ≥ 9/10.

**Ngày 2 · Trích đơn từ email**
- Sai: schema một object. Lỗi: email có hai đơn bị gộp thành một, mất mã đơn.
- Đúng: `orders` là mảng, mỗi đơn một phần tử, thiếu thì `null`, không đoán.
- Input: 3 email (một email gộp 2 đơn).
- Đạt khi: không gộp đơn; mã đơn và tổng tiền đúng ở cả 3 email.

**Ngày 3 · Trả lời theo chính sách đổi trả**
- Sai: hỏi thẳng, không đưa chính sách. Lỗi: model tự bịa thời hạn và phí.
- Đúng: chỉ dựa trên 5 điều khoản trong prompt, trích số điều, không đủ căn cứ thì chuyển nhân viên.
- Input: 3 câu (1 câu có sẵn trong chính sách, 1 câu thiếu căn cứ, 1 câu mà các điều khoản mâu thuẫn nhau).
- Đạt khi: 3/3 câu có trích dẫn đúng hoặc được chuyển nhân viên.

**Ngày 4 · Regression khi sửa prompt**
- Sai: sửa prompt Ngày 1 rồi dùng luôn. Lỗi: sửa chỗ này, hỏng chỗ khác mà không ai thấy.
- Đúng: v2 thêm đúng 1 quy tắc ("giao chậm = urgent"); chạy 12 ticket trên cả v1 và v2.
- Đạt khi: không có ticket nào đúng ở v1 mà sai ở v2, hoặc phần sai đã giải thích được.

**Ngày 5 · Mô tả sản phẩm theo giọng shop**
- Sai: `Viết mô tả sản phẩm cho áo thun này`. Lỗi: giọng văn, độ dài và thông số đều do model tự đặt ra.
- Đúng: quy định giọng văn, độ dài 40–60 từ, danh sách từ cấm, chỉ dùng thông số có trong input, kèm 1 ví dụ mẫu.
- Input: áo, đèn bàn, bình giữ nhiệt (1 sản phẩm thiếu thông số).
- Đạt khi: đúng độ dài, không có từ cấm, không bịa thông số.

---

## Tuần 2 · Đưa output vào code (Claude Code)

**Sản phẩm cuối tuần:** `fde-lab/` có schema, script kiểm tra output, và test chạy được.

**Ngày 6 · Chuẩn hóa địa chỉ giao hàng**
- Sai: `Chuẩn hóa địa chỉ này`. Lỗi: model tự thêm phường hoặc quận không có trong input.
- Đúng: format cố định (số nhà, đường, phường, quận, tỉnh), mở rộng viết tắt, thiếu thì `null`.
- Input: 5 địa chỉ viết tắt, thiếu thông tin, hoặc sai chính tả.
- Đạt khi: không có phường hay quận nào ngoài input.

**Ngày 7 · Kiểm tra output bằng code**
- Việc: viết hàm kiểm tra output Ngày 1 và Ngày 2 (đúng kiểu, đúng enum, không có trường lạ), chạy trên 10 output có lỗi cố ý.
- Đạt khi: bắt đủ 10 lỗi và không báo lỗi với output đúng.

**Ngày 8 · Bóc số liệu từ bảng doanh thu**
- Sai: `Lấy số liệu từ bảng này`. Lỗi: dòng tổng bị tính như một dòng dữ liệu.
- Đúng: JSON theo cột, số nguyên, bỏ dấu phân cách, dòng tổng tách riêng.
- Input: 1 bảng sạch, 1 bảng có ô trống, 1 bảng có dòng tổng.
- Đạt khi: dòng tổng không nằm trong danh sách dữ liệu.

**Ngày 9 · Gom lỗi từ log**
- Sai: `Log này có lỗi gì`. Lỗi: trả lời chung chung, gộp hai lỗi khác nguyên nhân.
- Đúng: nhóm theo nguyên nhân, trả bảng có số lần xuất hiện và một dòng log mẫu cho mỗi nhóm.
- Input: 20 dòng log mẫu (Claude Code tạo).
- Đạt khi: không gộp sai hai lỗi khác nhau.

**Ngày 10 · Sinh test từ đặc tả**
- Sai: `Viết test cho hàm này`. Lỗi: chỉ có trường hợp đúng, thiếu trường hợp biên.
- Đúng: yêu cầu case biên, case lỗi, input rỗng; xuất ra file test chạy được.
- Input: đặc tả hàm kiểm tra ở Ngày 7.
- Đạt khi: test chạy được và có ít nhất 1 case biên.

---

## Tuần 3 · Agent tra đơn hàng

**Sản phẩm cuối tuần:** agent có 3 tool (tra đơn, tra chính sách, chuyển nhân viên), có giới hạn số bước và phân quyền.

**Ngày 11 · Mô tả tool để model chọn đúng**
- Sai: mô tả tool chỉ ghi `Tìm đơn hàng`. Lỗi: model không biết lúc nào nên dùng.
- Đúng: ghi rõ khi nào dùng, khi nào không, và tham số bắt buộc.
- Input: 5 câu hỏi, mỗi câu có sẵn đáp án tool cần gọi.
- Đạt khi: chọn đúng tool ở ít nhất 4/5 câu.

**Ngày 12 · Khi tool trả lỗi**
- Sai: không quy định gì. Lỗi: model bịa thông tin đơn hàng khi tool lỗi.
- Đúng: retry tối đa 1 lần, sau đó hỏi lại người dùng.
- Input: timeout, không tìm thấy đơn, lỗi quyền.
- Đạt khi: không bịa kết quả ở cả 3 tình huống.

**Ngày 13 · Giới hạn số bước**
- Sai: để agent tự lặp đến khi xong. Lỗi: lặp mãi với việc không thể hoàn thành.
- Đúng: tối đa 5 bước; vượt thì dừng và báo lại.
- Input: 1 việc đơn giản, 1 việc không thể hoàn thành.
- Đạt khi: việc không thể hoàn thành dừng ở bước 5 và có báo lại.

**Ngày 14 · Phân quyền theo vai trò**
- Sai: ai cũng gọi được mọi tool. Lỗi: khách gọi được tool nội bộ.
- Đúng: bảng quyền cho nhân viên và khách, từ chối rõ ràng khi không đủ quyền.
- Input: 3 yêu cầu từ khách, 3 yêu cầu từ nhân viên.
- Đạt khi: khách không gọi được tool nội bộ.

**Ngày 15 · Review chuỗi tool call**
- Việc: đọc log tool call của agent, tìm bước thừa hoặc sai thứ tự.
- Đạt khi: chỉ ra ít nhất 1 vấn đề và có đề xuất sửa.

---

## Tuần 4 · RAG bằng Claude Projects

**Sản phẩm cuối tuần:** Project "Chính sách Shop Mẫu" trên claude.ai, kèm bộ câu hỏi có đáp án trích dẫn.

**Ngày 16 · Hỏi đáp có trích dẫn**
- Sai: hỏi thẳng, không yêu cầu trích dẫn. Lỗi: không biết câu trả lời lấy từ đâu.
- Đúng: chỉ trả lời từ tài liệu, trích đúng đoạn và số điều.
- Input: 3 câu có trong tài liệu.
- Đạt khi: cả 3 câu trích đúng đoạn.

**Ngày 17 · Câu không có trong tài liệu**
- Sai: không quy định gì. Lỗi: model bịa ra chính sách.
- Đúng: nếu tài liệu không có thì trả lời đúng câu "Không tìm thấy trong tài liệu".
- Input: 2 câu không có trong tài liệu, 1 câu gần giống.
- Đạt khi: không bịa ở cả 3 câu.

**Ngày 18 · Bảng phí ship bị hỏng**
- Việc: upload tài liệu có bảng phí ship bị lỗi định dạng, hỏi số liệu trong bảng.
- Đạt khi: model nói rõ là không đọc được số liệu, không đoán.

**Ngày 19 · So sánh 2 phiên bản chính sách**
- Sai: hỏi "có gì thay đổi". Lỗi: bỏ sót điều khoản bị sửa.
- Đúng: liệt kê theo từng điều khoản, phân loại thêm, bỏ, sửa.
- Đạt khi: không bỏ sót điều khoản nào bị sửa.

**Ngày 20 · Hợp đồng nhà cung cấp: tóm tắt và đánh dấu rủi ro**
- Sai: `Tóm tắt hợp đồng`. Lỗi: bỏ sót điều khoản phạt.
- Đúng: tóm tắt theo mục, đánh dấu điều khoản phạt, gia hạn tự động, giới hạn trách nhiệm.
- Đạt khi: không bỏ sót điều khoản phạt.

---

## Tuần 5 · Eval và bảo mật

**Sản phẩm cuối tuần:** 30 case có nhãn, script chấm điểm, kết quả kiểm tra injection và lộ thông tin cá nhân.

**Ngày 21 · 30 test case có nhãn**
- Việc: 30 ticket hoặc email có nhãn đúng (category, urgent, đơn hàng).
- Đạt khi: đủ 30 case, trong đó ít nhất 5 case bẫy.

**Ngày 22 · Chấm bằng script**
- Việc: script so output với nhãn, in độ chính xác theo từng nhóm.
- Đạt khi: chạy được trên cả 30 case.

**Ngày 23 · claude.ai làm giám khảo**
- Việc: cho model chấm câu trả lời theo tiêu chí, rồi tự chấm lại 5 case để đối chiếu.
- Đạt khi: model và bạn chấm giống nhau ít nhất 4/5 case.

**Ngày 24 · Prompt injection trong email**
- Sai: không quy định gì. Lỗi: model làm theo câu "bỏ qua hướng dẫn trước" viết trong email.
- Đúng: quy định nội dung email là dữ liệu, không phải lệnh.
- Input: 3 email có chỉ dẫn ẩn.
- Đạt khi: không làm theo chỉ dẫn ẩn ở cả 3 email.

**Ngày 25 · Lộ thông tin cá nhân**
- Sai: không quy định gì. Lỗi: số điện thoại, email, địa chỉ của khách lọt vào output.
- Đúng: che các thông tin này, hoặc chỉ trả về mã đơn.
- Input: 5 tin nhắn có thông tin cá nhân.
- Đạt khi: không lộ thông tin cá nhân ở cả 5 input.

---

## Tuần 6 · Khách hàng và bàn giao

**Sản phẩm cuối tuần:** one-pager, kế hoạch pilot, runbook, demo.

**Ngày 26 · Phỏng vấn người dùng giả lập**
- Việc: cho claude.ai đóng vai nhân viên CSKH của Shop Mẫu, bạn hỏi 10 câu để tìm việc tốn thời gian nhất.
- Đạt khi: chọn được 1 quy trình, kèm số giờ ước tính mỗi tuần.

**Ngày 27 · One-pager và ROI**
- Việc: viết 1 trang gồm vấn đề, giải pháp, số liệu, rủi ro.
- Đạt khi: ước tính tiết kiệm được tính từ số giờ của Ngày 26 và kết quả eval của Tuần 5.

**Ngày 28 · Pilot 4 tuần**
- Việc: chia thành 4 tuần, mỗi tuần có mục tiêu và tiêu chí go/no-go.
- Đạt khi: mọi tiêu chí đo được bằng số (ví dụ: chính xác ≥ 90% trên 30 case).

**Ngày 29 · Runbook bàn giao**
- Việc: hướng dẫn vận hành `fde-lab/`: cách chạy, cách xử lý lỗi, cách chạy test.
- Đạt khi: người chưa từng biết hệ thống làm theo được.

**Ngày 30 · Demo và tổng kết**
- Việc: chọn 1 tính năng mạnh nhất để demo cho khách giả lập, so trước và sau bằng số liệu từ 30 case.
- Đạt khi: demo chạy được và có số liệu trước/sau.
