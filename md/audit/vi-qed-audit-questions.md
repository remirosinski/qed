# Audit với QED

Bảng tiêu chí kiểm định sau đây đưa một dự án số qua lăng kính của 8+1 Định luật. Mỗi Định luật đặt ra vài câu hỏi chẩn đoán và đề xuất những đòn bẩy của nó, những hướng hành động chứ không phải các thiết lập của buồng lái. Có 2 cách dùng, tùy theo thời gian bạn có: chỉ đọc các câu hỏi, vốn đã đủ để làm lộ ra điều chưa ai nhìn tới, và chấm điểm từ 0 đến 5 cho từng Định luật, việc này cho ra hồ sơ của dự án và cho phép so sánh nó với chính nó, 6 tháng sau.

Nó cũng phù hợp với cách dùng mà cuốn sách này đề cao: hãy giao văn bản của nó cho một trợ lý, cùng với những gì bạn biết về dự án của mình, và sau khi tự mình trả lời, hãy yêu cầu trợ lý trả lời đến lượt nó để xem nó tìm ra gì. Bạn giữ quyền quyết định, nó giữ danh sách. Trước khi giao dự án cho nó, hãy xóa các tên riêng: mục “[Đặt câu hỏi cho cuốn sách này bằng AI](https://github.com/remirosinski/qed/blob/main/md/vi-quantum-expansive-design-qed.md#passage-interroger_ce_livre_avec_une_ia)” cho biết điều gì cần giữ lại ở phía bạn.

## Định luật 0: ý định trước tiên
*Mọi thứ bắt đầu từ một ý định, trước cả màn hình đầu tiên. Niềm tin được thiết kế ngay từ khởi nguyên.*

Câu hỏi
- Ý định có được viết ra trước bản mockup đầu tiên không?
- Ta có biết vì sao sản phẩm tồn tại, và cho ai, trước khi chọn giải pháp không?
- Niềm tin có được thiết kế ngay từ đầu không?

Đòn bẩy
- Diễn đạt ý định và vấn đề trước mọi giao diện.
- Phân biệt điều ta biết với điều ta giả định.

## Định luật 1: nội dung và hình thức cùng nhau
*Nội dung và hình thức không thể tách rời. Thiết kế và code cũng vậy.*

Câu hỏi
- Thiết kế và code có được nghĩ cùng nhau không?
- Một quyết định giao diện có biết chi phí xây dựng của nó, và một lựa chọn code có biết tác động của nó lên giao diện không?
- Nợ trải nghiệm có được gọi tên và chủ động chọn không?

Đòn bẩy
- Ngôn ngữ chung giữa thiết kế ↔ phát triển (token, hệ thống dùng chung).
- Quyết định khoản nợ khi đã hiểu rõ, trả dần ở mỗi vòng lặp.
- Làm cho việc từ chối, hủy đăng ký và chấm dứt hợp đồng đơn giản như việc đồng ý, đăng ký và đặt mua.

## Định luật 2: ảnh hưởng của bối cảnh
*Bối cảnh thay đổi mọi điều ta trải qua với một giao diện. Một trải nghiệm tốt biết thích ứng, và vẫn dùng được khi điều kiện xấu đi.*

Câu hỏi
- Trải nghiệm có đáp ứng bối cảnh quan sát được (nơi chốn, thời điểm, thiết bị, mạng, văn hóa) thay vì một người dùng trung bình không?
- Sản phẩm có còn dùng được khi mạng chậm hoặc khi sự chú ý bị cuốn đi nơi khác không?
- Sản phẩm có giới hạn mình ở bối cảnh nó quan sát được, không đoán một trạng thái bên trong không?

Đòn bẩy
- Thiết kế các trường hợp suy giảm như những trường hợp hàng đầu.
- Dựa vào điều quan sát được, không dựa vào suy luận mong manh.

## Định luật 3: nhất quán ở mọi cấp độ
*Cùng những motif lặp lại từ chi tiết đến hệ thống. Có những lớp tiến hóa nhanh, có những lớp tiến hóa chậm.*

Câu hỏi
- Các motif có nhất quán từ thành phần đến toàn bộ hệ thống không?
- Ta có biết điều gì có thể thay đổi nhanh và điều gì phải giữ ổn định không?
- Một thay đổi cục bộ có tôn trọng toàn bộ hệ thống không?

Đòn bẩy
- Nhất quán nhờ các motif tái sử dụng.
- Tách các lớp nhanh khỏi các lớp chậm, tôn trọng từng nhịp độ.

## Định luật 4: tiếp cận cho mọi người
*Trải nghiệm hướng tới những con người rất đa dạng, và từ nay cả máy móc. Con người trước tiên.*

Câu hỏi
- Ta có biết thiết kế này loại trừ ai (khuyết tật, bối cảnh, văn hóa) không?
- Công cụ tìm kiếm, trợ lý và tác tử có đọc, trích dẫn và sử dụng được sản phẩm không?
- Khi một AI hành động, ta có biết ai quyết định và ai chịu trách nhiệm không?

Đòn bẩy
- Trước hết hãy làm cho sản phẩm tiếp cận được với con người. Những gì bạn làm sau đó cho máy móc cũng sẽ có lợi cho họ.
- Kiến trúc trách nhiệm: khả năng đảo ngược, khả năng truy vết, quyền hạn theo vai trò của AI.

## Định luật 5: ký ức
*Ta nhớ đỉnh điểm và đoạn kết. Cảm xúc làm nên ký ức.*

Câu hỏi
- Đỉnh điểm và phần kết của trải nghiệm có được thiết kế không?
- Sự cộng hưởng được tìm kiếm có phục vụ người dùng, mà không giữ chân họ trái với lợi ích của họ không?
- Máy có thừa nhận điều nó không biết, thay vì tâng bốc hay bịa ra không?

Đòn bẩy
- Chăm chút những khoảnh khắc chuyển giao (onboarding, kết thúc, thành công).
- Thừa nhận giới hạn của mình, tạo những khoảng nghỉ, mời người dùng đi xem nơi khác.
- Đưa mỗi thủ thuật thuyết phục qua phép thử tấm kính: nó còn hiệu quả không nếu người đó nhìn thấy nó, và khi đó họ có thể cưỡng lại nó không?

## Định luật 6: thích ứng liên tục
*Một sản phẩm sống luôn để ngỏ. Nó học hỏi và đổi mới, mà không bao giờ làm người sử dụng mất phương hướng.*

Câu hỏi
- Sản phẩm có học hỏi mà không làm người dùng mất phương hướng không?
- Sự thích ứng có tuân theo những quy tắc mà nhóm làm chủ không?
- Người dùng có giữ được các mốc định hướng khi mọi thứ xung quanh thay đổi không?

Đòn bẩy
- Thích ứng có điều khiển: quy tắc tường minh, điểm mốc ổn định.
- Tiến hóa mà không phá vỡ bản đồ tư duy của người dùng.

## Định luật 7: mạng lưới sống
*Không sản phẩm nào tồn tại một mình. Sự tiết chế là một hành động thiết kế.*

Câu hỏi
- Ta có biết tác động của sản phẩm lên hệ sinh thái của nó và lên các sản phẩm khác không?
- Chi phí năng lượng có được cân nhắc, nhất là với các tác vụ xử lý bằng tác tử không?
- Điều thu được về chu kỳ làm việc có được đặt lên bàn cân với năng lượng nó tiêu tốn không?

Đòn bẩy
- Xem hiệu ứng mạng lưới và ngoại ứng như một phần của sản phẩm bàn giao.
- Cân nhắc một cách tường minh chi phí năng lượng.

## Định luật 8: giao diện ẩn mình
*Ở đỉnh cao nghệ thuật của mình, giao diện lùi lại. Nhưng cái vô hình phải luôn dễ hiểu và nằm trong tầm kiểm soát.*

Câu hỏi
- Những gì ẩn đi có còn dễ hiểu với người dùng không?
- Người dùng có giữ được quyền kiểm soát đối với những gì được quyết định mà không có họ không?
- Sự ẩn mình có làm nhẹ việc thực thi mà không che giấu quyết định không?

Đòn bẩy
- Làm hiện ra phần cốt yếu của những gì đang vận hành phía sau hậu trường.
- Giữ gìn quyền kiểm soát và khả năng giành lại quyền chủ động.

---

## Biểu đồ radar 8+1 Định luật

Chấm điểm một Định luật là đặt nó trên một thang từ 0 đến 5, cùng một thang cho cả 8+1 Định luật. Mỗi điểm mô tả điều nhóm thực sự làm:

- 0: chưa ai nghĩ đến.
- 1: có bàn đến, chưa làm gì.
- 2: có làm, thỉnh thoảng.
- 3: có làm, và đã kiểm tra một lần.
- 4: được duy trì lâu dài.
- 5: được duy trì, được đo lường, và phép đo đã từng làm thay đổi một quyết định.

Điểm số không nói câu trả lời có tốt hay không. Nó nói nhóm đã xử lý câu hỏi đến mức nào. Để chấm điểm một Định luật, hãy lấy 3 câu hỏi của nó lần lượt từng câu. Với mỗi câu, hãy tìm xem ai đã đặt ra nó, điều gì đã được làm, và điều gì chứng minh, một tài liệu, một màn hình, một con số. Sau đó đặt nó lên thang. Định luật nhận điểm của câu hỏi yếu nhất. Không tính trung bình: một câu hỏi ở mức 1 không được bù bằng 2 câu hỏi ở mức 5. Một câu hỏi gồm nhiều ý nhận điểm của ý yếu nhất. Một câu hỏi không áp dụng cho sản phẩm của bạn thì gạch bỏ, và không tính.

**Một ví dụ, Định luật 0 của cổng đặt phòng họp** (ví dụ của radar và của trang quyết định). Ý định có được viết ra trước bản mockup đầu tiên không? Có, một ghi chú đặt khung có ghi ngày, được đọc lại ở mỗi phiên bản: được duy trì lâu dài, 4. Ta có biết vì sao sản phẩm tồn tại, và cho ai, trước khi chọn giải pháp không? Các phàn nàn ở quầy lễ tân được đếm mỗi tháng, và con số này đã từng khiến một tính năng bị bỏ: 5. Niềm tin có được thiết kế ngay từ đầu không? Các dữ liệu được lưu giữ đã được liệt kê từ đầu, và danh sách được rà soát ở mỗi phiên bản: 4. Vậy Định luật 0 được 4, điểm của câu hỏi yếu nhất. Ta ghi nó lên trục Định luật 0 của radar.

Một ví dụ thứ hai, Định luật 4 của cùng cổng này. Ta có biết cổng loại trừ ai không? Một lượt đặt phòng đã thất bại khi dùng bàn phím, có bàn đến, chưa sửa gì, vậy là 1. Các trợ lý có đọc được cổng không? Các thẻ đánh dấu sạch sẽ, đã kiểm tra một lần, vậy là 3. Không AI nào hành động trong cổng, và câu hỏi thứ ba bị gạch bỏ. Định luật 4 được 1.

Một quy tắc cuối cùng giữ cho thang đo trung thực. Điều bạn giả định mà không thể chứng minh vẫn chỉ là giả định, và điểm số dừng ở đó. Một điểm số không có quan sát không vượt quá 2.

**Bạn kiểm định từ bên ngoài?** Những gì bạn có thể tự làm và tự thấy trong ứng dụng được tính là một quan sát: một thao tác thành công hay thất bại, một lần chờ được bấm giờ, một màn hình được chụp lại. Những gì cần đến nhóm vẫn là giả định, và không vượt quá 2. Khi đó radar nói lên điều người dùng trải qua, chứ không phải điều nhóm đã muốn. 9 bước của “[Kiểm định không có nhóm (từ bên ngoài)](https://github.com/remirosinski/qed/blob/main/md/vi-quantum-expansive-design-qed.md#kiểm-định-không-có-nhóm-từ-bên-ngoài)” đưa ra một phép thử cho mỗi Định luật, và cách đọc thang đo khi không có nhóm.

Sau đó hãy ghi lại 9 điểm số. Trên radar, mỗi Định luật có trục riêng: đánh dấu điểm trên trục, rồi nối 9 điểm lại. Hình dạng vẽ nên dấu ấn của dự án, và các chỗ lõm cho thấy cần hành động ở đâu trước. Nếu một AI đã mở dự án và tự chấm điểm, hãy vẽ đường của nó bằng một màu khác: một chênh lệch từ 2 điểm trở lên cần được thảo luận, và ta giữ điểm thấp hơn trong 2 điểm chừng nào chưa đi kiểm tra thực tế. Nếu nó chỉ có bản mô tả của bạn, hãy giữ các phản bác của nó, chứ không giữ đường của nó. Trong ví dụ ở các trang để in, AI là một tác tử đã mở code và các màn hình của cổng.

Radar không phải là một điểm tổng: 2 dự án có tổng điểm gần nhau có thể có điểm mạnh và điểm yếu trái ngược. Ta đọc các chỗ lõm, không đọc mức trung bình. Nhắm đến điểm 5 ở mọi nơi không phải là mục tiêu. Một sản phẩm chọn những Định luật quan trọng với nó, tùy theo đối tượng, chi phí, thời hạn hay quy định: một công cụ nội bộ do 10 chuyên gia sử dụng không có những đòi hỏi của một dịch vụ công. Điều quan trọng là biết vì sao một điểm số vẫn thấp, và đã chọn điều đó. Các thang đo khác của cuốn sách không được lẫn với thang này. Các đòn bẩy của buồng lái, cũng như việc bạn thực hành AI tác tử, nằm ở một nấc có tên gọi: ta xác định chúng đang ở nấc nào, không chấm điểm chúng. Chỉ số Đức hạnh, trên thang 100, là một chỉ báo được đo, không phải một thiết lập.

### **Cuốn sách này, ở mọi định dạng**

Ấn bản tiếng Việt này được cung cấp tự do, cho con người cũng như cho những trợ lý của họ. Nhẹ nhất là bản Markdown. Đây là 3 định dạng:

* **PDF** (18 MB): https://github.com/remirosinski/qed/blob/main/pdf/vi-quantum-expansive-design-qed.pdf

* **EPUB** (3 MB): https://github.com/remirosinski/qed/blob/main/epub/vi-quantum-expansive-design-qed.epub

* **Markdown** (0,9 MB), để đọc và để AI truy vấn: https://github.com/remirosinski/qed/blob/main/md/vi-quantum-expansive-design-qed.md

Tham chiếu lượng tử của cuốn sách: **UFE-R-202612292005-QED**

Đây là số của phiên bản này: chữ viết tắt của phương trình trong sách, ngày giờ, rồi chữ viết tắt của phương pháp.
