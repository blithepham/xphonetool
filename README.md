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
