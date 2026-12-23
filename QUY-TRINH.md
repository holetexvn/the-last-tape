# Quy trình làm game «The Last Tape» với Claude Opus 5.6

Đây là toàn bộ cách mình và Claude đã làm game kinh dị «The Last Tape», từ lúc chọn ý tưởng tới lúc có bản chơi được và trailer. Các bạn có thể dựa vào đây để tự làm một game của riêng mình.

> ⚠️ **Nên chơi game trước rồi mới đọc.** Tài liệu này kể cách làm, không kể các chỗ giật mình nằm ở đâu. Nhưng có nói ý tưởng chính của câu chuyện, nên đọc trước thì sẽ bớt sợ.

Video: https://www.youtube.com/watch?v=QEmqeDmxATY (video được Higgsfield tài trợ)

## Tóm tắt nhanh

| | |
|---|---|
| Thời gian làm game | khoảng 4 tiếng 15 phút (18:19 tới 22:35, ngày 22/12/2026), tính tới bản 3, chưa gồm lúc chọn ý tưởng |
| Số bản | 3 bản trong buổi tối, cộng 1 bản sửa lỗi sau khi chơi thử |
| Góp ý của mình | 3 đợt, mỗi đợt có thể gồm nhiều tin nhắn |
| Công cụ chính | Claude Code chạy Claude Opus 5.6 (mức suy nghĩ «high»), Unreal Engine 5.9 |
| Cách làm | Claude viết thẳng code C++ và Python cho Unreal |
| Đồ vật 3D | 13 mô hình lấy từ thư viện miễn phí Poly Haven, vài món tạo bằng Higgsfield |
| Âm thanh | 46 file, trong đó 44 file do code Python tạo ra |
| Trailer | 24 giây, làm bằng Muse Video 2 trên Higgsfield |
| Chi phí Higgsfield | 116,15 credit (game 56,15, trailer 60) |
| Token Claude | khoảng 95,2 triệu token cho phần làm game, nằm trong gói đăng ký Claude |

## 1. Công cụ cần có

- **Claude Code** với model **Claude Opus 5.6**. Mình để mức suy nghĩ (effort) là high, tức là cho Claude nghĩ kỹ hơn trước khi làm.
- **Unreal Engine 5.9** trên Windows. Game có code C++, nên máy cần cài Visual Studio để biên dịch.
- **Higgsfield** kết nối với Claude qua MCP, để Claude tự gọi Higgsfield tạo đồ vật 3D, hình, giọng đọc và video.
- **Poly Haven** (polyhaven.com): thư viện mô hình 3D và vật liệu miễn phí, giấy phép CC0, dùng trong game không cần ghi công.

MCP có thể hình dung như một cái cổng, giúp Claude dùng được một công cụ khác.

## 2. Chọn ý tưởng

Đầu tiên mình nhờ Claude tìm xem video game kinh dị nào đang có nhiều view, cả video AI làm game lẫn video chơi game. Vài video nó tìm được: «Which AI Can Make the Scariest Horror Game?» (2,44 triệu view), một video GPT-6 Astra làm game kinh dị bằng Unity (909 nghìn view), và các video chơi Fears to Fathom (có video tới 39 triệu view).

Từ đó thì mình chốt mấy điều:
- Chỉ cần **một màn**, nhưng chơi được từ đầu tới cuối. Lúc đầu chỉ định thử khoảng 90 giây, sau đó tăng dần, bản cuối chơi khoảng 7 phút.
- Chỉ ở trong **một căn phòng**, để Claude dồn sức làm cho thật đẹp.
- Không có quái vật hay máu me. Cái đáng sợ là cảm giác **có người đang theo dõi mình**.

Câu chuyện: năm 1999, bạn trực ca đêm một mình ở một tiệm sao chép băng video. Có người nhét qua khe cửa một cuộn băng ghi «FOR YOU». Cuộn băng chiếu lại đúng đường bạn vừa đi trong tiệm, quay từ sau lưng.

Claude cũng kiểm tra xem đã có game nào giống vậy chưa. Có vài game cùng chủ đề băng video (như Channel 64, The VHS Paradise), nhưng Claude không tìm thấy game nào có cuộn băng chiếu lại chính người chơi. Vì vậy mình giữ ý tưởng này.

Trước khi viết code, Claude còn dựng vài hình phác thảo bằng Blender (phần mềm làm 3D miễn phí) để mình hình dung diễn biến. Bước này không tốn credit nào.

## 3. Vòng 1: căn phòng (khoảng 40 phút)

Ở vòng đầu thì mình chỉ yêu cầu làm đúng căn phòng, chưa cần chơi được. Vòng này có mức trần là 40 credit và khoảng 60 phút. Làm xong thì Claude phải chụp bốn tấm hình thật trong game, rồi dừng lại để mình xem.

- Claude dựng căn phòng, đặt đồ vật và ánh sáng bằng code.
- Mô hình và vật liệu lấy từ Poly Haven (13 mô hình, kể cả cái TV).
- Cái máy quay và cái ghế xoay thì Claude gọi Higgsfield. Đầu tiên là tạo hình (Nano Banana 3 và Seedream 5.5, mỗi hình 0,75 tới 1 credit), rồi biến hình đó thành mô hình 3D bằng Rodin 2.5 (12,5 credit mỗi món). Ở các vòng sau có thêm hai món nữa, làm theo cùng một cách.
- Cả căn phòng hết 28,5 credit, tất cả là cho hai món này.
- Ảnh đầu tiên của căn phòng có lúc 18:47, căn phòng xong lúc 18:56, chạy 52 đến 56 khung hình/giây ở độ phân giải Full HD (1080p) trên card RTX 3070 Ti.
- Lỗi ở vòng này: lúc đầu game không mở được vì thiếu một số tệp của Unreal. Sau đó thì TV vỡ hình, tranh tường bị ngược, chữ FOR YOU bị kéo giãn. Claude đã sửa hết các lỗi này.

Một lưu ý: nếu hình đầu tiên mà xấu thì nên dừng luôn ở bước này, đừng làm tiếp. Lần này sửa xong các lỗi trên thì hình đẹp, nên mình làm tiếp.

## 4. Vòng 2: cuộn băng biết mình vừa làm gì

Đây là ý chính của game. Trong lúc bạn chơi, game ghi lại đường đi, thời gian và hướng nhìn của bạn. Sau đó game dựng lại đúng cảnh đó, nhìn từ sau lưng, rồi chiếu lên cái TV trong tiệm.

Vì vậy mỗi người chơi sẽ thấy một cuộn băng khác nhau. Bạn đứng lại nhìn cánh cửa, thì người trong băng cũng đứng lại nhìn cánh cửa. Riêng động tác cúi người thì code làm rõ hơn một chút, để nhìn trên TV dễ thấy.

Ở giai đoạn này, Claude viết một chương trình tự chơi hết bản ngắn này để kiểm tra, rồi quay lại thành video cho mình xem. Bản chạy thử đầu tiên (19:32 tới 19:40) dài 69 giây, chạy 62 khung hình/giây.

## 5. Góp ý và sửa

Mình không viết một prompt là xong. Mình xem từng bản rồi góp ý, Claude sửa. Dưới đây là những thay đổi lớn nhất:

1. **Phải có giật mình, và âm thanh phải đáng sợ.** Kế hoạch đầu tiên chỉ có không khí rùng rợn, chưa có chỗ nào giật mình. Claude thêm năm chỗ giật mình, và giấu thêm một chỗ nữa. Chỗ đó thì Claude chỉ nói là có, chứ không nói nằm ở đâu.
2. **Giữ không khí của bản 69 giây, thêm chi tiết.** Mình rất thích bản chạy thử, nên Claude giữ nguyên hình ảnh, chỉ thêm lời dẫn của nhân vật, lời thì thầm và vài đồ vật kể chuyện.
3. **Lộ quá sớm.** Ở một bản, người chơi thấy điều đáng sợ ngay từ đầu, khi chưa kịp làm gì, nên vừa hết sợ vừa khó hiểu. Mình nói với Claude là mình không hiểu nó ở đâu ra. Claude đổi lại thứ tự, và chỉ đổi thứ tự thôi mà game đáng sợ hơn hẳn.
4. **Cuộn băng chiếu lại khó hiểu.** Điểm này là do các agent kiểm tra của Claude phát hiện: xem đoạn băng thì chưa nhận ra là TV đang chiếu chính người chơi. Ở bản 3, Claude cho cuộn băng chiếu lại đoạn đường rõ hơn để người chơi nhận ra ngay.

## 6. Claude tự kiểm tra như thế nào

Phần này mình thấy đáng học nhất. Sau mỗi lần sửa, Claude không chỉ đọc code mà còn chạy game thật và đo:

| Giờ | Việc |
|---|---|
| 20:08 | Chương trình tự chơi hết cả tập lần đầu, 4 phút 18 giây. Phát hiện không có chữ nào hiện trên màn hình vì nạp phông chữ sai, các bản trước cũng bị mà chưa ai thấy. |
| 20:22 | Thử bảy kiểu người chơi không làm theo hướng dẫn. Kiểu nào cũng tới được đoạn kết. |
| 20:35 | Ghi lại tiếng thật từ game rồi đo: gần như mọi tiếng đều câm vì thiếu một thiết lập, và một tiếng bị lặp mãi. Sửa xong thì tiếng ở mỗi chỗ giật mình to vọt lên 14 đến 27 dB. |
| 20:45 | Thêm phần dạy chơi: phím hiện đúng lúc, dòng mục tiêu, lời nhắc, menu tạm dừng. |
| 20:56 | Giả lập phím và chuột chơi hết cả tập trên bản đã đóng gói. |
| 21:28 | Xem lại cả lượt chơi bằng video, tự liệt kê mười điểm phải sửa. |
| 21:49 | Thêm một lớp tiếng mà đo lại thì nhỏ đi 4 dB. Phải thử riêng từng lớp mới ra nguyên nhân. |
| 22:35 | Bản 3, bản đầu tiên cho người thật chơi, 63,8 khung hình/giây ở 1080p khi máy tự chơi. Lúc mình chơi và quay màn hình cùng lúc thì được 38,6. |

Tới bản 3, Claude đã biên dịch 47 lần, 40 lần được và 7 lần hỏng. Code C++ khoảng 685 dòng, Python khoảng 1.188 dòng trong 18 tệp (số dòng Python đếm sau khi có bản 4).

Nhưng máy vẫn có chỗ không thấy. Khi mình chơi bản 3 (6 phút 43 giây), mình thấy ba lỗi: một cuộn băng lơ lửng cách mặt kệ khoảng 8 cm, mình đi nhầm cửa vì dòng nhắc chưa rõ, và game mở trên màn hình phụ.

Bản để các bạn tải về là **bản 4**, đã sửa cả ba lỗi đó: cuộn băng nằm đúng trên kệ, dòng nhắc ghi rõ «cửa trước, cạnh cửa sổ», game tự mở toàn màn hình trên màn hình chính. Bản 4 chạy trung bình 61 khung hình/giây trên màn hình 4K khi máy tự chơi, game tự chọn độ nét. Lúc viết tài liệu này thì chưa có người thật chơi thử bản 4.

## 7. Âm thanh

- Game có 46 file tiếng. 44 file là Claude viết code Python để tạo ra, không lấy từ thư viện nào.
- Cách tạo: bắt đầu từ tiếng xè xè (nhiễu trắng) hoặc một âm đơn (sóng sin), lọc lấy dải tần cần thiết, rồi ghép theo thời gian. Ví dụ tiếng ù đèn tuýp là cộng các âm 100, 200, 300, 400, 600, 1000, 1200 và 2400 Hz, âm càng cao càng nhỏ, cho âm lượng dập dềnh 5%, thêm chút tiếng xè ở dải 2,5 đến 9 kHz.
- Tiếng nền lúc đầu chỉ có một lớp nên nghe phẳng. Claude làm lại thành sáu lớp, và bớt dần các lớp ngay trước mỗi chỗ giật mình.
- Hai câu thì thầm dùng một giọng đọc AI có sẵn, tạo qua Higgsfield. Claude thu thử sáu câu rồi chọn hai, hết 0,9 credit.
- Tiếng được đặt theo vị trí trong phòng (dùng plugin Resonance Audio có sẵn trong Unreal), nên đeo tai nghe sẽ nghe ra tiếng đến từ phía nào.

Mẹo: các bạn thử tắt hết tiếng rồi chơi lại, sẽ thấy game bớt sợ đi rất nhiều. Trong game kinh dị thì âm thanh quan trọng không kém gì hình.

## 8. Trailer bằng Muse Video 2

Sau khi có game, Claude gọi Muse Video 2 trên Higgsfield để làm trailer. Mỗi lần tạo dài tối đa 30 giây và có sẵn tiếng.

1. Claude viết danh sách chín cảnh quay cho trailer.
2. Làm thử ba đoạn 5 giây, chỉ bằng chữ (15 credit). Hình đẹp, nhưng hai đoạn có người trực đêm thì lại là hai người khác nhau, căn phòng cũng khác. Lý do là chỉ mô tả bằng chữ.
3. Claude chụp bốn tấm hình trong game, đưa cho Muse làm ảnh mẫu, rồi làm một đoạn dài 30 giây (30 credit). Lần này đúng tiệm, đúng đồ vật, đúng một người.
4. Có một cảnh hỏng: cánh cửa mở ngay trước mặt nhân vật, chứ không phải sau lưng. Claude gửi lại đoạn phim đó để sửa (5 credit), nhưng Muse làm ra gần như giống hệt. Lần thứ hai Claude chỉ gửi hình, không gửi phim, và tả lại góc máy (5 credit). Lần này thì đúng.
5. Một cảnh khác làm lại cũng bị chép y nguyên (5 credit), nên Claude cắt cảnh đó sớm hơn.

Tổng trailer: 15 + 30 + 10 + 5 = **60 credit**.

Hai bài học về Muse:
- Muốn các cảnh có cùng một người và cùng một căn phòng thì phải đưa **ảnh mẫu**, đừng chỉ tả bằng chữ.
- Đưa một đoạn phim làm mẫu thì Muse sẽ giữ luôn góc máy cũ. Muốn đổi góc máy thì đưa **ảnh**, đừng đưa phim.

## 9. Kết nối Claude với Unreal Engine (cách dễ nhất để bắt đầu)

Game này Claude làm bằng cách viết thẳng code C++ và Python. Còn nếu các bạn mới bắt đầu thì có cách dễ hơn: cho Claude điều khiển Unreal qua MCP. Các bước này đã được chạy thử từ đầu tới cuối trên Unreal 5.9, với một dự án mới:

1. Edit > Plugins: kiểm tra «Unreal MCP» và «All Toolsets» đã được tích (đang ghi là Experimental).
2. Edit > Editor Preferences, tìm «Model Context Protocol». Tích «Auto Start Server». Dòng Status hiện «Running» là được. Nếu hiện «Stopped» thì bấm «Start Server».
3. Client Selection chọn «Claude Code», rồi bấm «Generate Client Config». File .mcp.json sẽ nằm trong thư mục dự án.
4. Giữ Unreal mở, chạy Claude Code ở thư mục đó và chọn «Use this MCP server». Dòng được chọn sẵn là không dùng, nên đừng bấm Enter ngay.
5. Gõ /mcp để thấy unreal-mcp đã kết nối, rồi hỏi thử: «Trong cảnh này đang có những gì?». Nếu Claude kể đúng các thứ trong cảnh là đã kết nối thành công.

Tính năng này vẫn đang thử nghiệm, nên có lúc sẽ bị lỗi.

## 10. Chi phí

| Phần | Credit Higgsfield |
|---|---|
| Game: 6 lần tạo hình (5,25), 4 mô hình 3D bằng Rodin 2.5 (50), sáu câu thì thầm thu thử (0,9) | 56,15 |
| Trailer Muse Video 2 (tính cả các lần làm lại) | 60 |
| **Tổng** | **116,15** |

Trong video mình nói 56,4 và 116,4 credit. Số ở đây là theo sổ credit của Higgsfield, chính xác hơn (một tấm hình tốn 0,75 chứ không phải 1).

**Token Claude:** phần làm game trên máy (18:19 tới 22:35, tới bản mình chơi) dùng khoảng 95,2 triệu token Opus 5.6. Trong đó phần lớn là đọc lại bộ nhớ đệm (92,9 triệu), Claude viết ra khoảng 563 nghìn token. Nếu tính theo giá API của Anthropic thì khoảng 44 đô la, nhưng mình dùng gói đăng ký Claude nên không trả riêng khoản này. Con số chưa gồm phần viết cốt truyện và soát lại.

Unreal Engine miễn phí với một game nhỏ và phát miễn phí như thế này. Poly Haven cũng miễn phí.

## 11. Mẹo nếu các bạn muốn tự làm

- Bắt đầu thật nhỏ: một căn phòng, một màn, chơi được từ đầu tới cuối.
- Đặt mức trần credit và thời gian cho từng vòng, và yêu cầu Claude gửi hình thật trong game rồi dừng lại để mình xem.
- Cho Claude viết chương trình tự chơi để kiểm tra, nhưng cuối cùng vẫn phải có người thật chơi thử. Lỗi cuộn băng lơ lửng là mình thấy khi tự chơi.
- Góp ý bằng cảm giác của người chơi («đoạn này mình không hiểu»), không cần nói cách sửa. Claude tự tìm cách.
- Đừng nói là mọi thứ do AI làm ra hết. Ghi rõ món nào lấy từ thư viện, món nào tạo bằng AI.

## Prompt

Prompt nằm trong thư mục `prompts/`:
- [Prompt làm game](prompts/lam-game.md): lộ hết cốt truyện và các chỗ giật mình, các bạn chơi xong rồi hãy đọc.
- [Prompt làm trailer bằng Muse Video 2](prompts/trailer-muse-video-2.md).

Mình đưa ý tưởng và góp ý, còn phần chữ của các prompt này là do Claude viết ra từ ý của mình.
