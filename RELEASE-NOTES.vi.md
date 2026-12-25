# VRAM GPU Desk 2.0

## Điểm mới trong 2.0 — bảng điều khiển Turbo

Bảng điều khiển **Turbo** hiển thị biểu đồ nhỏ bên cạnh các đồng hồ đo mức sử dụng VRAM, tải GPU và nhiệt độ. Mỗi quạt có biểu tượng riêng và số vòng quay mỗi phút (RPM).

**Một hoặc hai card NVIDIA.** Bạn có thể so sánh số liệu hiện tại với xu hướng gần đây và điều chỉnh chế độ làm mát trong cùng một cửa sổ. Mỗi card có đồng hồ và cài đặt riêng. Các chỉ số chung của RAM, CPU và bộ nguồn nếu bật theo dõi chỉ xuất hiện một lần.

**Dòng điện tại đầu nối bộ nguồn.** Với các bộ nguồn tương thích như MSI MPG Ai1300TS, bảng hiển thị giá trị dòng điện cao nhất trong số các chân cắm hoặc tổng dòng điện của đầu nối nếu không có dữ liệu từng chân. Ở mức **12 A**, biểu tượng ngọn lửa màu cam xuất hiện. Khi vượt **12 A**, cả ngọn lửa và chữ số đều chuyển sang màu đỏ. Dấu hiệu này không thay đổi giới hạn phần cứng hay cài đặt bảo vệ.

_Ảnh chụp màn hình sử dụng số liệu mô phỏng._

![Một card NVIDIA · Graphite](images/turbo-2.0-graphite.png)

[Một card NVIDIA · System](images/turbo-2.0-system.png)

![Hai card NVIDIA · Graphite](images/turbo-2.0-dual.png)

[Windows x64 EXE](downloads/VRAM-GPU-Desk-2.0-Setup-x64.exe) · [ZIP](downloads/VRAM-GPU-Desk-2.0-Installer.zip)

# VRAM GPU Desk 1.29.1

## Mới trong 1.29.1 — thời gian chạy từ ngày tiến trình Windows thực tế

**Sửa thời gian của tiến trình thực tế.** Bộ phân tích nay chấp nhận định dạng ngày Microsoft/.NET do trình hỗ trợ Windows trả về, cùng dấu thời gian ISO. Trước đây, thời điểm tạo Windows hợp lệ có thể xuất hiện thành **—** trong cột thời gian.

Quy tắc đếm được giữ nguyên: tiến trình đã chạy khi mở VRAM được tính từ lúc mở VRAM; tiến trình sau đó được tính từ lúc tạo. Vẫn hiển thị giờ và phút, sắp xếp theo số và làm mới không đặt lại bộ đếm. Định dạng nhận dạng tiến trình gốc và các thao tác tiến trình được giữ nguyên.

Ví dụ tổng hợp về cột thời gian đã sửa, với công suất PSU và dòng điện các đầu nối được bật.

**So sánh các phiên bản chạy của cùng một ứng dụng.** Với các phiên được mở trong phiên VRAM hiện tại, thời gian chạy dài hơn giúp nhận biết phiên bắt đầu sớm hơn. Nếu cả hai đã chạy trước khi mở VRAM, thời gian hiển thị bằng nhau và không cho biết thứ tự khởi động thực tế.

![Graphite — 1.29.1](images/process-runtime-1.29.1-graphite.png)

[System — 1.29.1](images/process-runtime-1.29.1-system.png)

[Windows x64 EXE](downloads/VRAM-GPU-Desk-1.29.1-Setup-x64.exe) · [ZIP](downloads/VRAM-GPU-Desk-1.29.1-Installer.zip)

# VRAM GPU Desk 1.29

## Mới trong 1.29 — thời gian chạy trong danh sách tiến trình GPU

**Giờ và phút cho từng tiến trình.** Cột riêng hiển thị thời gian mỗi ứng dụng hoặc tiến trình chủ dịch vụ chạy trong phiên VRAM hiện tại. Tiến trình đã chạy trước khi mở VRAM được tính từ lúc mở VRAM; tiến trình mới được tính từ thời điểm tạo riêng của nó.

**Danh tính tiến trình và sắp xếp theo số.** Làm mới, lọc và sắp xếp không đặt lại bộ đếm. PID được tái sử dụng được phân biệt bằng danh tính tiến trình; các dòng cùng một tiến trình trên nhiều GPU có cùng thời gian. Khởi động lại VRAM bắt đầu lượt đếm mới. Thời điểm tạo không có hoặc không hợp lệ sẽ hiển thị **—**.

Với dịch vụ, giá trị thuộc tiến trình chủ, không phải bộ đếm riêng của dịch vụ được khởi động lại trong máy chủ dùng chung. Bộ điều khiển hợp nhất từ 1.28, giải phóng cưỡng bức nhiều dòng và các nút nhanh tùy chỉnh vẫn được giữ. Đóng cưỡng bức có thể làm mất công việc chưa lưu.

Ví dụ tổng hợp: cột thời gian và thẻ PSU đang bật với công suất và dòng điện của cả hai đầu nối.

![Graphite — 1.29](images/process-runtime-1.29-graphite.png)

[System — 1.29](images/process-runtime-1.29-system.png)

[Windows x64 EXE](https://github.com/2018-spec-fdsds/VRAM-GPU-Desk/releases/download/v1.29/VRAM-GPU-Desk-1.29-Setup-x64.exe) · [ZIP](https://github.com/2018-spec-fdsds/VRAM-GPU-Desk/releases/download/v1.29/VRAM-GPU-Desk-1.29-Installer.zip)

# VRAM GPU Desk 1.28

## Mới trong 1.28 — bộ điều khiển thống nhất và loại bỏ tiến trình trùng lặp

**Một bộ điều khiển cho các mô-đun.** `VRAM-Desk-Control.exe` quản lý nhiệt độ, quạt, cảm biến bộ nguồn và trạng thái giấy phép cục bộ. Bốn EXE phía khách riêng biệt được bỏ; các kênh độc lập chuyển vào Probe đang có. Giao diện Java khởi chạy mà không có tiến trình đóng gói bổ sung (`win.norestart=true`).

**Giảm từ 15 xuống 4 tiến trình trên máy đã cài đặt.** Với một GPU NVIDIA và tất cả mô-đun, đã xác nhận giao diện, Probe, ControlTask và Control. Một bộ điều khiển chung không có nghĩa toàn bộ ứng dụng chỉ dùng một tiến trình Windows. Bốn tác vụ Windows cũ được kiểm tra rồi chuyển sang một tác vụ Control.

Giữ nguyên kiểm tra đường dẫn, hàm băm, danh tính tiến trình, ACL và khôi phục điều khiển. Hai phiên GPU và mất kết nối đã được thử bằng kênh cách ly và mô phỏng; điều khiển GPU thứ hai vẫn mang tính thử nghiệm. Giữ nguyên chọn nhiều hàng và thao tác nhanh của 1.27.

Hình ảnh thể hiện giao diện hiện tại với giá trị tổng hợp. Số tiến trình thực tế được kiểm tra riêng trên máy đã cài đặt.

![Graphite — 1.28](images/control-processes-1.28-graphite.png)

[System — 1.28](images/control-processes-1.28-system.png)

[Windows x64 EXE](https://github.com/2018-spec-fdsds/VRAM-GPU-Desk/releases/download/v1.28/VRAM-GPU-Desk-1.28-Setup-x64.exe) · [ZIP](https://github.com/2018-spec-fdsds/VRAM-GPU-Desk/releases/download/v1.28/VRAM-GPU-Desk-1.28-Installer.zip)

# VRAM GPU Desk 1.27

## Mới trong 1.27 — giải phóng nhiều tiến trình qua menu ngữ cảnh

**Nhiều hàng, một thao tác.** Chọn một hoặc nhiều hàng bằng Ctrl/Shift rồi nhấp chuột phải và chọn “Buộc giải phóng khỏi bộ nhớ”. Thao tác bắt đầu ngay, không yêu cầu xác nhận. Công việc chưa lưu có thể bị mất.

**Đúng phiên bản tiến trình và dịch vụ được hỗ trợ.** Ứng dụng kết thúc đúng các phiên bản tiến trình đã chọn. Dịch vụ được hỗ trợ có tiến trình riêng được dừng qua trình quản lý dịch vụ Windows; chỉ xác nhận thành công sau khi phiên bản tiến trình ban đầu đã thoát. Tiến trình hệ thống được bảo vệ và tiến trình chủ dùng chung của dịch vụ vẫn được bảo vệ. Windows và trình điều khiển có thể giải phóng VRAM sau đó, nên số liệu bộ nhớ có thể chưa giảm ngay.

**Bảng gọn hơn và kết quả rõ ràng.** Bỏ bốn nút thao tác cũ bên dưới bảng; giữ nguyên các nút nhanh có thể cấu hình. Vùng chọn được giữ khi làm mới nếu vẫn còn đúng các phiên bản tiến trình đó. Bộ đếm và chi tiết từng hàng cho biết thao tác nào thành công.

Minh họa giao diện với dữ liệu tổng hợp; không kết thúc tiến trình thật để tạo những hình này.

![Graphite: menu ngữ cảnh](images/process-release-1.27-graphite.png)

[System: menu ngữ cảnh](images/process-release-1.27-system.png)

[Windows x64 EXE](https://github.com/2018-spec-fdsds/VRAM-GPU-Desk/releases/download/v1.27/VRAM-GPU-Desk-1.27-Setup-x64.exe) · [ZIP](https://github.com/2018-spec-fdsds/VRAM-GPU-Desk/releases/download/v1.27/VRAM-GPU-Desk-1.27-Installer.zip)

# VRAM GPU Desk 1.26

## Mới trong 1.26 — giới hạn công suất tải và phản hồi nhiệt nhanh hơn

Giới hạn công suất tải GPU độc lập: 0 là Auto, lấy 80% giới hạn công suất hiện tại được đọc khi kết nối điều khiển, tuân theo mức tối thiểu của phần cứng và giữ nguyên giới hạn thấp hơn đã có. Giá trị watt chỉ định rõ được áp dụng ở lần kết nối điều khiển tiếp theo. Phản hồi nhiệt gốc chạy mỗi 500 ms để giảm công suất nhanh và điều chỉnh xung sớm hơn, sau đó phục hồi chậm. Chỉ riêng dữ liệu UI quá cũ không làm tạo lại bộ điều khiển.

Thời hạn RPC của UI là 3 giây, khoảng chờ UI là 4 lần kiểm tra, thời hạn heartbeat gốc là 20 giây. Khi heartbeat hết hạn, các mức giới hạn bảo vệ vẫn được giữ; điều này không bảo đảm điều khiển chủ động vô thời hạn, xử lý trình điều khiển bị treo hay ngăn xung quá độ của PSU.

MSI MPG Ai1300TS có thao tác tắt tiếng cảnh báo hiện tại một lần, dùng lại lệnh MSI PSU MUTE. Hộp kiểm tự đặt lại sau thao tác. Đây không phải tắt tiếng vĩnh viễn, không có thao tác bật tiếng đã xác minh và không tự thử lại khi kết quả chưa chắc chắn. Cần DLL MSI Center đã cài đặt và khớp mã băm cố định; các cơ chế bảo vệ phần cứng không đổi. Không tuyên bố đã thử còi thực tế.

So sánh mô phỏng bước tải đạt 400 W sau 10 giây thay vì 40 giây chỉ là ví dụ mô hình. Bản 1.26 đã cài đặt đọc lại 460 W từ mức 575 W trong trạng thái nhàn rỗi thực tế và giữ mục tiêu 73 °C; đó không phải bằng chứng hiệu quả nhiệt dưới tải thật. Điều khiển GPU thứ hai vẫn là thử nghiệm. Hình dưới đây là minh họa tổng hợp do chúng tôi tạo.

![Graphite — 1.26](images/control-1.26-graphite.png)

![System — 1.26](images/control-1.26-system.png)

Windows x64 EXE (`VRAM-GPU-Desk-1.26-Setup-x64.exe`) · ZIP (`VRAM-GPU-Desk-1.26-Installer.zip`)

# VRAM GPU Desk 1.25

## Mới trong 1.25 — CPU và RAM trên lớp phủ

Lớp phủ trong suốt có năm chỉ báo dạng cốc: VRAM, GPU, TEMP, rồi CPU và RAM sau một khoảng cách nhỏ. Tiêu đề COMP nằm chính giữa phía trên hai chỉ báo mới. CPU có màu xanh ngọc biển, RAM có màu xanh nõn chuối; phông chữ và kích thước cốc GPU được giữ nguyên.

CPU và RAM hiển thị phần trăm sử dụng hệ thống từ cùng dữ liệu đã kiểm tra của bảng điều khiển chính, không hiển thị nhiệt độ CPU. Dữ liệu thiếu hoặc quá cũ được hiển thị bằng — thay vì 0%. Với hai GPU NVIDIA, nhóm COMP dùng chung chỉ xuất hiện một lần cạnh GPU đầu tiên; GPU thứ hai vẫn có ba chỉ báo độc lập và chức năng điều khiển vẫn mang tính thử nghiệm.

Các hình dưới đây dùng số liệu minh họa tổng hợp, không phải kết quả kiểm thử phần cứng.

| Nền tối | Nền sáng |
| --- | --- |
| ![Nền tối](images/overlay-cpu-ram-dark.png) | ![Nền sáng](images/overlay-cpu-ram-light.png) |

![Hai GPU](images/overlay-two-gpus-1.25.png)

Windows x64 EXE (`VRAM-GPU-Desk-1.26-Setup-x64.exe`) · ZIP (`VRAM-GPU-Desk-1.26-Installer.zip`)

# VRAM GPU Desk 1.24

## Mới trong 1.24 — khởi động điều khiển GPU

Đã sửa lỗi đường dẫn dữ liệu được bảo vệ và quyền truy cập có thể ngăn bộ điều khiển GPU gốc khởi động khi chạy qua Trình lập lịch tác vụ Windows với môi trường tối giản. Các kiểm tra chủ sở hữu, quyền truy cập và khôi phục vẫn được giữ.

Windows x64 EXE (`VRAM-GPU-Desk-1.26-Setup-x64.exe`) · ZIP (`VRAM-GPU-Desk-1.26-Installer.zip`)

# VRAM GPU Desk 1.23

## Mới trong 1.23: ô nhập nhỏ gọn đồng nhất và màu cho giá trị nhiệt độ đã đặt

**Điều khiển nhỏ gọn, đồng nhất.** Cả bảy ô số đều có nút −/+, đơn vị như °C hoặc % ngay trong ô và đường nhấn màu mảnh: nhiệt độ mục tiêu, ngưỡng cảnh báo quá nhiệt, nhiệt độ làm mát nhàn rỗi, phần trăm tốc độ quạt tối thiểu, phần trăm tải GPU cho chế độ khẩn cấp, chu kỳ làm mới và tỷ lệ lớp phủ. Thao tác bàn phím và giới hạn mô hình động do phần cứng báo cáo được giữ nguyên. Hộp chọn ngôn ngữ, giao diện và GPU, ô tìm kiếm và trình sửa nút nhanh cũng dùng cùng kiểu nhấn màu.

**Tương phản theo giao diện.** System dùng ô trắng với chữ tối; Graphite dùng ô tối với chữ sáng. Trạng thái vô hiệu hóa, tiêu điểm, vùng chọn và danh sách thả xuống cũng khớp giao diện.

**Chữ đỏ biểu thị giá trị nhiệt độ đã đặt.** Nhiệt độ mục tiêu được cấu hình **trên 80 °C, tức từ 81 °C**, có chữ số đỏ. Ngưỡng cảnh báo quá nhiệt được cấu hình **từ 86 °C** cũng có chữ số đỏ. Đây là chỉ dẫn trực quan cho giá trị cài đặt, không phải cảnh báo nhiệt độ GPU tức thời. Thuật toán điều khiển, mục tiêu mặc định **78 °C**, ngưỡng cảnh báo mặc định **85 °C** và lựa chọn đã lưu không đổi. Các tính năng khôi phục điều khiển, nhật ký và dòng nguồn của 1.22 được giữ lại.

![Ô nhiệt độ trong giao diện sáng](images/temperature-fields-light.png)

![Ô nhiệt độ trong giao diện tối](images/temperature-fields-dark.png)

Windows x64 EXE · ZIP

# VRAM GPU Desk 1.22

## Mới trong 1.22: khôi phục điều khiển liên tục, nhật ký ứng dụng và loại dòng điện rõ ràng

**Khôi phục điều khiển liên tục.** Khi bật khôi phục điều khiển cưỡng bức, ứng dụng thử sau 5, 10, 30 giây rồi tiếp tục mỗi 60 giây, không giới hạn số lần. Lựa chọn TẮT đã lưu được giữ nguyên. Cửa sổ cảnh báo không chặn chỉ tự đóng khi dữ liệu đo mới, hợp lệ xác nhận điều khiển đã phục hồi. Lựa chọn ô chọn cuối cùng được giữ qua quá trình dừng và khởi động lại. Chỉ tạo trình điều khiển mới sau khi xác nhận trình cũ đã dừng; các kiểm tra nhận dạng phần cứng, quyền sở hữu và an toàn vẫn bắt buộc. Điều này không ngăn MSI Afterburner hay bộ điều khiển khác truy cập GPU.

**Nhật ký ứng dụng.** Nút nhật ký mới ghi theo từng GPU: mất điều khiển, khôi phục, thử lại và trạng thái mọi ô chọn liên quan đến điều khiển. Nhật ký ghi mỗi thay đổi nhiệt độ nguyên từ **78 °C** trở lên và sự kiện trở về dưới 78 °C. Mỗi mục có dấu thời gian UTC và giờ địa phương. Tệp UTF-8 nằm tại `%LOCALAPPDATA%/VRAMDeskJava/logs/application.log`, tối đa 2 MiB mỗi tệp và năm tệp lưu trữ xoay vòng. Trình xem hiển thị 500 sự kiện gần nhất của phiên hiện tại; nút thư mục nhật ký mở nơi lưu cả các phiên trước.

**Dòng nguồn: lớn nhất hoặc tổng.** Với mỗi đầu nối nguồn GPU vật lý, chỉ cần một chân có số đo hợp lệ, ứng dụng hiển thị giá trị lớn nhất trong các chân đã biết, kể cả khi thiếu dữ liệu các chân còn lại. Khi không có thông tin từng chân, mới dùng tổng dòng đo được của đầu nối. Nhãn ghi rõ ‘lớn nhất’ hoặc ‘tổng’; số liệu chưa biết là dấu gạch ngang, số 0 thực vẫn hợp lệ. Chú giải giữ các giá trị chân có sẵn và tổng đầu nối; dòng đường nguồn không được coi là dòng của đầu nối.

**Nâng cấp từ 1.9.** Bản 1.9 cũ trong LocalAppData có thể vẫn đang chạy dù 1.22 đã cài đúng vào Program Files, khiến khay và giao diện hiển thị bản cũ cùng ít thiết lập hơn. Trước khi cài, hãy thoát bản cũ bằng menu khay, rồi cài và mở bằng lối tắt Start hiện tại. Kiểm tra **v1.22** trong cửa sổ chính; không khuyến nghị buộc kết thúc tiến trình.

Windows x64 EXE · ZIP

# VRAM GPU Desk 1.21

## Mới trong 1.21 — giám sát bộ nguồn tùy chọn và tương phản tự động

**Bố cục tùy chọn.** Khi giám sát nguồn TẮT hoặc không phát hiện nguồn tương thích, thẻ nguồn được ẩn và các thẻ khác dùng chiều rộng khả dụng, không để ô trống. Sau khi phát hiện nguồn, nếu số liệu tạm thời không khả dụng, thẻ vẫn hiển thị với dấu gạch ngang.

**Bảng điều khiển gọn hơn.** Đã bỏ thẻ “Thời gian VRAM > 50%” khỏi cả bố cục một và hai GPU. Giữ lại xếp hạng ứng dụng 30 ngày và lịch sử đã lưu.

**Giám sát bộ nguồn mặc định TẮT.** Một ô chọn riêng thêm thẻ nguồn bên cạnh các chỉ số hiện có, hiển thị công suất đầu ra khả dụng và dòng điện của tối đa hai đầu nối nguồn GPU thực tế. Dữ liệu thiếu hoặc cũ hiển thị —; dòng của đường nguồn không được coi là dòng của từng đầu nối. Thành phần chỉ đọc được bảo vệ được cài cùng lần thiết lập UAC duy nhất của ứng dụng, không giành quyền điều khiển GPU.

**Tương thích phụ thuộc từng mẫu.** Đã xác minh việc đọc cảm biến trên MSI MPG Ai1300TS. Ai1600TS đã được xác nhận về giao thức. Một số Corsair HXi/RMi, Thermaltake DPS G/iRGB PLUS và NZXT E bổ sung đã qua kiểm tra tổng hợp; kiểm chứng trên phần cứng thật còn chờ. Corsair cung cấp công suất đo được; tổng từ các đường nguồn Thermaltake được ghi rõ là tính toán; NZXT chỉ cung cấp dữ liệu đường nguồn, không tạo tổng giả. Đã nghiên cứu be quiet! Dark Power Pro 14 IO; chưa có bộ đọc đủ điều kiện cho Seasonic OptiGuard hoặc ASUS. Không tuyên bố hỗ trợ toàn bộ sáu thương hiệu. Xem [tương thích bộ nguồn](docs/psu-compatibility.md).

**Tương phản chữ tự động mặc định BẬT.** Chữ thích ứng với nền; tắt tùy chọn để chọn chữ sáng hoặc tối thủ công. Vẫn giữ nền trong suốt, chỉ báo nhỏ gọn, hai lớp phủ NVIDIA độc lập, nhấp đúp mở cửa sổ chính, vị trí và màu/âm thanh nhiệt độ.

Ảnh giao diện graphite bên dưới dùng dữ liệu trình diễn tổng hợp, gồm cả nguồn. Các thiết lập GPU, thao tác tiến trình, chế độ khẩn cấp và lựa chọn đã lưu giữ nguyên hành vi.

Windows x64 EXE · Installer ZIP
