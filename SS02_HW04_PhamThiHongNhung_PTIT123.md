Đáp án: B
Phân tích lý do lựa chọn

Phương án B thể hiện đúng trách nhiệm học thuật và vai trò của người học như một người kiểm chứng (Verifier) khi sử dụng AI.

Mặc dù AI có thể sinh ra mã nguồn hoạt động được, người học vẫn phải chịu trách nhiệm về tính đúng đắn và chất lượng kỹ thuật của bài làm. Trong lĩnh vực tài chính, việc sử dụng double hoặc float có thể tạo ra sai số do cách biểu diễn số thực trong hệ nhị phân. Vì vậy, giải pháp chuẩn trong Java là sử dụng lớp BigDecimal kết hợp với RoundingMode để đảm bảo độ chính xác khi tính toán tiền tệ.

Ngoài việc yêu cầu AI cải tiến mã nguồn, người học còn:

Tra cứu tài liệu Java chính thức để xác minh giải pháp.
Hiểu được lý do phải dùng BigDecimal.
Tự xây dựng các trường hợp kiểm thử với dữ liệu biên.
Xác nhận kết quả trước khi nộp bài.

Đây chính là tinh thần của Lesson 5: AI là công cụ hỗ trợ, không phải nguồn chân lý tuyệt đối. Người học phải kiểm chứng và chịu trách nhiệm với sản phẩm cuối cùng.

Nhược điểm của phương án A

Phương án A không phù hợp về mặt học thuật và kỹ thuật.

Lý do:

Tin tưởng hoàn toàn vào đầu ra của AI mà không kiểm chứng.
Chỉ dựa vào việc bài kiểm thử đơn giản của trường học chạy đúng.
Không đánh giá các rủi ro trong tình huống thực tế.

Hành vi này làm giảm vai trò tư duy phản biện của người học và đi ngược nguyên tắc kiểm chứng đầu ra AI. Một đoạn code có thể vượt qua một số test case nhưng vẫn sai về mặt thiết kế kỹ thuật.

Nhược điểm của phương án C

Phương án C còn tệ hơn vì thay double bằng float không giải quyết được vấn đề.

Lý do:

float cũng là kiểu dấu phẩy động và có độ chính xác thấp hơn double.
Sai số làm tròn vẫn tồn tại, thậm chí lớn hơn.
Không có bất kỳ hoạt động kiểm chứng hay tra cứu tài liệu nào.

Đây là ví dụ của việc chỉnh sửa mã nguồn theo cảm tính thay vì dựa trên kiến thức kỹ thuật và bằng chứng từ tài liệu chính thống.

Kết luận

Chọn phương án B

Vì đây là phương án duy nhất thể hiện đầy đủ:

Trách nhiệm học thuật.
Tư duy phản biện khi sử dụng AI.
Khả năng kiểm chứng đầu ra.
Tuân thủ tiêu chuẩn kỹ thuật thực tế trong lập trình tài chính.

Người học không chỉ sử dụng AI để tạo mã nguồn mà còn đóng vai trò kiểm duyệt viên cuối cùng, xác nhận rằng giải pháp là đúng, an toàn và phù hợp với yêu cầu nghiệp vụ trước khi nộp bài.