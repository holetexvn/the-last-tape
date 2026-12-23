# The Last Tape

**Game kinh dị ngắn, chơi miễn phí trên Windows và máy Mac chip M.** Năm 1999, bạn trực ca đêm một mình ở một tiệm sao chép băng video. Gần sáng, có người nhét qua khe cửa một cuộn băng ghi «FOR YOU». Bạn bỏ nó vào đầu máy.

Game do **Claude Opus 5.6** viết bằng **Unreal Engine 5.9**, trong video:
▶️ https://www.youtube.com/watch?v=QEmqeDmxATY

Video được Higgsfield tài trợ.

![The Last Tape](anh/the-last-tape.jpg)

## ⚠️ Trước khi chơi
- Game có **tiếng động lớn bất ngờ** và cảm giác **bị theo dõi**. Không có máu me hay quái vật.
- Nên chơi bằng tai nghe, tắt đèn, chơi một mạch khoảng **7 phút**.
- Chữ và giọng nói trong game là tiếng Anh.
- Đây là bản thử, một màn, còn có thể có lỗi.

## Tải và cài trên Windows
1. Vào mục [**Releases**](../../releases/latest). Ở phần **Assets**, bấm vào file cài đặt **`The-Last-Tape-Setup.exe`** (khoảng 406 MB). Đừng tải «Source code», vì file đó không có game.
   Trình duyệt có thể báo file này ít người tải: chọn giữ lại (Keep).
2. Mở file vừa tải. Nếu Windows hiện bảng «Windows đã bảo vệ PC của bạn», bấm **Thông tin thêm** (More info) rồi **Vẫn chạy** (Run anyway), giải thích ở [bên dưới](#canh-bao). Bộ cài có chữ tiếng Anh: chọn **I accept the agreement**, bấm **Next**, rồi **Install**. File cài đặt không đòi quyền quản trị.
3. Mở **The Last Tape** từ biểu tượng trên màn hình nền hoặc từ menu Start.

**Không muốn cài?** Nên dùng file cài đặt, nhưng bạn cũng có thể tải `The-Last-Tape-Windows.zip` (khoảng 429 MB) ở phần Assets. Bấm chuột phải vào file zip, chọn **Giải nén tất cả** (Extract All), mở thư mục `The Last Tape` rồi chạy `The Last Tape.exe`. Đừng chạy game ngay bên trong file zip.

**Gỡ game:** Cài đặt Windows > Ứng dụng > The Last Tape > Gỡ cài đặt. Nếu dùng bản zip thì chỉ cần xoá thư mục game. Thiết lập và bộ nhớ đệm của game nằm ở `%LOCALAPPDATA%\CuonBang` (dán dòng này vào thanh địa chỉ của File Explorer). Muốn sạch hẳn thì xoá luôn thư mục đó.

<a id="canh-bao"></a>

### Windows báo «Windows đã bảo vệ PC của bạn» (Windows protected your PC)?
Game chưa có chữ ký số, nên Windows hiện cảnh báo này giống như với các file `.exe` mới và ít người tải. Cảnh báo này không có nghĩa là Windows đã tìm thấy virus.
Nếu bạn tải file từ đúng trang này thì bấm **Thông tin thêm** (More info), rồi **Vẫn chạy** (Run anyway). Không cần tắt phần mềm diệt virus.

Muốn chắc file tải về đúng là file gốc, mở PowerShell trong thư mục chứa file và chạy:
```powershell
Get-FileHash .\The-Last-Tape-Setup.exe -Algorithm SHA256
```
Kết quả phải trùng với mã ghi ở mục Releases. Mỗi file có một mã riêng. Chữ hoa hay chữ thường đều được.

### Game không mở hoặc báo thiếu file .dll?
Game đã kèm sẵn các thư viện này. Nếu máy vẫn báo thiếu file, bạn cài thư viện Visual C++ của Microsoft có sẵn trong thư mục game:
1. Bấm chuột phải vào biểu tượng game trên màn hình nền, chọn **Mở vị trí tệp** (Open file location).
2. Nếu thư mục vừa mở tên là `Win64`, bấm mũi tên lên (↑) cạnh thanh địa chỉ ba lần, tới khi thấy thư mục `Engine`.
3. Vào `Engine\Extras\Redist\en-us`, chạy `vc_redist.x64.exe`. Windows có thể hỏi quyền quản trị.
4. Mở lại game.

Với bản zip, thư mục `Engine` nằm ngay trong thư mục `The Last Tape`. Game cũng có thể tự hỏi cài thư viện này ở lần mở đầu tiên.

## Tải và cài trên Mac (chip M)
Cần máy Mac chip Apple (M1 trở lên) và macOS 14 trở lên. Máy Mac chip Intel không chạy được.

1. Vào mục [**Releases**](../../releases/latest). Ở phần **Assets**, bấm vào **`The-Last-Tape-Mac.dmg`** (khoảng 371 MB).
2. Mở file vừa tải, kéo **The Last Tape** vào thư mục **Applications**.
3. Mở game từ Applications, có hướng dẫn kèm trong file «Cách mở.txt». Lần đầu macOS sẽ chặn, vì game chưa được Apple công chứng (notarize). Bấm **Done** (Xong), đừng bấm Move to Trash.
4. Vào **System Settings** (Cài đặt hệ thống) > **Privacy & Security** (Quyền riêng tư & Bảo mật), kéo xuống dưới, bấm **Open Anyway** (Vẫn mở), rồi xác nhận bằng mật khẩu máy. Chỉ làm vậy khi bạn tải file từ đúng trang này. Những lần sau mở bình thường.

Bản Mac mới được thử trên một máy M1 Pro 32 GB: khoảng 30 hình mỗi giây ở cửa sổ 1080p. Máy M1, M2 bản thường có thể chậm hơn. Game có thể dùng tới khoảng 7 GB bộ nhớ, nên máy 8 GB có thể bị giật.

**Gỡ game:** xoá The Last Tape trong Applications.

## Cấu hình cho bản Windows
| | Nên có (ước tính) | Đã thử |
|---|---|---|
| Hệ điều hành | Windows 10 hoặc 11, 64-bit | Windows 11 |
| Card đồ hoạ | DirectX 12, RTX 3060 / RX 6600 trở lên | RTX 3070 Ti 8 GB |
| RAM | 16 GB (game dùng khoảng 4,4 GB) | 64 GB |
| Ổ cứng | Khoảng 1 GB trống khi cài, game chiếm hơn 500 MB | |

Bản này mới được chạy thử trên đúng một máy như cột bên phải. Chưa thử trên Windows 10, các card khác và máy chưa có Visual C++. Máy yếu hơn có thể chạy giật hoặc không chạy được.

## Điều khiển
| Phím | Việc |
|---|---|
| Chuột | Nhìn quanh |
| W A S D | Đi |
| E | Dùng, lấy, mở |
| Space | Đứng dậy |
| Esc | Tạm dừng: chỉnh độ nhạy chuột, âm lượng |

## Game được làm thế nào
- Claude Opus 5.6 viết code C++ và Python cho Unreal Engine 5.9: căn phòng, ánh sáng, âm thanh và các chỗ giật mình.
- Bốn đồ vật trong phòng được tạo bằng Higgsfield. 13 mô hình 3D và phần lớn vật liệu tường, sàn, gỗ lấy từ thư viện miễn phí [Poly Haven](https://polyhaven.com) (CC0).
- Gần hết tiếng động do code tạo ra. Vài câu thoại ngắn dùng giọng đọc AI.

⚠️ **Chơi xong rồi hãy đọc hai mục này, vì có tiết lộ nội dung game:**
- Toàn bộ cách làm, chi phí và những lỗi đã gặp: [QUY-TRINH.md](QUY-TRINH.md)
- Prompt làm game và trailer: [prompts/](prompts/)

Đừng kể đoạn cuối trong phần bình luận cho người chưa chơi nhé.

## Giấy phép
Game được tặng miễn phí để chơi. Vui lòng không bán lại hoặc đăng lại file game ở nơi khác; hãy chia sẻ link trang này. Ghi công và điều khoản đầy đủ: [GIAY-PHEP.txt](GIAY-PHEP.txt).

The Last Tape uses Unreal® Engine. Unreal® is a trademark or registered trademark of Epic Games, Inc. in the United States of America and elsewhere. Unreal® Engine, Copyright 1998 – 2026, Epic Games, Inc. All rights reserved.
