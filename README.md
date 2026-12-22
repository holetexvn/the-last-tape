# The Last Tape

**Game kinh dị ngắn, chơi miễn phí trên Windows.** Năm 1999, bạn trực ca đêm một mình ở một tiệm sao chép băng video. Gần sáng, có người nhét qua khe cửa một cuộn băng ghi «FOR YOU». Bạn bỏ nó vào đầu máy.

Game do **Claude Opus 5.6** viết bằng **Unreal Engine 5.9**, trong video:
▶️ ‹LINK VIDEO›

Video được Higgsfield tài trợ.

![The Last Tape](anh/the-last-tape.jpg)

## ⚠️ Trước khi chơi
- Game có **tiếng động lớn bất ngờ** và cảm giác **bị theo dõi**. Không có máu me hay quái vật.
- Nên chơi bằng tai nghe, tắt đèn, chơi một mạch khoảng **7 phút**.
- Chữ và giọng nói trong game là tiếng Anh.
- Đây là bản thử, một màn, còn có thể có lỗi.

## Tải và chơi
Game không cần cài đặt. Các bạn tải về, giải nén rồi chạy luôn.

1. Vào mục [**Releases**](../../releases/latest). Ở phần **Assets**, bấm vào **`The-Last-Tape-Windows.zip`** (‹DUNG LƯỢNG ZIP›). Đừng tải «Source code», vì file đó không có game.
   Trình duyệt có thể báo file này ít người tải: chọn giữ lại (Keep).
2. Bấm chuột phải vào file zip, chọn **Giải nén tất cả** (Extract All). Đừng chạy game ngay bên trong file zip.
3. Mở thư mục vừa giải nén, mở tiếp thư mục `The Last Tape`, rồi chạy **`‹TÊN FILE EXE›`**.

Muốn gỡ game thì chỉ cần xoá thư mục đó.

### Windows báo «Windows đã bảo vệ PC của bạn» (Windows protected your PC)?
Game chưa có chữ ký số, nên Windows hiện cảnh báo này giống như với các file `.exe` mới và ít người tải. Cảnh báo này không có nghĩa là Windows đã tìm thấy virus.
Nếu các bạn tải file từ đúng trang này thì bấm **Thông tin thêm** (More info), rồi **Vẫn chạy** (Run anyway). Không cần tắt phần mềm diệt virus.

Muốn chắc file tải về đúng là file gốc, mở PowerShell trong thư mục chứa file và chạy:
```powershell
Get-FileHash .\The-Last-Tape-Windows.zip -Algorithm SHA256
```
Kết quả phải trùng với mã ghi ở mục Releases.

### Game không mở hoặc báo thiếu file .dll?
Chạy file `Engine\Extras\Redist\en-us\UEPrereqSetup_x64.exe` trong thư mục game để cài các thư viện Windows cần thiết, rồi mở lại game.

## Cấu hình
| | Nên có (ước tính) | Đã thử |
|---|---|---|
| Hệ điều hành | Windows 10 hoặc 11, 64-bit | Windows 11 |
| Card đồ hoạ | DirectX 12, RTX 3060 / RX 6600 trở lên | RTX 3070 Ti |
| RAM | 16 GB | 64 GB |
| Ổ cứng | ‹DUNG LƯỢNG GIẢI NÉN› trống | |

Mới thử trên một máy như cột bên phải: ‹FPS BẢN SHIPPING›. Máy yếu hơn vẫn có thể chạy nhưng sẽ giật hơn.
Bản Mac: chưa có.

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
- Máy quay, cái ghế, áo khoác và một món nữa được tạo bằng Higgsfield. 13 mô hình 3D và phần lớn vật liệu tường, sàn, gỗ lấy từ thư viện miễn phí [Poly Haven](https://polyhaven.com) (CC0).
- Gần hết tiếng động do code tạo ra. Vài câu thoại ngắn dùng giọng đọc AI.

Toàn bộ cách làm, chi phí và những lỗi đã gặp: [QUY-TRINH.md](QUY-TRINH.md). Prompt làm game và trailer: [prompts/](prompts/). Prompt làm game lộ hết các chỗ giật mình, nên các bạn chơi xong rồi hãy đọc. Đừng kể đoạn cuối trong phần bình luận cho người chưa chơi nhé.

## Giấy phép
Game được tặng miễn phí để chơi. Vui lòng không bán lại hoặc đăng lại file game ở nơi khác; hãy chia sẻ link trang này. Ghi công và điều khoản đầy đủ: [GIAY-PHEP.txt](GIAY-PHEP.txt).

The Last Tape uses Unreal® Engine. Unreal® is a trademark or registered trademark of Epic Games, Inc. in the United States of America and elsewhere. Unreal® Engine, Copyright 1998 – 2026, Epic Games, Inc. All rights reserved.
