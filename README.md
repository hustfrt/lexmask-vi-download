# LexMask-VI – Ẩn danh hồ sơ tiếng Việt / 越南语文件脱密

Chương trình Windows miễn phí, giúp thay họ tên, số giấy tờ, số tài khoản, địa chỉ… trong hồ sơ tiếng Việt bằng mã trước khi gửi cho AI. Mọi xử lý đều thực hiện trên máy của bạn.

免费的 Windows 程序：把越南语案件材料交给 AI 之前，先把姓名、证件号、账号、地址等换成代码。全部在自己电脑上处理。

## ⬇ Tải về / 下载

### [Tải LexMask-VI-Setup.exe / 下载安装程序](https://github.com/hustfrt/lexmask-vi-download/releases/latest/download/LexMask-VI-Setup.exe)

Khoảng 200 MB, Windows 10/11 64 bit. Không cần tài khoản GitHub. Tải xong, bấm đúp để cài đặt.

约 200 MB，适用于 64 位 Windows 10/11，不需要 GitHub 账号。下载后双击安装。

**Không bắt buộc: gói mô hình 4B** (nên có RAM từ 16 GB). Tải cả 3 tệp vào cùng một thư mục rồi bấm đúp tệp `.exe`.

**可选：4B 模型包**（建议内存 16 GB 以上）。3 个文件都要下载到同一个文件夹，再双击其中的 `.exe`。

- [LexMask-VI-Model-Qwen3.5-4B.exe](https://github.com/hustfrt/lexmask-vi-download/releases/latest/download/LexMask-VI-Model-Qwen3.5-4B.exe) (2 MB)
- [LexMask-VI-Model-Qwen3.5-4B-1.bin](https://github.com/hustfrt/lexmask-vi-download/releases/latest/download/LexMask-VI-Model-Qwen3.5-4B-1.bin) (1,9 GB)
- [LexMask-VI-Model-Qwen3.5-4B-2.bin](https://github.com/hustfrt/lexmask-vi-download/releases/latest/download/LexMask-VI-Model-Qwen3.5-4B-2.bin) (0,8 GB)

---

# Hướng dẫn / 使用说明

**Lưu ý: phần tiếng Việt trong tài liệu này và trong chương trình chưa được người bản ngữ hiệu đính.** Nếu có chỗ khó hiểu, hãy đối chiếu phần tiếng Trung hoặc hỏi người đã gửi chương trình cho bạn.

**注意：本说明和程序里的越南语没有经过母语者校对。** 有看不懂的地方，请对照中文，或询问把程序发给你的人。

Chương trình thay họ tên, số giấy tờ, số tài khoản, địa chỉ, tên tổ chức… trong hồ sơ tiếng Việt bằng mã (ví dụ `[PERSON_01]`), để bạn có thể gửi văn bản cho AI trực tuyến phân tích. Mọi xử lý đều thực hiện trên máy của bạn, không tải hồ sơ lên mạng.

程序把越南语案件材料里的姓名、证件号、账号、地址、单位等换成代码（如 `[PERSON_01]`），得到可以交给在线 AI 分析的文本。全部在自己电脑上处理，不上传材料。

## 1. Yêu cầu máy tính / 系统要求

- Windows 10 hoặc Windows 11, 64 bit. Không cần quyền quản trị.
- RAM từ 8 GB. Nếu cài thêm gói mô hình, nên có từ 16 GB.
- Ổ đĩa trống: khoảng 2 GB; nếu cài cả gói mô hình, nên có khoảng 8 GB.

中文：

- 64 位 Windows 10 或 11，不需要管理员权限。
- 内存 8 GB 以上；要装模型包的话，建议 16 GB 以上。
- 硬盘空间：约 2 GB；连模型包一起装，建议留出约 8 GB。

## 2. Tải và cài đặt / 下载和安装

1. Mở https://github.com/hustfrt/lexmask-vi-download và tải `LexMask-VI-Setup.exe` (khoảng 200 MB). Không cần tài khoản GitHub.
2. Bấm đúp tệp để cài đặt. Bấm **Tiếp** cho đến khi xong.
3. Mở chương trình từ biểu tượng ngoài màn hình hoặc menu Start.
4. Nếu đã cài bản cũ: đóng chương trình rồi chạy lại tệp cài đặt mới. Dữ liệu hồ sơ và gói mô hình được giữ nguyên.

中文：

1. 打开 https://github.com/hustfrt/lexmask-vi-download ，下载 `LexMask-VI-Setup.exe`（约 200 MB）。不需要 GitHub 账号。
2. 双击安装，一路点“下一步”。
3. 从桌面图标或开始菜单打开程序。
4. 装过旧版的：先关闭程序，再运行新的安装文件。案件数据和模型包都会保留。

## 3. Khi Windows hoặc phần mềm diệt virus chặn / 被 Windows 或杀毒软件拦截时

Chương trình chưa mua chứng thư ký số, nên Windows có thể báo “Windows đã bảo vệ máy tính của bạn” hoặc “Nhà phát hành không xác định”. Chỉ tiếp tục nếu bạn nhận tệp từ trang tải chương trình hoặc trực tiếp từ người bạn tin cậy.

- **Cảnh báo SmartScreen**: bấm **Thông tin thêm (More info) → Vẫn chạy (Run anyway)**.
- **Bị Windows Security cách ly**: mở Windows Security → Virus & threat protection → Protection history, chọn đúng tệp LexMask → Actions → Allow, rồi chạy lại tệp cài đặt.
- **Phần mềm diệt virus khác**: thêm riêng tệp cài đặt và thư mục `%LOCALAPPDATA%\Programs\LexMask-VI` vào danh sách cho phép. Không nên tắt toàn bộ phần mềm diệt virus.
- **Smart App Control (Windows 11)** có thể chặn hẳn mà không có nút “Vẫn chạy”. Khi đó hãy dùng máy khác hoặc hỏi người gửi chương trình.
- Muốn chắc tệp không bị thay đổi: chạy `certutil -hashfile LexMask-VI-Setup.exe SHA256` trong Command Prompt và so với `SHA256.txt` trên trang tải.

中文：

程序没有购买代码签名，所以 Windows 可能提示“Windows 已保护你的电脑”或“未知发布者”。只有文件来自下载页，或由你信任的人直接发来时，才继续安装。

- **SmartScreen 提示**：点 **更多信息 → 仍要运行**。
- **被 Windows 安全中心隔离**：打开 Windows 安全中心 → 病毒和威胁防护 → 保护历史记录，找到 LexMask 对应的那一条 → 操作 → 允许，再重新运行安装文件。
- **其他杀毒软件**：只把安装文件和 `%LOCALAPPDATA%\Programs\LexMask-VI` 文件夹加入信任名单，不要关闭整个杀毒软件。
- **智能应用控制（Windows 11）**可能直接拦截，没有“仍要运行”按钮。这时请换一台电脑，或询问发给你程序的人。
- 想确认文件没有被改动：在命令提示符里运行 `certutil -hashfile LexMask-VI-Setup.exe SHA256`，与下载页的 `SHA256.txt` 对比。

## 4. Có nên cài gói mô hình không? / 要不要装模型包？

Không bắt buộc. Có mô hình thì nhận dạng tốt hơn, nhất là tin nhắn, văn bản không dấu và tên người nước ngoài, nhưng xử lý chậm hơn.

- **RAM 8 GB**: không cài.
- **RAM 16 GB**: cài gói 4B.
- **RAM trên 16 GB**: gói 4B là đủ; muốn nhận dạng tốt hơn nữa thì có thể thử 9B.

**Cài gói 4B**: tải tất cả tệp có tên bắt đầu bằng `LexMask-VI-Model-Qwen3.5-4B` (1 tệp .exe và 2 tệp .bin, khoảng 2,6 GB), để trong cùng một thư mục, bấm đúp tệp .exe, rồi mở lại chương trình.

**Dùng 9B**: tải `Qwen3.5-9B-Q4_K_M.gguf` (khoảng 5,7 GB) tại https://huggingface.co/unsloth/Qwen3.5-9B-GGUF và để vào thư mục `%LOCALAPPDATA%\LexMask-VI\models` (nếu chưa có thì tự tạo), rồi mở lại chương trình. Nếu có cả hai, chương trình dùng mô hình lớn hơn.

Góc trên bên trái của chương trình cho biết mô hình có đang được dùng hay không.

中文：

不装也能用。装了以后认得更准，尤其是聊天记录、不打声调的文字和外国人名，但处理会变慢。

- **内存 8 GB**：不装。
- **内存 16 GB**：装 4B 模型包。
- **内存 16 GB 以上**：4B 就够用；想更准一点可以试 9B。

**安装 4B**：下载全部 `LexMask-VI-Model-Qwen3.5-4B` 开头的文件（1 个 .exe 和 2 个 .bin，共约 2.6 GB），放在同一个文件夹，双击 .exe，再重新打开程序。

**使用 9B**：从 https://huggingface.co/unsloth/Qwen3.5-9B-GGUF 下载 `Qwen3.5-9B-Q4_K_M.gguf`（约 5.7 GB），放进 `%LOCALAPPDATA%\LexMask-VI\models` 文件夹（没有就自己新建），再重新打开程序。两个都有时，程序用较大的那个。

程序左上角会显示当前有没有用上模型。

## 5. Cách sử dụng / 使用步骤

1. Nhập tên hồ sơ ở bên trái, bấm **Tạo hồ sơ**. Nên dùng mã số, không dùng tên đương sự.
2. Kéo ảnh, PDF, Word vào, bấm **Lưu vào hồ sơ này**.
3. Bấm **Xử lý toàn bộ tệp trong hồ sơ** và chờ đến khi xong.
4. Mở thẻ **③ Tệp đã ẩn danh**, sao chép toàn văn hoặc tải tệp Markdown/Word.
5. Kiểm tra nhanh theo mục 6, rồi gửi văn bản cho AI.
6. Dán câu trả lời của AI vào thẻ **④ Khôi phục câu trả lời AI**, bấm **Khôi phục**. Các mã sẽ được đổi lại thành tên thật.

Câu yêu cầu gợi ý cho AI:

> Đây là hồ sơ vụ án đã được ẩn danh. Mã trong ngoặc vuông thay cho người, tổ chức và địa chỉ thật; cùng một mã luôn chỉ cùng một đối tượng. Hãy dùng trực tiếp các mã này, tóm tắt tình tiết và vấn đề tranh chấp, rồi phân tích theo quy định pháp luật và các án lệ, bản án liên quan.

中文：

1. 左侧输入案件名称，点**创建案件**。建议用编号，不要用当事人姓名。
2. 把照片、PDF、Word 拖进来，点**保存到本案件**。
3. 点**一键处理本案件全部文件**，等待完成。
4. 打开 **③ 脱密文件**，复制全文，或下载 Markdown / Word。
5. 按第 6 节快速检查，然后把文本交给 AI。
6. 把 AI 的回答贴到 **④ 还原 LLM 回答**，点**还原**，代码会换回真实姓名。

可以这样对 AI 说：

> 这是脱密后的案件材料，方括号里的代码代表真实的人、单位和地址，同一代码始终指同一对象。请直接使用这些代码，梳理案件事实和争议焦点，并结合法律规定和相关案例分析。

## 6. Kiểm tra trước khi gửi ra ngoài / 外发前检查

Chương trình có thể bỏ sót. Một vài lỗi chữ không sao, nhưng hãy xem lại các mục sau:

- Các dòng có ⚠️ ở thẻ **② Rà soát** và các mục nghi còn sót trong khung đỏ.
- Tìm thử tên khách hàng, tên viết tắt, số điện thoại, số giấy tờ: không được còn kết quả nào.
- Tin nhắn, ảnh chụp và chữ viết tay dễ bị sót nhất: hãy đọc lướt toàn văn.

Tên tệp có `_CHUA_DAT` nghĩa là vẫn còn chỗ nghi ngờ; xem lại và thấy không có vấn đề thì vẫn dùng được.

**Chỉ gửi tệp trong thư mục `output`.** Không gửi `vault.json` (bảng đối chiếu mã và tên thật), `Bao_cao_xu_ly_处理报告.md`, và các thư mục `input`, `unified`: những tệp này chứa thông tin thật.

中文：

程序可能有遗漏。少量错字没关系，但请看这几样：

- **② 复核**里带 ⚠️ 的条目，以及红色提示里的残留项。
- 搜一下当事人的姓名、简称、电话、证件号，确认搜不到。
- 聊天记录、照片和手写材料最容易漏，请快速扫一遍全文。

文件名带 `_CHUA_DAT`（未通过复查），表示还有可疑内容；看过确认没问题就可以用。

**只发 `output` 文件夹里的文件。** 不要发 `vault.json`（代码和真实姓名的对照表）、`Bao_cao_xu_ly_处理报告.md`，以及 `input`、`unified` 文件夹，里面都是真实信息。

## 7. Dữ liệu và nhật ký / 数据和日志位置

- Dữ liệu hồ sơ: thư mục người dùng của bạn (`%USERPROFILE%`), trong `Documents\越南语文件脱密\案件数据`.
- Dữ liệu **không được mã hóa**. Không đặt vào thư mục đồng bộ như OneDrive, Google Drive. Gỡ chương trình không xóa dữ liệu; nếu không cần nữa, hãy tự xóa.
- Nhật ký lỗi: `%LOCALAPPDATA%\LexMask-VI\app.log`. Khi gặp lỗi, gửi tệp này cho người đã gửi chương trình cho bạn; xem trước để chắc rằng trong đó không có thông tin của đương sự.
- Nếu chương trình báo “Hãy đóng tệp đang mở”, hãy đóng tệp trong Word rồi xử lý lại. Tệp `.doc` cũ cần máy có cài Word.

中文：

- 案件数据：在你的用户文件夹（`%USERPROFILE%`）下的 `Documents\越南语文件脱密\案件数据`。
- 数据**没有加密**。不要放进 OneDrive、Google Drive 等同步文件夹。卸载程序不会删除数据，不需要时请自行删除。
- 错误日志：`%LOCALAPPDATA%\LexMask-VI\app.log`。出错时把它发给提供程序的人，先看一眼里面有没有当事人信息。
- 提示“请先关闭正在打开的文件”时，关掉 Word 里打开的文件再处理。旧版 `.doc` 文件需要电脑上装有 Word。

## Thành phần bên thứ ba / 第三方组件

Tesseract OCR (Apache-2.0), llama.cpp (MIT), Qwen3.5-4B (Apache-2.0), libheif/libde265 (LGPL-3.0)… Danh sách đầy đủ nằm trong tệp `THIRD-PARTY-NOTICES.txt` / 完整清单见 `THIRD-PARTY-NOTICES.txt`。
