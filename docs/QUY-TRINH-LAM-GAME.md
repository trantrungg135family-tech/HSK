# Quy trình làm game cùng giáo viên: bài học từ Classroom Feud

Tài liệu này dành cho các phiên Claude Code khác. Nó tóm tắt cách giáo viên (chủ repo) và Claude đã làm game **Classroom Feud** từ đầu đến khi chạy được trên web. Đọc trước khi bắt đầu một game mới để không lặp lại lỗi cũ.

Game mẫu: `classroom-feud/Classroom-Feud.html`
Link chạy thật: https://trantrungg135family-tech.github.io/HSK/classroom-feud/Classroom-Feud.html
Hướng dẫn cho người dùng: `docs/Huong-dan-Classroom-Feud.pdf`

---

## 1. Người dùng là ai, muốn gì

- Giáo viên tiếng Anh, dạy nhiều lớp (1A, 2A, 3A...). Mỗi lớp ứng với một cấp Cambridge: Starters, Movers, Flyers, KET.
- Không phải lập trình viên. Viết tiếng Việt, câu ngắn, đôi khi gõ thiếu dấu hoặc sai chính tả. Trả lời bằng tiếng Việt, dễ hiểu.
- Dùng game trên lớp với máy chiếu và loa. Cần thao tác **ít, nhanh, không phải nhớ đáp án**.
- Muốn game "đẹp, thú vị, học sinh thích thú": có âm thanh, ánh sáng, pháo giấy, bục vinh danh.
- Muốn hiểu **phương pháp và bản chất**, không chỉ bấm nút. Khi viết hướng dẫn, phải giải thích vì sao.

## 2. Các giai đoạn đã đi qua

| # | Giai đoạn | Kết quả |
|---|-----------|---------|
| 1 | Đọc game gốc ở Desktop, đưa vào repo | Một file HTML duy nhất, chạy offline |
| 2 | Bộ tạo câu hỏi | Skill `feud-questions`: giáo viên nêu chủ đề, Claude soạn câu hỏi theo cấp độ |
| 3 | Kiểm duyệt | Cột `Approved`: giáo viên gõ `Y` thì câu hỏi mới vào game |
| 4 | Ngân hàng câu hỏi | Google Sheet, mỗi cấp một tab, mỗi cấp 5 bộ, mỗi bộ 5 câu trộn chủ đề |
| 5 | Lớp học | Gắn lớp với cấp độ, lưu lịch sử chơi, dùng lại bộ câu hỏi |
| 6 | Hiệu ứng | Trống dồn, tiếng đám đông, giọng đọc, đối đầu bấm chuông, chuỗi đúng, bục vinh danh, pháo hoa theo màu đội |
| 7 | Ô nhập đáp án | Gõ câu trả lời của học sinh: đúng thì lật ô, sai thì strike, theo luật cướp điểm |
| 8 | Lên web | GitHub Pages, có một link cố định để dùng mọi lúc |
| 9 | Hướng dẫn | PDF tiếng Việt 34 trang, có ảnh chụp màn hình |

Thứ tự này hợp lý: **có dữ liệu (câu hỏi) trước, rồi mới làm đẹp, rồi mới tự động hoá, cuối cùng là phát hành và tài liệu.**

## 3. Cách làm việc đã chốt

### 3.1. Hỏi trước khi làm việc lớn
Với yêu cầu lớn, hỏi 2–4 câu bằng lựa chọn có sẵn (AskUserQuestion), mỗi câu có một lựa chọn được đề xuất. Ví dụ đã hỏi: xuất Excel hay Google Sheet, mỗi cấp bao nhiêu bộ, giữ hay bỏ bước duyệt, ai đọc tài liệu hướng dẫn. Giáo viên trả lời nhanh, tránh làm sai hướng.

### 3.2. Đề xuất, giáo viên duyệt, rồi mới làm
Phần hiệu ứng làm theo cách: viết đề xuất (`classroom-feud/PROPOSAL-FX.md`) chia nhóm (âm thanh, hình ảnh, tương tác), giáo viên duyệt từng mục, rồi mới code. Không tự thêm tính năng người dùng chưa duyệt.

### 3.3. Session phụ và bàn giao (skill `session-relay`)
- Task nặng (viết hiệu ứng, làm PDF, sửa nhiều UI) chạy ở session phụ để phiên chính giữ context thấp.
- Khi context đạt 40–50%: cập nhật `TODO.md`, commit, push, rồi clear chat.
- Phiên mới luôn đọc `TODO.md` trước (theo `CLAUDE.md`).

### 3.4. Kiểm tra nhẹ, đúng một lần
Giáo viên đã ngắt khi Claude kiểm tra đi kiểm tra lại. Quy tắc: kiểm tra một lần, đủ để chắc chắn, báo kết quả, dừng. Không xâu chuỗi nhiều bước xác minh.

### 3.5. Khi người dùng nhắc lại cùng một câu
Nếu giáo viên gửi lại y nguyên yêu cầu (hoặc ngắt giữa chừng rồi gửi lại), nghĩa là cách đang làm quá chậm. Đổi cách: giao cho session phụ, hoặc làm thẳng mà không khảo sát lan man.

## 4. Kỹ thuật nên dùng lại

- **Một file HTML tự chứa**: JS thuần, không thư viện, không build. Âm thanh nhúng base64 (Opus) ngay trong file. Mở bằng file:// hay web đều chạy. Dễ copy sang USB hoặc máy trường.
- **Song ngữ**: object `I18N` (en/vi), đổi ngôn ngữ trong Setup.
- **Lưu dữ liệu**: `localStorage`. Lưu ý dữ liệu tách theo nguồn mở, nên bản trên web và bản file:// **không chung** lớp học hay lịch sử. Phải nói rõ với người dùng.
- **Đọc Google Sheet không cần API key**: dùng `https://docs.google.com/spreadsheets/d/<ID>/gviz/tq?tqx=out:csv&headers=1&sheet=<Tab>`. Khi mở bằng file://, Google không trả header CORS, nên dùng phương án dự phòng JSONP. Sheet chỉ cần chia sẻ "ai có link đều xem được".
- **Phím tắt cho giáo viên**: Q/P bấm chuông đối đầu, O bắt đầu đối đầu, số để lật ô (giữ để có trống dồn), X strike, N vòng sau, H ẩn bảng điều khiển, `/` hoặc Enter để vào ô nhập đáp án.
- **So khớp đáp án**: chấp nhận lỗi gõ nhẹ (ví dụ "australya" vẫn ra "Australia"). Khi đang lật ô (khoảng 1,1 giây trống dồn) thì **xếp hàng câu trả lời mới**, không được bỏ.
- **Hiệu ứng ánh sáng** tắt khi máy bật "giảm chuyển động" (reduced motion), trừ khi tick ô "bật bắt buộc". Đây là lý do thường gặp khi người dùng kêu "mất hiệu ứng".
- **Tài nguyên ngoài**: chỉ dùng CC0, hoặc CC-BY kèm ghi công (xem `classroom-feud/SOUNDS.md`).
- **Phát hành**: GitHub Pages từ nhánh `main`, thư mục gốc. Mỗi lần push thì khoảng 1 phút sau link tự cập nhật.

## 5. Lỗi đã gặp và cách tránh

| Lỗi | Nguyên nhân | Cách tránh |
|-----|-------------|------------|
| "Mất hết hiệu ứng, âm thanh" | Giáo viên mở bản cũ ở Desktop, hoặc bản xem trước trong app (data: URL, giảm chuyển động, không lưu được) | Hỏi đang mở file nào, ở đâu. Đổi tên bản cũ cho rõ (`... (ban cu ...).html`), chép bản mới nhất ra Desktop |
| Gõ đáp án khi ô đang lật thì bị mất | Ô nhập bị khoá trong lúc trống dồn | Xếp hàng câu trả lời, xử lý ngay sau khi lật xong |
| Lỡ commit PDF giáo trình có bản quyền | Dùng `git add -A` | Thêm `*.pdf` vào `.gitignore`, chỉ ngoại lệ file hướng dẫn. Repo là public, xem lại trước khi commit |
| Push từ shell của Claude bị lỗi | Shell không cho hiện cửa sổ đăng nhập | Nhờ giáo viên push một lần ở terminal của họ để đăng nhập, sau đó dùng được |
| Không vào được trang cài đặt GitHub Pages | Trình duyệt trong app chưa đăng nhập | Nhờ giáo viên tự đăng nhập, Claude không gõ mật khẩu |
| Bản game ở Desktop biến mất sau một session phụ | Session phụ dọn file | Sau khi session phụ xong, kiểm tra lại bản mà giáo viên hay mở |
| Không có Python, Node, ffmpeg trên máy | Máy Windows cơ bản | Dùng PowerShell 5.1, Excel, Edge headless (in PDF). Máy chủ thử nghiệm: PowerShell HttpListener |

## 6. Quy tắc bắt buộc

- Không gõ mật khẩu. Đăng nhập GitHub, Google do giáo viên tự làm.
- Commit dùng email noreply của GitHub. Không ghi email thật của giáo viên vào file nào.
- Không commit tài liệu có bản quyền (giáo trình PDF).
- Git nằm ở `C:\Program Files\Git\cmd\git.exe` nếu không có trong PATH.
- Thư mục dự án hiện tại: `F:\Downloads\Classroom feud claude` (đã chuyển từ `C:\Users\Admin\Downloads\HSK`).

## 7. Checklist cho game mới

1. Đọc `TODO.md`, `CLAUDE.md`, file này.
2. Hỏi rõ: chơi trên lớp thế nào, ai điều khiển, mấy đội, cấp độ học sinh, nội dung lấy từ đâu.
3. Làm bản chạy được, một file HTML, có dữ liệu thật.
4. Nối nguồn câu hỏi (Google Sheet) và bước duyệt của giáo viên.
5. Viết đề xuất hiệu ứng, chờ duyệt, rồi làm.
6. Giảm thao tác tay cho giáo viên (ô nhập đáp án, phím tắt).
7. Thử một lần trong trình duyệt: luồng chơi chính, âm thanh giải mã được, dữ liệu tải được.
8. Commit, push, kiểm tra link GitHub Pages trả về được.
9. Viết hướng dẫn tiếng Việt có ảnh, giải thích lý do chứ không chỉ các bước.
10. Cập nhật `TODO.md`: đã xong gì, còn gì chờ giáo viên (thử loa thật, máy chiếu thật, duyệt câu hỏi).
