## 3.6 Tổng quan về Website

Trong bối cảnh xạ trị hiện đại, sự dịch chuyển từ các phác đồ phân liều quy ước (Conventionally Fractionated Radiotherapy – CFRT) sang các phác đồ giảm phân liều (Hypofractionated Radiotherapy – HFRT) và xạ trị định vị lập thể (SBRT/SABR) đã trở thành xu hướng chủ đạo tại các trung tâm ung bướu. Việc gia tăng liều trên mỗi phân liều đòi hỏi độ chính xác không chỉ về phân bố liều hình học mà còn về tính toán hiệu quả sinh học bức xạ. Một biến thiên nhỏ về liều vật lý ở dải phân liều cao có thể dẫn đến thay đổi phi tuyến tính lớn về Liều hiệu dụng sinh học (Biologically Effective Dose – BED) và Liều tương đương quy về phân liều 2 Gy (Equivalent Dose in 2 Gy fractions – EQD2), tác động trực tiếp đến khả năng kiểm soát khối u và nguy cơ biến chứng muộn trên cơ quan nguy cấp (Organs at Risk – OAR).

Nhằm số hóa các mô hình toán – sinh học nêu trên, phần mềm ứng dụng web BEDLab (Hệ thống Tính toán Sinh học Bức xạ) đã được nghiên cứu và phát triển bởi Nhóm 4 thuộc Bộ môn Vật lý Hạt nhân, Khoa Vật lý – Vật lý Kỹ thuật, Trường Đại học Khoa học Tự nhiên, Đại học Quốc gia Thành phố Hồ Chí Minh, dưới sự hướng dẫn chuyên môn của TS. Nguyễn Thị Cẩm Thu.

BEDLab được xây dựng dưới dạng một trang web tĩnh, vận hành trực tiếp trên trình duyệt và không cần cài đặt. Toàn bộ phép tính được thực hiện phía máy khách (client-side) bằng JavaScript, không gửi dữ liệu lên máy chủ. Giao diện sử dụng khung thiết kế Tailwind CSS nạp qua mạng phân phối nội dung (CDN) và bộ font Be Vietnam Pro, do đó cần kết nối Internet ở lần tải trang đầu tiên. Bố cục được thiết kế đáp ứng (responsive) theo ba ngưỡng màn hình, hiển thị được trên máy tính cá nhân, máy tính bảng và điện thoại di động.

Mục tiêu cốt lõi của hệ thống gồm bốn điểm:

- **Tự động hóa và chuẩn hóa quy trình tính toán sinh học bức xạ.** Hệ thống thay thế các bảng tính thủ công bằng thuật toán được mã hóa theo mô hình Tuyến tính – Bậc hai (Linear-Quadratic – LQ) và công thức Joiner hiệu chỉnh sai liều.
- **Tăng cường tính minh bạch trong kiểm soát chất lượng (Quality Assurance – QA).** Mỗi module đều có khối "Kiểm tra chéo công thức (QA)" hiển thị lại công thức gốc kèm một dòng thế số cụ thể, cho phép người dùng đối chiếu nhanh kết quả trước khi sử dụng.
- **Hỗ trợ nhập liệu nhanh.** Các nút chọn sẵn giá trị α/β theo mô (mô lành: 2 – 3 – 10 Gy; mô bướu: 1,5 – 4 – 10 Gy) và ba tổ hợp tham số tái sinh dựng sẵn ở Module 02 giúp giảm thao tác nhập liệu.
- **Hỗ trợ in và xuất PDF.** Mỗi module có nút "In / Xuất PDF" gọi hộp thoại in của trình duyệt; khi in, thanh điều hướng và các nút thao tác được tự động ẩn để bản in chỉ còn phần thông số và kết quả.

Về mặt tổ chức, giao diện gồm sáu tab: Trang chủ, Giới thiệu và bốn module tính toán. Tab Giới thiệu tóm tắt cơ sở lý thuyết mô hình LQ (công thức tỷ lệ sống sót, BED, EQD2) cùng bảng ý nghĩa tỷ số α/β theo nhóm mô. Mỗi module tính toán được bố cục thành ba cột: thông số đầu vào, kết quả kèm phần kiểm tra chéo, và đồ thị trực quan.

## 3.7 Chi tiết các module chức năng

Hệ thống BEDLab gồm bốn module chức năng, giải quyết bốn nhóm bài toán sinh học phóng xạ thường gặp trong thực hành lâm sàng. Cả bốn module dùng chung một bố cục ba cột và một quy ước hiển thị: kết quả được làm tròn hai chữ số thập phân; đơn vị của BED được ghi kèm chỉ số dưới là giá trị α/β tương ứng (ví dụ Gy₁₀, Gy₃, Gy₁,₅) nhằm tránh nhầm lẫn khi so sánh các BED khác thang.

### 3.7.1 BED không tính tái sinh (Module 01)

#### Cơ sở lý thuyết và mô hình toán học

Module 01 đánh giá hiệu quả sinh học của một phác đồ xạ trị trong điều kiện chưa xét yếu tố thời gian và sự tái tăng sinh tế bào. Cơ sở toán học là mô hình LQ, giả định xác suất sống sót của tế bào SF (Surviving Fraction) sau khi nhận liều tích lũy D qua n phân liều, mỗi phân liều d (Gy), tuân theo hàm mũ:

SF = exp(−αD − βdD)

Trong đó α (Gy⁻¹) đặc trưng cho tổn thương không thể sửa chữa, gây ra bởi một sự kiện tương tác đơn lẻ của hạt mang điện (tương ứng với đứt gãy chuỗi kép DNA trực tiếp); β (Gy⁻²) đặc trưng cho tổn thương dưới mức gây chết (Sublethal Damage – SLD), hình thành từ sự tích tụ của hai sự kiện tương tác riêng rẽ và có khả năng phục hồi nếu khoảng giãn cách đủ lớn.

Tỷ số α/β (Gy) là thông số sinh học cốt lõi phản ánh độ nhạy cảm của mô với kích thước phân liều. Về mặt đồ thị, α/β là giá trị liều mà tại đó tổn thương do thành phần tuyến tính αd bằng tổn thương do thành phần bậc hai βd².

Từ mô hình LQ, Liều hiệu dụng sinh học được định nghĩa:

BED = D · (1 + d/(α/β)) = n · d · (1 + d/(α/β))

Trong đó RE = 1 + d/(α/β) là Hệ số hiệu quả tương đối (Relative Effectiveness). Để quy đổi các phác đồ có phân liều khác nhau về cùng một mặt bằng so sánh chuẩn với phân liều quy ước 2 Gy/buổi, Liều tương đương EQD2 được xác định theo phương trình bảo toàn BED:

EQD2 = BED / (1 + 2/(α/β)) = D · (d + α/β) / (2 + α/β)

#### Quy trình nhập liệu

Người dùng nhập bốn thông số: số phân liều n, liều mỗi phân liều d (Gy), tỷ số α/β của mô lành và tỷ số α/β của mô bướu. Hai thông số α/β được nhập độc lập để cùng một phác đồ có thể đánh giá song song trên hai mô có độ nhạy cảm phân liều khác nhau.

Giá trị α/β tham khảo: khoảng 10 Gy với mô đáp ứng sớm và phần lớn u biểu mô; 2 – 3 Gy với mô lành đáp ứng muộn; 1,5 – 1,8 Gy với ung thư tuyến tiền liệt; 3,5 – 4,0 Gy với ung thư vú. Module cung cấp các nút chọn nhanh: mô lành 2 – 3 – 10 Gy (tủy sống, mô muộn, mô sớm) và mô bướu 1,5 – 4 – 10 Gy (tiền liệt tuyến, ung thư vú, u thường). Do mỗi lần chỉ nhập được một giá trị α/β mô lành, muốn đối chiếu đồng thời mô đáp ứng sớm và mô đáp ứng muộn, người dùng cần chạy module hai lần với hai giá trị tương ứng.

#### Kết quả đầu ra và trực quan hóa

Kết quả gồm tổng liều vật lý D = n·d, bốn chỉ số BED và EQD2 tính riêng cho mô lành và mô bướu, cùng một dòng kiểm tra chéo ghi lại phép thế số. Cột thứ ba hiển thị đồ thị với hai chế độ chuyển đổi:

- **So sánh liều:** biểu đồ cột đặt cạnh nhau năm đại lượng – tổng liều D, BED mô lành, EQD2 mô lành, BED mô bướu và EQD2 mô bướu.
- **Sống sót LQ:** hai đường cong SF theo liều chiếu, vẽ cho mô lành và mô bướu. Đường cong lõm xuống do khi liều tăng, thành phần bậc hai βd² chiếm ưu thế dần. Hai đường cong dùng chung một giá trị α minh họa nên chỉ có ý nghĩa so sánh định tính về hình dạng, không dùng để đọc giá trị SF tuyệt đối.

Ví dụ với thông số mặc định n = 20, d = 3,0 Gy, α/β mô lành = 3 Gy, α/β mô bướu = 1,5 Gy: tổng liều D = 60,00 Gy; BED mô lành = 120,00 Gy₃ và EQD2 = 72,00 Gy; BED mô bướu = 180,00 Gy₁,₅ và EQD2 = 77,14 Gy. Việc BED mô bướu lớn hơn BED mô lành phản ánh ưu thế của phác đồ giảm phân liều đối với cặp mô trong đó khối u có α/β thấp hơn mô lành lân cận.

### 3.7.2 BED có tính tái sinh (Module 02)

#### Cơ sở lý thuyết về hiện tượng tái tăng sinh tế bào

Trong xạ trị kéo dài, các tế bào gốc ung thư còn sống sót sau những tuần chiếu đầu tiên bị kích hoạt cơ chế tự vệ, dẫn đến hiện tượng tái tăng sinh với tốc độ tăng tốc (accelerated repopulation). Hiện tượng này khởi phát sau một thời gian trễ Tk (kick-off time), ví dụ Tk ≈ 21 – 28 ngày với ung thư biểu mô vảy vùng đầu – cổ.

Nếu tổng thời gian điều trị T (tính từ buổi chiếu đầu tiên đến buổi chiếu cuối cùng) vượt mốc Tk, một phần liều bức xạ sẽ bị triệt tiêu chỉ để bù đắp lượng tế bào u mới sinh ra. Tốc độ tổn thất được đặc trưng bởi hệ số K. Về mặt lý thuyết, K liên hệ với thời gian nhân đôi thế năng Tpot và độ nhạy cảm bức xạ qua hệ thức K = ln2/(α·Tpot); giá trị thực nghiệm điển hình K ≈ 0,5 – 0,9 Gy/ngày với u tăng sinh nhanh. Phương trình hiệu chỉnh có dạng:

BED_thực = n · d · (1 + d/(α/β)) − K · max(0, T − Tk)

EQD2_thực = BED_thực / (1 + 2/(α/β))

Hàm max(0, ·) bảo đảm khi T ≤ Tk thì số hạng hiệu chỉnh bằng 0, tức phác đồ hoàn tất trước mốc khởi phát tái sinh và không bị tổn thất BED.

#### Quy trình nhập liệu

Phần thông số khối u gồm n, d, α/β mô bướu, tổng thời gian điều trị T (ngày), thời điểm khởi phát tái sinh Tk (ngày) và hệ số tổn thất K (Gy/ngày). Ba tổ hợp dựng sẵn: "Ví dụ Đầu – Cổ" (T = 42; Tk = 28; K = 0,9), "Thông số giả định B" (42; 28; 0,2) và "Thông số giả định C" (42; 21; 0,5).

Phần thông số mô lành gồm liều mỗi buổi d_c (Gy), hệ số tái sinh K_c (Gy/ngày) và thời điểm T_k,c (ngày), phản ánh khả năng phục hồi khác biệt giữa mô lành và mô bướu. Hai nút chọn nhanh ứng với hai giả định: "Mô muộn" đặt K_c = 0 và T_k,c = 999 ngày, tức mô lành muộn không tái sinh trong thời gian điều trị; "Mô sớm" đặt K_c = 0,3 và T_k,c = 21 ngày.

#### Mô hình hiệu chỉnh cho mô lành

BED của mô lành được tính theo cùng dạng thức nhưng với bộ tham số riêng:

BED_lành = n · d_c · (1 + d_c/(α/β)_lành) − K_c · max(0, T − T_k,c)

Cần lưu ý một giả định của mô hình: số phân liều dùng cho mô lành lấy bằng n của phác đồ, tức ngầm định mô lành nhận liều d_c ở mọi buổi chiếu. Giả định này phù hợp khi cơ quan nguy cấp nằm trong hoặc sát thể tích đích; với cơ quan ở xa, d_c cần được hiểu là liều trung bình mỗi buổi mà cơ quan đó thực sự nhận.

#### Kết quả đầu ra và trực quan hóa

Kết quả khối u gồm bốn chỉ số: BED trước tái sinh, lượng BED hao hụt, BED thực tế và EQD2 sau tái sinh. Kết quả mô lành gồm ba dòng: BED trước tái sinh, BED hao hụt và BED sau hiệu chỉnh; module không xuất EQD2 cho mô lành. Cột thứ ba vẽ đồ thị BED theo tổng thời gian T: đường BED giữ nguyên mức lý thuyết từ ngày 0 đến mốc Tk, sau đó giảm tuyến tính với độ dốc −K, kèm một điểm đánh dấu giá trị BED tại thời điểm T đang xét.

Ví dụ với thông số mặc định n = 30, d = 2,0 Gy, α/β = 10 Gy, T = 42 ngày, Tk = 28 ngày, K = 0,9 Gy/ngày: BED trước tái sinh = 72,00 Gy₁₀; lượng hao hụt = 0,9 × (42 − 28) = 12,60 Gy₁₀; BED thực tế = 59,40 Gy₁₀; EQD2 sau tái sinh = 49,50 Gy. Như vậy 14 ngày kéo dài vượt mốc Tk làm mất 17,5% BED, tương đương khoảng 5,3 buổi chiếu 2 Gy (mỗi buổi 2 Gy tương ứng 2,4 Gy₁₀).

### 3.7.3 Chuyển đổi phác đồ (Module 03)

#### Cơ sở toán học của chuyển đổi đồng hiệu quả sinh học

Bài toán đặt ra: từ phác đồ gốc n₁ phân liều với liều mỗi buổi d₁, tìm phác đồ mới n₂ phân liều với liều mỗi buổi d₂ sao cho hiệu quả kiểm soát khối u không đổi, tức BED₁ = BED₂:

n₁ · d₁ · (1 + d₁/(α/β)) = n₂ · d₂ · (1 + d₂/(α/β))

Module cung cấp hai chế độ giải tích:

- **Cố định n₂, tìm d₂.** Đưa phương trình về dạng bậc hai theo d₂:

  (n₂/(α/β)) · d₂² + n₂ · d₂ − BED₁ = 0

  Nghiệm dương của phương trình:

  d₂ = [ −n₂ + √( n₂² + 4·(n₂/(α/β))·BED₁ ) ] / ( 2·n₂/(α/β) )

- **Cố định d₂, tìm n₂.** Số phân liều mới xác định bằng phép chia trực tiếp:

  n₂ = BED₁ / [ d₂ · (1 + d₂/(α/β)) ]

#### Quy trình nhập liệu

Người dùng nhập n₁, d₁ và một giá trị α/β tham chiếu duy nhất (nút chọn nhanh 1,5 – 3 – 4 – 10 Gy), chọn chế độ chuyển đổi bằng nút radio, sau đó nhập n₂ (chế độ 1) hoặc d₂ (chế độ 2). Ô nhập ứng với chế độ không chọn được ẩn đi.

#### Kết quả đầu ra

Bảng so sánh đặt song song phác đồ gốc và phác đồ mới theo năm dòng: số buổi, liều mỗi buổi, tổng liều vật lý D, BED và EQD2. Bên dưới là một dòng nhận xét nêu mức chênh lệch tổng liều vật lý giữa hai phác đồ trong khi BED được giữ nguyên, một dòng kiểm tra chéo và biểu đồ cột so sánh ba nhóm đại lượng (D, BED, EQD2) giữa hai phác đồ.

Ví dụ với phác đồ vú quy ước 25 × 2,0 Gy (D₁ = 50,00 Gy) và α/β = 4 Gy: BED₁ = 50 × (1 + 2/4) = 75,00 Gy₄, EQD2₁ = 50,00 Gy. Chuyển sang 15 phân liều, nghiệm phương trình cho d₂ = 2,90 Gy/buổi, tổng liều D₂ = 43,48 Gy; BED₂ = 75,00 Gy₄ và EQD2₂ = 50,00 Gy, tức hiệu quả trên khối u được bảo toàn trong khi tổng liều vật lý giảm 6,52 Gy.

#### Lưu ý về mô lành phản ứng muộn

Do module dùng một giá trị α/β tham chiếu duy nhất, bảng kết quả chỉ phản ánh hiệu quả trên mô có α/β đang chọn. Để đánh giá tác động lên mô lành phản ứng muộn, cần chạy lại module với α/β = 3 Gy và so sánh cặp EQD2 thu được.

Nguyên lý của bước kiểm tra này: mô lành muộn có α/β rất thấp nên rất nhạy với kích thước phân liều. Khi chuyển từ phác đồ phân liều nhỏ sang phác đồ có d₂ > d₁, BED trên khối u được giữ nguyên nhưng EQD2 tác động lên mô lành muộn luôn tăng. Với ví dụ trên, chạy lại ở α/β = 3 Gy cho thấy EQD2 mô lành muộn tăng từ 50,00 Gy lên 51,30 Gy dù tổng liều vật lý giảm. Đây là cơ sở để nhà vật lý y khoa phải siết chặt các ràng buộc thể tích – liều (DVH constraints) trên cơ quan nguy cấp khi giảm số phân liều.

### 3.7.4 Sửa sai phân liều và bù gián đoạn điều trị (Module 04)

Module 04 xử lý hai tình huống sự cố ngoài kế hoạch, chuyển đổi qua lại bằng hai nút con: chiếu sai liều ở một số phân liều đầu, và gián đoạn đợt điều trị.

#### Tình huống A – Sửa sai phân liều theo phương pháp Joiner

Ký hiệu: P là tổng liều kế hoạch (Gy), p là liều mỗi buổi theo kế hoạch (Gy), E là tổng liều đã chiếu sai thực tế (Gy), e là liều mỗi buổi của phần chiếu sai (Gy). Số buổi kế hoạch là P/p và số buổi đã chiếu sai là E/e.

Yêu cầu đặt ra là phần còn lại phải bù sao cho tổng tổn thương sinh học khi kết thúc liệu trình bằng đúng kế hoạch. Gọi D_bù là tổng liều còn phải chiếu và d_bù là liều mỗi buổi của phần bù, điều kiện bảo toàn BED là:

P·(1 + p/(α/β)) − E·(1 + e/(α/β)) = D_bù·(1 + d_bù/(α/β))

Khai triển và nhóm theo hai số hạng độc lập với α/β:

(P − E − D_bù) + [ P·p − E·e − D_bù·d_bù ] / (α/β) = 0

Phương trình chỉ nghiệm đúng với mọi giá trị α/β khi cả hai số hạng cùng triệt tiêu, tức:

D_bù = P − E

d_bù = (p·P − e·E) / (P − E)

n_bù = D_bù / d_bù

Đây là nội dung của phương pháp Joiner: thay vì giải theo một giá trị α/β giả định, phương pháp chọn cặp (D_bù, d_bù) sao cho hệ số của cả α lẫn β đều được bảo toàn, nhờ đó kết quả không phụ thuộc α/β của mô. Hệ quả là một phác đồ bù duy nhất đúng cho cả mô bướu và mô lành.

Hệ thống nhận bốn thông số P, p, E, e và xuất tổng liều bù, liều mỗi buổi bù, số buổi bù chính xác, một khối khuyến nghị thực hành, một dòng kiểm tra chéo và biểu đồ cột so sánh tổng liều kế hoạch với tổng liều thực tế sau bù.

Ví dụ với P = 60 Gy, p = 2,0 Gy, E = 15 Gy, e = 3,0 Gy: D_bù = 45,00 Gy; d_bù = (2,0×60 − 3,0×15)/45 = (120 − 45)/45 = 1,67 Gy; n_bù = 45/1,67 = 27 buổi.

**Lưu ý thực hành.** Số buổi bù tính được có thể không nguyên và có thể khác số buổi còn lại theo lịch ban đầu. Trong ví dụ trên, kế hoạch gồm 30 buổi và đã chiếu sai 5 buổi, nghĩa là chỉ còn 25 buổi theo lịch, nhưng phương pháp Joiner yêu cầu 27 buổi, đưa tổng số buổi lên 32. Hệ thống xuất số buổi dưới dạng số thực để người dùng chủ động quyết định; việc làm tròn số buổi và tính lại liều mỗi buổi là bước thủ công, cần kiểm tra lại BED sau khi làm tròn và cân nhắc ảnh hưởng của việc kéo dài tổng thời gian điều trị.

#### Tình huống B – Bù gián đoạn điều trị ngoài kế hoạch

Khi bệnh nhân phải tạm dừng xạ trị đột xuất (hỏng máy, nghỉ lễ kéo dài, tác dụng phụ cấp tính nặng), hiện tượng tái sinh bùng phát tế bào u trong những ngày nghỉ làm suy giảm tổng BED diệt u một lượng:

ΔBED = K · ΔT

Module nhận số buổi kế hoạch n, liều mỗi buổi d, α/β, số buổi đã chiếu, số ngày nghỉ thêm ΔT, hệ số K và số buổi còn lại n_bù. BED mục tiêu và BED đã đạt tại thời điểm xét:

BED_mục tiêu = n · d · (1 + d/(α/β))

BED_đã đạt = n_đã · d · (1 + d/(α/β))

Lượng BED cần bù trong n_bù buổi còn lại:

BED_cần = BED_mục tiêu − BED_đã đạt + K · ΔT

Liều mỗi buổi mới d_mới là nghiệm dương của phương trình bậc hai:

(n_bù/(α/β)) · d_mới² + n_bù · d_mới − BED_cần = 0

Hệ thống xuất lượng BED cần bù thêm, liều mỗi buổi mới, một khối khuyến nghị phác đồ bù, một dòng kiểm tra chéo và biểu đồ cột xếp chồng thể hiện phần liều đã chiếu và phần liều cần bù so với kế hoạch gốc.

Ví dụ với n = 33, d = 2,0 Gy, α/β = 10 Gy, đã chiếu 15 buổi, ΔT = 7 ngày, K = 0,6 Gy/ngày và n_bù = 18 buổi: BED_mục tiêu = 79,20 Gy₁₀; BED_đã đạt = 36,00 Gy₁₀; phần hao hụt = 4,20 Gy₁₀; BED_cần = 47,40 Gy₁₀; giải phương trình cho d_mới = 2,16 Gy/buổi.

**Lưu ý về an toàn.** Việc nâng liều mỗi buổi để bù lượng BED đã mất làm tăng đồng thời BED trên mô lành phản ứng muộn, vì mô này có α/β thấp và rất nhạy với kích thước phân liều. Do đó sau khi áp dụng phác đồ bù, cần tính lại EQD2 của mô lành với α/β = 3 Gy và đối chiếu với ràng buộc DVH đã duyệt. Nếu liều mỗi buổi vượt ngưỡng an toàn, nên ưu tiên bổ sung buổi chiếu vào cuối tuần thay vì tiếp tục tăng liều mỗi buổi.
