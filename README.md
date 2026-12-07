# HELIOS-9: Đường về Trái Đất — game kinh dị co-op

**Chơi ngay:** https://lonelystar05.github.io/helios9/

Toàn bộ game nằm trong một file `index.html`. Các bản cũ được giữ lại dưới tên `index.backup-*.html` (chỉ có trong thư mục trên máy).

### Cập nhật bản online

GitHub Pages đang phát từ nhánh `gh-pages` của repo `LonelyStar05/helios9`. Sửa `index.html` xong thì đẩy lên cả hai nhánh:

```bash
git add -A && git commit -m "cập nhật game"
git push origin main && git push origin main:gh-pages
```

Khoảng 1 phút sau, link chơi sẽ có bản mới.

## Cốt truyện

Năm 2094. Tàu nghiên cứu HELIOS-9 đang trên chặng về nhà sau 18 tháng lấy mẫu băng cổ ở rìa Hệ Mặt Trời, chỉ còn cách quỹ đạo Trái Đất 42.000 km. Đúng lúc đó, Mimic-X (thứ ẩn trong mẫu vật) phá lồng giam, đánh sập nguồn điện chính và làm nhiễu liên lạc. Nó học giọng nói và khoác bộ đồ của đồng đội. Nếu cả đội gục ngã, nó sẽ dùng chính giọng các bạn để xin hạ cánh xuống Trái Đất.

Qua các ô kính ở Buồng Lái và Hành Lang Quan Sát (mạn Bắc và Tây-Bắc), bạn nhìn thấy Trái Đất thật bằng 3D: lục địa, đại dương, mây trôi, đèn thành phố ở nửa đêm và quầng khí quyển.

## Chạy thử trên máy

```bash
cd horror_3d_local
python -m http.server 8765
```

Mở `http://localhost:8765` bằng Chrome hoặc Edge. Phải mở qua `localhost` hoặc `https://`. Nếu mở bằng `http://192.168.x.x`, trình duyệt sẽ chặn mic.

Muốn tự test chơi nhiều người trên một máy thì mở 2 cửa sổ Chrome. Cửa sổ 1 bấm **Tạo phòng online**. Cửa sổ 2 nhập mã tàu rồi bấm **Lên tàu**.

## Gửi cho bạn bè chơi

1. Đưa `index.html` lên một hosting tĩnh có HTTPS, ví dụ GitHub Pages, Netlify (kéo thả thư mục) hoặc Cloudflare Pages.
2. Chủ phòng bấm **Tạo phòng online**, rồi bấm vào ô **PHÒNG** ở góc trên trái để copy link mời. Link có sẵn mã phòng, bạn bè mở ra là mã được điền sẵn.

### Nếu bạn bè không vào được phòng (thường gặp khi dùng 4G hoặc mạng công ty)

Mạng của họ chặn kết nối trực tiếp, nên cần thêm máy chủ TURN để chuyển tiếp dữ liệu. Các máy chủ TURN "dùng chung không cần đăng ký" trên mạng hiện đều đã ngừng chạy (đã thử ngày 07/12/2026).

**Cách dễ nhất — Metered Open Relay (miễn phí 20 GB/tháng):** đăng ký tài khoản miễn phí ở metered.ca, tạo app, lấy link dạng `https://TEN-APP.metered.live/api/v1/turn/credentials?apiKey=KHOA`, rồi dán vào hằng `TURN_API_URL` trong `index.html` (hoặc thêm `?turnApi=<link đó>` vào link game). Game tự lấy mật khẩu TURN trước khi tạo/vào phòng.

Hoặc tự cấu hình TURN theo 2 cách cũ:

- Tự dựng `coturn` trên một VPS, hoặc dùng một dịch vụ TURN có gói miễn phí.
- Thêm thông tin TURN vào link:
  `https://link-game-cua-ban/?turn=turn:ten-may-chu:3478&turnUser=TEN&turnPass=MATKHAU`

Link mời mà chủ phòng copy sẽ giữ nguyên các tham số này, nên bạn bè tự động dùng chung TURN.

Máy chủ mai mối mặc định là PeerJS Cloud (miễn phí). Nếu muốn tự host, thêm `?peerHost=...&peerPort=443&peerPath=/` vào link.

## Đoạn phim

- **Intro khoảng 35 giây**, dựng bằng camera 3D ngay trong tàu (không dùng video): Trái Đất ngoài cửa kính, sự cố ở khoang sinh học, tiếng vọng giả danh qua bộ đàm, rồi bạn tỉnh dậy và đội mũ bảo hộ để vào thẳng game. Bấm **Space** để bỏ qua.
- **Khởi động Lò Phản Ứng:** cảnh 2–3 giây dãy đèn bật sáng dọc tàu.
- **Kết thúc thắng:** động cơ đốt lửa xanh, cảnh nhìn từ ngoài vũ trụ thấy tàu bay về Trái Đất… và một cú lật cuối dưới gầm ghế phụ.
- **Kết thúc thua:** bạn nằm sau lớp kính mũ nứt. Thực Thể mặc bộ đồ của bạn đi tới bảng điều khiển và dùng giọng bạn xin hạ cánh xuống Trái Đất.
- Thêm `?cine=0` vào link nếu muốn tắt mọi đoạn phim.

## Chuỗi 5 nhiệm vụ liên kết

1. **Lò Phản Ứng (Tây), lõi pin:** 2 lõi pin cao áp văng ra ở các ngã rẽ tối (mạn Đông-Bắc và Tây-Nam; radar có chấm vàng nếu không bị nhiễu). Nhặt rồi mang về lắp vào ổ. Ai chết khi đang cầm lõi thì lõi văng về chỗ cũ.
2. **Lò Phản Ứng, đánh lửa:** kim chạy qua lại. Bấm **Space** hoặc **E** đúng vùng sáng **3 lần liên tiếp**, mỗi lần vùng hẹp hơn và kim nhanh hơn. Bấm trượt sẽ nổ hồ quang 90dB và Thực Thể lao tới. Khởi động xong thì có điện và các khoang khác mở chốt. Trước đó, mọi trạm khác đều báo **mất điện**.
3. **Khoang Dưỡng Khí (Đông) và Trạm Liên Lạc (giữa tàu):**
   - Oxy dự trữ tụt dần (hết trong khoảng 12 phút). Hết oxy thì cả đội ngạt thở sau 25 giây.
   - Giữ **E** để hàn van lọc O2. Sửa xong thì màn hình cảm biến hiện **tần số chống nhiễu 3 số**.
   - Mang mã (hoặc đọc qua bộ đàm cho đồng đội đứng ở Trạm Liên Lạc) để nhập vào bảng tần số bằng phím số và Enter.
   - **Thực Thể sẽ đọc mã giả qua bộ đàm.** Nhập sai thì còi báo động kéo nó tới, và bảng bị khóa 6 giây.
4. **Động Cơ Đẩy (Đông-Nam):** gạt cần bơm (**E**), tuabin gầm 25 giây và kéo Thực Thể tới. Có lúc đèn nháy vàng báo **kẹt áp suất**: phải bấm **E** xả van trong 7 giây, nếu không thì tuabin chết máy và mất 22% tiến độ. Cả đội dùng pháo sáng (**G**) và EMP (**X**) để bảo vệ người trực van.
5. **Buồng Lái (Cực Bắc):** đủ 4 hệ thống thì còi sơ tán vang lên, Thực Thể lột bỏ lớp giả dạng và săn đuổi không ngừng. Cả đội được chạy nhanh hơn 20%. Chạy lên Buồng Lái và gạt cần phóng tàu.

## Cách chơi

| Phím | Tác dụng |
|---|---|
| WASD, chuột | Di chuyển, nhìn quanh |
| **Giữ V** | Nói qua bộ đàm: cả tàu nghe thấy, có nhiễu sóng. Thả V thì chỉ người ở gần nghe thấy bạn |
| Tab | Mở bộ đàm để gõ chữ |
| E | Nhặt đồ, lắp lõi pin, mở bảng thao tác, giữ để hàn van O2, xả van, phóng tàu |
| Space | Nhảy · trong mini-game lò phản ứng: chốt nhịp · trong đoạn phim: bỏ qua |
| Phím số, Enter, Esc | Nhập và gửi tần số ở Trạm Liên Lạc, Esc để đóng bảng |
| G | Ném pháo sáng để dụ Thực Thể đi chỗ khác |
| X | Bắn xung EMP để lột lớp ngụy trang (hồi chiêu 14 giây) |
| F | Bật/tắt đèn |

### Luật của Thực Thể (để phân biệt người thật và đồ giả)

- **Nó nghe lén bộ đàm** cho tới khi Trạm Liên Lạc được sửa xong. Đọc ám hiệu hoặc mã tần số qua bộ đàm là nó biết ngay.
- **Nó nhại giọng thật của bạn**: nó ghi vài đoạn 2 giây rồi phát lại, qua bộ đàm hoặc ngay sau góc tường.
- **Nó đọc mã tần số giả** để lừa người đứng ở Trạm Liên Lạc. Ở chế độ chơi một mình, Hải (đồng đội máy) chỉ đọc đúng mã nếu đã tự đi qua khoang O2.
- **Nó bắt chước cử chỉ**: khoảng 65% số lần nó sẽ nhảy theo bạn, nhưng thường trễ nửa nhịp.
- **Nó chỉ vồ người đi lẻ** đứng sát nó khoảng 3 giây. Đi theo cặp sẽ an toàn hơn (trừ khi còi sơ tán đã vang).
- **Nói to, tiếng hàn, tiếng tuabin, hồ quang và EMP đều kéo nó tới.**
- **Bắn EMP nhầm người thật** sẽ gây tiếng nổ lớn, và nó lao thẳng tới chỗ bạn.
- **Người chết** sẽ xem qua mắt đồng đội và chỉ nói chuyện được với những người đã chết.

## Đồ họa

Mọi họa tiết (cả Trái Đất) đều được vẽ bằng code ngay khi mở game, không cần tải file ảnh. Vì vậy con tàu trông giống hệt nhau trên máy của mọi người trong phòng.

- **Chọn mức đồ họa ở sảnh chờ:** Thấp (máy yếu), Vừa (mặc định), hoặc Cao (có đổ bóng đèn pin và nhiều bụi hơn).
- **Tự hạ mức:** nếu 6 giây đầu trận chạy dưới khoảng 28 FPS, game tự hạ xuống một mức (chỉ hạ một lần).
- **Ép mức qua link:** thêm `?gfx=low`, `?gfx=med` hoặc `?gfx=high`. Khi ép qua link thì game không tự hạ nữa.
- **Trái Đất và bầu trời sao** chỉ được vẽ khi bạn đứng ở chỗ nhìn thấy cửa kính, nên gần như không tốn thêm sức máy.
- **Khi chưa có điện:** tàu chỉ có đèn khẩn cấp đỏ. Khởi động Lò Phản Ứng thì đèn trần bật lan dần từ Lò ra khắp tàu.
- **Khi Thực Thể ở gần:** đèn trần và đèn pin bị chập. Đây là dấu hiệu để đoán nó đang ở đâu.

## Quyền riêng tư

Mic chỉ gửi giọng cho người trong phòng. Các đoạn giọng 2 giây mà Thực Thể dùng để nhại chỉ nằm trong bộ nhớ trình duyệt và mất khi đóng tab. Đoạn kết thua có thể phát lại một đoạn giọng của chính bạn. Ai không muốn bị nhại giọng thì bỏ tick ô đồng ý ở sảnh chờ.

## Giới hạn hiện tại

- Chủ phòng giữ AI của Thực Thể và trạng thái nhiệm vụ. Chủ phòng thoát thì trận kết thúc với mọi người.
- Nhận dạng giọng nói tiếng Việt cho bộ đàm (chuyển giọng thành chữ) chỉ chạy trên Chrome và Edge. Lời thoại trong đoạn phim dùng giọng đọc có sẵn của máy (nếu máy không có giọng tiếng Việt thì chỉ hiện phụ đề).
- Câu trả lời của Thực Thể khi bị thẩm vấn là câu viết sẵn theo luật, không phải AI sinh câu mới.
