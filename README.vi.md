# VRAM GPU Desk 2.0

[English](README.md) · [Русский](README.ru.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [中文](README.zh.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [العربية](README.ar.md) · [हिन्दी](README.hi.md) · [Tiếng Việt](README.vi.md)

**Theo dõi bộ nhớ và điều khiển nhiệt độ GPU NVIDIA cục bộ cho Windows x64. Chỉ hỗ trợ NVIDIA; không hỗ trợ GPU AMD hoặc Intel.**

## Ứng dụng dùng để làm gì

- **Theo dõi và giải phóng VRAM NVIDIA trên Windows.** Buộc đóng ứng dụng để giải phóng VRAM, kể cả bằng các nút nhanh một lần nhấp có thể cấu hình, gắn với đúng phiên tiến trình đã chọn.
- **Quản lý các ứng dụng cùng tranh VRAM.** Dành cho nhiều tác vụ đồng thời: mô hình cục bộ sinh mã, tạo ảnh và video, phiên âm và phân tích dữ liệu.
- **Điều chỉnh nhiệt độ và làm mát từ từ.** Điều chỉnh nhiệt độ GPU linh hoạt qua các giới hạn công suất và xung nhịp được hỗ trợ, đồng thời làm mát GPU khi tải nặng lẫn nhàn rỗi.
- **Chế độ khẩn cấp khi quá nhiệt.** Một chế độ tùy chọn có thể buộc đóng ứng dụng tải nặng GPU để giảm tải. Chế độ này TẮT ở mỗi lần mở; việc buộc đóng có thể làm mất công việc chưa lưu.

## Tính năng chính

- Bảng điều khiển **Turbo** hiển thị biểu đồ nhỏ bên cạnh các đồng hồ đo mức sử dụng VRAM, tải GPU và nhiệt độ. Mỗi quạt có biểu tượng riêng và số vòng quay mỗi phút (RPM).

- Cột thời gian riêng theo giờ và phút, sắp xếp theo số và giữ bộ đếm khi làm mới.

- Một tiến trình điều khiển chung, loại bỏ các tiến trình phụ trùng lặp trước đây.

- Chọn một hoặc nhiều hàng bằng Ctrl/Shift rồi nhấp chuột phải để buộc giải phóng khỏi bộ nhớ ngay; bỏ bốn nút thao tác cũ bên dưới bảng.

- Giới hạn công suất tải GPU độc lập (0 = Auto), phản hồi nhiệt mỗi 500 ms và tắt tiếng cảnh báo hiện tại của MSI MPG Ai1300TS một lần.

- Năm chỉ báo lớp phủ trong suốt cho VRAM, GPU, nhiệt độ, CPU và RAM; CPU màu xanh ngọc biển, RAM màu xanh nõn chuối, tiêu đề COMP dùng chung ở giữa.

- Bảy ô số dùng nút −/+ nhỏ gọn, đơn vị ngay trong ô và viền nhấn màu mảnh; đổi tương phản theo giao diện và hiển thị giá trị nhiệt độ đặt cao bằng chữ đỏ.

- Liên tục thử khôi phục điều khiển an toàn và tự đóng cảnh báo sau khi xác nhận phục hồi; nhật ký ghi sự kiện điều khiển, trạng thái ô chọn và thay đổi nhiệt độ từ 78 °C. Dòng nguồn phân biệt giá trị lớn nhất ở chân với tổng của đầu nối.

- Tùy chọn công suất nguồn và dòng điện của tối đa hai đầu nối GPU theo mẫu và cảm biến hỗ trợ; mặc định TẮT.
- Tương phản chữ lớp phủ tự động mặc định BẬT; khi tắt có thể chọn chữ sáng hoặc tối thủ công.

- Giám sát cục bộ VRAM, tải và nhiệt độ NVIDIA, RAM hệ thống và mức dùng CPU, với biểu đồ và thanh theo lõi.
- Bộ nhớ GPU theo tiến trình, tìm kiếm, sắp xếp và xuất CSV UTF-8.
- Điều khiển nhiệt độ và làm mát nhàn rỗi theo khả năng được từng GPU báo cáo.
- Bốn nút một lần nhấp có thể cấu hình, gắn với đúng phiên bản tiến trình; tính năng kết thúc khẩn cấp tùy chọn luôn TẮT khi khởi động ứng dụng.
- 10 ứng dụng đứng đầu theo mức sử dụng VRAM đã ghi trong 30 ngày.
- 12 ngôn ngữ, hai giao diện, khay hệ thống và tùy chọn khởi động cùng Windows.
- Hai bảng NVIDIA với thiết lập độc lập; điều khiển GPU thứ hai là tính năng thử nghiệm.
- Cảnh báo mất điều khiển và thử lại thủ công; khôi phục BẬT cho cài đặt mới, giữ lựa chọn TẮT đã lưu.

Phiên bản **2.0** · [Bộ cài Windows](downloads/VRAM-GPU-Desk-2.0-Setup-x64.exe) · [ZIP bộ cài](downloads/VRAM-GPU-Desk-2.0-Installer.zip)


**RAM, CPU và giám sát nguồn thông minh/AI tùy chọn**

- RAM: đã dùng/tổng GiB, bộ nhớ khả dụng và biểu đồ năm phút.
- CPU: tải tổng thể và thanh tải mỗi nhân vật lý; không có nhiệt độ CPU.
- Nguồn thông minh/AI tương thích: watt đầu ra và dòng tối đa hai cổng nguồn GPU vật lý khi có dữ liệu; mặc định TẮT.

Tương thích: cảm biến MSI MPG Ai1300TS đã được xác minh trên phần cứng; Ai1600TS và một số Corsair HXi/RMi, Thermaltake DPS G/iRGB PLUS có bộ đọc giao thức đủ điều kiện nhưng chưa kiểm chứng phần cứng.

## Điểm mới trong 2.0 — bảng điều khiển Turbo

**Một hoặc hai card NVIDIA.** Bạn có thể so sánh số liệu hiện tại với xu hướng gần đây và điều chỉnh chế độ làm mát trong cùng một cửa sổ. Mỗi card có đồng hồ và cài đặt riêng. Các chỉ số chung của RAM, CPU và bộ nguồn nếu bật theo dõi chỉ xuất hiện một lần.

**Dòng điện tại đầu nối bộ nguồn.** Với các bộ nguồn tương thích như MSI MPG Ai1300TS, bảng hiển thị giá trị dòng điện cao nhất trong số các chân cắm hoặc tổng dòng điện của đầu nối nếu không có dữ liệu từng chân. Ở mức **12 A**, biểu tượng ngọn lửa màu cam xuất hiện. Khi vượt **12 A**, cả ngọn lửa và chữ số đều chuyển sang màu đỏ. Dấu hiệu này không thay đổi giới hạn phần cứng hay cài đặt bảo vệ.

_Ảnh chụp màn hình sử dụng số liệu mô phỏng._

![Một card NVIDIA · Graphite](images/dashboard-graphite.png)

[Một card NVIDIA · System](images/turbo-2.0-system.png)

![Hai card NVIDIA · Graphite](images/turbo-2.0-dual.png)

## Mới trong 1.29.1 — thời gian chạy từ ngày tiến trình Windows thực tế

**Sửa thời gian của tiến trình thực tế.** Bộ phân tích nay chấp nhận định dạng ngày Microsoft/.NET do trình hỗ trợ Windows trả về, cùng dấu thời gian ISO. Trước đây, thời điểm tạo Windows hợp lệ có thể xuất hiện thành **—** trong cột thời gian.

Quy tắc đếm được giữ nguyên: tiến trình đã chạy khi mở VRAM được tính từ lúc mở VRAM; tiến trình sau đó được tính từ lúc tạo. Vẫn hiển thị giờ và phút, sắp xếp theo số và làm mới không đặt lại bộ đếm. Định dạng nhận dạng tiến trình gốc và các thao tác tiến trình được giữ nguyên.

Ví dụ tổng hợp về cột thời gian đã sửa, với công suất PSU và dòng điện các đầu nối được bật.

**So sánh các phiên bản chạy của cùng một ứng dụng.** Với các phiên được mở trong phiên VRAM hiện tại, thời gian chạy dài hơn giúp nhận biết phiên bắt đầu sớm hơn. Nếu cả hai đã chạy trước khi mở VRAM, thời gian hiển thị bằng nhau và không cho biết thứ tự khởi động thực tế.

![Graphite — 1.29.1](images/process-runtime-1.29.1-graphite.png)

[System — 1.29.1](images/process-runtime-1.29.1-system.png)

## Mới trong 1.29 — thời gian chạy trong danh sách tiến trình GPU

**Giờ và phút cho từng tiến trình.** Cột riêng hiển thị thời gian mỗi ứng dụng hoặc tiến trình chủ dịch vụ chạy trong phiên VRAM hiện tại. Tiến trình đã chạy trước khi mở VRAM được tính từ lúc mở VRAM; tiến trình mới được tính từ thời điểm tạo riêng của nó.

**Danh tính tiến trình và sắp xếp theo số.** Làm mới, lọc và sắp xếp không đặt lại bộ đếm. PID được tái sử dụng được phân biệt bằng danh tính tiến trình; các dòng cùng một tiến trình trên nhiều GPU có cùng thời gian. Khởi động lại VRAM bắt đầu lượt đếm mới. Thời điểm tạo không có hoặc không hợp lệ sẽ hiển thị **—**.

Với dịch vụ, giá trị thuộc tiến trình chủ, không phải bộ đếm riêng của dịch vụ được khởi động lại trong máy chủ dùng chung. Bộ điều khiển hợp nhất từ 1.28, giải phóng cưỡng bức nhiều dòng và các nút nhanh tùy chỉnh vẫn được giữ. Đóng cưỡng bức có thể làm mất công việc chưa lưu.

Ví dụ tổng hợp: cột thời gian và thẻ PSU đang bật với công suất và dòng điện của cả hai đầu nối.

![Graphite — 1.29](images/process-runtime-1.29-graphite.png)

[System — 1.29](images/process-runtime-1.29-system.png)

## Mới trong 1.28 — bộ điều khiển thống nhất và loại bỏ tiến trình trùng lặp

**Một bộ điều khiển cho các mô-đun.** `VRAM-Desk-Control.exe` quản lý nhiệt độ, quạt, cảm biến bộ nguồn và trạng thái giấy phép cục bộ. Bốn EXE phía khách riêng biệt được bỏ; các kênh độc lập chuyển vào Probe đang có. Giao diện Java khởi chạy mà không có tiến trình đóng gói bổ sung (`win.norestart=true`).

**Giảm từ 15 xuống 4 tiến trình trên máy đã cài đặt.** Với một GPU NVIDIA và tất cả mô-đun, đã xác nhận giao diện, Probe, ControlTask và Control. Một bộ điều khiển chung không có nghĩa toàn bộ ứng dụng chỉ dùng một tiến trình Windows. Bốn tác vụ Windows cũ được kiểm tra rồi chuyển sang một tác vụ Control.

Giữ nguyên kiểm tra đường dẫn, hàm băm, danh tính tiến trình, ACL và khôi phục điều khiển. Hai phiên GPU và mất kết nối đã được thử bằng kênh cách ly và mô phỏng; điều khiển GPU thứ hai vẫn mang tính thử nghiệm. Giữ nguyên chọn nhiều hàng và thao tác nhanh của 1.27.

Hình ảnh thể hiện giao diện hiện tại với giá trị tổng hợp. Số tiến trình thực tế được kiểm tra riêng trên máy đã cài đặt.

![Graphite — 1.28](images/control-processes-1.28-graphite.png)

[System — 1.28](images/control-processes-1.28-system.png)

## Mới trong 1.27 — giải phóng nhiều tiến trình qua menu ngữ cảnh

**Nhiều hàng, một thao tác.** Chọn một hoặc nhiều hàng bằng Ctrl/Shift rồi nhấp chuột phải và chọn “Buộc giải phóng khỏi bộ nhớ”. Thao tác bắt đầu ngay, không yêu cầu xác nhận. Công việc chưa lưu có thể bị mất.

**Đúng phiên bản tiến trình và dịch vụ được hỗ trợ.** Ứng dụng kết thúc đúng các phiên bản tiến trình đã chọn. Dịch vụ được hỗ trợ có tiến trình riêng được dừng qua trình quản lý dịch vụ Windows; chỉ xác nhận thành công sau khi phiên bản tiến trình ban đầu đã thoát. Tiến trình hệ thống được bảo vệ và tiến trình chủ dùng chung của dịch vụ vẫn được bảo vệ. Windows và trình điều khiển có thể giải phóng VRAM sau đó, nên số liệu bộ nhớ có thể chưa giảm ngay.

**Bảng gọn hơn và kết quả rõ ràng.** Bỏ bốn nút thao tác cũ bên dưới bảng; giữ nguyên các nút nhanh có thể cấu hình. Vùng chọn được giữ khi làm mới nếu vẫn còn đúng các phiên bản tiến trình đó. Bộ đếm và chi tiết từng hàng cho biết thao tác nào thành công.

Minh họa giao diện với dữ liệu tổng hợp; không kết thúc tiến trình thật để tạo những hình này.

![Graphite: menu ngữ cảnh](images/process-release-1.27-graphite.png)

[System: menu ngữ cảnh](images/process-release-1.27-system.png)

## Mới trong 1.26 — giới hạn công suất tải và phản hồi nhiệt nhanh hơn

Giới hạn công suất tải GPU độc lập: 0 là Auto, lấy 80% giới hạn công suất hiện tại được đọc khi kết nối điều khiển, tuân theo mức tối thiểu của phần cứng và giữ nguyên giới hạn thấp hơn đã có. Giá trị watt chỉ định rõ được áp dụng ở lần kết nối điều khiển tiếp theo. Phản hồi nhiệt gốc chạy mỗi 500 ms để giảm công suất nhanh và điều chỉnh xung sớm hơn, sau đó phục hồi chậm. Chỉ riêng dữ liệu UI quá cũ không làm tạo lại bộ điều khiển.

Thời hạn RPC của UI là 3 giây, khoảng chờ UI là 4 lần kiểm tra, thời hạn heartbeat gốc là 20 giây. Khi heartbeat hết hạn, các mức giới hạn bảo vệ vẫn được giữ; điều này không bảo đảm điều khiển chủ động vô thời hạn, xử lý trình điều khiển bị treo hay ngăn xung quá độ của PSU.

MSI MPG Ai1300TS có thao tác tắt tiếng cảnh báo hiện tại một lần, dùng lại lệnh MSI PSU MUTE. Hộp kiểm tự đặt lại sau thao tác. Đây không phải tắt tiếng vĩnh viễn, không có thao tác bật tiếng đã xác minh và không tự thử lại khi kết quả chưa chắc chắn. Cần DLL MSI Center đã cài đặt và khớp mã băm cố định; các cơ chế bảo vệ phần cứng không đổi. Không tuyên bố đã thử còi thực tế.

So sánh mô phỏng bước tải đạt 400 W sau 10 giây thay vì 40 giây chỉ là ví dụ mô hình. Bản 1.26 đã cài đặt đọc lại 460 W từ mức 575 W trong trạng thái nhàn rỗi thực tế và giữ mục tiêu 73 °C; đó không phải bằng chứng hiệu quả nhiệt dưới tải thật. Điều khiển GPU thứ hai vẫn là thử nghiệm. Hình dưới đây là minh họa tổng hợp do chúng tôi tạo.

![Graphite — 1.26](images/control-1.26-graphite.png)

![System — 1.26](images/control-1.26-system.png)

## Mới trong 1.25 — CPU và RAM trên lớp phủ

Lớp phủ trong suốt có năm chỉ báo dạng cốc: VRAM, GPU, TEMP, rồi CPU và RAM sau một khoảng cách nhỏ. Tiêu đề COMP nằm chính giữa phía trên hai chỉ báo mới. CPU có màu xanh ngọc biển, RAM có màu xanh nõn chuối; phông chữ và kích thước cốc GPU được giữ nguyên.

CPU và RAM hiển thị phần trăm sử dụng hệ thống từ cùng dữ liệu đã kiểm tra của bảng điều khiển chính, không hiển thị nhiệt độ CPU. Dữ liệu thiếu hoặc quá cũ được hiển thị bằng — thay vì 0%. Với hai GPU NVIDIA, nhóm COMP dùng chung chỉ xuất hiện một lần cạnh GPU đầu tiên; GPU thứ hai vẫn có ba chỉ báo độc lập và chức năng điều khiển vẫn mang tính thử nghiệm.

Các hình dưới đây dùng số liệu minh họa tổng hợp, không phải kết quả kiểm thử phần cứng.

| Nền tối | Nền sáng |
| --- | --- |
| ![Nền tối](images/overlay-cpu-ram-dark.png) | ![Nền sáng](images/overlay-cpu-ram-light.png) |

![Hai GPU](images/overlay-two-gpus-1.25.png)

## Mới trong 1.24 — khởi động điều khiển GPU

Đã sửa lỗi đường dẫn dữ liệu được bảo vệ và quyền truy cập có thể ngăn bộ điều khiển GPU gốc khởi động khi chạy qua Trình lập lịch tác vụ Windows với môi trường tối giản. Các kiểm tra chủ sở hữu, quyền truy cập và khôi phục vẫn được giữ.

## Mới trong 1.23: ô nhập nhỏ gọn đồng nhất và màu cho giá trị nhiệt độ đã đặt

**Điều khiển nhỏ gọn, đồng nhất.** Cả bảy ô số đều có nút −/+, đơn vị như °C hoặc % ngay trong ô và đường nhấn màu mảnh: nhiệt độ mục tiêu, ngưỡng cảnh báo quá nhiệt, nhiệt độ làm mát nhàn rỗi, phần trăm tốc độ quạt tối thiểu, phần trăm tải GPU cho chế độ khẩn cấp, chu kỳ làm mới và tỷ lệ lớp phủ. Thao tác bàn phím và giới hạn mô hình động do phần cứng báo cáo được giữ nguyên. Hộp chọn ngôn ngữ, giao diện và GPU, ô tìm kiếm và trình sửa nút nhanh cũng dùng cùng kiểu nhấn màu.

**Tương phản theo giao diện.** System dùng ô trắng với chữ tối; Graphite dùng ô tối với chữ sáng. Trạng thái vô hiệu hóa, tiêu điểm, vùng chọn và danh sách thả xuống cũng khớp giao diện.

**Chữ đỏ biểu thị giá trị nhiệt độ đã đặt.** Nhiệt độ mục tiêu được cấu hình **trên 80 °C, tức từ 81 °C**, có chữ số đỏ. Ngưỡng cảnh báo quá nhiệt được cấu hình **từ 86 °C** cũng có chữ số đỏ. Đây là chỉ dẫn trực quan cho giá trị cài đặt, không phải cảnh báo nhiệt độ GPU tức thời. Thuật toán điều khiển, mục tiêu mặc định **78 °C**, ngưỡng cảnh báo mặc định **85 °C** và lựa chọn đã lưu không đổi. Các tính năng khôi phục điều khiển, nhật ký và dòng nguồn của 1.22 được giữ lại.

![Ô nhiệt độ trong giao diện sáng](images/temperature-fields-light.png)

![Ô nhiệt độ trong giao diện tối](images/temperature-fields-dark.png)




## Mới trong 1.22: khôi phục điều khiển liên tục, nhật ký ứng dụng và loại dòng điện rõ ràng

**Khôi phục điều khiển liên tục.** Khi bật khôi phục điều khiển cưỡng bức, ứng dụng thử sau 5, 10, 30 giây rồi tiếp tục mỗi 60 giây, không giới hạn số lần. Lựa chọn TẮT đã lưu được giữ nguyên. Cửa sổ cảnh báo không chặn chỉ tự đóng khi dữ liệu đo mới, hợp lệ xác nhận điều khiển đã phục hồi. Lựa chọn ô chọn cuối cùng được giữ qua quá trình dừng và khởi động lại. Chỉ tạo trình điều khiển mới sau khi xác nhận trình cũ đã dừng; các kiểm tra nhận dạng phần cứng, quyền sở hữu và an toàn vẫn bắt buộc. Điều này không ngăn MSI Afterburner hay bộ điều khiển khác truy cập GPU.

**Nhật ký ứng dụng.** Nút nhật ký mới ghi theo từng GPU: mất điều khiển, khôi phục, thử lại và trạng thái mọi ô chọn liên quan đến điều khiển. Nhật ký ghi mỗi thay đổi nhiệt độ nguyên từ **78 °C** trở lên và sự kiện trở về dưới 78 °C. Mỗi mục có dấu thời gian UTC và giờ địa phương. Tệp UTF-8 nằm tại `%LOCALAPPDATA%/VRAMDeskJava/logs/application.log`, tối đa 2 MiB mỗi tệp và năm tệp lưu trữ xoay vòng. Trình xem hiển thị 500 sự kiện gần nhất của phiên hiện tại; nút thư mục nhật ký mở nơi lưu cả các phiên trước.

**Dòng nguồn: lớn nhất hoặc tổng.** Với mỗi đầu nối nguồn GPU vật lý, chỉ cần một chân có số đo hợp lệ, ứng dụng hiển thị giá trị lớn nhất trong các chân đã biết, kể cả khi thiếu dữ liệu các chân còn lại. Khi không có thông tin từng chân, mới dùng tổng dòng đo được của đầu nối. Nhãn ghi rõ ‘lớn nhất’ hoặc ‘tổng’; số liệu chưa biết là dấu gạch ngang, số 0 thực vẫn hợp lệ. Chú giải giữ các giá trị chân có sẵn và tổng đầu nối; dòng đường nguồn không được coi là dòng của đầu nối.

**Nâng cấp từ 1.9.** Bản 1.9 cũ trong LocalAppData có thể vẫn đang chạy dù 1.22 đã cài đúng vào Program Files, khiến khay và giao diện hiển thị bản cũ cùng ít thiết lập hơn. Trước khi cài, hãy thoát bản cũ bằng menu khay, rồi cài và mở bằng lối tắt Start hiện tại. Kiểm tra **v1.22** trong cửa sổ chính; không khuyến nghị buộc kết thúc tiến trình.



![Nhật ký ứng dụng](images/application-log.png)

## Chỉ số RAM, CPU và bộ nguồn thông minh/AI

- **RAM hệ thống:** bộ nhớ vật lý đã dùng/tổng cộng theo GiB, phần trăm sử dụng, bộ nhớ khả dụng và biểu đồ lịch sử năm phút.
- **CPU:** phần trăm sử dụng tổng thể, số nhân vật lý và luồng logic, cùng thanh tải cho từng nhân vật lý. Chỉ hiển thị tải CPU, không hiển thị nhiệt độ CPU.
- **Bộ nguồn USB kỹ thuật số/thông minh/AI tương thích:** truy vấn cảm biến chỉ đọc hiển thị công suất đầu ra đo được khi thiết bị cung cấp và dòng điện của tối đa hai cổng nguồn GPU vật lý, gồm sáu dòng điện tiếp điểm mỗi cổng nếu hỗ trợ. Đã xác minh việc đọc cảm biến trên **MSI MPG Ai1300TS**. Giá trị tính toán được ghi riêng; dòng đường nguồn không phải dòng của một đầu nối riêng lẻ.

Giám sát nguồn có ô chọn riêng và **mặc định TẮT**. Khi tắt hoặc không phát hiện nguồn tương thích, thẻ nguồn được ẩn và các thẻ khác lấp đầy chiều rộng, không để ô trống. Sau khi phát hiện nguồn, nếu số liệu tạm thời không khả dụng, thẻ vẫn giữ lại với dấu gạch ngang.

Với hai GPU NVIDIA, các chỉ số RAM, CPU và nguồn dùng chung và chỉ xuất hiện một lần. Nhãn “AI” hay tên tiếp thị không bảo đảm tương thích; cần xác định đúng mẫu và giao thức. Xem [tương thích bộ nguồn](docs/psu-compatibility.md). Hình dùng giá trị trình diễn tổng hợp, không phải kết quả đo phần cứng.

![RAM, CPU và chỉ số nguồn tùy chọn](images/with-psu-strip.png)

[Không có nguồn: các thẻ khác mở rộng](images/without-psu-strip.png)

### Tương thích những bộ nguồn nào?

| Mẫu / định danh đủ điều kiện | Dữ liệu và kiểm chứng |
| --- | --- |
| MSI MPG Ai1300TS PCIE5 / Ai1600TS PCIE5 | Ai1300TS: cảm biến xác minh trên phần cứng, W đầu ra đo được và hai cổng với sáu dòng tiếp điểm mỗi cổng. Ai1600TS: bộ đọc và giao thức đủ điều kiện; chưa thử phần cứng. |
| Corsair HX750i, HX850i, HX1000i, HX1200i, HX1500i; RM650i, RM750i, RM850i, RM1000i | W đầu ra đo được; không có dòng từng cổng GPU. Bộ đọc đã triển khai, kiểm tra tổng hợp đạt; kiểm chứng phần cứng còn chờ. Chỉ các định danh USB trong danh sách đầy đủ. |
| Thermaltake DPS G / iRGB PLUS | Chỉ 264A:2329. Đầu ra ≈W được tính từ điện áp×dòng đường nguồn; không có dòng từng cổng GPU. Kiểm tra tổng hợp đạt; kiểm chứng phần cứng còn chờ. |
| NZXT E500 / E650 / E850 | Bộ đọc bổ sung một phần: cảm biến đường nguồn, không có tổng W đo được hay dòng cổng vật lý cho thẻ PSU. Kiểm tra tổng hợp đạt; không hỗ trợ thẻ đầy đủ. |

Chỉ nghiên cứu: chưa có bộ đọc 1.21 cho be quiet! Dark Power Pro 14 IO 1300W/1600W. Seasonic và ASUS chưa có bộ đọc đủ điều kiện. Nhãn “AI” không bảo đảm tương thích.

## Mới trong 1.21 — giám sát bộ nguồn tùy chọn và tương phản tự động

**Bố cục tùy chọn.** Khi giám sát nguồn TẮT hoặc không phát hiện nguồn tương thích, thẻ nguồn được ẩn và các thẻ khác dùng chiều rộng khả dụng, không để ô trống. Sau khi phát hiện nguồn, nếu số liệu tạm thời không khả dụng, thẻ vẫn hiển thị với dấu gạch ngang.

**Bảng điều khiển gọn hơn.** Đã bỏ thẻ “Thời gian VRAM > 50%” khỏi cả bố cục một và hai GPU. Giữ lại xếp hạng ứng dụng 30 ngày và lịch sử đã lưu.

**Giám sát bộ nguồn mặc định TẮT.** Một ô chọn riêng thêm thẻ nguồn bên cạnh các chỉ số hiện có, hiển thị công suất đầu ra khả dụng và dòng điện của tối đa hai đầu nối nguồn GPU thực tế. Dữ liệu thiếu hoặc cũ hiển thị —; dòng của đường nguồn không được coi là dòng của từng đầu nối. Thành phần chỉ đọc được bảo vệ được cài cùng lần thiết lập UAC duy nhất của ứng dụng, không giành quyền điều khiển GPU.

**Tương thích phụ thuộc từng mẫu.** Đã xác minh việc đọc cảm biến trên MSI MPG Ai1300TS. Ai1600TS đã được xác nhận về giao thức. Một số Corsair HXi/RMi, Thermaltake DPS G/iRGB PLUS và NZXT E bổ sung đã qua kiểm tra tổng hợp; kiểm chứng trên phần cứng thật còn chờ. Corsair cung cấp công suất đo được; tổng từ các đường nguồn Thermaltake được ghi rõ là tính toán; NZXT chỉ cung cấp dữ liệu đường nguồn, không tạo tổng giả. Đã nghiên cứu be quiet! Dark Power Pro 14 IO; chưa có bộ đọc đủ điều kiện cho Seasonic OptiGuard hoặc ASUS. Không tuyên bố hỗ trợ toàn bộ sáu thương hiệu. Xem [tương thích bộ nguồn](docs/psu-compatibility.md).

**Tương phản chữ tự động mặc định BẬT.** Chữ thích ứng với nền; tắt tùy chọn để chọn chữ sáng hoặc tối thủ công. Vẫn giữ nền trong suốt, chỉ báo nhỏ gọn, hai lớp phủ NVIDIA độc lập, nhấp đúp mở cửa sổ chính, vị trí và màu/âm thanh nhiệt độ.

Ảnh giao diện graphite bên dưới dùng dữ liệu trình diễn tổng hợp, gồm cả nguồn. Các thiết lập GPU, thao tác tiến trình, chế độ khẩn cấp và lựa chọn đã lưu giữ nguyên hành vi.


Hai GPU NVIDIA: có số liệu nguồn / không có nguồn tương thích.

![Có số liệu nguồn](images/dual-with-psu.png)

![Không có nguồn tương thích](images/dual-without-psu.png)

## 1.20.1

Nhấp đúp vào lớp phủ để mở cửa sổ chính.

## 1.20 — Bộ theo dõi GPU nổi

Bộ theo dõi nhỏ trong suốt trên cửa sổ Windows thông thường, không có bảng nền chung. Mỗi GPU NVIDIA có một lớp phủ riêng ≈164 × 114 pixel vật lý, tối đa hai card. Lưu vị trí riêng, cho phép kéo, khóa, đổi tỷ lệ và độ tương phản chữ. Mặc định ẩn, âm thanh bật và có thể tắt riêng. Dùng dữ liệu đo hiện có, không điều khiển GPU thêm.

Mức dùng VRAM và tải GPU; nhiệt độ: ≤40 xanh lá, 41–75 vàng, 76–81 cam, 82–86 đỏ, ≥87 nhấp nháy. Có âm báo từ 88 °C.

![ Bộ theo dõi GPU nổi ](images/floating-monitor-dark.png)



Dữ liệu minh họa tổng hợp và trạng thái điều khiển mô phỏng. Cả hai tùy chọn khẩn cấp đều TẮT mỗi lần mở. Khôi phục BẬT cho cài đặt mới; lựa chọn TẮT đã lưu được giữ lại.


> **Điều khiển GPU:** Điều khiển các tham số nhiệt độ GPU cần xác nhận UAC một lần khi cài thành phần điều khiển. Sau đó, bật điều khiển nhiệt độ và làm mát không yêu cầu UAC lần nữa. Chỉ giám sát thì không cần UAC.

> **Điều khiển GPU đồng thời:** Điều khiển các tham số nhiệt độ GPU có thể xung đột với chương trình khác đồng thời thay đổi công suất, xung nhịp hoặc tốc độ quạt, chẳng hạn MSI Afterburner. Chỉ sử dụng một bộ điều khiển đang hoạt động cho các tham số này. Cảnh báo này nói về việc thay đổi cài đặt đồng thời, không phải giám sát thụ động.


## Điểm mới trong 1.19: thích ứng từng thiết bị NVIDIA RTX 30, 40 và 50

**Dùng giới hạn thực tế, không đặt sẵn một mức watt cố định.** Mỗi phiên đọc giới hạn công suất của GPU đó và lưu giới hạn lúc bắt đầu làm trần phiên cùng mốc khôi phục, thay vì dùng mặc định nhà máy. Việc nhận phiên không ghi công suất hay xung nhịp ban đầu. Thay đổi công suất theo **1% giới hạn đầu phiên mỗi giây**, trong phạm vi thiết bị và trần phiên. Điều chỉnh xung nhịp dựa trên phạm vi hỗ trợ đã xác thực.

**Chỉ dùng điều khiển khả dụng.** Nếu không hỗ trợ điều khiển xung nhịp, chế độ chỉ điều chỉnh công suất vẫn có thể dùng nếu được hỗ trợ. Khi nhiệt độ hợp lệ, chế độ này có thể tiếp tục dù chưa biết tải GPU. Mục tiêu vượt giới hạn nhiệt phần cứng được báo cáo sẽ bị chặn; giới hạn thiếu vẫn là chưa biết. Tính năng không hỗ trợ vẫn hiện là không khả dụng. Khôi phục quạt độc lập với khôi phục máy khách công suất. BIOS, OEM, trình điều khiển và hạn chế của laptop có thể thay đổi khả năng; từng GPU được đánh giá riêng.

**Dữ liệu tham khảo không phải lệnh điều khiển.** [Tài liệu RTX 30 trở lên](docs/nvidia-rtx30-plus/README.md) và [CSV UTF-8](docs/nvidia-rtx30-plus/REFERENCE-GPUS.csv) gồm **45 nhóm mẫu/biến thể: 27 máy bàn và 18 laptop**. Đây là nhóm tài liệu tham khảo, không phải 45 phép thử phần cứng; công suất bo mạch và TGP laptop được công bố không phải thiết lập để thực thi. Dòng RTX 3060 Ti 200 W là thông số tham chiếu, không áp dụng cho mọi biến thể GDDR6X hoặc OEM.

**Vùng CPU gọn hơn khi có hai GPU.** Cạnh dưới thẻ CPU nay ngang với cạnh dưới bảng làm mát nhàn rỗi bên cạnh, phía trên các hàng khẩn cấp và khôi phục. RAM vẫn ở trên; tải CPU và thanh lõi vật lý vẫn hiển thị. Bố cục sáu thẻ cho một GPU không thay đổi.

## Điểm mới trong 1.18: mức dùng CPU và bố cục hai GPU rõ ràng hơn

**Tải CPU bên cạnh RAM hệ thống.** Thẻ CPU hiển thị mức dùng tổng thể, số lõi vật lý và luồng logic, và một thanh mức dùng tức thời cho mỗi lõi vật lý. Mỗi thanh gộp các luồng logic thuộc lõi đó; phần trăm tổng được tính có trọng số theo bộ xử lý logic. Số đo tích hợp của Windows không cần UAC bổ sung, trình điều khiển hay ứng dụng giám sát khác. Số đo thiếu, không hợp lệ hoặc cũ hơn sáu giây hiển thị **—** cùng các thanh lõi không khả dụng.

**Một GPU: sáu thẻ ở 1200×900.** Bốn thẻ GPU, RAM hệ thống và tải CPU cùng hiện trên màn hình. **Hai GPU NVIDIA: tối thiểu 1920×1050.** Mỗi GPU có khối bốn thẻ 2×2 riêng, số đo thẳng hàng và đầy đủ điều khiển. Các đường phân cách dọc mảnh ngăn vùng GPU với cột chung bên phải: RAM ở trên, thẻ CPU cao hơn ở dưới. RAM và CPU hệ thống chỉ xuất hiện một lần, không phụ thuộc lựa chọn GPU. Điều khiển GPU thứ hai vẫn mang tính thử nghiệm.

Cả ba chỉ báo quạt luôn thấy được nhờ xuống dòng khi thiếu chỗ. Logic điều khiển quạt không thay đổi. Giữ nguyên nút nhanh gọn, tên tiến trình dễ đọc và mọi cài đặt hiện có.

## Điểm mới trong 1.17: RAM hệ thống trong tầm mắt

Thẻ thứ năm **RAM hệ thống** hiển thị bộ nhớ vật lý đã dùng/tổng cộng theo GiB, phần trăm sử dụng, bộ nhớ khả dụng và biểu đồ năm phút. Tổng dung lượng là RAM vật lý Windows có thể dùng; đây là bộ nhớ hệ thống, khác với VRAM và giới hạn commit có tính tệp hoán trang.

Số đo RAM thuộc toàn bộ máy tính, không phụ thuộc GPU được chọn. Với hai bảng NVIDIA, bảng chính có năm thẻ còn bảng thứ hai giữ bốn thẻ GPU; RAM hệ thống chỉ xuất hiện một lần. Các điều khiển GPU hiện có vẫn được giữ lại.

RAM cập nhật theo chu kỳ làm mới hiện tại và không cần UAC. Số đo thiếu, không hợp lệ hoặc cũ hơn sáu giây hiển thị **—**, để trống đoạn biểu đồ thay vì tạo một giá trị giả.

## Điểm mới trong 1.16: khôi phục tin cậy hơn và tùy chọn thu nhỏ

**Khôi phục điều khiển được bật cho cài đặt mới hoặc khi chưa có mục này.** Lựa chọn được lưu riêng cho từng GPU; trạng thái TẮT đã lưu rõ ràng được giữ nguyên. Ứng dụng kết nối lại cùng card sau khoảng chờ và khi xác nhận máy khách cũ đã kết thúc. Tính năng này không tạo quyền điều khiển độc quyền trước MSI Afterburner hay bộ điều khiển khác.

**Chọn cách thu nhỏ cửa sổ.** “Thu nhỏ vào khay” mặc định bật. Tắt mục này để thu nhỏ bình thường vào thanh tác vụ Windows. Lựa chọn được lưu; khởi động cùng Windows vẫn là cài đặt độc lập.

**Giao tiếp tin cậy hơn và trạng thái rõ hơn.** Thời hạn yêu cầu Java nay là 7 giây, có khoảng đệm cho cửa sổ phản hồi 6 giây của kênh native. Watchdog native bắt đầu tính sau khi nhận quyền điều khiển GPU thành công; bảo vệ 6 giây vẫn giữ nguyên. Lỗi và số đo cũ không còn hiện như dữ liệu mới: RPM cũ được ẩn, thời gian chờ kết nối được phân biệt với thay đổi bên ngoài đã xác nhận. Nhật ký cục bộ có giới hạn lưu lỗi và siêu dữ liệu phản hồi chậm, không chứa bí mật kết nối.

## Điểm mới trong 1.15: bảng NVIDIA độc lập và khôi phục điều khiển

Hai GPU NVIDIA được hỗ trợ có số liệu riêng, mỗi GPU bốn biểu đồ và thiết lập điều khiển độc lập. **Điều khiển GPU NVIDIA thứ hai là tính năng thử nghiệm.** Một NVIDIA đi cùng AMD/Intel dùng một bảng NVIDIA. Bộ chọn GPU lọc danh sách tiến trình và lịch sử dùng chung; không đổi GPU mà bộ điều khiển đã gắn.

**Bốn nút nhanh gọn vẫn nằm trên một hàng ngang.** Menu `⋮` chung cho phép Gán/Gán lại, Đổi tên và Xóa từng ô, kể cả khi mục tiêu đã mất. Có thể đổi tên riêng mà không gắn lại; chữ vừa chiều rộng và chú giải giữ tên đầy đủ. Vẫn kiểm tra chính xác PID, thời điểm tạo và đường dẫn EXE.

**Khi mất điều khiển, ứng dụng hiện cảnh báo và thao tác thử lại thủ công. Trong 1.16, khôi phục BẬT cho cài đặt mới hoặc khi thiếu mục này, được lưu riêng theo GPU; lựa chọn TẮT đã lưu rõ ràng được giữ lại.** Thử lại theo nhịp 5/10/30/60 giây, yêu cầu máy khách cũ đã kết thúc và số liệu mới từ cùng GPU. Kiểm tra native về lease, quyền sở hữu, đọc lại và an toàn vẫn bắt buộc. Không thể độc quyền chặn MSI Afterburner hay bộ điều khiển khác. Cả hai tùy chọn khẩn cấp đều TẮT mỗi lần mở.

Đã kiểm tra cho 1.15: **2262 kiểm tra UI**, **215 native**, **61 vòng đời/I/O máy khách**, **48 khôi phục**, **167 tệp gói** và **93 lớp Java**. Kích thước tối thiểu: một GPU **1200×900**, hai bảng **1600×950**. Giữ quy trình cài đặt 1.14 đóng bản đang chạy khi được đồng ý và tùy chọn mở ứng dụng sau cài đặt được đánh dấu sẵn.

![NVIDIA GPU panels — demonstration](images/dual-gpu-graphite.png)

## Điểm mới trong 1.14

**1.12 – Graphite Studio:** Giao diện gọn hiển thị đủ 17 cài đặt và mười hai thao tác chính ở 1200×900, gồm bảy cột, sáu hàng tiến trình, bốn biểu đồ và lịch sử Top 10. Tên tiến trình dùng chữ đậm 14 pt, tương phản cao. Hồ sơ mới mặc định Graphite; lựa chọn System hoặc Graphite đã lưu rõ ràng được giữ nguyên.

**1.13 – hiển thị khoảng trễ:** Khoảng trễ cố định 4 °C được hiển thị; chú giải động minh họa 32→36 °C và 35→39 °C. Thuật toán làm mát không thay đổi.

**1.14 – cập nhật và mở ứng dụng:** Nếu phiên JVM thuộc ứng dụng đã xác minh chính xác còn chạy, bộ cài hỏi Có/Không/Hủy trước khi đóng. Windows Restart Manager dùng flags 0, không ép kết thúc. Bộ cài chờ các thành phần điều khiển thoát bình thường và tệp được mở khóa. Không, từ chối, hết thời gian hoặc tệp khóa sẽ chặn cập nhật; chế độ im lặng không tự đóng ứng dụng.

«Mở VRAM GPU Desk sau khi cài đặt» **được chọn sẵn** và có thể bỏ chọn. Trình khởi chạy cố định cho phép mở bình thường bằng token Medium của cùng người dùng; nếu thiếu ngữ cảnh này, hãy dùng lối tắt thường trong menu Start. Lựa chọn khởi động cùng Windows là riêng biệt và được giữ nguyên.

Đã xác minh 107 kiểm tra RM, 17 kiểm tra trình khởi chạy, chín ca tích hợp Pascal, 166 tệp, 88 lớp Java và khởi chạy gói qua đường dẫn Unicode.

## Chức năng

- Hiển thị VRAM vật lý đã dùng/còn trống, mức sử dụng GPU và nhiệt độ cùng biểu đồ lịch sử nhỏ.
- Liệt kê ứng dụng và dịch vụ cục bộ dùng bộ nhớ GPU, có tìm kiếm, sắp xếp và bộ lọc tùy chọn **trên 0,5 GiB**.
- Hiển thị mười ứng dụng đứng đầu và nhóm «Khác» bằng tỷ lệ chuẩn hóa của các mẫu bộ nhớ tiến trình quan sát trong 30 ngày qua. Tổng là 100%; đây là phân bổ lịch sử số đo, không phải các phần VRAM vật lý có thể cộng lại.
- Xuất báo cáo CSV UTF-8 đến đường dẫn cục bộ đã chọn.
- Lưu lựa chọn thu nhỏ vào khay hệ thống hoặc thanh tác vụ Windows thông thường, khôi phục cửa sổ hiện có khi chạy lại và tùy chọn khởi động cùng Windows.
- Có giao diện hệ thống và graphite tối, mười hai ngôn ngữ, cập nhật mỗi 1–5 giây, mặc định 2 giây.
- Điều khiển nhiệt độ mềm tùy chọn qua giới hạn công suất và xung nhân được hỗ trợ. Bảo vệ độc lập với chu kỳ cập nhật giao diện.
- Làm mát nhàn rỗi, số vòng/phút và biểu tượng quạt động. Cấu hình mới yêu cầu bật điều khiển nhiệt độ và làm mát nhàn rỗi; lựa chọn tắt thủ công đã lưu được giữ nguyên. Chỉ hiển thị điều khiển hoạt động sau kết nối đã xác nhận.
- Cảnh báo khi nhiệt độ cao hơn ngưỡng 75–92 °C đã chọn trong ít nhất mười giây. Đỉnh nhiệt ngắn không gây cảnh báo.
- Tùy chọn khẩn cấp riêng, ban đầu tắt, cho ứng dụng được chọn rõ ràng. Đóng/kết thúc có thể mất công việc chưa lưu; loại trừ tiến trình được bảo vệ hoặc không xác minh được.


## Bốn nút thao tác nhanh

Gán **Đóng ứng dụng** hoặc **Kết thúc tiến trình** cho một trong bốn nút nhỏ; thay đổi bằng menu `⋮` bên cạnh. Mỗi liên kết chỉ áp dụng cho phiên bản tiến trình đã chọn, nhận dạng bằng PID, thời điểm tạo và đường dẫn tệp thực thi. Khi tiến trình kết thúc, ứng dụng không tự chọn tiến trình khác hoặc PID được tái sử dụng.

Nút đã gán thực hiện bằng một lần nhấp **không xác nhận thêm**. Có thể mất công việc chưa lưu. Các kiểm tra gốc đối với tiến trình được bảo vệ, quan trọng hoặc không xác minh được vẫn giữ nguyên. Tùy chọn khẩn cấp riêng ban đầu tắt và vẫn chỉ áp dụng cho ứng dụng đã chọn.

![VRAM GPU Desk — giao diện hệ thống](images/dashboard-system.png)

## Khẩn cấp: kết thúc tiến trình có tải GPU cao — 1.11

Một tùy chọn **riêng, tắt ở mỗi lần khởi động**, có thể kết thúc các tiến trình có thể truy cập đang tải nặng GPU đã chọn sau ít nhất **mười giây** nhiệt độ xác nhận cao hơn ngưỡng quá nhiệt. Ngưỡng tải mặc định **20%**, chỉnh từ **10 đến 100%**; mỗi tiến trình phải giữ mức tải đó ít nhất **ba giây**. Đo GPU engine bận nhất của tiến trình, **không dùng lượng VRAM**.

**Cảnh báo: có thể kết thúc cả ứng dụng cần thiết lẫn không cần thiết và làm mất công việc chưa lưu.** Tùy chọn chỉ thực hiện một lần rồi tự tắt sau lần thử. Muốn thử lại phải chủ động bật lại. Không thể bật nếu chưa có dữ liệu tải tiến trình được xác nhận và cảm biến hợp lệ; dữ liệu không rõ hoặc cũ không cho phép kết thúc tiến trình.

GPU được gắn duy nhất; nhiệt độ và danh tính tiến trình được kiểm tra lại trước khi thực hiện. PID, thời điểm tạo, đường dẫn EXE và cùng handle tiến trình ngăn việc tự chọn PID đã tái sử dụng. Bỏ qua thành phần Windows/NVIDIA được bảo vệ, tiến trình quan trọng hoặc không xác minh được và chính tiện ích. Không kết thúc cây tiến trình, không dừng dịch vụ hay yêu cầu nâng quyền thêm. Tùy chọn khẩn cấp hiện có dành cho một ứng dụng đã chọn vẫn tách biệt. Đây là biện pháp bổ sung, không bảo đảm ngăn hư hại GPU.

Đã kiểm tra cho 1.11: 40 bài kiểm tra CPU gốc với hành động kết thúc mô phỏng, 256 kiểm tra Java/danh mục/bảo vệ, 673 kiểm tra giao diện trong 48 trường hợp bao phủ mười hai ngôn ngữ và hai giao diện, đọc bộ đếm PDH thật, rà soát mã gốc độc lập, đủ 164 tệp và hash broker, cài/gỡ cô lập và khởi chạy gói với Java đi kèm qua đường dẫn Unicode.

## Nhiệt độ mục tiêu và độ trễ chuyển trạng thái

Ngưỡng dừng/khởi động lại riêng và thời gian chờ ngắn tránh chuyển trạng thái liên tục khi số đo dao động.

| Cài đặt | Hoạt động thực tế | Lý do |
|---|---|---|
| Mục tiêu nhàn rỗi, mặc định **32 °C**, chỉnh 28–40 °C | Sau ba giây ở 32 °C hoặc thấp hơn khi nhàn rỗi, trở về AUTO của firmware. Làm mát khởi động lại ở 36 °C, tức mục tiêu +4 °C. Với mục tiêu 35 °C, khởi động lại ở 39 °C. | Khoảng trễ 4 °C tránh bật/tắt quạt liên tục. Firmware AUTO quyết định có dừng quạt hoàn toàn hay không. |
| Nhàn rỗi/có tải | Cho phép nhàn rỗi khi GPU dùng tối đa 10%; từ 15% dùng đường cong tải. Khoảng 11–14% giữ trạng thái trước. Không biết mức sử dụng: tiếp tục làm mát. | Tránh chuyển trạng thái vì dao động nhỏ. |
| Mục tiêu nhiệt độ mềm, 70–88 °C | Giới hạn công suất và xung nhân điều chỉnh dần theo xu hướng nhiệt. Nhiệt độ có thể thấp hơn hoặc tạm thời vượt mục tiêu. | Quán tính nhiệt, cảm biến và driver không cho phép trần nhiệt tuyệt đối. Đây là mục tiêu điều chỉnh, không phải ngắt khẩn cấp. |
| Cảnh báo quá nhiệt | Nhiệt độ phải cao hơn ngưỡng trong ít nhất mười giây. | Bỏ qua đỉnh nhiệt ngắn. |

Nhiệt độ nhàn rỗi **không phải** giới hạn khi tải kéo dài. Môi trường, firmware và driver ảnh hưởng nhiệt độ đạt được và phản ứng quạt. Không chạy đồng thời bộ điều khiển quạt/xung cạnh tranh trên cùng GPU.

## Phần cứng và yêu cầu

Dành cho NVIDIA GeForce **RTX 30 / 40 / 50**. Theo dõi và điều khiển phụ thuộc GPU và driver; chức năng không được hỗ trợ sẽ không khả dụng thay vì được mô phỏng.

Windows 10/11 x64, .NET Framework 4.8 và driver NVIDIA phù hợp. Có sẵn Java runtime, không cần cài Java riêng. Người dùng Windows đang đăng nhập phải là quản trị viên với token desktop được lọc thông thường. Bộ cài yêu cầu UAC một lần, đặt thành phần điều khiển trong thư mục Program Files cố định được bảo vệ; không hỗ trợ thông tin quản trị viên khác. Một tác vụ Windows được bảo vệ khởi động bộ điều khiển chung theo yêu cầu, với trình khởi chạy cố định và giao tiếp cục bộ có kiểu dữ liệu. Kênh đã cài được thiết kế để khởi động điều khiển không hỏi UAC lần nữa; nếu không xác thực được, điều khiển không khả dụng thay vì yêu cầu nâng quyền khác.

Không có danh sách cho phép theo phiên bản driver hoặc hash DLL. NVML hệ thống phải vượt qua kiểm tra chữ ký Windows ngoại tuyến với bên ký NVIDIA Corporation đã xác minh, đường dẫn an toàn và API cần thiết. Cập nhật driver không cần thêm phiên bản/hash. Thiếu dữ liệu tin cậy cục bộ có thể làm kiểm tra thất bại; ứng dụng không tải chứng chỉ hoặc driver.

## Cài đặt và quyền riêng tư

1. Tải bộ cài và so SHA-256 với [SHA256SUMS.txt](SHA256SUMS.txt).
2. Chạy bộ cài bình thường từ tài khoản quản trị đang đăng nhập và chấp nhận UAC. Nếu phiên riêng của ứng dụng còn chạy, hãy chọn có cho phép thoát bình thường hay không. Bộ cài chờ thành phần điều khiển thoát và tệp được mở khóa; Không, từ chối, timeout hoặc tệp khóa sẽ chặn cập nhật. Thư mục được bảo vệ là cố định.
3. Giữ lựa chọn mở sau khi cài đặt hoặc bỏ chọn. Nếu không có ngữ cảnh Medium phù hợp, mở lối tắt thường trong menu Start. Chọn GPU và kiểm tra trạng thái đã xác nhận. Cài đặt vẫn cục bộ, lựa chọn tắt đã lưu được giữ nguyên. Lần mở này không bật khởi động cùng Windows.

Ứng dụng dùng giao diện Windows/GPU cục bộ. Không thiết kế gửi telemetry, suy luận đám mây, tự cập nhật hoặc tải mô hình khi chạy. CSV, lịch sử và cài đặt ở cục bộ. Điều này **không bảo đảm** cách ly mạng toàn hệ thống hoặc hành vi driver bên thứ ba, chẩn đoán Windows hay phần mềm đồng bộ.

Bộ cài không có chữ ký. Phân phối ứng dụng dạng nhị phân đã biên dịch; **mã nguồn ứng dụng không được công bố trong kho này**. Bytecode Java không mã hóa và không bảo đảm chống dịch ngược. Thông báo giấy phép runtime bên thứ ba được giữ nguyên.

Ảnh chụp dùng dữ liệu minh họa tổng hợp và trạng thái điều khiển mô phỏng. Chúng minh họa giao diện, không chứng minh hoạt động hay hiệu năng phần cứng.

## Thay đổi trong 1.10

- Bốn nút tùy chỉnh gắn đúng phiên bản tiến trình, đóng/kết thúc bằng một nhấp, gán lại được và giữ kiểm tra gốc.
- Chú thích nhỏ hơn, chiều cao biểu đồ tăng từ 35 lên 55 pixel; giữ biểu tượng khay tương phản cao.
- Cài thành phần điều khiển được bảo vệ một lần qua UAC. Cấu hình nhiệt/nhàn rỗi mới bật; lựa chọn tắt thủ công đã lưu giữ nguyên.
- Sửa alias thận trọng: loại alias màn hình gián tiếp không render đã xác nhận, không gộp GPU vật lý riêng dựa vào tên hoặc bộ nhớ.
- Sửa cài đặt dở dang an toàn và báo giai đoạn, mã, HRESULT cụ thể khi thiết lập thành phần thất bại.
- Giữ hai giao diện, mười hai ngôn ngữ, lịch sử cục bộ, CSV UTF-8, danh tính GPU và quy tắc lease, watchdog, khôi phục hiện có.

Đã kiểm tra: 48 trường hợp giao diện cô lập trong mười hai ngôn ngữ và hai giao diện, biểu tượng, mặc định cài đặt, liên kết/thực thi nút nhanh, kiểm tra token CLR thực tế, đường dẫn Unicode, đủ 163 tệp và hash broker nhúng, cài/gỡ cô lập và đăng ký tác vụ tạm thời thực tế với quyền nâng cao, đọc lại XML/DACL, rollback và dọn dẹp. Các tác vụ **không chạy**; thử nghiệm không gọi tác vụ sản xuất.

Ảnh chụp là minh họa tổng hợp với điều khiển mô phỏng.

## Giấy phép

Được sử dụng miễn phí cho mục đích phi thương mại theo [PolyForm Noncommercial 1.0.0](LICENSE.md), với điều kiện tuân thủ các điều khoản và yêu cầu thông báo. Sử dụng thương mại cần được cho phép riêng. Đây không phải giấy phép mã nguồn mở; mã nguồn ứng dụng không được công bố. Giấy phép của runtime bên thứ ba không thay đổi.


![GPU × 2](images/dual-floating-monitors-dark.png)

[Nền sáng](images/floating-monitor-light.png) · [GPU × 2](images/dual-floating-monitors-light.png)

**1080p → ≈122 × 86 px · 1440p → ≈164 × 114 px · 2160p / 4K → ≈245 × 171 px**

## Ủng hộ dự án

Nếu VRAM GPU Desk hữu ích với bạn, bạn có thể [tự nguyện ủng hộ việc phát triển ứng dụng](https://github.com/2018-spec-fdsds/multiroute-downloader/blob/main/docs/support.md).

<img src="images/support-usdt-erc20.png" width="160" alt="QR code">

Quét mã QR bằng ví tương thích.
