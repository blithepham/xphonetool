# xPhoneTool — bản 0.1.25 (thiết lập Change + Sao lưu/Khôi phục + API xViewer)

Tác giả: **BlithePham**.

Phần mềm mới tách riêng, kế thừa nền phonetool Rust (Direct2D, cửa sổ
Windows native, sidebar Điều khiển/Proxy/Cài đặt/Dịch vụ/Change/
Sao lưu/Khôi phục, **Thông tin** ở dưới cùng sidebar, quét adb tự động, cửa sổ thiết bị
scrcpy). Mục **Change** trong sidebar là **trang thiết lập
thuần** — mở app vào **Điều khiển**
trước. Change chạy từ **một nút Change duy nhất trên bar cửa sổ
máy**; máy boot xong app **tự cấp root một lần cho phiên đó** rồi
mới kiểm tra/chặn mạng TikTok. Phần Proxy giữ nguyên popup/lùi
ngày/cấu hình WiFi/get proxy theo key như phonetool, chỉ khác
bước gắn proxy cuối: qua API xViewer `proxy-apply` (không
autostart) thay app socks.

> **Bản 0.1.25** icon mới (x nhỏ + điện thoại chữ P cùng hàng
> bằng chân trong vòng tròn xanh, nền trong suốt — exe,
> sidebar, setup và shortcut dùng chung; cỡ 16/24/32/48/64/
> 128/256), bỏ dòng giải thích dưới tiêu đề **Sao lưu/Khôi
> phục** và dòng chữ đáy tab đó (cảnh báo ngắn vẫn ở hộp xác
> nhận sao lưu/khôi phục), **Thông tin** xuống dưới cùng
> sidebar (trên nút Thu gọn, badge **Mới**/chấm đỏ cập nhật
> theo đúng mục đó). Thêm **bộ cài đặt**
> `xphonetool-setup-v0.1.25.exe`: hỏi thư mục cài, mặc định
> `%LOCALAPPDATA%\Programs\xPhoneTool` (per-user, không cần
> admin; app lưu config/key trong `config\` cạnh exe nên
> tránh cài vào Program Files), cài `xphonetool.exe` +
> `config\scrcpy\` đầy đủ + shortcut Desktop/Start Menu icon
> mới + mục gỡ cài đặt trong Windows. **Nâng cấp** bằng setup
> giữ nguyên `config\` (thiết lập, key, bản quyền, log) và
> file scrcpy đã có (chỉ bổ sung file thiếu), chỉ ghi đè
> exe/README/icon; đóng xPhoneTool trước khi cài/nâng cấp
> (setup nhắc nếu app đang chạy). **Gỡ cài đặt** hỏi có xoá
> luôn `config\` không (mặc định giữ; gỡ silent luôn giữ).
> Setup **chưa ký số (unsigned)**: Windows SmartScreen có thể
> hiện "Windows protected your PC" — bấm **More info → Run
> anyway** để chạy. Bản zip vẫn dùng như cũ (giải nén, tự đặt
> scrcpy vào `config\scrcpy\`).
> **Chưa live-test** — checklist 0.1.25 ở mục checklist.
>
> **Bản 0.1.24** đổi tên **xPhoneTool** (sidebar/title
> `xPhoneTool v0.1.24`/exe `xphonetool.exe`, tác giả
> **BlithePham** dưới version ở sidebar), thêm **bản quyền
> theo mã máy** + **cập nhật qua GitHub** và **bỏ log không
> cần thiết**. Config cũ **tương thích nguyên vẹn** (giữ
> nguyên tên file trong `config/`, giải nén đè không mất
> thiết lập/key/scrcpy; exe cũ `changetool.exe` xoá tay
> nếu muốn, app không tự xoá).
> **Bản quyền**: mỗi lần mở app kiểm tra gist
> https://gist.githubusercontent.com/blithepham/2679d25fbd25dfeecd79e5aeb4ab7517/raw/xphonetool.txt
> (link ngắn, sửa gist không đổi link), mỗi dòng một mã máy
> (UUID phần cứng, hiện + copy được ở cửa sổ bản quyền và
> mục **Thông tin**). Có mã thì vào app; chưa có thì hiện
> cửa sổ bản quyền (mã máy + **Copy mã máy** + **Kiểm tra
> lại**). **Gist hiện đang để tạm `1` — không phải mã máy**:
> app sẽ chặn và báo rõ "chưa có mã máy hợp lệ" cho tới khi
> Admin điền mã máy thật vào gist, mỗi dòng một mã. Mất
> mạng/lỗi gist **không khóa oan vĩnh viễn**: cache lần kiểm
> tra OK gần nhất (`config/license.dat`, chỉ hash + thời
> điểm) còn trong **grace 14 ngày** thì vẫn vào app kèm cảnh
> báo log; quá hạn/chưa từng OK thì hiện cửa sổ bản quyền
> kèm lý do mạng cụ thể, có mạng bấm **Kiểm tra lại** là
> vào. Admin xoá mã khỏi gist = thu hồi ngay lần mở sau
> (cache bị xoá, không grace lại được). **Cập nhật**: kiểm
> tra khi mở app + nút **Kiểm tra cập nhật** ở **Thông
> tin**, nguồn version
> https://raw.githubusercontent.com/blithepham/xphonetool/main/version.txt,
> bản mới báo badge **Mới** ở Thông tin + nhật ký; **Cập
> nhật ngay** tải asset của release tag tương ứng tại
> https://github.com/blithepham/xphonetool/releases (ưu
> tiên `xphonetool.exe`, không có thì zip tên chứa
> xphonetool — chỉ
> lấy exe trong zip), kiểm tra PE x64 rồi thay exe đang
> chạy và tự khởi động lại; **không ghi đè
> `config/`/`config/scrcpy/`/key**, lỗi nào cũng báo cụ thể
> và giữ bản cũ. **Log**: `config/xphonetool.log` chỉ còn
> lỗi/cảnh báo/panic (bỏ checkpoint/trace thường); nhật ký
> trong app giữ nguyên; **log vòng sao lưu** file riêng
> `config/log/backup-loop-*.log` giữ đủ từng dòng như cũ.
> **Chưa live-test** — checklist 0.1.24 ở mục checklist.
>
> **Bản 0.1.23** gọn tab **Sao lưu/Khôi phục**: **thư mục
> đích** (picker) + **thư mục con** (hiện sẵn, mặc định ID
> máy đang chọn, sửa tay giữ nguyên khi đổi máy như cơ chế
> `sub_dir_auto` cũ) + **thời gian chờ mở app random
> từ-đến giây** (mặc định **10-16**, validate từ ≤ đến,
> 0-3600 giây, lưu `config/backup_config.json` tương thích
> config cũ) chuyển vào **popup Setting**; ngoài popup còn
> tên bản sao lưu, số vòng −/+, toggle kèm Change, tóm tắt
> chờ mở app, nút **Setting** và các nút chính **SAO LƯU
> NGAY / SAO LƯU N BẢN KÈM CHANGE / KHÔI PHỤC**. Popup là
> **nháp**: **Lưu thiết lập**/Enter mới ghi config, **Huỷ/
> Esc/bấm ngoài bỏ nháp không lưu**, không đếm ngược, lỗi
> validate hiện ngay trong popup. Vòng sao lưu nhiều bản
> dùng khoảng chờ Setting cho cả TikTok lẫn Shopee thay
> hằng 10-16 cũ (chụp lúc xác nhận vòng, đổi Setting giữa
> vòng không đổi vòng đang chạy). **Danh sách backup chia
> tab theo ID thiết bị**: mỗi tab là một thư mục con trong
> thư mục đích chứa file **`.tar`** (chỉ `.tar`, loại
> `.tar.lastrestore`), bấm tab xem backup máy đó, chuột
> phải đổi tên như cũ, bấm một bản điền file nguồn khôi
> phục; tab máy đang chọn là mặc định nếu có, nhiều tab
> cuộn ngang bằng lăn chuột trên dải tab + nút ‹ ›; thư
> mục đích trống/không có thư mục con/không tồn tại hiện
> rõ lý do trong khung. Thêm: **sau bản sao lưu cuối cùng
> vòng kết thúc luôn**, không chạy đoạn boot/đổi proxy/mở
> app thừa — số lượng **1**, máy đã Change sạch: đổi
> proxy/mở app → sao lưu kèm Change → hết. Giao diện gọn,
> không tràn cửa sổ tối thiểu 760×680. **Chưa live-test**
> — checklist 0.1.23 ở mục checklist.
>
> **Bản 0.1.22** gọn **hộp xác nhận vòng sao lưu nhiều
> bản** (ảnh user: chú thích quá dài tràn giao diện, nút
> bị đẩy khuất): hộp chỉ còn tiêu đề, câu hỏi **máy mới
> đã Change sạch xong chưa**, **máy + thư mục đích** và
> **cảnh báo kèm Change 1 dòng** (wipe/toggle phá huỷ
> theo thiết lập đã lưu), đủ 3 nút **Huỷ / Chưa Change
> sạch / Đã Change sạch** luôn thấy hết kể cả ở cửa sổ
> tối thiểu, **không đếm ngược**, hành vi hai nhánh giữ
> nguyên như 0.1.20/0.1.21 (chi tiết từng nhánh/vòng
> 2..N/retry/root dự phòng ở mục 0.1.20/0.1.21 dưới +
> log vòng lặp). Rà các hộp xác nhận khác: sao lưu
> đơn/khôi phục dùng cảnh báo kèm Change + ghi chú .tar
> bản gọn, cảnh báo ghi đè khôi phục 1 dòng; panel hộp
> xác nhận/đổi tên **kẹp trong vùng nội dung** nên đường
> dẫn/lỗi dài bất thường cũng không đẩy nút khỏi cửa sổ;
> hộp Xác nhận Change trên bar ghi chú gọn 1 dòng, tóm
> tắt thiết lập được cao hơn, nút cố định ở đáy popup;
> hộp đóng app khi vòng đang chạy rút gọn câu. **Chưa
> live-test** — checklist 0.1.22 ở mục checklist.
>
> **Bản 0.1.21** sửa 3 điểm từ log thật 2026-12-25
> (backup+change thành công, cấp root cổng **5038**, adbd
> restart máy nhảy **5037** uid=0, bản cũ chờ cổng cũ 5038
> 30s kết luận Unknown rồi vòng **Change lại oan**):
> **(1)** `grant_root`/`grant_root_again` sau `adb root`
> chờ online + xác minh `uid=0` ở **cả 5037/5038 đang
> listening** (chỉ cổng đang nghe, không tự dựng server
> giành USB, không kill adb server xViewer), thấy máy/
> uid=0 ở cổng nào thì **cập nhật cổng nhớ cổng đó**, log
> diag từng cổng — không kết luận fail khi cổng kia đã
> uid=0. **(2)** Vòng sao lưu nhiều bản mà root vẫn lỗi:
> nối mạng dự phòng qua API xViewer
> `POST /api/xrom/wifi-connect` (serial + WiFi đã lưu
> **ssid/pass/type=wpa2** theo config WiFi hiện có,
> `X-API-Key`, **không autostart**); chặn/gỡ chặn mạng
> TikTok/Shopee không được thì **ghi log cụ thể vào log
> vòng lặp và đi tiếp chấp nhận**, không hủy vòng chỉ vì
> root/chặn; đổi proxy vẫn **lần đầu + tối đa 2 lần thử
> lại** như cũ. **(3)** Khi vòng chạy: **tắt scrcpy và
> ĐÓNG LUÔN cửa sổ điều khiển máy đó** (không chỉ ẩn/không
> spawn, không điều khiển qua scrcpy, bấm mở tay ở main
> cũng không mở trong lúc vòng); trạng thái vòng xem ở
> **tab Sao lưu/Khôi phục + hàng máy main**. Vòng
> xong/kết thúc/dừng/lỗi **KHÔNG tự mở lại cửa sổ** — chỉ
> user tự mở lại từ main. Chỉ kill scrcpy của app, không
> kill adb server xViewer. **Chưa live-test** — test vòng
> 2 bản trên máy phụ trước (checklist ở cuối mục này).
>
> **Bản 0.1.20** thêm **xác nhận vòng đầu** cho vòng sao
> lưu nhiều bản (nền 0.1.19, user live-test chạy ngon):
> bấm **SAO LƯU N BẢN KÈM CHANGE** thì hộp xác nhận hỏi
> **máy mới đã Change sạch xong chưa**, hai lựa chọn rõ
> ràng **Đã Change sạch** / **Chưa Change sạch** + **Huỷ**,
> **tuyệt đối không đếm ngược** tự xác nhận/huỷ — Huỷ/Esc/
> bấm ngoài hộp thì **không chạy gì cả**. Nhánh **Đã Change
> sạch**: đổi proxy theo key đã lưu (chỉ đổi proxy, không
> lùi ngày giờ, lỗi thử lại tối đa 2 lần = tổng tối đa 3
> lần thử) → gỡ chặn mạng TikTok (5 gói thật) + Shopee →
> mở TikTok chờ **random 10-16s** → mở Shopee chờ **random
> 10-16s** → **sao lưu kèm Change bản 1**. Nhánh **Chưa
> Change sạch**: Change theo thiết lập đã lưu → chờ máy
> boot xong (`sys.boot_completed=1`) + cấp root đầu phiên
> → đổi proxy → gỡ chặn/mở hai app như trên → sao lưu kèm
> Change bản 1. Trước đổi proxy vẫn chặn Shopee (cổng an
> toàn như mọi vòng: chưa chặn được/quét lỗi/không có gói
> thì dừng ngay, không đổi proxy tiếp). Sau bản 1, phần
> còn lại của vòng 1 và **vòng 2..N giữ nguyên 0.1.19**
> (chờ boot/root → đổi proxy → gỡ chặn/mở app; vòng sau
> sao lưu kèm Change máy đã chuẩn bị ở vòng trước). Lỗi
> bước chuẩn bị vòng đầu bất kỳ (kể cả đổi proxy hết 3 lần
> thử): ghi lỗi, **vòng 1 không tính thành công**, còn vòng
> thì **Change sang vòng tiếp theo**; tổng kết **sao lưu
> X/N** + vòng nào lỗi gì như cũ. Log từng bước kèm **lựa
> chọn nhánh vòng đầu** ghi ngay (flush + sync) vào file
> log vòng lặp `config/log/backup-loop-<serial>-<ngày
> giờ>.log`; trạng thái **vòng i/N + bước hiện tại** (kèm
> bước vòng đầu) ở tab/hàng máy/dải đáy, nút **Dừng vòng**
> và khoá thao tác theo serial giữ nguyên. **Chưa
> live-test** bản này — test máy phụ số lượng 2 trước, cả
> hai nhánh Đã/Chưa Change sạch và Huỷ ở hộp xác nhận.
>
> **Bản 0.1.19** quay nền sạch **0.1.15** (source trong zip
> 0.1.15) rồi port lại toàn bộ tính năng 0.1.16 (nhãn "Đang
> sao lưu và Change"), 0.1.17 (vòng sao lưu nhiều bản 1-100
> kèm Change) và 0.1.18 (checkpoint/panic hook/cửa sổ ngoài
> màn hình/lỗi vẽ log HRESULT). Cô lập crash: PE 0.1.15-18
> cùng subsystem/entry/imports, build.rs/manifest/icon/deps
> không đổi; 0.1.16 không chạm main/diag/config nên đường
> khởi động giống hệt 0.1.15; **không có single-instance
> guard** ở bất kỳ bản nào. Thêm chống "mở không hiện":
> checkpoint `[early]` ghi append ngay đầu main trước mọi
> init/guard, log append thay vì truncate (instance mới
> không xoá log instance cũ, >1MB mới rút gọn), title cửa
> sổ chính kèm version, phát hiện cửa sổ xPhoneTool khác
> đang chạy thì ghi log + lệch vị trí 48px + đưa cửa sổ mới
> lên trước. **Chưa live-test** — mở app trước tiên, kiểm
> tra title "xPhoneTool v0.1.19" và dòng `[early]` +
> checkpoint trong `config/xphonetool.log`.
>
> **Bản 0.1.18** sửa/chẩn đoán lỗi **mở app không hiện cửa
> sổ rồi thoát** (báo ở 0.1.16/0.1.17, 0.1.15 chạy được).
> Đối chiếu source trong zip: 0.1.15→0.1.16 chỉ đổi nhãn
> trạng thái "Đang sao lưu và Change" (app.rs/backup.rs/
> op_lock.rs), không chạm khởi tạo/vẽ/mở cửa sổ máy, không
> đệ quy nhãn/draw/Drop; log máy thật cho thấy app đã quét
> thấy máy, cấp root xong, cửa sổ máy nhận click và nhúng
> scrcpy xong rồi mới dừng, không có dòng PANIC. Bản này:
> **vị trí cửa sổ chính đã lưu nằm ngoài mọi monitor thì tự
> đưa về (120,80)** thay vì mở ngoài màn hình; **lỗi vẽ cửa
> sổ chính ghi log một lần** thay vì nuốt im (nội dung trong
> suốt); **checkpoint `config/xphonetool.log`** ở khởi động
> (version/pid), ShowWindow main kèm vị trí, tick/frame đầu
> trước-sau, mở cửa sổ máy, nhúng scrcpy trước-sau,
> WM_CLOSE/WM_DESTROY/shutdown/thoát sạch — phân biệt chết
> crash với thoát thường; **panic hook ghi thêm thread +
> backtrace**, khóa log không chết theo poison. Spec cũ giữ
> nguyên. **Chưa live-test** — mở app, nếu vẫn không hiện
> cửa sổ/thoát thì gửi `config/xphonetool.log` (dòng
> checkpoint cuối + PANIC nếu có) và mã ngoại lệ Event
> Viewer (faulting module + exception code).
>
> **Bản 0.1.17** thêm **vòng sao lưu nhiều bản** trong tab
> Sao lưu/Khôi phục: chọn số lượng bản (nút −/+, 1-100,
> mặc định 2, lưu config), bấm **SAO LƯU N BẢN KÈM
> CHANGE** — **bắt buộc sao lưu kèm Change**
> (`backup-full` `changeinfo=1`, thiết lập Change đã lưu,
> không theo toggle), **xác nhận một lần** cho cả vòng
> lặp, **không đếm ngược**. Tên backup tự đặt
> **serial+ngày giờ mỗi vòng** (`<serial>-YYYYMMDD-HHMMSS-v<i>`).
> Mỗi vòng: sao lưu kèm Change → chờ máy boot xong
> (`sys.boot_completed=1`) + cấp root đầu phiên → **tự
> đổi proxy theo key proxy đã lưu trên phần mềm** (get
> proxy + proxy-apply payload tối thiểu không autostart,
> WiFi đã lưu như flow proxy hiện có; **chỉ đổi proxy,
> tuyệt đối không lùi ngày giờ/manual time**) → gỡ chặn
> mạng TikTok (5 gói thật) + Shopee → mở TikTok chờ
> **random 10-16s** → mở Shopee chờ **random 10-16s** →
> vòng tiếp theo. Đổi proxy lỗi **thử lại tối đa 2 lần,
> tức tổng tối đa 3 lần thử** (lần đầu + 2 lần thử lại,
> mỗi lần lấy proxy mới theo key); vẫn lỗi hoặc lỗi bước
> khác: ghi lỗi, vòng đó **không tính sao lưu thành
> công**, còn vòng thì **Change máy** theo thiết lập đã
> lưu sang vòng tiếp theo. Xong báo **tổng kết "sao lưu
> X/N"** + vòng nào lỗi vấn đề gì ở UI + nhật ký. Nút
> **Dừng vòng**: không bắt đầu vòng mới, vòng/bước API
> đang chạy chạy nốt (không hủy được giữa chừng, ghi rõ).
> Trạng thái **vòng i/N + bước hiện tại** kèm đồng hồ
> loading ở tab, hàng máy main, dải đáy cửa sổ máy và
> dropdown chọn máy. **Log từng bước ghi ngay** (flush +
> sync từng dòng, phòng mất điện) vào
> `config/log/backup-loop-<serial>-YYYYMMDD-HHMMSS.log`
> cạnh exe. Khoá thao tác theo serial giữ suốt vòng lặp,
> chống chồng Change/proxy/backup/probe; đóng cửa sổ máy
> bị chặn (báo bấm Dừng vòng), đóng app giữa vòng có hộp
> cảnh báo kèm đường dẫn log. Spec cũ giữ nguyên: adb
> chung 5037/5038 không server riêng/không kill xViewer,
> root sau boot 1 lần/phiên + thử cổng còn lại,
> proxy-apply tối thiểu không autostart, chặn
> Shopee/TikTok, cookies chỉ trên bar, danh sách chỉ
> `.tar`, sub_dir mặc định serial, xác nhận một lần,
> trạng thái Đang sao lưu và Change. **Chưa live-test**
> bản này — checklist 0.1.17 ở mục checklist, test máy
> phụ **số lượng 2** trước. Vòng sửa review 0.1.17 (giữ
> nguyên version): **Dừng vòng theo từng máy** (2 máy chạy
> vòng song song, Dừng chỉ dừng máy đang chọn); **mở
> TikTok/Shopee kiểm exit code + output monkey**
> (`Events injected >= 1`, rỗng/lỗi = vòng lỗi không tính
> thành công, đúng cổng adb của máy); **dải đáy giữ nhãn
> vòng i/N + bước nội bộ + loading** khi đổi proxy (Stage/
> Stop nội bộ không đè mất nhãn vòng); **chặn Shopee thất
> bại/quét lỗi/không có gói thì dừng vòng ngay trước đổi
> proxy**, không đổi proxy tiếp. Ghi file log lỗi báo nhật
> ký UI; panic giữa vòng vẫn giữ tổng kết các vòng đã xong.
>
> **Bản 0.1.16** hiện rõ trạng thái **"Đang sao lưu và
> Change"** khi sao lưu kèm Change (`backup-full`
> `changeinfo=1`): suốt quá trình từ lúc bắt đầu gọi API
> tới khi hoàn thành/lỗi, kể cả giai đoạn máy đang
> change/reboot/mất khỏi vòng quét, nhãn này hiện ở tab
> Sao lưu/Khôi phục (tiêu đề thẻ + dòng trạng thái kèm
> đồng hồ loading + trạng thái máy trong dropdown chọn
> máy), hàng máy ở main Điều khiển (kèm đồng hồ loading,
> máy mất khỏi quét vẫn giữ hàng) và dải đáy cửa sổ máy
> (karaoke + đồng hồ loading, tick ghi lại mỗi vòng nên
> không bị trạng thái khác ghi đè). Sao lưu thường vẫn
> "Đang sao lưu", khôi phục vẫn "Đang khôi phục". Hoàn
> thành/lỗi thì nhãn đang chạy được gỡ ngay, chuyển sang
> thông điệp kết quả (thành công/lỗi, hoặc chờ kết nối
> lại khi máy đang reboot sau khi API xong) — không kẹt
> nhãn. Nhật ký ghi rõ "Sao lưu kèm Change · bắt đầu:
> Đang sao lưu và Change", từng mốc gọi API và "Sao lưu
> kèm Change · kết thúc: thành công/thất bại — ...".
> Câu báo máy bận/chan đóng cửa sổ/reset scrcpy trong lúc
> này cũng nói "đang sao lưu và Change"; hộp xác nhận ghi
> "Xác nhận sao lưu kèm Change" và cờ kèm Change được
> chụp lúc mở hộp (tắt toggle giữa chừng không đổi job
> đang chạy, chỉ áp cho lần sau). Spec cũ giữ nguyên:
> adb chung 5037/5038 không server riêng/không kill
> xViewer, root một lần/phiên sau boot (thử cổng còn
> lại), proxy-apply payload tối thiểu không autostart,
> quét 5 gói TikTok + chặn Shopee, clipboard MOD+c/v,
> tab Sao lưu/Khôi phục (danh sách chỉ `.tar` 5 dòng,
> sub_dir mặc định serial, đổi tên chuột phải, xác nhận
> một lần, tên sao lưu tự đặt theo thời gian), cookies
> Shopee chỉ trên bar, tác giả BlithePham. **Chưa
> live-test** bản này — checklist 0.1.16 ở mục checklist.
>
> **Bản 0.1.15** chặn mạng Shopee như TikTok + tên sao lưu
> tự đặt theo thời gian. **Tự chặn Shopee**: máy boot xong
> (`sys.boot_completed=1`) app tự cấp root một lần/phiên rồi
> quét thật gói `com.shopee.vn` (khớp chính xác, `pm list
> packages` không lọc — phân biệt quét lỗi với không có gói):
> có gói thì chặn mạng theo UID Shopee (iptables qua lệnh
> root thẳng `adb shell` không `su`/`-c` trên cổng chung
> 5037/5038, `uid_cache`, Permission denied cấp root lại một
> lần) + force-stop Shopee như TikTok, nhật ký ghi đầu ra cụ
> thể exit/stdout/stderr; không có gói không chặn; quét lỗi
> không đoán/không phá huỷ, probe thử lại vòng sau (root lỗi
> thì chỉ quét chỉ-đọc cho bar, chưa chặn). **Bar menu Mạng**
> thêm **Khóa/Mở mạng Shopee** riêng cạnh Khóa/Mở mạng
> TikTok, nhãn ghi rõ TikTok/Shopee kèm trạng thái Shopee
> thật (đang khóa/đang mở/chưa rõ/chưa rõ gói); quét được
> máy không có Shopee thì ẩn mục Shopee (máy không TikTok +
> không Shopee thì ẩn cả nút Mạng), bấm khóa chặn/bấm mở gỡ
> chặn đúng UID Shopee, khoá thao tác theo serial chống bấm
> chồng với Change/proxy/khoá-mở TikTok/probe. **Sau
> Change/khôi phục/sao lưu kèm Change/cài APK**: quét lại
> Shopee + chặn lại + bar cập nhật trạng thái (recheck chờ
> khoá thao tác rảnh mới chặn, không chạy chồng). **Proxy
> TikTok giữ nguyên**: đổi proxy chỉ chặn/mở/mở TikTok,
> không mở Shopee thay thế khi máy không có TikTok, mở mạng
> TikTok không gỡ chặn Shopee. **Tên sao lưu tự đặt**: ô Tên
> bản sao lưu để trống hoặc còn giữ tên gợi ý cũ (chưa gõ
> tay) thì khi bấm SAO LƯU NGAY tự đặt tên
> `<serial>-YYYYMMDD-HHMMSS` theo thời gian sao lưu lúc đó
> (hợp lệ `A-Za-z0-9_.-`), ô tên cập nhật + nhật ký ghi tên
> tự đặt, hộp xác nhận hiện đúng tên đó; đã gõ tên riêng thì
> giữ nguyên. Spec cũ giữ nguyên: adb chung 5037/5038 không
> server riêng/không kill xViewer, root một lần/phiên sau
> boot (thử cổng còn lại), proxy-apply payload tối thiểu
> không autostart, cookies Shopee chỉ trên bar, tab Sao
> lưu/Khôi phục, xác nhận một lần. **Chưa live-test** bản
> này — checklist 0.1.15 ở mục checklist.
>
> **Bản 0.1.14** gồm ba việc ở tab sao lưu/khôi phục.
> **Đổi tên tab**: mục sidebar **Sao lưu** thành
> **Sao lưu/Khôi phục**, tiêu đề trang khớp; sidebar thu gọn
> vẫn chỉ icon (không chữ/tooltip) như cũ, tên file config
> nội bộ (`config/backup_config.json`) giữ nguyên nên thiết
> lập cũ không mất. **Đổi tên bản sao lưu**: chuột phải một
> bản trong danh sách → menu **Đổi tên...** → hộp nhập tên
> mới điền sẵn tên hiện tại (chọn sẵn phần tên trước `.tar`
> như Explorer), Enter/nút **Đổi tên** xác nhận,
> Esc/**Huỷ**/bấm ngoài đóng không đổi, không đếm ngược.
> Tên mới validate theo quy tắc tên file Windows: chặn
> `\ / : * ? " < > |`, tên rỗng, tên dành riêng
> CON/PRN/AUX/NUL/COM1-9/LPT1-9, khoảng trắng đầu/cuối và
> dấu chấm cuối (kể cả ngay trước `.tar`); khoảng trắng/dấu
> tiếng Việt giữa tên được phép. Đuôi luôn đúng một `.tar`
> (gõ kèm `.tar`/`.TAR` hay không đều ra một `.tar`, không
> `.tar.tar`). **Không ghi đè file trùng tên** — trùng tên
> file khác, file nguồn đã bị xoá/di chuyển ngoài app, hay
> lỗi rename của hệ điều hành đều báo rõ trong hộp + trạng
> thái + nhật ký kèm đường dẫn cụ thể, hộp giữ mở để sửa
> (nguồn mất thì danh sách tự quét lại bỏ dòng cũ). Đổi
> xong danh sách cập nhật ngay giữ vị trí cuộn; ô **File
> nguồn** đang điền đúng file đó thì tự cập nhật theo tên
> mới + lưu config. Đang khôi phục từ chính file đó thì
> chặn đổi tên giữa chừng, báo rõ chờ khôi phục xong.
> Menu chuột phải đóng khi bấm ngoài/Esc/Alt-Tab như menu
> text cũ (dùng chung cơ chế cửa sổ/capture, không kẹt
> trạng thái); ô nhập tên mới vẫn có menu chuột phải
> Cắt/Sao chép/Dán/Xoá/Chọn tất cả + Ctrl+A/C/X/V.
> **Xác nhận một lần**: sao lưu và khôi phục đều chỉ xác
> nhận **một lần** — bỏ lớp xác nhận thứ hai của khôi phục
> (0.1.11–0.1.13), cảnh báo ghi đè dữ liệu hiện tại nằm
> trong hộp duy nhất, vẫn không đếm ngược tự xác nhận/huỷ,
> vẫn re-validate máy/file/dung lượng ngay trước khi gọi
> API. Spec cũ giữ nguyên: adb chung 5037/5038 không
> server riêng/không kill xViewer, root một lần/phiên sau
> boot, proxy-apply payload tối thiểu không autostart, quét
> 5 gói TikTok, cookies Shopee chỉ trên bar. **Chưa
> live-test** bản này — checklist 0.1.14 ở mục checklist
> (checklist 0.1.11/0.1.12 nhắc restore hai lớp/tab Sao
> lưu là lịch sử bản cũ, đã bị bản này thay thế).
>
> **Bản 0.1.13** sửa tự cấp root đầu phiên theo log thật
> 2026-12-25 (máy `982AY12QCQ` hiện cổng 5037 ở giây 2.4 rồi
> chuyển 5038 ở giây 4.7; tự cấp root phiên 1 báo
> `RootFailed root=Unknown` ở giây 45, bấm cấp root ở bar thì
> được uid=0): **tự cấp root (`grant_root`) giờ hỏi cổng đã
> nhớ trước, cổng đã nhớ không thấy máy hoặc máy chưa sẵn sàng
> (state khác `device`) thì thử cổng còn lại trong 5037/5038**
> — chỉ cổng đang có server nghe (kiểm tra listening trước,
> tuyệt đối không dựng server giành USB với xViewer) như cấp
> ở bar (`grant_root_again`) vốn đã thử cả hai cổng. Thấy máy
> sẵn sàng ở cổng nào thì cập nhật cổng đã nhớ của máy đó và
> cấp root trên cổng đó; cả hai cổng đều không thấy/chưa sẵn
> sàng thì báo Unknown nêu rõ từng cổng (không thấy máy /
> trạng thái / chưa có server nghe). **Diag từng bước tự cấp
> root vào file log** `config/xphonetool.log` (tiền tố
> `grant-root <serial>:`): cổng đang hỏi + trạng thái thấy
> máy, bỏ qua cổng không listening, `shell id` trước (uid=0
> hay chưa), output dòng đầu `adb root`, verdict/uid0/online
> kết quả, và mọi lý do trả Unknown sớm (chưa chọn adb, path
> lỗi, không thấy máy, máy chưa sẵn sàng, máy mất khi root,
> chưa online lại) — trước đây các bước này chỉ vào nhật ký
> UI nên file log không chẩn đoán được; nhật ký UI giữ nguyên.
> **Bỏ log `clipboard/focus (activate-deferred)`** (spam mỗi
> lần cửa sổ máy active; hành vi focus giữ nguyên, log
> embed/close-popup/copy-paste verify giữ nguyên). Spec giữ
> nguyên: chỉ root khi `sys.boot_completed=1`, root một
> lần/phiên, đã uid=0 không chạy `adb root` lại, adb chung
> 5037/5038 không server riêng/không kill xViewer, cookies
> Shopee không đổi. **Chưa live-test** bản này — checklist
> 0.1.13 ở mục checklist.
>
> **Bản 0.1.12** sửa tab Sao lưu theo kết quả live-test
> restore-full thành công ở 0.1.11 (file backup thật là
> `.tar`; sau restore xViewer để lại file phụ
> `....tar.lastrestore` 13 B cạnh file `.tar`):
> **Danh sách bản sao lưu chỉ hiện file đuôi cuối cùng đúng
> `.tar`** — loại `.tar.lastrestore` và mọi đuôi phụ khác
> (vd `.tar.xxx`); thư mục chỉ có file phụ thì báo chưa có
> file backup `.tar`. **`sub_dir` mặc định = id/serial máy
> đang chọn** ở tab Sao lưu: mới mở tab/chọn máy lần đầu/máy
> mới xuất hiện trong danh sách thì tự điền, đổi máy thì cập
> nhật theo máy mới — **chỉ khi user chưa tự sửa tay** ô
> sub_dir; đã sửa tay (kể cả xoá trống) thì giữ nguyên không
> ghi đè khi đổi máy. Cờ tự động/sửa tay lưu kèm
> `config/backup_config.json` (`sub_dir_auto`); config cũ
> 0.1.11 chưa có cờ: sub_dir trống = mặc định theo máy, có
> chữ = đã sửa tay. Serial có ký tự không làm tên thư mục
> Windows được (vd `:` của serial WiFi) đổi thành `-`.
> **Khung danh sách cao đúng 5 dòng file**, nhiều hơn 5 bản
> thì lăn chuột trong khung để xem thêm (cuộn kẹp ở bản cuối
> cùng). **Dòng chữ số bản/lăn chuột/bấm điền nguồn nằm
> riêng dưới khung danh sách**, không còn đè lên dòng file
> như 0.1.11. Thẻ nhật ký ngắn lại tương ứng (kéo cửa sổ cao
> hơn để đọc nhiều dòng). **Bỏ nút Cookies Shopee ở tab Sao
> lưu** (không liên quan sao lưu; nút **SAO LƯU NGAY** giãn
> hết chiều ngang thẻ) — lấy cookies Shopee qua menu
> **Cookies → Cookies Shopee** trên bar cửa sổ máy như cũ,
> toàn bộ logic cookies Shopee/TikTok giữ nguyên như 0.1.11
> (chưa chốt hướng chỉ lấy `SPC_ST`). **Chưa
> live-test** bản này — checklist 0.1.12 ở mục checklist.
>
> **Bản 0.1.11** thêm tab riêng **Sao lưu** ở cuối sidebar
> (sau Change) và **cookies Shopee**. Tab Sao lưu: chọn thiết
> bị với trạng thái chi tiết 0.1.10; **Sao lưu full** qua
> `POST /api/xrom/backup-full` — tên tự gợi ý serial + thời
> gian (sửa được, chỉ `A-Za-z0-9_.-`, validate trước khi
> gọi), thư mục đích `output_dir` chọn bằng picker + `sub_dir`
> tuỳ chọn (đường tuyệt đối ổ đĩa local, không đường mạng,
> kiểm tra đã tồn tại và là thư mục trước khi mở hộp xác nhận
> và ngay trước khi gọi API — thư mục chưa tạo/là file bị
> chặn rõ sớm; API kéo backup về PC rồi xoá khỏi máy), tuỳ chọn **Kèm
> Change đã lưu** dùng thiết lập Change **đã lưu** (nháp chưa
> lưu không dùng) + cảnh báo rõ hệ quả wipe; **Khôi phục
> full** qua `POST /api/xrom/restore-full` — chọn file
> `source` bằng picker (kiểm tra tồn tại + hiện dung lượng),
> toggle `disable_wifi`, cảnh báo ghi đè dữ liệu hiện tại +
> **xác nhận hai lớp**. Hộp Xác nhận/Huỷ của Sao lưu/Khôi
> phục **tuyệt đối không đếm ngược** tự chạy/tự huỷ. Khi
> chạy: đồng hồ loading tròn + trạng thái ở tab Sao lưu,
> hàng máy ở Điều khiển và dải đáy cửa sổ máy; nhật ký mốc
> thời gian từng bước + payload (API key/Auth token không
> ghi giá trị), response nguyên văn, lỗi báo cụ thể
> HTTP/body; chống double-run theo serial bằng khoá thao
> tác dùng chung Change/proxy; timeout 3600 giây. Sau khôi
> phục (hoặc sao lưu kèm Change): chờ máy online/boot, cấp
> root đầu phiên, nối scrcpy cùng cửa sổ, quét lại 5 gói
> TikTok và gói Shopee — chỉ phục hồi bước thật thiếu
> (sao lưu thuần máy/root/scrcpy còn nguyên thì hoàn tất
> thẳng). **Danh sách bản sao lưu** trong thư mục đích
> (tên/dung lượng/thời gian sửa, bấm chọn điền file nguồn;
> thư mục trống/không đọc được hiện rõ). Thiết lập tab
> (đường dẫn/toggle) lưu `config/backup_config.json`, không
> chứa key/token. **Cookies Shopee** (`com.shopee.vn`): nút
> **Cookies Shopee** trong tab Sao lưu và menu **Cookies**
> trên bar (submenu **Cookies TikTok / Cookies Shopee**, nút
> Cookies luôn hiện kể cả máy chưa có TikTok) — kiểm tra gói
> đã cài trên máy thật bằng `pm list packages` không lọc
> (như quét gói TikTok: output rỗng = quét lỗi, quét được mà
> không có `com.shopee.vn` = không thấy gói, hai trường hợp
> báo khác nhau; quét lại gói Shopee sau khôi phục/sao lưu
> kèm Change cũng không lọc), chống bấm đúp cookies
> TikTok/Shopee theo serial bằng khoá thao tác dùng chung
> (bar + tab cùng máy không chạy hai luồng dùng chung
> `/sdcard/Cookies`/`Cookies_shopee`), đọc
> `/data/data/com.shopee.vn/app_webview/Default/Cookies` qua
> root adb dùng chung 5037/5038 (lệnh thẳng `adb shell`,
> không `su`/`-c`, nhật ký mã thoát + stdout/stderr), parse
> và copy clipboard dạng `name=value; …` (mọi cặp đọc được,
> không đoán tên cookie phiên; value rỗng/mã hoá ở
> `encrypted_value` thì báo rõ, không giải mã/đoán; giá trị
> cookie không ghi nhật ký). Không có gói Shopee thì báo
> rõ, không đoán đường Cookies.
>
> ⚠ **Chưa rõ từ tài liệu API** (ghi ở 0.1.11; 0.1.12 đã
> xác nhận file backup là `.tar` + file phụ
> `.tar.lastrestore` sau restore, danh sách chỉ hiện
> `.tar`): trùng tên xử lý ra sao, tương thích máy/ROM khi
> khôi phục. Hãy sao lưu → khôi phục
> thử trên **máy phụ/máy test** trước, kiểm tra file kéo về
> và dữ liệu sau khôi phục. Payload kèm changeinfo ghép
> phẳng các trường changeinfo đã lưu vào cùng body
> backup-full theo tóm tắt tài liệu, chưa có mẫu request
> thật để đối chiếu. **Chưa live-test** Windows/xViewer/máy
> thật — checklist 0.1.11 ở mục checklist.
>
> **Bản 0.1.10** gồm hai việc. **Sidebar**: bỏ dòng
> "Setting Change · xViewer" dưới tên xPhoneTool và dòng
> "Proxy: … · WiFi: luôn bật" ở đáy sidebar; dưới version
> (v0.1.10) thêm dòng tác giả **BlithePham**. Sidebar thu
> gọn vẫn chỉ icon/logo/chevron căn giữa, không chồng chữ
> khi animate mở/thu. **Trạng thái adb/thiết bị chi tiết**
> thay vì chỉ sẵn sàng/không: **Đang khởi động** (adb thấy
> `device`, `sys.boot_completed` chưa =1), **Sẵn sàng**
> (`sys.boot_completed=1`), **Offline**, **Chưa cấp quyền**
> (unauthorized), **Recovery**, **Sideload**, **Bootloader**
> nếu adb thấy, **Chưa thấy xViewer** (không cổng 5037/5038
> nào có server nghe), **Mất kết nối** (máy biến mất sau
> hysteresis chống nhấp nháy), và **Lỗi kiểm tra khởi
> động** khi probe boot lỗi — phân biệt với đang khởi
> động, không đoán (kèm đầu ra cụ thể trong nhật ký).
> Hiển thị ở hàng thiết bị main (kèm chấm màu theo loại,
> header/thẻ trống báo Chưa thấy xViewer, hàng tạm Mất kết
> nối/Chưa thấy xViewer giữ tối đa 60 giây sau khi máy
> biến mất), dải trạng thái đáy cửa sổ máy khi không có
> thao tác nào đang chạy, và nhật ký **một lần mỗi lần
> chuyển trạng thái** (không spam mỗi vòng quét). Probe
> boot dùng nhịp probe sẵn có của supervisor trên thread
> nền (máy chờ boot thử lại mỗi vòng quét, sẵn sàng thì
> không probe lại), timeout getprop 5 giây: không nghẽn
> UI, không gọi dồn dập. Giữ nguyên: adb dùng chung
> 5037/5038 đang nghe, không server riêng, không tự
> start/kill server xViewer, hysteresis + port stickiness,
> root đầu phiên, quét 5 gói TikTok, proxy-apply không
> autostart. **Chưa live-test** — checklist 0.1.10 ở mục
> checklist.
>
> **Bản 0.1.9** sửa **copy/paste hai chiều chập chờn** (test thật
> 0.1.8 ngày 2026-12-24: Ctrl+V lúc chỉ vào clipboard Android
> không tự điền, lúc điền; copy máy → PC đa phần không được, 1
> lần được). Nguyên nhân xác định trong code + tài liệu scrcpy:
> Ctrl+C/Ctrl+V chỉ là phím Ctrl chuyển tiếp cho app Android —
> app/ô nhập không xử lý Ctrl+C/V thì copy không xảy ra, paste
> chỉ đồng bộ clipboard mà không điền; MOD+c/MOD+v mới là lệnh
> scrcpy (MOD+c inject COPY, MOD+v đồng bộ clipboard PC → máy
> rồi inject PASTE trong cùng một shortcut). Thêm race focus:
> 0.1.8 focus con ngay trong WM_MOUSEACTIVATE/WM_ACTIVATE nên
> WM_SETFOCUS của cha đến sau ghi đè, và `focus_scrcpy` lấy
> `ok` từ GetFocus trước detach (hàng đợi đã gộp, ok giả) trong
> khi `focus_sau_detach` chỉ ghi log không gate; chord Ctrl+C/V
> còn bị tách cha/con khi focus đổi giữa chừng. Nay: hook bàn
> phím phạm vi hẹp chỉ chặn Ctrl+C/Ctrl+V khi **cửa sổ máy
> đang foreground** (kể cả con scrcpy giữ focus) và không có
> popup bar đang mở — main/popup thuê/menu chuột phải/app khác
> không bao giờ bị chặn, copy/paste trong ô text của tool giữ
> nguyên; chord được đổi thành **đúng một** sequence MOD+c/MOD+v
> (prefix **LCtrl up → RCtrl up** để xoá Ctrl vật lý khỏi mod
> state SDL, rồi Alt down → C/V down/up → Alt up,
> WM_SYSKEYDOWN/UP, cuối cùng **khôi phục Ctrl down** đúng bên
> còn đang giữ vật lý) gửi thẳng
> HWND con scrcpy sau khi focus + **xác nhận focus sau detach**
> (GetGUIThreadInfo, poll tối đa 4 lần cách 15ms), không gửi
> thêm Ctrl+V sau MOD+v (tránh dán hai lần), nút Dán bar dùng
> cùng đường thay SendInput Ctrl+V cũ. Copy kiểm chứng không
> block UI: tick poll `GetClipboardSequenceNumber` 1,5s, dải
> trạng thái báo đã copy về PC hoặc chưa thấy text về. Focus
> con sau activation được xếp hàng (WM_FOCUS_SCRCPY) thay vì
> focus ngay trong WM_MOUSEACTIVATE/WM_ACTIVATE/WM_SETFOCUS của
> cha. Alt+C/Alt+V thủ công, Alt+F4, Alt+Space, gõ thường, IME
> giữ nguyên; log `clipboard/...` ghi từng bước (focus_ok,
> posted x/6 (+1 mỗi bên Ctrl khôi phục, log `restore_ctrl=`),
> seq trước/sau, không ghi nội dung clipboard).
> Giữ nguyên spec 0.1.8 trở xuống. **Chưa live-test** —
> checklist lặp 10 lần mỗi chiều ở cuối.
>
> **Bản 0.1.8** sửa **copy điện thoại → PC** (paste PC → máy
> vẫn chạy, giữ nguyên): MOD của scrcpy trên Windows là Alt nên
> Alt+C (MOD+c) đến cửa sổ cha dưới dạng WM_SYSKEYDOWN, bản cũ
> chỉ chuyển tiếp WM_KEYDOWN/UP/CHAR nên Alt+C rơi vào
> DefWindowProc và không tới scrcpy khi cửa sổ cha giữ focus.
> Nay chuyển tiếp cả WM_SYSKEYDOWN/UP (trừ Alt+F4/Alt+Space giữ
> chuẩn Windows), bấm vào cửa sổ máy thì focus xuống scrcpy ngay
> cả khi cửa sổ đã active, log thêm `focus_sau_detach` +
> dòng Alt+C/Ctrl+C chuyển tiếp để đối chiếu. **Không** thêm cờ
> clipboard: autosync của scrcpy mặc định bật cả hai chiều, chỉ
> có cờ tắt `--no-clipboard-autosync` (từ v1.21), cờ
> `--clipboard-autosync` không tồn tại — thêm vào scrcpy sẽ
> thoát vì option lạ. Giữ nguyên spec 0.1.7 (5 gói TikTok, adb
> chung 5037/5038, proxy-apply không autostart, root đầu phiên).
> **Chưa live-test** — checklist copy hai chiều ở cuối.
>
> **Bản 0.1.7** tích hợp **5 gói TikTok** (port cơ chế phonetool
> 3.0.1): quét máy thật bằng `pm list packages`, khớp **chính
> xác** `com.ss.android.ugc.trill`, `com.zhiliaoapp.musically`,
> `com.ss.android.ugc.tiktok.lite`, `com.zhiliaoapp.musically.go`,
> `com.tiktok.lite.go` (không substring), cache theo serial ở
> `config/tiktok_packages.json`. Máy **chỉ có TikTok Lite/
> musically** nay có bar đầy đủ nút + chặn mạng thật thay vì bị
> coi như không có TikTok. Nhiều gói cùng cài: chặn/mở mạng,
> dừng, xoá dữ liệu áp dụng **mọi gói**; mở app/Home/restart/
> cookies ưu tiên gói **foreground**, sau đó bản chính trước
> Lite (cookies thử tiếp gói còn lại nếu gói chính không có
> sessionid). **Quét lỗi khác không có app**: không thu hẹp
> bar, không ghi đè cache, không bước phá huỷ/đổi proxy dựa
> đoán — probe/recheck quét lại. Quét lại khi probe, mở/reset
> cửa sổ, sau cài APK/Change/factory (recheck tới ~3 phút).
> Giữ nguyên toàn bộ spec 0.1.6 dưới đây (adb chung 5037/5038
> không server riêng, proxy-apply payload tối thiểu không
> autostart, recovery chỉ khi thật mất máy/root, root đầu phiên
> lỗi mới cấp lại, log mốc thời gian, Change không đóng cửa sổ,
> một adb không mặc định). **Chưa live-test** — checklist 5 gói
> ở cuối mục checklist.
>
> **Bản 0.1.6** điều tra ngắt xViewer ở bước đổi proxy (bằng
> chứng 2026-12-24: đổi proxy bằng giao diện xViewer không
> ngắt, bật WiFi/cấp root từ bar không ngắt, và **script Python
> chỉ gọi một lần POST proxy-apply** (không adb/scrcpy/WiFi/
> root/autostart) **cũng làm xViewer ngắt** — đã chứng minh
> ngắt là hành vi của endpoint API, khác đường nội bộ xViewer,
> không phải bước phụ của tool; bản này **không hứa hết ngắt**,
> tool tự phục hồi sau ngắt):
> payload proxy-apply tối thiểu khớp tài liệu (bỏ `type` khi
> socks5 vì là mặc định server, không `user`/`pass` rỗng,
> không `autostart`, `port` dạng số — bỏ `type` có tránh được
> ngắt hay không chưa chứng minh, cần test thật bản này);
> bỏ airplane/tắt WiFi thừa trước khi nối WiFi đã lưu; sau
> proxy-apply/changeinfo đọc trạng thái thật (online/root/
> scrcpy, lệnh chỉ-đọc) — còn đủ thì hoàn tất thẳng, **không
> chờ boot, không cấp root lại, không kill/nối lại scrcpy**,
> chỉ mất máy/root/scrcpy mới recovery đúng bước thiếu; log
> mốc thời gian HH:MM:SS.mmm từng bước proxy/Change (trước gọi
> trạng thái + payload che pass, HTTP/body, ngay sau gọi trạng
> thái) vào nhật ký + `config/xphonetool.log` để đối chiếu ngắt
> trong hay sau lời gọi. **Chưa live-test** — checklist so sánh
> xViewer-only vs tool ở cuối file.
>
> **Bản 0.1.5** gộp 4 nhóm theo chốt mới nhất:
> 1. **Không xoá / Xoá app đúng hình mẫu**: Không xoá chỉ còn
>    toggle **Đặt lại tên máy**; Xoá app có **App cần xoá** —
>    ô "Tìm package... (từ máy đầu đã chọn)", danh sách
>    checkbox package tải từ máy đầu tiên đã chọn qua adb dùng
>    chung 5037/5038 (`pm list packages`, nhãn `system` cho
>    package hệ thống), tìm/lọc theo text, chọn nhiều package,
>    toggle **Xoá dấu vết app trên bộ nhớ** (`wipe_hidden`) +
>    chú thích "Xoá dữ liệu các app đã chọn và mọi tài khoản
>    trên máy (Google, WhatsApp...), app vẫn còn." + **Đặt lại
>    tên máy**. Lựa chọn tách nháp/đã lưu như cũ, payload
>    `packages` đúng các package đã chọn cách nhau dấu phẩy.
>    Chưa có máy/chưa tải được thì khung danh sách hiện trạng
>    thái rõ; đổi máy đầu thì tải lại, package đã chọn không
>    còn trong danh sách vẫn giữ và hiện rõ "không còn trên
>    máy" ở đầu danh sách.
> 2. **Root đầu phiên, bỏ ensure-root trước mỗi lệnh** (thống
>    nhất mới, thay quy tắc 0.1.4): cấp quyền root **một lần
>    đầu phiên** (máy boot/phiên mới/reconnect; đã `uid=0`
>    thì không `adb root` lại tránh restart adbd làm xViewer
>    ngắt), sau đó lệnh root chạy thẳng
>    `adb -P <cổng> -s <serial> shell <lệnh>` không `su`/`-c`,
>    **không kiểm tra `shell id`/xin root trước mỗi lệnh**.
>    Chỉ khi lệnh lỗi `Permission denied`/`must be root` mới
>    cấp root lại rồi chạy lại đúng một lần; vẫn lỗi báo đầu
>    ra nguyên văn. Sau `proxy-apply` máy reset mất root =
>    phiên mới: chờ online/boot, cấp root một lần, nối lại
>    scrcpy cùng cửa sổ, rồi mở mạng + mở TikTok. Đường lấy
>    lại scrcpy không chạy `adb root`/`kill-server`/forward
>    thủ công; nhật ký ghi rõ nguyên nhân ngắt (adbd restart)
>    + đầu ra cụ thể khi cấp root.
> 3. **Bar TikTok sau Change**: Change xoá dữ liệu xong cài
>    lại TikTok thì bar tự kiểm tra lại gói TikTok (lặp tới
>    ~3 phút) và hiện đầy đủ nút ngay khi thấy gói, không cần
>    reset cửa sổ; áp dụng cả sau cài APK thủ công.
> 4. **Cài đặt khác trên bar** thêm **Cấp quyền root** thủ
>    công (`adb root` đúng cổng máy, log đầu ra cụ thể, cập
>    nhật trạng thái root của phiên) và **Reset độ phân
>    giải** gồm **Đặt lại DPI** (`adb shell wm density
>    reset`) + **Đặt lại độ phân giải** (`adb shell wm size
>    reset`) hiện thẳng trong menu, lỗi báo nhật ký + dải đáy
>    cửa sổ.
>
> Giữ nguyên: dùng chung adb server 5037/5038 của xViewer
> (không server cổng riêng, không kill/restart xViewer),
> proxy giữ nguyên phonetool chỉ bước cuối `proxy-apply`
> không autostart + thử lại dùng proxy phiên trước, trang
> Change gọn (không gửi country/fake, để mặc định server),
> mapping Xoá bộ nhớ trong=`piccoma` (Factory nhanh bật/tắt
> được), Gỡ app=`uninstall_apps`, Xoá WiFi=`wipe_wifi`, Xoá
> dấu vết=`wipe_hidden`, Đặt lại tên máy=`reset_name`, Change
> không đóng cửa sổ + loading Đang change, một adb duy nhất
> từ config không mặc định, hãng Random tự random brand,
> bar một nút Change + Xác nhận/Hủy không đếm ngược, khoá
> thao tác theo serial, hysteresis chống chập chờn.
> **Chưa test lại trên Windows/máy thật** — qua `cargo test`
> offline + cross-compile exe Windows x64. Cần test theo
> checklist ở cuối trước khi dùng cho máy quan trọng.

## Cách dùng

1. Mở **xViewer trước** trên cùng máy tính (API chỉ chạy local
   `http://127.0.0.1:22222`). App dùng chung adb server
   5037/5038 của xViewer và **không tự dựng adb server riêng**;
   chưa thấy server nào thì nhật ký/dải trạng thái báo "chưa
   thấy xViewer — mở xViewer trước" và app không quét/điều
   khiển được máy cho tới khi xViewer mở (tránh giành USB làm
   xViewer mất kết nối).
2. Vào mục **Change** thiết lập:
   - **API key** (Dashboard xViewer) và **Auth token** (trang tài
     khoản portal xViewer). Bấm vào ô thì gợi ý biến mất và caret
     hiện rõ để gõ ngay; ô đã có giá trị thì hiện dấu chấm che,
     bấm vào không xoá giá trị. Không chia sẻ file config chứa
     hai giá trị này.
   - **Đường dẫn adb:** (bắt buộc, không có mặc định) bấm **Chọn…**
     chọn `adb.exe` (hoặc thư mục chứa nó/thư mục gốc xViewer, app
     tự ghép), hoặc gõ tay đường dẫn đầy đủ. Đường dẫn có dấu cách
     như `E:\Program Files\xViewer\tools\adb.exe` dùng nguyên,
     không cần ngoặc kép; gõ tên trần `adb.exe` là chưa hợp lệ
     (app cảnh báo, không dùng PATH/cwd). Đây là **một đường dẫn
     adb duy nhất cho toàn app** (quét, điều khiển, cài APK,
     proxy, tự cấp root, scrcpy qua biến `ADB`) — app không tự
     dùng adb nào khác. **Chưa chọn** thì mọi thao tác cần adb báo
     rõ "chưa chọn đường dẫn adb" và không chạy adb nào.
   - **Thư mục APK:** ngay dưới đường dẫn adb — bấm **Chọn…** chọn
     thư mục (picker thư mục native) hoặc gõ tay. App quét file
     `.apk/.xapk/.apks/.apkm` ở **tầng trên cùng** của thư mục và
     hiện số file/danh sách gọn ngay dưới ô. Khi Change, app gửi
     `apk` = đường dẫn tuyệt đối các file cách nhau dấu phẩy, sắp
     xếp ổn định theo tên file; kết quả `apkInstalled`/
     `apkInstallOk` nếu API trả về sẽ ghi nhật ký. Chưa chọn/trống
     thì không gửi `apk`; đường dẫn đã chọn mà không đọc được/
     không tồn tại thì báo rõ nhật ký khi lưu và khi Change, và
     không gửi apk hỏng.
   - **Hãng** (Random/Google/Infinix/Nokia/Poco/Redmi/Samsung/
     Vivo/Xiaomi), **Android** 14/15/16 (mặc định 15), **Chế độ**
     (Không xoá/Xoá app/Factory/Factory nhanh) và các toggle
     theo chế độ (mặc định BẬT, xem mục Setting Change). Không
     còn toggle fake/ô Country: server mặc định bật/VN, payload
     không gửi các trường đó. Chọn **Random** thì mỗi lần Change
     app tự random một
     hãng trong 8 hãng còn lại, gửi hãng đó như chọn tay (không
     gửi `random=1`) và ghi nhật ký hãng trúng.
   - Bấm **LƯU THIẾT LẬP**. **Chỉ thiết lập đã lưu mới áp dụng cho
     bar** (kể cả đường dẫn adb/thư mục APK vừa chọn): sửa chưa
     lưu hiện rõ trạng thái "Chưa lưu — bar vẫn dùng bản đã lưu",
     đóng app không tự lưu bản nháp. Enter trong ô nhập cũng là
     lưu như nút (trừ ô Tìm package chỉ để lọc). Config cũ đọc không mất lựa chọn; trường mới
     thiếu trong config cũ lấy mặc định theo spec dưới đây.
3. Cắm máy, bật USB debugging. App quét bằng adb đã chọn chỉ
   trên **cổng adb server dùng chung 5037/5038 của xViewer**
   (chỉ cổng đã có server nghe — kiểm tra TCP trước khi hỏi để
   lệnh adb không tự dựng server mới giành USB), gộp danh
   sách, khử trùng theo serial và nhớ cổng từng máy cho lệnh
   điều khiển/scrcpy/tự cấp root. Nhật ký ghi dòng chẩn đoán
   cổng quét (máy ở cổng nào, cổng nào bỏ qua vì chưa có
   server) mỗi khi kết quả đổi. Mở tool/quét/mở cửa sổ
   scrcpy/đóng tool không làm xViewer mất máy/mất root: app
   không dựng/kill/restart server nào của xViewer.
4. **Tự cấp root:** máy boot xong (`boot_completed`) app tự chạy
   `adb root` **một lần cho phiên kết nối đó** bằng adb đã chọn
   trên đúng cổng máy hiện diện (5037/5038), parse
   xroot/root và xác minh `uid=0`. Rút ra cắm lại hoặc reboot sau
   Change/boot mới là phiên mới, cấp lại một lần; trong cùng
   phiên không cấp lặp mỗi vòng quét. **Root thành công mới**
   kiểm tra gói TikTok trên máy và chặn truy cập mạng TikTok
   theo cơ chế sẵn có (iptables theo UID); kết quả ghi nhật ký.
   Root lỗi: nhật ký + dải trạng thái đáy cửa sổ điều khiển,
   không chặn mạng, không retry dồn dập — chỉ thử lại khi phiên
   boot/kết nối mới. Chưa chọn adb thì báo rõ, không lấy adb khác.
5. **Change từ bar:** mở cửa sổ điều khiển của máy, bấm nút
   **Change thiết bị** trên bar (một nút duy nhất, không menu
   con). Hộp **Xác nhận Change** hiện serial + tóm tắt thiết lập
   đã lưu với nút **Xác nhận/Hủy** — **không đếm ngược tự xác
   nhận/tự hủy**, để bao lâu cũng chỉ chạy khi bấm Xác nhận; Hủy
   thì không làm gì. Xác nhận mới chạy `changeinfo` cho serial
   của cửa sổ đó theo thiết lập đã lưu. **Cửa sổ điều khiển
   không bị đóng**: dải đáy cửa sổ máy hiện đồng hồ loading
   tròn + "Đang change", hàng thiết bị đó ở main (Điều khiển)
   cũng hiện đồng hồ + "Đang change" (máy reset mất khỏi quét
   vẫn giữ hàng đó), trang Change hiện "Đang change... (serial)".
   Thành công máy tự reset, ghi nhật ký (kèm
   `deviceNameSet`/`apkInstalled`/`apkInstallOk` nếu API trả),
   máy quay lại thì scrcpy nối lại trong cùng cửa sổ; lỗi ghi
   nhật ký + dải đáy và cửa sổ vẫn còn để bấm Change lại. Không
   watch/poll trong lúc chờ. Máy đang Change bấm nữa bị chặn;
   máy khác vẫn Change được. Đang Change mà bấm X đóng cửa sổ
   máy, bấm hàng máy ở main, Reset toàn bộ cửa sổ hoặc máy mất
   khỏi quét: cửa sổ **không bị đóng**, nhật ký + dải đáy báo
   chờ Change xong rồi đóng. Đang Change/tự cấp root mà đóng
   app, app hỏi xác nhận trước. Máy trong
   `config/devices_deny.txt` không Change/tự cấp root được.

**Khóa thao tác theo máy:** trên cùng một máy, **Change**,
**Đổi proxy** (mọi nhánh trong popup, kể cả gắn proxy thủ
công), **Khóa/Mở khóa truy cập mạng TikTok** và **kiểm tra
máy lúc boot** (tự cấp root/chặn mạng/force-stop) loại trừ
nhau: máy đang làm một việc thì bấm việc khác bị từ chối ngay,
nhật ký + dải đáy báo rõ máy đang Change/đang đổi proxy/đang
khóa-mở mạng/đang kiểm tra máy lúc boot, không chạy song song
trên cùng máy. Khóa được giữ đồng bộ ngay khi bấm (không có
khe bấm nhanh chạy hai luồng, kể cả nút **Bỏ proxy cũ, lấy
mới** cũng không chen vào lúc máy đang bận). Nhánh **Lùi ngày
thủ công**: gắn proxy xong khóa **vẫn giữ** trong suốt lúc chờ
chỉnh ngày trong Settings (tối đa 30 phút) — bấm Change/Đổi
proxy/Khóa-Mở mạng lúc đó bị từ chối với lý do "đang đổi proxy
(chờ chỉnh ngày)", chỉ khi chỉnh xong mở mạng + mở TikTok
hoặc hết thời gian chờ khóa mới nhả. Máy vừa boot mà đang bận
việc khác thì kiểm tra lúc boot **hoãn** (chưa cấp root/chặn
mạng, không mất lượt cấp root của phiên) và tự thử lại ở vòng
quét sau. Máy khác vẫn chạy song song bình thường. Xong việc
(kể cả lỗi) khóa tự nhả, bấm tiếp được ngay.

**Zip này không kèm `adb.exe`/`scrcpy.exe`** và **không kèm file
config thật nào** — chỉ có thư mục rỗng `config\scrcpy\` để chép
bộ scrcpy vào; giải nén đè lên bản cũ không ghi đè config/key của
người dùng. Cấu trúc cạnh `xphonetool.exe`:

```text
xphonetool.exe
config\scrcpy\scrcpy.exe  (chép bộ scrcpy kèm các file đi cùng vào config\scrcpy)
config\change_config.json (app tự tạo khi bấm LƯU THIẾT LẬP)
```

## Setting Change

Trang Change đã gọn lại (2026-12-23): không còn toggle Fake
SIM/Fake vị trí/Random MAC/Đếm bước chân/Fake giờ cài và ô
Country — các thông số đó **server xViewer mặc định bật**
(`country=VN`, `fakesim/fakelocation/randommac/stepcounter/
fakeinstalltime=1`) nên app không hiển thị và **payload không
gửi** các trường `country/fakesim/fakelocation/randommac/
stepcounter/fakeinstalltime` nữa, để nguyên mặc định server.
Config cũ còn các trường này thì đọc bỏ qua không lỗi, lưu lại
không giữ nữa.

- **Hãng Random**: tự random cho từng lần Change, gửi
  `brand=<hãng đã random>`, nhật ký ghi hãng trúng.
- **Chế độ**: gửi `wipe=none/apps/full/fast`. Chọn **Xoá app**
  hiện picker **App cần xoá**: ô "Tìm package... (từ máy đầu
  đã chọn)" + danh sách checkbox package tải từ máy đầu tiên
  đã chọn (máy đầu tiên đang mở cửa sổ, chưa mở thì máy sẵn
  sàng đầu tiên) qua adb dùng chung 5037/5038
  (`pm list packages` + `pm list packages -s` phân biệt nhãn
  `system`), tìm/lọc theo text (cuộn chuột trong danh sách,
  kéo cao cửa sổ thì danh sách dài hơn), chọn nhiều package;
  cần chọn ít nhất 1 package rồi **LƯU THIẾT LẬP** mới chạy
  được (nháp/đã lưu tách riêng, payload `packages` đúng các
  package đã chọn cách nhau dấu phẩy). Chưa có máy/đang
  tải/tải lỗi: khung danh sách hiện trạng thái rõ, không
  crash; đổi máy đầu thì tải lại danh sách, lựa chọn đã lưu
  giữ nguyên — package không còn trong danh sách vẫn giữ
  trong lựa chọn và ghim đầu danh sách nhãn "không còn trên
  máy" để tự bỏ chọn nếu muốn. API key/Auth token chứa
  khoảng trắng bị chặn trước khi chạy.
- **Mapping nhãn toggle → tham số** (chốt 2026-12-23, nhật ký
  ghi dòng mapping kèm giá trị thực gửi mỗi lần Change):
  **Xoá bộ nhớ trong = `piccoma`**, **Gỡ app đã cài (về như
  máy mới) = `uninstall_apps`**, **Xoá WiFi đã lưu =
  `wipe_wifi`**, **Xoá dấu vết app trên bộ nhớ =
  `wipe_hidden`**, **Đặt lại tên máy = `reset_name`**.
- **Factory**: một cột nhãn trái (căn phải) nút gạt phải đúng
  hình mẫu: Xoá bộ nhớ trong, Gỡ app đã cài (về như máy mới),
  Xoá WiFi đã lưu, Xoá dấu vết app trên bộ nhớ, dòng cảnh báo
  "⚠ Xoá dữ liệu app và tài khoản, không hoàn tác. App đã cài,
  ảnh và file vẫn còn nếu không bật \"Gỡ app đã cài\" và \"Xoá
  bộ nhớ trong\".", rồi Đặt lại tên máy. **Mọi toggle mặc định
  BẬT**, tắt tay được, nhớ lựa chọn, chỉ áp dụng khi **LƯU
  THIẾT LẬP** (bản nháp/đã lưu tách riêng, bar dùng bản đã lưu).
- **Factory nhanh**: Xoá bộ nhớ trong, Gỡ app đã cài (về như
  máy mới), Xoá WiFi đã lưu + cùng dòng cảnh báo; **không có**
  Xoá dấu vết app trên bộ nhớ (`wipe_hidden=0`), **không có**
  Đặt lại tên máy (`reset_name=0`). Toggle Xoá bộ nhớ trong
  (`piccoma`) ở Factory nhanh **mặc định BẬT như hình mẫu, tắt
  tay được** (không khoá): bật thì payload gửi `piccoma=1` kèm
  `wipe=fast`, tắt thì gửi `piccoma=0`; lưu thiết lập/bản nháp
  như các toggle khác (chỉ áp dụng khi **LƯU THIẾT LẬP**),
  nhật ký Change ghi mapping nhãn→tham số kèm giá trị thực gửi.
- **Không xoá**: đúng hình mẫu — **chỉ** toggle **Đặt lại
  tên máy** (`reset_name`); payload mask
  `piccoma/uninstall_apps/wipe_wifi/wipe_hidden=0`.
- **Xoá app**: đúng hình mẫu — picker **App cần xoá** (trên),
  toggle **Xoá dấu vết app trên bộ nhớ** (`wipe_hidden`, mặc
  định BẬT) + chú thích "Xoá dữ liệu các app đã chọn và mọi
  tài khoản trên máy (Google, WhatsApp...), app vẫn còn.",
  toggle **Đặt lại tên máy** (`reset_name`); payload mask
  `piccoma/uninstall_apps/wipe_wifi=0`, `wipe_hidden`/
  `reset_name` theo toggle, `packages` đúng các package đã
  chọn.
- Config cũ `uninstall_apps/wipe_wifi=false` (hệ quả khoá
  toggle bản cũ): mở app giữ nguyên, lần đầu chọn
  Factory/Factory nhanh ở bản này mặc định BẬT; đã tự tay tắt
  ở bản này thì app nhớ và giữ tắt. `piccoma` tương tự ở
  Factory/Factory nhanh (mở app không tự bật nguy hiểm; đã tắt
  tay thì giữ tắt, chưa chạm tay thì chọn Factory/Factory
  nhanh lần đầu mặc định BẬT).
- **Thư mục APK**: xem bước 2; quét tầng trên cùng, sắp xếp theo
  tên file, gửi đường dẫn tuyệt đối cách nhau dấu phẩy.
- `reboot=1` khi Factory/Factory nhanh, còn lại `reboot=0`.

## Bar cửa sổ máy

- **Change thiết bị**: một nút duy nhất → hộp Xác nhận/Hủy không
  đếm ngược (mục Cách dùng bước 5). Không còn change kiểu
  cũ/kiểu mới/chỉ change.
- Menu **Cài đặt khác** không còn **Cấu hình ROM** và **Xoá dữ
  liệu**; giữ Cài đặt ứng dụng, **Cấu hình WiFi** (nơi duy nhất
  thiết lập WiFi cho đổi proxy), Reset toàn bộ cửa sổ, và thêm
  (0.1.5): **Cấp quyền root** thủ công — `adb root` thẳng đúng
  cổng máy, nhật ký ghi đầu ra cụ thể, cập nhật trạng thái
  root của phiên (adbd restart thì nối lại scrcpy cùng cửa
  sổ); **Reset độ phân giải** gồm **Đặt lại DPI**
  (`adb shell wm density reset`) và **Đặt lại độ phân giải**
  (`adb shell wm size reset`) hiện thẳng trong menu, chạy
  thẳng adb shell đúng cổng máy, log đầu ra cụ thể, lỗi báo
  nhật ký + dải đáy cửa sổ. Các chức năng khác của bar giữ
  nguyên (kể cả Xóa dữ liệu Tiktok trong menu TikTok).
- **Sau Change/cài APK**: bar tự kiểm tra lại 5 gói TikTok
  (ngay + lặp mỗi 5 giây tới ~3 phút) và hiện đầy đủ nút
  ngay khi thấy gói, không cần reset cửa sổ. Quét lỗi/chưa
  thấy gói trong lúc chờ cài lại không thu hẹp bar; hết lượt
  mà quét thành công không có gói nào mới rút gọn.
- **Đổi proxy**: popup giữ nguyên như phonetool (Đổi proxy / Lùi
  5 ngày + Đổi proxy / Lùi tùy chỉnh... / Lùi ngày thủ công /
  Gắn proxy thủ công). Máy đang có proxy phiên trước chờ thử
  lại thì popup hiện thêm dòng "Đang có proxy phiên trước chờ
  thử lại" + nút **Bỏ proxy cũ, lấy mới**. Xem mục Đổi proxy
  qua proxy-apply.

## Tự cấp root + chặn mạng TikTok

- Chỉ sau khi máy boot xong, một lần/phiên/serial (xem bước 4);
  không còn nút Cấp quyền root trên trang Change, không cài thêm
  gì lên máy.
- Dùng đúng adb đã chọn trên đúng cổng máy hiện diện
  (5037/5038); cổng đó không thấy serial sẵn sàng thì
  báo lỗi rõ, không chạy root, không chờ 30 giây. Adb xViewer báo
  `adbd is already running as xroot`/`restarting adbd as xroot`
  (và biến thể `as root`) là đã có root;
  `cannot run as root/xroot in production builds` là không cấp
  được. App chờ máy online lại tối đa 30 giây trên cùng cổng rồi
  xác minh `adb shell id` có `uid=0` (bước xác minh không làm
  sai kết quả khi adbd đã báo xroot).
- **Root đầu phiên, không ensure trước mỗi lệnh** (0.1.5,
  thay quy tắc kiểm tra quyền trước mọi lệnh của 0.1.4 — quan
  sát thật: tool lấy lại scrcpy/đổi proxy thì xViewer ngắt
  rồi nối lại ngay, khả năng do cấp quyền root restart adbd):
  root chỉ cấp **một lần đầu phiên** (máy boot/phiên
  mới/reconnect; kiểm tra nhẹ `adb shell id` lúc đầu phiên,
  đã `uid=0` thì **không chạy `adb root` lại** tránh restart
  adbd). Sau đó mọi lệnh/nhóm lệnh root (chặn/mở mạng
  TikTok, WiFi, ngày giờ, cookies, IME) chạy thẳng
  `adb -P <cổng> -s <serial> shell <lệnh>` không `su`/`-c`,
  **không kiểm tra `shell id`/xin root trước mỗi lệnh**. Chỉ
  khi lệnh lỗi `Permission denied`/`must be root` mới cấp
  root lại (`adb root` thẳng đúng cổng máy, nhật ký ghi
  nguyên nhân ngắt adbd restart + đầu ra cụ thể, nối lại
  scrcpy cùng cửa sổ nếu adbd restart) rồi **chạy lại lệnh
  đúng một lần**; vẫn lỗi báo mã thoát + stdout/stderr
  nguyên văn — không retry vô hạn. Cờ root một-lần/phiên
  reset khi máy mất khỏi quét/kết nối lại/adbd reset để
  phiên sau tự cấp lại; probe boot giữ khoá thao tác theo
  máy. Lấy lại scrcpy (Reset phiên scrcpy/nối lại) không
  chạy `adb root`/`kill-server`/forward thủ công, chỉ kill
  scrcpy của app + spawn scrcpy mới trên cổng dùng chung —
  nhật ký chẩn đoán ghi rõ điều này để đối chiếu nếu xViewer
  vẫn ngắt lúc lấy scrcpy.
- Root thành công mới quét 5 gói TikTok thật trên máy
  (0.1.7): có gói nào chặn mạng gói đó theo UID tươi
  (iptables IPv4+IPv6), chính + Lite cùng cài thì chặn cả
  hai, rồi force-stop mọi gói đã cài. Quét lỗi thì probe lại
  vòng sau, bar/cache giữ nguyên. Root lỗi không chặn mạng
  nhưng vẫn quét chỉ-đọc để bar đúng gói thật. Lệnh root chạy thẳng
  `adb -P <cổng của máy> -s <serial> shell <lệnh>` như mẫu
  `run_adb_su` — **bỏ `su`/`-c`** vì adb đã root/xroot (bản cũ
  chen `su -c` nên chặn mạng thất bại trên máy xViewer). Nhật
  ký ghi rõ có/không TikTok, UID, và khi lỗi ghi **đầu ra cụ
  thể của lệnh** (mã thoát + stdout/stderr nguyên văn), không
  còn thông báo chung chung "thất bại — xem log". Áp dụng cả mở
  mạng TikTok và các lệnh root trong luồng proxy (bật/nối WiFi,
  đặt ngày giờ). Root lỗi không check để chặn, không retry
  trong phiên.

## Chống chập chờn kết nối adb

Nguyên nhân trong code: quét gộp 5037/5038 mỗi ~2
giây (timeout 3 giây/cổng), trước đây một vòng quét
lỗi/timeout, server dùng chung tạm chưa nghe, hoặc máy thoáng
`offline`/`unauthorized` là máy bị coi mất/không sẵn sàng
ngay — đóng cửa sổ/scrcpy, trạng thái ở main nhấp nháy; cùng
serial sẵn sàng ở nhiều cổng thì cổng chọn theo ưu tiên từng
vòng nên cổng của máy nhảy qua lại. Nay:

- **Hysteresis N=3 vòng**: máy đang sẵn sàng mà một vòng
  không cổng nào thấy sẵn sàng (lỗi/timeout/offline/
  unauthorized/mất khỏi danh sách) thì giữ nguyên trạng thái
  sẵn sàng + cổng cũ, không đóng scrcpy, không đổi trạng thái
  hiển thị; chỉ sau **3 vòng quét liên tiếp** không thấy sẵn
  sàng ở mọi cổng mới coi mất máy/chuyển trạng thái thật.
  Máy quay lại trước đó thì khôi phục êm, không đóng/mở cửa
  sổ. Vòng quét lỗi toàn bộ mọi cổng không tính vào đếm.
- **Port stickiness**: cổng đang dùng còn thấy máy sẵn sàng
  thì giữ cổng đó, không nhảy cổng theo ưu tiên khi cổng khác
  thoáng thấy máy; chỉ đổi cổng khi cổng cũ không còn thấy
  máy sẵn sàng và cổng mới thấy sẵn sàng.
- **Log chẩn đoán khi đổi trạng thái** (tạm mất/khôi phục/mất
  hẳn/đổi cổng) kèm cổng + lý do (timeout/lỗi cổng/chưa có
  server/offline/unauthorized), ghi một lần lúc chuyển, không
  spam mỗi vòng quét.
- Root cấp một lần đầu phiên, lệnh root chạy thẳng không
  kiểm tra/xin root trước mỗi lệnh nên không tự gây restart
  adbd/rớt scrcpy (xem mục Tự cấp root).

## Change qua API xViewer

- `POST http://127.0.0.1:22222/api/xrom/changeinfo`, header
  `X-API-Key` + `X-Auth-Token`, body JSON gồm serial/hãng/
  Android/wipe/piccoma/uninstall_apps/wipe_wifi/wipe_hidden/
  reset_name (+ packages khi Xoá app, + apk khi thư mục APK có
  file) /reboot. **Không gửi** `country/fakesim/fakelocation/
  randommac/stepcounter/fakeinstalltime` (để mặc định server).
  Nhật ký ghi dòng mapping nhãn→tham số kèm giá trị thực gửi
  (Xoá bộ nhớ trong=piccoma, Gỡ app=uninstall_apps, Xoá
  WiFi=wipe_wifi, Xoá dấu vết=wipe_hidden, Đặt lại tên
  máy=reset_name; piccoma ở Factory/Factory nhanh gửi đúng
  giá trị toggle đã chọn, Không xoá/Xoá app mask `piccoma=0`).
  Gọi qua `curl.exe` có sẵn trên Windows (header/body qua
  stdin, không lộ key/token trong command line/log).
- Request chờ tới khi đổi xong mới trả (timeout 3600 giây) trên
  thread nền, UI không treo; không theo dõi adb/status, không
  log từng mốc. Khi bắt đầu, app **giữ nguyên cửa sổ điều
  khiển** (đáy cửa sổ + hàng thiết bị ở main hiện đồng hồ
  loading + "Đang change") và giữ máy khỏi tự probe/tự mở mới
  để không tranh chấp xViewer lúc reboot — máy reset mất khỏi
  quét cũng không đóng cửa sổ; xong thả giữ — phiên mới nên máy
  boot xong được tự cấp root lại một lần, probe xong scrcpy nối
  lại trong cùng cửa sổ. Lỗi thì cửa sổ còn nguyên để bấm lại.
- Timeout/đứt kết nối không có nghĩa máy chưa đổi xong — kiểm tra
  trực tiếp trên xViewer như log nhắc.

## Đổi proxy qua proxy-apply (xViewer)

Giữ nguyên như phonetool: popup Đổi proxy (Đổi proxy / Lùi 5
ngày / Lùi tùy chỉnh / Lùi ngày thủ công / Gắn proxy thủ công),
cấu hình WiFi ở **Cài đặt khác > Cấu hình WiFi** trên bar (không
tạo cấu hình WiFi mới ở mục Proxy), key TMproxy/ktproxy ở mục
Proxy, chặn/mở mạng TikTok, vị trí lùi ngày trong luồng. Chỉ
khác bước gắn proxy cuối: không dùng app socks nữa, thay bằng
API xViewer.

Luồng một lần Đổi proxy:

1. **Kiểm tra trước, chưa chặn mạng**: đã có cấu hình WiFi ở menu
   bar chưa (chưa có thì báo thiết lập ở Cài đặt khác > Cấu hình
   WiFi trước khi chạy), X-API-Key đã lưu ở thiết lập Change
   chưa (chưa lưu thì báo vào mục Change lưu trước), và **nguồn
   proxy + key**: gắn thủ công hoặc có proxy phiên trước chờ thử
   lại thì không cần key; phải lấy proxy mới mà ô key trống thì
   **dừng báo rõ ngay, chưa chặn/force-stop TikTok**.
2. **Chặn mạng TikTok trước** (nếu máy có TikTok; chặn thất bại
   thì dừng, nhật ký ghi đầu ra lệnh cụ thể).
3. Lùi ngày thủ công (nếu chọn) đặt lại ngày giờ như phonetool.
   (0.1.6: bỏ airplane/tắt WiFi thừa — cả lựa chọn WiFi
   Bật/Tắt ở trang Proxy đều chỉ lưu config cũ
   `wifi_off_on_change`, không còn tác dụng lên máy; chỉ đảm
   bảo WiFi bật + nối SSID đã lưu ở bước 4.)
4. **Lệnh root thẳng `adb shell`** (không `su -c`, đúng cổng
   `-P` theo serial) bật WiFi + kết nối WiFi đã lưu trong cấu
   hình WiFi menu bar, đợi kết nối có mạng (tối đa 60 giây).
5. **Lấy thông tin proxy lấy host/port** theo key TMproxy/
   ktproxy hiện có (kèm cooldown/phân bổ key như cũ), hoặc dùng
   proxy thủ công người dùng nhập (`host:port`,
   `host:port:user:pass`, `user:pass@host:port`, có thể kèm
   `socks5://`/`http://`).
6. **Gắn proxy**: `POST http://127.0.0.1:22222/api/xrom/proxy-apply`
   với header `X-API-Key` đã lưu (không `X-Auth-Token`),
   `Content-Type: application/json`, body JSON tối thiểu chỉ
   trường có giá trị thật: `serial/host/port` (`port` dạng
   **số**), `type` chỉ khi khác socks5 (socks5 là mặc định
   server nên bỏ), `user`/`pass` chỉ khi không rỗng —
   **tuyệt đối không gửi `autostart`**. Log mốc thời gian
   quanh lời gọi: trước gọi trạng thái máy/root/scrcpy +
   payload đã che pass, sau gọi elapsed + HTTP/body + trạng
   thái ngay sau.
7. **Thành công** (0.1.6): đọc trạng thái thật ngay sau
   proxy-apply (online/root/scrcpy, lệnh chỉ-đọc). Máy vẫn
   online + root còn + scrcpy còn sống thì **hoàn tất thẳng**:
   không chờ boot, không cấp root lại, không kill/nối lại
   scrcpy — lùi ngày (nếu chọn), mở mạng + mở TikTok ngay.
   Chỉ khi thật sự mất máy/root/scrcpy mới phục hồi đúng bước
   thiếu, ghi rõ từng bước trong nhật ký:
   (a) chờ máy online lại + `sys.boot_completed=1` tối đa
   **180 giây** (đáy cửa sổ máy + hàng máy ở main hiện "Đang
   chờ máy kết nối lại…", cửa sổ điều khiển giữ nguyên, không
   đóng/mở lại; nhật ký ghi trạng thái từng cổng khi đổi);
   (b) cấp quyền root một lần cho phiên mới (máy reset mất
   root; đã `uid=0` thì không `adb root` lại); (c) nối lại scrcpy **trong cùng cửa sổ điều khiển**
   (đúng một scrcpy/máy, chờ child cũ chết hẳn trước khi spawn
   thay thế; nối lại sau adbd restart/proxy-apply chạy ngay
   không bị debounce 12 giây nuốt — chỉ yêu cầu trùng thường
   khi scrcpy đang sống mới hoãn hẹn lại, và scrcpy thoát lúc
   giữ cửa sổ thì app tự nối lại khi máy sẵn sàng, tối đa 3
   lần cách nhau ≥5 giây); rồi mới lùi ngày tự động (nếu chọn)
   ở đúng vị trí như phonetool, **mở mạng TikTok và mở
   TikTok**. Phục hồi quá 180 giây/chưa root được: nhật ký +
   dải đáy nói thẳng **TikTok vẫn đang bị chặn mạng**, cửa sổ
   giữ nguyên trạng thái chờ, thử lại bằng menu **Mạng TikTok
   > Mở khóa truy cập mạng** trên bar (lệnh iptables lỗi
   Permission denied thì app cấp root lại + chạy lại một
   lần) hoặc thử lại Đổi proxy. Lùi ngày thủ công: mở màn hình chỉnh ngày như cũ,
   chỉnh xong mới mở mạng + mở TikTok; trong lúc chờ chỉnh
   ngày khóa thao tác của máy vẫn giữ (xem mục Khóa thao tác
   theo máy), hết 30 phút không chỉnh thì báo hết thời gian
   chờ và nhả khóa.
8. **Thất bại**: báo rõ bước (chặn mạng / đợi WiFi / lấy proxy /
   proxy-apply) + đầu ra cụ thể. Lỗi **sau khi đã chặn mạng**
   (đợi WiFi quá hạn, lấy proxy lỗi, gắn proxy lỗi) nhật ký +
   dải đáy nói thẳng **TikTok vẫn đang bị chặn mạng** và cách
   gỡ: menu **Mạng TikTok > Mở khóa truy cập mạng** trên bar,
   hoặc thử lại Đổi proxy. Proxy đã lấy được mà gắn lỗi
   thì app lưu proxy đó theo serial vào
   `config/proxy_retry/<serial>.txt` (bền qua restart app; file
   chứa user/pass proxy như config key, không chia sẻ thư mục
   config): bấm Đổi proxy **thử lại dùng luôn proxy phiên trước
   gọi proxy-apply lại, không lấy proxy mới** (không tốn
   key/cooldown). Muốn bỏ proxy cũ: mở popup Đổi proxy (có dòng
   "Đang có proxy phiên trước chờ thử lại") bấm **Bỏ proxy cũ,
   lấy mới** — lần đổi tiếp theo lấy proxy mới theo key. Gắn
   thành công thì xoá bản lưu, lần đổi sau lấy proxy mới. Nhập
   proxy thủ công mới thì dùng proxy mới đó. API proxy-apply trả
   `success:false` luôn tính là gắn thất bại kể cả kèm `code:0`.

## Đóng cửa sổ/thoát app: chỉ kill adb/scrcpy của app

Hai bên dùng chung một file `adb.exe` của xViewer nên app **không
bao giờ kill theo tên** `adb.exe`/`scrcpy.exe` (không `taskkill`,
không `adb kill-server` trên 5037/5038):

- **scrcpy**: đóng cửa sổ máy nào chỉ kill đúng tiến trình scrcpy
  app tự spawn cho máy đó (serial/generation, kiểm chứng pid +
  thời điểm tạo); thoát app kill toàn bộ scrcpy của app như vậy.
  scrcpy chỉ mở từ `config\scrcpy\scrcpy.exe`, nhận adb đã chọn
  qua biến `ADB` kèm cổng của máy; chưa chọn adb thì không mở,
  báo rõ. Chưa chép bộ scrcpy thì Change/tự cấp root vẫn dùng
  được, chỉ cửa sổ điều khiển không mở.
- **adb — dùng chung hoàn toàn với xViewer** (2026-12-23):
  nguyên nhân xViewer đang chạy bình thường mà mở tool là mất
  kết nối là bản cũ **tự dựng adb server cổng riêng** ngay khi
  mở app (kế thừa phonetool) và quét/lệnh không serial đi cổng
  riêng đó — hai server giành một thiết bị USB. Bản này **bỏ
  hẳn cổng riêng**: chỉ hỏi/dùng server 5037/5038 của xViewer
  bằng đúng file adb đã chọn; trước khi hỏi một cổng app kiểm
  tra TCP có server nghe không, cổng chưa nghe thì bỏ qua
  không chạy lệnh adb (lệnh adb tới cổng chưa nghe tự dựng
  server mới giành USB); lệnh không rõ cổng máy cũng không
  chạy (trừ `adb version` kiểm chung file). Chưa thấy server
  5037/5038 nào: nhật ký + dải trạng thái báo "chưa thấy
  xViewer — mở xViewer trước", không tự dựng server. Mọi lệnh
  adb/scrcpy đi đúng cổng máy hiện diện (env
  `ANDROID_ADB_SERVER_PORT`/`ADB_SERVER_PORT` = 5037/5038),
  không nằm trong Job Object của app, cây kill loại trừ
  `adb.exe`; đóng cửa sổ/đóng tool chỉ kill scrcpy/lệnh adb
  của app, **không kill/restart/kill-server server xViewer**
  nên xViewer giữ nguyên máy/root.

## Bản quyền theo mã máy (0.1.24)

- Mã máy là UUID phần cứng mainboard
  (`Win32_ComputerSystemProduct`): ổn định theo máy, cài
  lại Windows vẫn nguyên; đổi mainboard thì mã đổi, cần cấp
  phép lại. Xem/copy mã ở mục **Thông tin** (thẻ **Mã máy
  (bản quyền)**) hoặc ở cửa sổ bản quyền khi chưa được cấp.
- Danh sách cấp phép: gist
  https://gist.githubusercontent.com/blithepham/2679d25fbd25dfeecd79e5aeb4ab7517/raw/xphonetool.txt
  — mỗi dòng một mã máy, sửa gist là có hiệu lực lần mở app
  sau (link ngắn không chứa revision). Dòng không đúng dạng
  mã máy (ghi chú, nội dung tạm như `1`) bị bỏ qua và app
  báo rõ số mã hợp lệ.
- Mất mạng/lỗi gist: grace 14 ngày từ lần kiểm tra OK gần
  nhất (cache `config/license.dat`); quá hạn thì chặn kèm
  lý do cụ thể + nút **Kiểm tra lại**, không khóa vĩnh
  viễn. Không đọc được mã máy (UUID rỗng/toàn 0) thì chặn
  kèm hướng dẫn khởi động lại máy.
- Không nhập key, không hạn dùng cho máy đã được cấp.

## Cập nhật (0.1.24)

- Kiểm tra khi mở app (lỗi mạng thì im lặng) và bằng nút
  **Kiểm tra cập nhật** ở **Thông tin** (lỗi báo cụ thể).
  Nguồn version:
  https://raw.githubusercontent.com/blithepham/xphonetool/main/version.txt
  (dòng đầu). Có bản mới: badge **Mới** ở mục Thông tin,
  ghi chú phát hành + nút **Cập nhật ngay**.
- Cập nhật tải asset của release tag tương ứng tại
  https://github.com/blithepham/xphonetool/releases: app
  tra Releases API theo tag, ưu tiên asset `xphonetool.exe`,
  rồi exe/zip tên chứa xphonetool (zip giải nén
  tạm bằng `tar.exe` sẵn có, chỉ lấy exe). Khi phát hành
  nên đính kèm `xphonetool.exe` và/hoặc
  `xphonetool-v<version>.zip`, đồng thời cập nhật
  `version.txt` lên version đó.
- Chỉ thay file exe đang chạy (bản cũ thành `.bak`, bản mới
  khởi động xong tự dọn); `config/`, `config/scrcpy/`, key
  và thiết lập không bị ghi đè. Tải hỏng/sai PE/lỗi mạng:
  báo cụ thể, giữ nguyên bản cũ, bấm **Cập nhật ngay** thử
  lại được.

## Log (0.1.24)

- `config/xphonetool.log`: chỉ lỗi/cảnh báo quan trọng +
  panic/fatal. Checkpoint khởi động và trace từng bước
  (proxy/Change/clipboard/cấp root) không còn ghi vào file
  nữa; chi tiết từng bước vẫn hiện ở nhật ký trong app.
- Log vòng sao lưu nhiều bản: file riêng
  `config/log/backup-loop-<serial>-<ngày giờ>.log`, giữ đủ
  từng dòng như cũ.

## Khác biệt so với phonetool Rust

- Exe riêng `xphonetool.exe`, version 0.1.24, tiêu đề
  xPhoneTool, tác giả BlithePham, config riêng trong
  `config/` cạnh exe (tên file config giữ nguyên từ bản
  ChangeTool để tương thích config cũ). Cửa sổ chính mặc
  định 880×720.
- Bản quyền theo mã máy bằng gist riêng của xPhoneTool
  (không dùng gist/license của phonetool); cập nhật từ repo
  `blithepham/xphonetool` (không dùng bản cập nhật của
  phonetool).
- Probe máy mới không tự cài KernelSU như phonetool.
- Icon riêng xPhoneTool (0.1.25): vòng xanh xP nền trong suốt
  cho exe/sidebar/setup/shortcut.

## Checklist test thật trên Windows (bản 0.1.25)

- [ ] **Icon mới**: `xphonetool.exe` trong Explorer/taskbar/
      Alt-Tab hiện vòng xanh xP nền trong suốt (không nền
      trắng/viền trắng), cỡ nhỏ 16/24 vẫn nhận ra vòng xanh;
      sidebar (thu gọn + mở rộng) hiện cùng icon cạnh
      **xPhoneTool**.
- [ ] **Tab Sao lưu/Khôi phục gọn**: dưới tiêu đề không còn
      dòng giải thích, đáy tab không còn dòng chữ .tar;
      hộp xác nhận sao lưu/khôi phục vẫn có cảnh báo ngắn.
- [ ] **Thông tin ở đáy sidebar**: thứ tự Điều khiển/Proxy/
      Cài đặt/Dịch vụ/Change/Sao lưu/Khôi phục, **Thông
      tin** dưới cùng trên nút Thu gọn (cả thu gọn + mở
      rộng, tooltip khi thu gọn đúng vị trí); có bản mới
      thì badge **Mới**/chấm đỏ ở đúng mục Thông tin, bấm
      vào mở trang Thông tin như cũ.
- [ ] **Cài mới bằng setup**: chạy
      `xphonetool-setup-v0.1.25.exe` (SmartScreen: **More
      info → Run anyway**) → hỏi thư mục cài, mặc định
      `%LOCALAPPDATA%\Programs\xPhoneTool`; cài xong có
      exe + `config\scrcpy\scrcpy.exe` + shortcut
      Desktop/Start Menu icon mới, mở app từ shortcut chạy,
      title `xPhoneTool v0.1.25`.
- [ ] **Nâng cấp bằng setup**: cài đè lên bản đã có
      config/key/scrcpy riêng (đổi thử 1 file trong
      `config\scrcpy\`) → thiết lập/key/bản quyền còn
      nguyên, file scrcpy đã đổi không bị ghi đè, exe lên
      0.1.25; đang mở app mà chạy setup → setup nhắc đóng
      app trước.
- [ ] **Gỡ cài đặt**: gỡ từ Windows Settings/Start Menu →
      shortcut + exe mất, hộp hỏi xoá `config\` chọn **No**
      thì config còn nguyên, cài lại dùng tiếp thiết lập cũ;
      chọn **Yes** thì `config\` mất hẳn.

## Checklist test thật trên Windows (bản 0.1.24)

- [ ] **Đổi tên + config cũ**: giải nén đè lên thư mục bản
      cũ (giữ `config/` + scrcpy + key), mở `xphonetool.exe`
      → title `xPhoneTool v0.1.24`, sidebar mở rộng hiện
      **xPhoneTool**, dưới version là **BlithePham**; thiết
      lập Change/proxy/WiFi/backup cũ còn nguyên, máy quét
      như cũ.
- [ ] **Gist đang để tạm `1`**: mở app → cửa sổ **Kích hoạt
      xPhoneTool** hiện mã máy + lý do "chưa có mã máy hợp
      lệ… Admin cần điền mã máy thật", **Copy mã máy** dán
      ra đúng mã, đóng cửa sổ là thoát app (không mở main).
- [ ] **Cấp phép thật**: điền mã máy đó thành 1 dòng trong
      gist, bấm **Kiểm tra lại** → vào thẳng main; đóng/mở
      lại app vào thẳng (không nhảy cửa sổ bản quyền); mục
      **Thông tin** thẻ **Mã máy** hiện cùng mã, **Copy mã
      máy** dán đúng.
- [ ] **Mất mạng grace**: đã vào được ít nhất 1 lần, ngắt
      mạng, mở app → vẫn vào main; `config/xphonetool.log`
      có dòng cảnh báo grace. (Test quá hạn: sửa epoch dòng
      2 trong `config/license.dat` lùi >14 ngày + ngắt mạng
      → bị chặn kèm lý do quá hạn grace + nút Kiểm tra lại;
      nối mạng bấm Kiểm tra lại vào được.)
- [ ] **Chưa từng OK + mất mạng**: xoá `config/license.dat`,
      ngắt mạng, mở app → cửa sổ bản quyền báo lý do mạng cụ
      thể (curl code), không vào main; nối mạng bấm **Kiểm
      tra lại** → vào được.
- [ ] **Thu hồi**: xoá mã máy khỏi gist, mở app → bị chặn
      "chưa có trong danh sách cấp phép", `config/license.dat`
      bị xoá; ngắt mạng mở lại vẫn bị chặn (không grace).
- [ ] **Kiểm tra cập nhật**: mở app (version.txt đang
      0.1.23, app 0.1.24) → không badge; **Thông tin** bấm
      **Kiểm tra cập nhật** → báo đang dùng bản mới nhất.
      Khi phát hành bản mới hơn + cập nhật `version.txt`:
      mở app thấy badge **Mới** ở Thông tin + nhật ký có
      dòng bản mới.
- [ ] **Cập nhật ngay** (khi có bản mới thật): bấm **Cập
      nhật ngay** → tiến độ tải, tự cài + khởi động lại bản
      mới, title version mới; `config/` + `config/scrcpy/`
      + key nguyên vẹn, `.bak`/file tạm cạnh exe được dọn.
      Thử cả asset dạng zip nếu release chỉ đính zip.
- [ ] **Log gọn**: dùng app bình thường (mở máy/Change/proxy)
      → `config/xphonetool.log` không phình dòng thường,
      chỉ có lỗi/cảnh báo nếu có; chạy vòng sao lưu →
      `config/log/backup-loop-*.log` vẫn đủ từng dòng.

## Checklist test thật trên Windows (bản 0.1.23)

- [ ] **Popup Setting ở cửa sổ tối thiểu**: kéo cửa sổ
      chính về nhỏ nhất (sidebar mở rộng), vào tab **Sao
      lưu/Khôi phục** → ngoài popup thấy tên bản, số vòng
      −/+, toggle kèm Change, tóm tắt chờ mở app, nút
      **Setting**, **SAO LƯU NGAY**, **SAO LƯU N BẢN KÈM
      CHANGE**, file nguồn + **KHÔI PHỤC**, không tràn/cắt
      nút. Bấm **Setting** → popup gọn trong cửa sổ, đủ
      thư mục đích + **Chọn…**, thư mục con, chờ mở app
      từ-đến giây, nút **Huỷ / Lưu thiết lập** thấy hết.
- [ ] **Nháp Setting không lưu khi huỷ**: sửa thư mục
      đích/con/chờ mở app trong popup rồi **Huỷ** (lặp lại
      với **Esc** và bấm ngoài popup) → mở lại Setting thấy
      thiết lập cũ, config không đổi; để lâu không tự đếm
      ngược/lưu/huỷ. Picker thư mục đích chỉ điền nháp,
      huỷ popup sau picker vẫn không lưu.
- [ ] **Lưu Setting + validate chờ mở app**: đặt chờ
      **3-5** → **Lưu thiết lập** → tóm tắt ngoài popup
      hiện 3-5s, đóng/mở lại app vẫn 3-5s
      (`open_wait_min_secs`/`open_wait_max_secs` trong
      `config/backup_config.json`); config cũ không có hai
      trường này thì mặc định 10-16. Nhập **16-10**, trống,
      chữ, thập phân, âm, quá 3600 → popup giữ mở, báo lỗi
      cụ thể, không lưu. Thư mục con mặc định hiện ID máy
      đang chọn, đổi máy thì theo máy mới; sửa tay thư mục
      con rồi đổi máy vẫn giữ nguyên.
- [ ] **Tab danh sách theo ID máy**: thư mục đích có vài
      thư mục con ID máy chứa `.tar` (+ file
      `.tar.lastrestore`) → mỗi thư mục con một tab kèm số
      bản, chỉ `.tar` hiện trong danh sách; vào tab/đổi máy
      thì tab máy đang chọn được chọn mặc định nếu có; bấm
      tab máy khác xem đúng backup máy đó, bấm một bản điền
      file nguồn, chuột phải đổi tên vẫn được và danh sách
      cập nhật tại chỗ. Nhiều tab: lăn chuột trên dải tab +
      nút ‹ › cuộn ngang, tab không tràn thẻ. Thư mục đích
      trống / không có thư mục con / không tồn tại → khung
      hiện rõ lý do + nhắc bấm Setting.
- [ ] **Vòng dùng khoảng chờ Setting**: đặt chờ 3-5s,
      chạy vòng 2 bản máy phụ → log vòng lặp ghi chờ random
      3-5s theo Setting cho cả TikTok lẫn Shopee (chuẩn bị
      vòng đầu + sau bản 1), không còn hằng 10-16.
- [ ] **Số lượng 1 kết thúc sau sao lưu**: số vòng **1**,
      máy đã Change sạch → **Đã Change sạch** → đổi proxy/
      mở TikTok/Shopee chờ theo Setting → sao lưu kèm
      Change xong **kết thúc luôn**, log ghi bản cuối không
      đổi proxy/mở app sau bản cuối, tổng kết 1/1, không
      thêm đoạn boot/proxy/mở app thừa. Lặp với N=2: sau
      bản 1 vẫn có đoạn chuẩn bị bản 2, sau bản 2 kết thúc
      luôn như trên.

## Checklist test thật trên Windows (bản 0.1.22)

- [ ] **Hộp vòng sao lưu gọn ở cửa sổ tối thiểu**: kéo cửa
      sổ chính về nhỏ nhất (sidebar mở rộng) → bấm **SAO
      LƯU N BẢN KÈM CHANGE** → hộp chỉ có tiêu đề, câu hỏi
      máy mới Change sạch chưa, máy + thư mục đích, cảnh
      báo kèm Change 1 dòng; đủ 3 nút **Huỷ / Chưa Change
      sạch / Đã Change sạch** thấy hết, bấm được cả ba;
      để lâu không tự đếm ngược/chọn; Huỷ/Esc/bấm ngoài
      hộp không chạy gì.
- [ ] **Hai nhánh giữ nguyên**: máy phụ số lượng 2, thử
      **Đã Change sạch** và **Chưa Change sạch** như
      checklist 0.1.20 — vòng chạy đúng nhánh, log vòng
      lặp ghi lựa chọn.
- [ ] **Hộp sao lưu đơn/khôi phục ở cửa sổ tối thiểu**:
      sao lưu kèm Change, sao lưu không kèm, khôi phục —
      cảnh báo gọn, nút **Huỷ/Xác nhận** thấy hết; hộp
      đổi tên bản sao lưu (chuột phải) nút thấy hết.
- [ ] **Hộp Xác nhận Change trên bar**: tóm tắt thiết lập
      đọc được, ghi chú 1 dòng, nút **Hủy/Xác nhận** ở
      đáy popup, để lâu không tự chạy.

## Checklist test thật trên Windows (bản 0.1.20)

- [ ] **Hộp xác nhận vòng đầu + Huỷ**: bấm **SAO LƯU N BẢN
      KÈM CHANGE** → hộp hỏi máy mới đã Change sạch xong
      chưa, đủ 3 nút **Huỷ / Chưa Change sạch / Đã Change
      sạch**, để hộp mở lâu **không tự đếm ngược/chọn**;
      bấm **Huỷ** (và thử Esc/bấm ngoài hộp) → trạng thái
      "Đã huỷ — không chạy vòng sao lưu nào", máy không
      Change/đổi proxy/sao lưu gì.
- [ ] **Nhánh Đã Change sạch (số lượng 2, máy phụ đã Change
      sạch)**: chọn **Đã Change sạch** → vòng 1/N hiện bước
      vòng đầu: chặn Shopee/đổi proxy theo key (ngày giờ
      **không bị lùi**) → gỡ chặn TikTok/Shopee → mở TikTok
      chờ 10-16s → mở Shopee chờ 10-16s → sao lưu kèm
      Change bản 1 (file `-v1`) → chờ boot/root → đổi proxy
      → mở hai app; vòng 2 sao lưu `-v2` như 0.1.19. Tổng
      kết **sao lưu 2/2**, file log vòng lặp ghi lựa chọn
      "ĐÃ Change sạch" + từng bước.
- [ ] **Nhánh Chưa Change sạch (số lượng 2, máy phụ chưa
      Change)**: chọn **Chưa Change sạch** → Change theo
      thiết lập đã lưu → chờ boot xong + root đầu phiên →
      đổi proxy → gỡ chặn/mở TikTok/Shopee chờ random →
      sao lưu kèm Change bản 1, rồi như trên. Log ghi lựa
      chọn "CHƯA Change sạch".
- [ ] **Lỗi proxy vòng đầu**: key proxy hỏng/hết lượt →
      đổi proxy thử đủ 3 lần, ghi lỗi, vòng 1 không tính
      thành công, Change sang vòng 2; tổng kết sao lưu X/N
      ghi rõ vòng 1 lỗi đổi proxy.

- [ ] **Vòng sao lưu số lượng 2 trên máy phụ trước**: chọn
      máy phụ, thư mục đích/sub_dir đúng, thiết lập Change
      đã lưu + key proxy + WiFi đã lưu sẵn; số bản để **2**
      → bấm **SAO LƯU 2 BẢN KÈM CHANGE** → hộp xác nhận
      một lần ghi rõ vòng 2 bản/kèm Change/đổi proxy không
      lùi ngày/retry 3 lần thử/log config/log — Xác nhận.
      Vòng 1: sao lưu kèm Change (tên
      `<serial>-<ngày giờ>-v1` trong thư mục đích) → máy
      boot xong + root → đổi proxy theo key (kiểm tra ngày
      giờ máy **không bị lùi**) → gỡ chặn TikTok/Shopee →
      mở TikTok chờ 10-16s → mở Shopee chờ 10-16s. Vòng 2
      lặp lại với tên `-v2` và proxy mới. Xong tổng kết
      **sao lưu 2/2**, danh sách hiện 2 file `.tar` mới.
- [ ] **Trạng thái vòng i/N + bước**: suốt vòng lặp tab
      Sao lưu/Khôi phục, hàng máy main, dải đáy cửa sổ máy
      đều hiện đồng hồ loading + "Đang sao lưu và Change ·
      vòng i/2 · <bước>" (sao lưu/boot/root/đổi proxy lần
      thử/mở TikTok chờ Ns...), kể cả lúc máy reboot/mất
      khỏi quét; xong chuyển tổng kết, không kẹt nhãn.
- [ ] **File log vòng lặp**: mở
      `config/log/backup-loop-<serial>-<ngày giờ>.log` —
      có từng bước bắt đầu vòng/tên backup/kết quả
      backup-change/boot-root/đổi proxy từng lần thử/gỡ
      chặn/mở TikTok-Shopee chờ giây random/tổng kết; rút
      điện/kill app giữa vòng trên máy test thì log còn tới
      bước cuối trước khi mất.
- [ ] **Dừng vòng**: đang vòng 1 bấm **DỪNG VÒNG** — vòng
      1 chạy nốt, không bắt đầu vòng 2, tổng kết sao lưu
      X/2 + ghi vòng chưa chạy do dừng; đóng cửa sổ máy
      giữa vòng bị chặn kèm hướng dẫn Dừng vòng; đóng app
      giữa vòng hiện hộp cảnh báo kèm log.
- [ ] **Lỗi đổi proxy/retry**: trên máy test làm key
      proxy sai/hết hạn — đổi proxy thử đủ **3 lần** (lần
      đầu + 2 lần thử lại, log ghi từng lần), vòng đó
      không tính thành công, máy được Change sang vòng
      tiếp theo; tổng kết ghi vòng nào lỗi đổi proxy.
      Lỗi bước khác (vd máy không có Shopee) cũng ghi rõ
      vòng/bước lỗi.
- [ ] **Hai máy chạy vòng song song + Dừng đúng máy**:
      chạy vòng trên 2 máy phụ cùng lúc, chọn máy A ở
      dropdown bấm **DỪNG VÒNG** — chỉ A không chạy vòng
      mới, B chạy tiếp đủ vòng; chọn máy không chạy vòng
      bấm Dừng thì báo máy đang chọn không có vòng, không
      dừng nhầm máy kia. Dải đáy lúc đổi proxy/đợi mạng
      vẫn hiện "vòng i/N · <bước nội bộ>" + đồng hồ
      loading, không mất nhãn vòng khi có "Đổi proxy thành
      công!" nội bộ.
- [ ] **Mở app/chặn Shopee lỗi không tính thành công**:
      máy test không có Shopee (hoặc gỡ Shopee sau Change)
      — vòng dừng ngay trước đổi proxy, log ghi rõ không
      có gói/chưa chặn được, không đổi proxy tiếp, tổng
      kết không tính vòng đó; mở TikTok/Shopee mà monkey
      lỗi/không mở được cũng ghi vòng lỗi kèm output.
- [ ] **Không chồng thao tác + không hồi quy**: đang vòng
      lặp bấm Change/đổi proxy/khoá mạng/cookies/sao lưu
      đơn trên cùng máy đều bị từ chối "đang sao lưu nhiều
      bản kèm Change (vòng lặp)", máy khác song song được;
      sao lưu đơn/khôi phục/đổi tên `.tar`/cookies bar/
      clipboard/adb chung 5037/5038 không ngắt xViewer
      như cũ.

## Checklist test thật trên Windows (bản 0.1.16)

- [ ] **Sao lưu kèm Change hiện đúng nhãn suốt quá trình**
      (máy phụ/test trước): bật "Kèm Change đã lưu" → hộp
      xác nhận ghi "Xác nhận sao lưu kèm Change" → Xác
      nhận — ngay từ lúc bắt đầu: tab Sao lưu/Khôi phục
      hiện đồng hồ loading + "Đang sao lưu và Change" (tiêu
      đề thẻ, dòng trạng thái, trạng thái máy trong
      dropdown), hàng máy ở main Điều khiển hiện đồng hồ +
      "Đang sao lưu và Change", dải đáy cửa sổ máy hiện
      đồng hồ + "Đang sao lưu và Change". Trong lúc máy
      change/reboot/mất khỏi vòng quét cả ba nơi vẫn giữ
      đúng nhãn đó (không rút về "Đang sao lưu", không
      thành "Mất kết nối"/"Đang change"). Tắt toggle "Kèm
      Change đã lưu" giữa chừng — nhãn vẫn "Đang sao lưu
      và Change" tới khi xong (toggle chỉ áp lần sau).
- [ ] **Hoàn thành/lỗi không kẹt nhãn**: sao lưu kèm Change
      xong — tab/hàng main/dải đáy chuyển sang thông điệp
      kết quả thành công (hoặc chờ kết nối lại rồi sẵn
      sàng), không còn "Đang sao lưu và Change"; nhật ký
      có "Sao lưu kèm Change · bắt đầu" và "Sao lưu kèm
      Change · kết thúc: thành công". Ca lỗi (vd ngắt
      xViewer giữa chừng trên máy test) — nhãn được gỡ,
      hiện lỗi cụ thể, nhật ký ghi "kết thúc: thất bại".
- [ ] **Sao lưu thường/khôi phục không đổi nhãn**: tắt kèm
      Change sao lưu — cả ba nơi hiện "Đang sao lưu";
      khôi phục một bản trên máy test — hiện "Đang khôi
      phục"; xong đều chuyển kết quả, không kẹt nhãn.
- [ ] **Báo bận/chan đóng cửa sổ lúc sao lưu kèm Change**:
      đang chạy mà bấm Change/đổi proxy/khoá mạng/cookies
      trên cùng máy — bị từ chối với câu "đang sao lưu và
      Change"; đóng cửa sổ máy bị chặn với cùng nhãn; reset
      scrcpy ở bar bị từ chối với cùng nhãn. Máy khác vẫn
      thao tác song song được.
- [ ] **Không hồi quy**: adb chung 5037/5038 không ngắt
      xViewer, root một lần/phiên sau boot, proxy-apply
      không autostart, quét 5 gói TikTok + chặn Shopee,
      clipboard copy/dán, danh sách `.tar` 5 dòng + đổi tên
      chuột phải + xác nhận một lần + tên tự đặt, cookies
      Shopee ở bar.

## Checklist test thật trên Windows (bản 0.1.15)

- [ ] **Máy có Shopee tự chặn sau boot/reboot**: cắm máy có
      `com.shopee.vn` (xViewer mở trước) — boot xong nhật ký
      có cấp root phiên đầu, "máy có gói Shopee", đã chặn
      mạng Shopee (UID …) + Shopee bị force-stop; mở Shopee
      tay không có mạng. Reboot máy — probe lại tự chặn lại
      như trên, không cần bấm bar. Bar menu Mạng hiện Khóa/
      Mở mạng TikTok + Khóa/Mở mạng Shopee, nhãn Shopee ghi
      "(đang khóa)".
- [ ] **Máy không Shopee**: máy không có `com.shopee.vn` —
      nhật ký ghi rõ không có gói Shopee, không chặn gì;
      menu Mạng chỉ còn TikTok (máy không TikTok nữa thì
      không có nút Mạng), TikTok vẫn tự chặn như cũ.
- [ ] **Khóa/mở Shopee ở bar**: bấm Mở mạng Shopee — nhật
      ký đã mở (UID Shopee), Shopee vào mạng được, nhãn đổi
      "(đang mở)"; bấm Khóa mạng Shopee — chặn lại +
      force-stop, nhãn "(đang khóa)". Bấm chồng nhanh
      khóa/mở hoặc bấm lúc đang Change/đổi proxy — bị từ
      chối rõ máy đang bận, không chạy hai lệnh song song.
      Gỡ Shopee rồi cài lại APK Shopee — sau cài tự quét
      lại + chặn lại, bar cập nhật không cần reset cửa sổ.
- [ ] **Change/khôi phục xong chặn lại Shopee**: Change một
      vòng (và khôi phục một bản trên máy test) — máy về
      sẵn sàng thì Shopee bị chặn lại + bar đúng trạng thái,
      kể cả Change hoàn tất thẳng không reboot. Cài APK bất
      kỳ khi Shopee đang mở tay — sau cài Shopee bị chặn
      lại theo spec.
- [ ] **Đổi proxy TikTok không mở Shopee**: Shopee đang
      khóa, đổi proxy thành công — chỉ TikTok được mở mạng
      + mở app, Shopee vẫn bị chặn (mở Shopee tay không có
      mạng), nhãn bar Shopee vẫn "(đang khóa)". Máy không
      có TikTok mà có Shopee: đổi proxy xong không tự mở
      Shopee, nhật ký ghi rõ không mở Shopee thay thế.
- [ ] **Tên sao lưu tự đặt theo thời gian**: để ô Tên bản
      sao lưu trống (xoá hết chữ) rồi bấm SAO LƯU NGAY —
      ô tên tự điền `<serial>-YYYYMMDD-HHMMSS` đúng giờ lúc
      bấm, nhật ký ghi tên tự đặt, hộp xác nhận hiện đúng
      tên đó, sao lưu xong file đúng tên. Để nguyên tên gợi
      ý cũ từ lúc chọn máy (đợi vài phút) rồi bấm — tên
      được làm mới theo giờ bấm, không dùng giờ gợi ý cũ.
      Gõ tên riêng (vd `ban-quan-trong-1`) rồi bấm — giữ
      nguyên đúng tên đó, không bị ghi đè.
- [ ] **Không hồi quy**: cookies Shopee ở bar vẫn lấy được
      (máy có Shopee), tab Sao lưu/Khôi phục + xác nhận một
      lần như 0.1.14, xViewer không bị ngắt bởi probe/khoá
      Shopee (chỉ proxy-apply như cũ nếu có).

## Checklist test thật trên Windows (bản 0.1.14)

- [ ] **Tên tab Sao lưu/Khôi phục**: mở rộng sidebar — mục
      cuối hiện "Sao lưu/Khôi phục" không tràn/cắt chữ, bấm
      vào tiêu đề trang cũng "Sao lưu/Khôi phục"; thu gọn
      sidebar — chỉ icon căn giữa như cũ, animate mở/thu
      vài lần không chồng chữ. Đóng/mở lại app — thiết lập
      thư mục đích/sub_dir/file nguồn cũ vẫn còn (config
      không đổi tên).
- [ ] **Đổi tên bản sao lưu**: chuột phải một bản `.tar`
      trong danh sách — menu chỉ có "Đổi tên...", bấm ngoài/
      Esc/Alt-Tab menu đóng không kẹt, bấm lại chuột phải
      vẫn mở. Chọn Đổi tên — hộp điền sẵn tên hiện tại chọn
      sẵn phần trước `.tar`; gõ tên mới không kèm `.tar`,
      Enter — file trên PC đổi tên đúng một đuôi `.tar`,
      danh sách cập nhật ngay giữ vị trí cuộn (thử với trên
      5 bản, cuộn xuống rồi đổi tên bản ở dưới), nhật ký ghi
      tên cũ -> tên mới. Lặp lại gõ kèm `.tar` và `.TAR` —
      vẫn đúng một `.tar`, không `.tar.tar`. Tên có khoảng
      trắng/dấu tiếng Việt giữa tên — đổi được.
- [ ] **Đổi tên lỗi báo rõ, không ghi đè**: đổi thành tên
      của bản khác đang có — bị chặn báo trùng tên kèm
      đường dẫn, cả hai file nguyên vẹn, hộp giữ mở sửa
      được. Thử tên rỗng, `a/b`, `a:b`, `CON`, `ten.`,
      `ten ` (khoảng trắng cuối), `.tar` — đều bị chặn nêu
      lý do cụ thể, file không đổi. Xoá/di chuyển file bằng
      Explorer rồi mới bấm Đổi tên (danh sách chưa làm mới)
      — báo file nguồn không còn tồn tại kèm đường dẫn +
      lỗi hệ điều hành, danh sách tự bỏ dòng cũ. Esc/Huỷ/
      bấm ngoài hộp — đóng, file giữ nguyên. Chuột phải
      trong ô tên mới — menu Cắt/Sao chép/Dán vẫn chạy.
- [ ] **File nguồn theo tên mới**: bấm một bản để điền File
      nguồn, chuột phải chính bản đó đổi tên — ô File
      nguồn tự cập nhật đường dẫn mới, đóng/mở lại app vẫn
      đường dẫn mới. Đổi tên bản khác không phải file nguồn
      đang điền — ô File nguồn giữ nguyên.
- [ ] **Xác nhận một lần**: bấm KHÔI PHỤC (máy test) — chỉ
      MỘT hộp xác nhận có cảnh báo ghi đè dữ liệu, bấm Xác
      nhận là chạy ngay (không hộp lớp 2), để yên 30 giây
      không tự chạy/tự đóng, Huỷ/Esc/bấm ngoài không chạy
      gì. SAO LƯU NGAY vẫn một hộp như cũ. Không hồi quy:
      sao lưu -> khôi phục một vòng trên máy test, loading/
      nhật ký/quét lại TikTok + Shopee như 0.1.12; menu
      chuột phải ô text khác (API key, token, ô đường dẫn)
      vẫn đủ 5 mục + phím mũi tên/Enter/Esc như cũ.

## Checklist test thật trên Windows (bản 0.1.13)

- [ ] **Tự cấp root khi máy chuyển cổng**: mở xViewer + cắm
      máy (hoặc rút/cắm lại) sao cho máy hiện một cổng rồi
      chuyển cổng còn lại như log 2026-12-25 — tự cấp root
      phiên đầu phải thành công (uid=0) không cần bấm cấp ở
      bar; nhật ký có dòng máy sẵn sàng ở cổng mới + cập nhật
      cổng nhớ nếu khác cổng đã nhớ, file
      `config/xphonetool.log` có các dòng `grant-root
      <serial>:` từng bước (hỏi cổng nào, thấy máy state gì,
      shell id trước, adb root output, verdict/uid0).
- [ ] **Log activate-deferred đã bỏ**: bấm qua lại cửa sổ máy
      nhiều lần — file log không còn dòng `clipboard/focus
      (activate-deferred)`; log embed/close-popup và copy/dán
      (Ctrl+C/V, nút Dán) vẫn ghi và vẫn chạy như cũ, gõ phím
      vào máy sau khi bấm cửa sổ vẫn vào.
- [ ] **Không hồi quy root**: máy đã uid=0 cắm lại — không
      chạy `adb root` lại (không ngắt xViewer/scrcpy thừa);
      đóng tool — xViewer vẫn giữ máy/root.

## Checklist test thật trên Windows (bản 0.1.12)

- [ ] **Danh sách chỉ .tar**: thư mục đích có file `.tar` +
      `.tar.lastrestore` (sau restore) — danh sách chỉ hiện
      file `.tar`, số bản đếm đúng file `.tar`; thêm thử file
      `x.tar.xxx`/`ghi-chu.txt` rồi Làm mới — vẫn không hiện.
      Thư mục chỉ còn `.tar.lastrestore` — báo chưa có file
      backup `.tar`.
- [ ] **sub_dir mặc định theo máy**: xoá `sub_dir` trong
      config (hoặc máy mới) rồi vào tab Sao lưu — ô Thư mục
      con tự điền serial máy đang chọn, danh sách quét theo
      `output_dir\serial`. Đổi máy trong dropdown — sub_dir
      đổi theo serial máy mới. Sửa tay sub_dir thành tên
      riêng (Enter/bấm ra ngoài để lưu) rồi đổi máy qua lại —
      giữ nguyên tên riêng; xoá trống bằng tay rồi đổi máy —
      vẫn trống. Đóng/mở lại app — sub_dir tự động vẫn theo
      máy chọn, sub_dir sửa tay vẫn giữ. Đang ở tab Sao lưu
      chưa có máy, cắm máy/mở xViewer — máy tự chọn + sub_dir
      tự điền.
- [ ] **Danh sách 5 dòng + dòng gợi ý riêng**: thư mục có
      trên 5 file `.tar` — khung hiện đúng 5 dòng, lăn chuột
      trong khung xem được các bản còn lại, lăn tiếp ở cuối
      không trôi quá; dòng "N bản · lăn chuột… bấm một bản để
      điền file nguồn" nằm dưới khung, không đè dòng file
      nào; bấm một bản vẫn điền file nguồn. Thu cửa sổ về
      tối thiểu — thẻ nhật ký không tràn đáy cửa sổ.
- [ ] **Không hồi quy**: sao lưu/khôi phục một vòng trên máy
      test (xác nhận không đếm ngược, restore hai lớp). Tab
      Sao lưu không còn nút Cookies Shopee, nút SAO LƯU NGAY
      hết chiều ngang thẻ, không khoảng trống lệch; bar
      Cookies → Cookies Shopee (và Cookies TikTok) vẫn copy
      clipboard như 0.1.11.

## Checklist test thật trên Windows (bản 0.1.11)

- [ ] **Sao lưu full (máy test)**: mở xViewer, nhập API key
      ở tab Change + LƯU THIẾT LẬP; vào tab Sao lưu — máy tự
      chọn đúng trạng thái chi tiết, tên gợi ý serial + thời
      gian; sửa tên có ký tự lạ (dấu cách/tiếng Việt) — bấm
      Sao lưu ngay bị chặn, báo ký tự không hợp lệ, không
      gọi API. Chọn thư mục đích bằng picker (+ thư mục con)
      — danh sách hiện trạng thái trống/đúng file. Bấm Sao
      lưu ngay — hộp Xác nhận/Huỷ **không đếm ngược** (để yên
      30 giây không tự chạy/tự đóng); bấm Huỷ/bấm ngoài/Esc
      không chạy gì. Xác nhận — đồng hồ loading + "Đang sao
      lưu" ở tab/hàng máy Điều khiển/dải đáy cửa sổ máy,
      nhật ký mốc thời gian + payload (không lộ key/token),
      response nguyên văn; xong kiểm tra file thật trong thư
      mục đích (tên/dung lượng), danh sách tự làm mới, tên
      gợi ý mới cho lần sau. Thử trùng tên bản cũ — ghi lại
      xViewer xử lý ra sao (ghi đè/lỗi) để chốt hành vi.
- [ ] **Sao lưu kèm Change**: bật "Kèm Change đã lưu" — dòng
      cảnh báo wipe khớp thiết lập đã lưu (Factory/Factory
      nhanh/Xoá app); sửa nháp ở tab Change chưa lưu rồi sao
      lưu — hộp xác nhận + nhật ký nói rõ dùng bản đã lưu.
      Chạy trên máy test — sau khi xong máy reboot/đổi thông
      tin, app chờ boot, cấp root đầu phiên, nối scrcpy cùng
      cửa sổ, quét lại TikTok + Shopee trong nhật ký.
- [ ] **Khôi phục full (máy test, dữ liệu bỏ được)**: chọn
      file nguồn bằng picker và bằng bấm danh sách — hiện
      dung lượng; file không tồn tại/rỗng bị chặn rõ. Bấm
      Khôi phục — xác nhận **hai lớp**, cả hai không đếm
      ngược, huỷ ở lớp nào cũng không chạy. Xác nhận cả hai
      — loading/log như sao lưu, dữ liệu máy bị ghi đè đúng
      bản backup, chờ boot + root đầu phiên + scrcpy cùng
      cửa sổ + quét lại 5 gói TikTok và Shopee. Thử bật/tắt
      "Tắt WiFi sau boot" kiểm tra WiFi sau khôi phục.
- [ ] **Chống double-run/đóng cửa sổ**: đang sao lưu/khôi
      phục bấm Sao lưu/Khôi phục/Change/Đổi proxy cùng máy —
      bị từ chối báo rõ đang bận; máy khác vẫn chạy song
      song. Đóng cửa sổ máy/đóng app giữa lúc chạy — bị chặn/
      hỏi xác nhận, không kill server xViewer.
- [ ] **Cookies Shopee**: máy có Shopee đã đăng nhập — nút
      Cookies Shopee ở tab Sao lưu và bar Cookies → Cookies
      Shopee đều copy `name=value; …` vào clipboard (dán thử
      kiểm tra), nhật ký chỉ số lượng/tên cookie, không giá
      trị. Máy không có Shopee — báo rõ không thấy gói (không
      báo quét lỗi, không chờ quét lại 3 phút rồi báo lỗi).
      Shopee chưa đăng nhập/value mã hoá — báo rõ, không
      copy rác. Bar Cookies → Cookies TikTok vẫn chạy như cũ;
      máy chưa có TikTok vẫn thấy nút Cookies trên bar. Bấm
      đúp cookies TikTok/Shopee (bar + tab) cùng máy — lần hai
      bị từ chối báo đang lấy cookies; máy khác vẫn lấy song
      song. Sao lưu với `output_dir` chưa tồn tại/là file —
      bị chặn rõ trước hộp xác nhận, không gọi API.

## Checklist test thật trên Windows (bản 0.1.10)

- [ ] **Sidebar (0.1.10)**: mở rộng — dưới xPhoneTool không
      còn "Setting Change · xViewer", đáy sidebar chỉ còn
      v0.1.10 + BlithePham (không còn dòng Proxy/WiFi); thu
      gọn — chỉ logo/icon/chevron căn giữa, không chữ chồng/
      tràn; bấm Thu gọn/mở vài lần, animate mượt, nội dung
      phải giãn theo.
- [ ] **Trạng thái chi tiết (0.1.10)**: chưa mở xViewer —
      header + thẻ trống "Chưa thấy xViewer", nhật ký một
      lần, không tự dựng server (xViewer mở sau vẫn thấy
      máy). Cắm máy chưa cấp quyền — hàng "Chưa cấp quyền"
      chấm vàng, chấp nhận USB debugging — chuyển "Đang
      khởi động"/"Sẵn sàng" đúng một dòng nhật ký mỗi lần
      chuyển. Reboot máy đang mở cửa sổ — hàng + dải đáy
      hiện Đang khởi động rồi Sẵn sàng, không spam nhật ký
      mỗi vòng quét. Rút cáp thật — sau hysteresis hàng tạm
      "Mất kết nối" (tối đa 60 giây), cửa sổ đóng, nhật ký
      một lần; cắm lại khôi phục. Đóng xViewer khi máy đang
      sẵn sàng — "Chưa thấy xViewer" phân biệt với Mất kết
      nối. Máy ở recovery/sideload (nếu có máy test) — hàng
      hiện đúng Recovery/Sideload. Để yên vài phút — trạng
      thái không nhấp nháy, nhật ký không spam.

## Checklist test thật trên Windows (bản 0.1.9)

- [ ] **Copy/paste deterministic (test chính 0.1.9) — lặp 10
      lần mỗi chiều, đếm đủ 10/10 mới đạt**: PC → máy: copy một
      chuỗi khác nhau ở Notepad, bấm vào ô nhập trên máy rồi
      Ctrl+V — lặp 10 lần (xen kẽ: bấm thẳng màn hình máy /
      bấm caption/dải trạng thái / Alt+Tab sang cửa sổ máy /
      nút Dán trên bar), mỗi lần text phải **điền vào ô đúng
      một lần** (không chỉ vào clipboard Android, không dán
      đôi). Máy → PC: bôi đen text khác nhau trên máy, Ctrl+C
      rồi dán vào Notepad — lặp 10 lần xen kẽ các cách focus
      trên, mỗi lần Notepad phải nhận đúng text mới, dải trạng
      thái báo "Đã copy từ máy vào clipboard PC". Thêm: Alt+C/
      Alt+V thủ công vẫn chạy; Alt+F4 đóng cửa sổ máy, Alt+Space
      mở menu hệ thống; gõ thường + tiếng Việt/IME trên máy
      không đổi; Ctrl+C/V trong ô nhập main/popup thuê/popup
      Wi-Fi/menu chuột phải copy/dán text của tool như cũ (không
      bị hook chặn); mở popup bar rồi Ctrl+V không dán vào máy
      sau popup. Log `config/xphonetool.log` có dòng
      `clipboard/focus ... ok=true`, `clipboard paste/copy ...
      posted=7/7 restore_ctrl=trai` (Ctrl trái; Ctrl phải
      `restore_ctrl=phai`, nút Dán `posted=6/6
      restore_ctrl=khong`), copy có dòng `clipboard PC da doi
      seq`. **Thêm vòng 2**: Ctrl **phải**+C/V copy/dán như Ctrl
      trái; Ctrl+V xong **không nhả Ctrl** bấm tiếp Ctrl+A (bôi
      đen hết, không gõ chữ a) rồi Ctrl+C; **giữ** Ctrl+V 2–3
      giây chỉ dán **một lần**, nhả ra không dán tiếp; giữ C rồi
      bấm V chồng nhau không kẹt phím (bấm lại Ctrl+C/V bình
      thường); đang giữ Ctrl+V thì Alt+Tab sang app khác, quay
      lại Ctrl+V vẫn dán; Win+Ctrl+V không dán vào máy.
      **Thêm vòng 3**: **giữ** Ctrl+V → **giữ** Alt → nhả V →
      nhả Alt → Ctrl+V phải dán ngay lần đầu (không bị nuốt im
      lặng do bit V kẹt từ WM_SYSKEYUP).
      Nếu một lần không đạt: giữ nguyên log + ghi lần thứ mấy,
      cách focus, app/ô nhập trên máy.
- [ ] **Copy hai chiều (0.1.8, giữ để đối chiếu)**: máy → PC: bôi đen
      text trên máy, bấm Copy trên máy (autosync) rồi dán vào
      Notepad PC; bôi đen rồi Alt+C (MOD+c) dán vào Notepad;
      bấm caption/dải trạng thái cửa sổ máy trước rồi Alt+C
      (log có dòng `Alt+C (MOD+c) o cua so cha, chuyen tiep`);
      Ctrl+C tương tự. PC → máy: copy text ở Notepad, nút Dán
      trên bar và Ctrl+V đều dán vào ô đang focus trên máy
      (không hồi quy). Alt+F4 vẫn đóng cửa sổ máy, Alt+Space
      vẫn mở menu hệ thống. Log `focus scrcpy` có
      `focus_sau_detach` bằng `child` khi bấm vào cửa sổ máy.

- [ ] **5 gói TikTok (test chính 0.1.7)**: máy chỉ có TikTok
      Lite (`com.ss.android.ugc.tiktok.lite` hoặc
      `com.zhiliaoapp.musically.go`/`com.tiktok.lite.go`) —
      bar đầy đủ nút, nhật ký probe ghi đúng gói Lite, chặn
      mạng theo UID của Lite (mở TikTok Lite không có mạng),
      Home/restart mở đúng Lite, Cookies lấy được, Xoá dữ
      liệu xoá đúng Lite. Máy chỉ có `com.zhiliaoapp.musically`
      tương tự. Máy có cả bản chính + Lite: chặn/dừng/xoá áp
      dụng cả hai, mở app ưu tiên gói đang foreground (đưa
      Lite lên trước rồi Đổi proxy xong mở đúng Lite), cookies
      thử gói chính rồi gói còn lại. Sau Change/factory cài
      lại TikTok (kể cả Lite): bar tự đầy đủ nút không reset
      cửa sổ. Kiểm tra `config/tiktok_packages.json` ghi đúng
      serial → gói đã cài + gói chính.

- [ ] Mở app vào **Điều khiển**; trang Change là thiết lập thuần:
      không mục Thiết bị, không nút Cấp quyền root, không nút
      Change — nút là **LƯU THIẾT LẬP**.
- [ ] Sửa thiết lập (hãng/toggle/adb/thư mục APK) chưa lưu:
      hiện rõ "Chưa lưu", bấm Change trên bar vẫn dùng bản đã
      lưu cũ (nhật ký nhắc); bấm LƯU THIẾT LẬP mới áp dụng; đóng
      mở app giữ bản đã lưu, bản nháp chưa lưu không thành bản
      đã lưu. Config cũ (còn country/fake) mở lên không lỗi,
      không mất lựa chọn, lưu lại không còn các trường đó.
- [ ] Thư mục APK: chọn thư mục có .apk/.xapk/.apks/.apkm lẫn
      file khác/thư mục con — hiện đúng số file tầng trên cùng;
      Change máy test gửi đúng các file theo thứ tự tên, nhật ký
      có `apkInstalled`/`apkInstallOk` nếu API trả; thư mục trống/
      chưa chọn không gửi apk; sửa path thành không tồn tại rồi
      lưu + Change: nhật ký báo rõ, không gửi apk hỏng.
- [ ] **Trang Change gọn**: không còn toggle fake/ô Country.
      Factory đúng hình mẫu: một cột nhãn trái nút phải — Xoá
      bộ nhớ trong (piccoma), Gỡ app đã cài (về như máy mới)
      (uninstall_apps), Xoá WiFi đã lưu (wipe_wifi), Xoá dấu
      vết app trên bộ nhớ (wipe_hidden), dòng cảnh báo, Đặt lại
      tên máy (reset_name); mọi toggle mặc định BẬT, tắt tay
      được, nhớ lựa chọn sau LƯU THIẾT LẬP + đóng mở app.
      Factory nhanh: Xoá bộ nhớ trong mặc định bật, tắt/bật
      tay được, Gỡ app, Xoá WiFi + cảnh báo, không Xoá dấu
      vết/Đặt lại tên máy; bật thì payload/nhật ký mapping ghi
      `piccoma=1` kèm `wipe=fast`, tắt tay + LƯU THIẾT LẬP thì
      ghi `piccoma=0` và đóng mở app vẫn giữ tắt (chỉ test
      `piccoma=1` trên máy test — xoá bộ nhớ trong không hoàn
      tác). **Không xoá chỉ còn toggle Đặt lại tên máy.**
      **Xoá app đúng hình mẫu**: App cần xoá có ô "Tìm
      package... (từ máy đầu đã chọn)" + danh sách checkbox
      package từ máy đầu đã chọn, nhãn `system` đúng package
      hệ thống, gõ tìm lọc đúng, cuộn chuột trong danh sách
      được, tích nhiều package + toggle Xoá dấu vết app trên
      bộ nhớ + chú thích tài khoản + Đặt lại tên máy; chưa lưu
      thì bar vẫn dùng bản cũ, LƯU THIẾT LẬP xong Change máy
      test gửi đúng `packages` các package đã chọn +
      `wipe_hidden` theo toggle. Chưa cắm máy/chưa mở xViewer
      vào Xoá app: khung danh sách báo trạng thái rõ, không
      crash; cắm máy/đổi máy đầu: danh sách tải lại đúng máy
      mới, lựa chọn đã lưu giữ nguyên, package đã chọn không
      còn trên máy hiện "không còn trên máy" ở đầu danh sách
      và bỏ tích được. Ô Thư mục APK: gợi ý trong ô và dòng
      quét APK ngay dưới ô **không chồng nhau**, nằm trong
      thẻ, trang không còn khoảng trống thừa; kéo cao cửa sổ
      danh sách package dài hơn, cửa sổ tối thiểu nút LƯU
      THIẾT LẬP vẫn thấy.
- [ ] Bar: nút Change là một nút duy nhất, không menu con; menu
      Cài đặt khác không còn Cấu hình ROM/Xoá dữ liệu, có thêm
      **Cấp quyền root**, **Đặt lại DPI**, **Đặt lại độ phân
      giải**. Bấm Cấp quyền root: nhật ký ghi `adb root` đúng
      cổng máy + đầu ra cụ thể, trạng thái root cập nhật, đã
      root sẵn thì báo already running as xroot không rớt
      scrcpy/xViewer. Đổi DPI/độ phân giải trên máy rồi bấm
      Đặt lại DPI / Đặt lại độ phân giải: máy về mặc định,
      nhật ký ghi lệnh + đầu ra; gây lỗi (rút máy) thì nhật ký
      + dải đáy báo rõ. Bấm Change:
      hộp Xác nhận/Hủy hiện, **để lâu không tự chạy/tự hủy**;
      Hủy không làm gì; Xác nhận mới chạy, **cửa sổ điều khiển
      không bị đóng**: đáy cửa sổ máy hiện đồng hồ loading tròn
      + "Đang change", hàng thiết bị đó ở main cũng hiện đồng hồ
      + "Đang change" (nhiều máy thì đúng máy đó; máy reset mất
      khỏi quét vẫn giữ hàng), trang Change hiện trạng thái đang
      change kèm serial, bấm Change lần nữa cùng máy bị chặn.
      Thành công máy tự reset rồi scrcpy nối lại trong cùng cửa
      sổ; **Change xoá dữ liệu xong cài lại TikTok: bar tự
      hiện đầy đủ nút TikTok ngay khi TikTok cài xong, không
      cần reset cửa sổ** (cài APK TikTok thủ công từ Cài đặt
      ứng dụng cũng vậy); cố tình gây lỗi Change (API key sai)
      thì cửa sổ còn nguyên, lỗi ở dải đáy, bấm Change lại
      được ngay.
- [ ] Tự cấp root: cắm máy/boot xong app tự root một lần, nhật ký
      rõ cổng + kết quả; vòng quét sau không root lặp; rút cắm
      lại hoặc reboot sau Change thì root lại một lần. Root thành
      công mới chặn mạng TikTok (máy có TikTok: nhật ký chặn theo
      UID, TikTok mất mạng — kiểm tra lại máy từng báo chặn mạng
      thất bại theo UID); máy không TikTok ghi rõ không chặn;
      nếu chặn/mở mạng lỗi, nhật ký ghi đầu ra cụ thể của lệnh
      iptables (mã thoát + stdout/stderr), không còn thông báo
      chung chung;
      root lỗi: nhật ký + dải đáy cửa sổ điều khiển, không chặn
      mạng, không retry dồn dập. Chưa chọn adb: báo rõ, không
      chạy adb khác.
- [ ] **xViewer đang chạy bình thường, mở xPhoneTool không
      mất máy**: mở xViewer trước cho nhận máy + root, rồi mở
      tool, quét, mở/đóng cửa sổ điều khiển/scrcpy, đóng tool —
      xViewer vẫn thấy máy, không mất kết nối/mất root ở mọi
      bước; nhật ký chẩn đoán ghi máy ở cổng 5037 hay 5038.
      Đóng xViewer rồi mở tool: nhật ký/dải trạng thái báo
      "chưa thấy xViewer — mở xViewer trước", tool không tự
      dựng server (kiểm tra Task Manager không có adb server
      cổng lạ do tool dựng); mở xViewer lên thì tool tự thấy
      máy ở vòng quét sau.
- [ ] API key/token sai: Change báo lỗi rõ ở nhật ký + dải đáy,
      không treo; Hãng Random ghi nhật ký hãng trúng.
- [ ] Sidebar mở + cửa sổ tối thiểu 760×680 và 880×720: trang
      Change không tràn/chồng ở cả 4 chế độ (API/Auth/adb/APK +
      nút Chọn…, Hãng/Android, segmented Chế độ, picker App cần
      xoá/toggle một cột + cảnh báo/chú thích, hàng LƯU THIẾT
      LẬP, nhật ký còn chỗ).
- [ ] Đổi proxy khi **chưa cấu hình WiFi**: báo thiết lập ở Cài
      đặt khác > Cấu hình WiFi trên bar trước, chưa chặn mạng
      TikTok. Chưa lưu API key ở mục Change cũng báo trước tương
      tự. Cấu hình WiFi + lưu API key xong: Đổi proxy chạy đúng
      thứ tự nhật ký — chặn mạng TikTok, root bật/nối WiFi đã
      lưu, đợi có mạng, lấy proxy theo key TMproxy/ktproxy, gọi
      proxy-apply (nhật ký host:port/type/user + HTTP/body,
      không mật khẩu), thành công mở mạng + mở TikTok, TikTok
      đi qua proxy mới. Kiểm tra trên xViewer proxy đã gắn và
      **không có autostart** được bật.
- [ ] Lùi 5 ngày / Lùi tùy chỉnh / Lùi ngày thủ công + Đổi
      proxy: ngày giờ lùi đúng vị trí như phonetool (thủ công:
      chỉnh ngày xong mới mở mạng + mở TikTok). Gắn proxy thủ
      công dạng host:port:user:pass + lùi ngày: gắn qua
      proxy-apply đúng host/port đó.
- [ ] Khóa thao tác theo máy: đang Change/Đổi proxy/Khóa-Mở
      mạng thì bấm việc còn lại trên cùng máy bị từ chối ngay ở
      nhật ký + dải đáy, máy khác vẫn chạy; bấm nhanh hai lần
      Đổi proxy không chạy hai luồng; đang đổi proxy bấm **Bỏ
      proxy cũ, lấy mới** không bỏ được proxy phiên trước. Lùi
      ngày thủ công: gắn proxy xong, lúc chờ chỉnh ngày bấm
      Change/Đổi proxy/Khóa-Mở mạng đều bị từ chối "đang đổi
      proxy (chờ chỉnh ngày)"; chỉnh ngày xong mở mạng + mở
      TikTok rồi bấm tiếp được; không chỉnh quá 30 phút thì báo
      hết thời gian chờ và bấm tiếp được. Máy boot lại trong
      lúc đang đổi proxy/chờ chỉnh ngày: nhật ký ghi probe hoãn
      một lần, xong việc probe tự chạy lại và vẫn tự cấp root/
      chặn mạng một lần cho phiên đó; trong lúc máy đang tự cấp
      root/chặn mạng lúc boot, bấm Change/Đổi proxy/Khóa-Mở
      mạng bị từ chối "đang kiểm tra máy lúc boot".
- [ ] Gây lỗi proxy-apply (tắt xViewer/API key sai sau khi đã
      lấy proxy): báo rõ bước proxy-apply + đầu ra cụ thể; sửa
      xong bấm Đổi proxy thử lại — nhật ký ghi dùng proxy phiên
      trước, **không lấy proxy mới** (key không cooldown thêm);
      đóng mở lại app giữa chừng thử lại vẫn dùng proxy cũ
      (config/proxy_retry/); gắn thành công thì lần đổi sau lấy
      proxy mới.
- [ ] Khóa thao tác theo máy: đang Change bấm Đổi proxy/Khóa
      mạng cùng máy bị từ chối báo rõ; đang Đổi proxy bấm Change
      bị từ chối; máy khác vẫn chạy song song. Đang Change bấm X
      đóng cửa sổ/hàng máy ở main: cửa sổ không đóng, có thông
      báo chờ Change xong.
- [ ] Ô key proxy trống + không có proxy phiên trước: Đổi proxy
      dừng báo nhập key, TikTok chưa bị chặn/force-stop. Có proxy
      phiên trước: popup hiện dòng chờ thử lại + nút Bỏ proxy cũ,
      lấy mới; bấm bỏ xong lần đổi sau lấy proxy mới theo key.
      Lỗi sau khi đã chặn (WiFi sai/lấy proxy lỗi): nhật ký nói
      rõ TikTok đang bị chặn + cách mở ở menu Mạng TikTok.
- [ ] **Đổi proxy xong scrcpy nối lại, mạng mở được, TikTok
      mở** (lỗi test thật 2026-12-22): đổi proxy trên máy có
      TikTok — nếu scrcpy thoát/máy reset sau proxy-apply, cửa
      sổ điều khiển **không bị đóng**, đáy cửa sổ + hàng máy ở
      main hiện "Đang chờ máy kết nối lại…"; máy về thì nhật ký
      đúng thứ tự chờ online/boot → cấp root một lần phiên mới
      → nối lại scrcpy trong cùng cửa sổ → mở mạng TikTok → mở
      TikTok, **không còn lỗi iptables Permission denied**,
      TikTok có mạng qua proxy mới. **Root đầu phiên**: lệnh
      root thường (khóa/mở mạng, WiFi, ngày giờ, cookies) chạy
      thẳng, nhật ký **không** còn dòng kiểm tra quyền root
      trước mỗi lệnh, scrcpy/xViewer không ngắt; gây mất root
      (adb unroot/reset adbd) rồi bấm **Mạng TikTok > Mở khóa
      truy cập mạng**: lệnh đầu Permission denied, nhật ký ghi
      cấp root lại + chạy lại đúng một lần rồi mở được; vẫn
      lỗi thì báo đầu ra nguyên văn. **Lấy lại scrcpy** (Reset
      phiên scrcpy) khi xViewer đang nhận máy: xViewer không
      ngắt (nếu vẫn ngắt, gửi nhật ký — dòng chẩn đoán lấy lại
      scrcpy + dòng cấp root kế trước để truy nguyên nhân).
- [ ] **Mục kết nối adb không chập chờn**: để yên quan sát
      vài phút (kể cả lúc xViewer bận/đổi proxy): máy không
      lúc hiện lúc mất, trạng thái sẵn sàng ở main không nhảy
      offline/sẵn sàng, cửa sổ/scrcpy không đóng mở lại, cổng
      của máy không nhảy 5037↔5038; rút cáp thật thì sau
      khoảng 3 vòng quét (~6 giây) mới coi mất máy, cắm lại
      khôi phục êm; nhật ký chẩn đoán ghi lý do kèm cổng khi
      tạm mất/khôi phục/đổi cổng, không spam mỗi vòng.
- [ ] Giải nén zip ở thư mục trống: có `config\scrcpy` rỗng,
      không config/key sẵn; giải nén đè bản đang dùng không mất
      config cũ.

### Checklist so sánh ngắt xViewer (bản 0.1.6, test chính)

Chuẩn bị: một máy test, xViewer + xPhoneTool cùng mở, ghi giờ
đồng hồ lúc xViewer ngắt/nối lại (nếu có) để đối chiếu log mốc
`[HH:MM:SS.mmm] … Đổi proxy · …` / `Change · …` trong nhật ký
và `config/xphonetool.log`.

- [ ] **A. Chỉ xViewer đổi proxy** (không bấm gì trong tool):
      xViewer có ngắt không? (Kỳ vọng theo bằng chứng
      2026-12-24: không ngắt.)
- [ ] **B. Tool đổi proxy** cùng máy/proxy tương đương: xViewer
      ngắt ở mốc nào — trước `gọi proxy-apply bắt đầu`, giữa
      bắt đầu→xong, hay sau `ngay sau proxy-apply` /
      `quyết định recovery` / `cấp root recovery` /
      `nối lại scrcpy` / `mở mạng + mở TikTok`? Gửi kèm các
      dòng log mốc đó + trạng thái trước/sau (online/root/
      scrcpy) + payload đã che pass + HTTP/body.
- [ ] Nếu log ghi `recovery bỏ qua` (online+root+scrcpy còn)
      mà xViewer vẫn ngắt đúng trong lời gọi proxy-apply: khớp
      kết quả script chỉ-gọi-API đã chứng minh (endpoint gây
      ngắt, payload 0.1.6 đã bỏ `type` socks5 vẫn không tránh
      được) — ghi rõ để chốt đây là hành vi endpoint, tool chỉ
      phục hồi sau ngắt.
- [ ] Nếu log ghi mất root sau proxy-apply rồi
      `cấp root recovery` và xViewer ngắt đúng mốc đó: ngắt do
      `adb root` restart adbd để lấy lại root (cần cho mở mạng
      iptables) — ghi rõ để quyết định hướng xử lý tiếp.
- [ ] **C. Tool Change** (Không xoá trước, rồi chế độ hay dùng):
      đối chiếu mốc `trước changeinfo` / `gọi changeinfo xong`
      / `ngay sau changeinfo` / `quyết định sau changeinfo`;
      direct thì không probe/root lại/kill scrcpy.
- [ ] Sau mỗi lần: TikTok đã mở mạng + mở app chưa, scrcpy còn
      hình không, root còn không (menu Cài đặt khác > Cấp
      quyền root chỉ bấm khi cần kiểm chứng riêng).
