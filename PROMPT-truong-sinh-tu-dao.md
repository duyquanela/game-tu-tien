# PROMPT: Game "Trường Sinh Tu Đạo"

Hãy viết một game tu tiên nhàn rỗi (idle) tên **"Trường Sinh Tu Đạo"**, là **một file HTML duy nhất** (HTML + CSS + JavaScript thuần, không dùng thư viện ngoài), giao diện **tiếng Việt**, chơi tốt trên cả điện thoại lẫn máy tính. Tiến độ lưu bằng `localStorage` (khóa `truong-sinh-tu-dao-v1`). Trạng thái giao diện (thu gọn ô, khóa sao lưu, mốc đọc tin riêng) lưu riêng ở khóa `truong-sinh-tu-dao-ui`.

Mọi tên nhân vật, bí tịch, thần thông đều là **sáng tác riêng**. Không dùng tên riêng, nhân vật hay chiêu thức của truyện hoặc game có sẵn. Tên cảnh giới chung của thể loại tu tiên thì dùng được.

---

## 1. Giao diện chính (Bố cục 2 tầng, gọn trong một màn hình)

- **Tiêu đề** "Trường Sinh Tu Đạo" (font có chân, màu vàng kim). Cùng hàng với tiêu đề, bên phải, là 3 huy hiệu ấn xếp ngang gọn (`flex-direction: row`, không xuống dòng): Thanh Minh Ấn, Huyền Hoàng Ấn, Hồng Mông Ấn (có thì sáng, chưa có thì mờ, có tooltip giải thích cơ duyên), và dòng "Cảnh giới không giới hạn".
- **Trên máy tính (rộng ≥ 901px, cao ≥ 600px) cả trang nằm gọn trong một màn hình, không kéo lên kéo xuống:** `body` cao `100vh` (có `100dvh` cho trình duyệt hỗ trợ), không cuộn. Tầng 1 chiếm phần chiều cao còn lại. Cột phải và danh sách tin nhắn tự cuộn bên trong khi không đủ chỗ. **Chống bị cắt:** mọi hộp thoại (Tàng Kinh Các, Động phủ, Hệ thống Đạo Lữ, Sao lưu…) có `max-height: 94vh; overflow: auto`, bảng debug có `max-height: calc(100vh - 20px); overflow-y: auto`, nên cửa sổ thấp vẫn cuộn được bên trong. Cửa sổ thấp hơn 600px hoặc hẹp hơn 901px thì bỏ chế độ một màn hình, trang cuộn bình thường.
- **Tầng 1 (2 cột, `grid-template-columns: minmax(0,1.35fr) minmax(320px,.9fr)`, cân chiều cao):**
  - **Cột trái: cụm "Nhân vật & Đạo lữ"** (`grid-template-columns: .72fr 1.28fr`, `align-items: stretch`):
    - **Khung tu luyện (bên trái cụm, hàng trên):** ảnh tu sĩ áo trắng ngồi thiền giữa dải ngân hà (`nhan-vat.jpg`), giãn theo chiều cao cụm. Có hào quang đổi màu theo cảnh giới, hạt linh khí bay vào người mỗi lần hấp thu. Không có icon avatar nhỏ ở góc. Góc dưới trái ghi Đạo hiệu và tên cảnh giới (ví dụ "Kết Đan Trung kỳ"), dưới đó là dòng "Nhân giới · Đại cảnh giới 3 · Trung kỳ". **Khi bị treo máy**, cả khung tối và xám lại, giữa khung hiện chữ "Treo máy" và đồng hồ "Mở lại sau HH:MM:SS (7:00 sáng)".
    - **Chế độ Tĩnh tâm:** nút tròn nhỏ hình hoa sen ở góc trên phải khung (nút Bí cảnh dịch sang trái để không đè). Bấm vào thì khung tu luyện phóng to cả màn hình; mọi phần khác (tiêu đề, đạo lữ, ô đăng nhập, cột phải, Truyền âm, chân trang) ẩn đi. Vẫn giữ ảnh tu sĩ, hào quang, hạt linh khí, sét thiên kiếp, chip trận pháp, nút Bí cảnh, lớp "Treo máy" và dòng tên/cảnh giới (mờ đi một chút). Toast và hộp thoại vẫn hiện lên trên. Thoát bằng cách bấm lại nút đó hoặc phím **Esc**. Trạng thái được nhớ giữa các lần mở game (lưu trong khóa UI). Game vẫn chạy bình thường, chỉ đổi cách hiển thị; hợp để treo máy trên màn hình phụ.
    - **Ô đăng nhập hằng ngày (bên trái cụm, ngay dưới khung tu luyện):** chữ nhỏ, canh giữa. Hiện trạng thái ngắn ("Chưa đăng nhập hôm nay. Ngày mới (7:00) sau …" / "Đã đăng nhập hôm nay (+0,1% linh khí). …" / "Hôm nay treo máy, không nhận quà. …"), tóm tắt quà và nút **Đăng nhập**. Nút ẩn khi đã đăng nhập hoặc đang treo máy; khi treo máy **không** nhắc "bấm Đăng nhập". Luật đầy đủ để ở tooltip của ô.
    - **Khung đạo lữ (bên phải cụm, chiếm cả 2 hàng, lưới 2 cột × 3 hàng):** **chỉ hiện khuôn mặt** (không tên, không danh hiệu, không badge quà, không thanh thiện cảm, không lời thoại, không nút Đổi tên). Rê chuột vào ảnh thì tooltip ghi tên, danh hiệu, thiện cảm, quà hôm nay. Có quà hôm nay thì góc ảnh có chấm hồng. **Bấm ảnh để hiện hoặc ẩn đạo lữ đó** (ảnh màu là đang hiện, ảnh xám là đang ẩn). Ô thứ 6 là nút **"Hệ thống Đạo Lữ (N/84) · xem đầy đủ"**. Thanh công cụ nhỏ phía trên chỉ giữ trạng thái và nút `Song tu`, cùng nút thu gọn.
  - **Cột phải (xếp gọn, tự cuộn bên trong nếu thiếu chỗ):**
    - Thanh linh khí (%, kèm số tuyệt đối), dòng "Mỗi lần hấp thu 0,01% · chu kỳ 10 giây · lần kế tiếp sau N giây", cảnh giới kế tiếp, nút **Đột phá**. **Không** có ô tích "Tự động đột phá tiểu cảnh giới": tiểu cảnh giới luôn tự đột phá.
    - Ô **"Chỉ số & bí tịch"** (gọn, 2 cột): tiêu đề, nút **Động phủ** và nút **Tàng Kinh Các** trên một hàng. Tu vi và Thể chất đứng cạnh nhau, mỗi bên có dòng "+N% đột phá đại cảnh giới" / "+N% độ thiên kiếp", **thanh tiến độ** mảnh và dòng "12/15 → +2%". Khi chạm mức tối đa của bậc, thanh đầy và ghi "Tối đa +N% · lên bậc mới mở thêm" (xem mục 4). Bên dưới là bí tịch đã học, thần thông đã lĩnh ngộ, **tàn trang bí tịch "N/?"** và tàn quyển đã ghép.
    - Ô **"Hôm nay"**: nút **Túi đan (số viên)**, nút **☸ Thiên Cơ Bàn** (kèm số lượt, xem mục 10d), dòng **Chuỗi đăng nhập** (7 chấm, chấm thứ 7 hình thoi là ngày quà lớn, kèm "Ngày k/7 · còn N ngày tới quà lớn") và dòng **Nhiệm vụ đạo lữ** (xem mục 5 và 7).
- **Tầng 2 (full-width ngay trên chân trang):**
  - **Ô Truyền âm** tách riêng thành một hàng ngang, gọn, có thể thu gọn. Gồm 2 tab `Phòng chung` và `Tin riêng`, khung cuộn tin, ô nhập tin, **nút/dải gợi ý sticker tu tiên** và nút Gửi (xem mục 12b).
- **Trên điện thoại và màn hình hẹp (`≤ 900px`):** xếp dọc theo thứ tự: Nhân vật → Đăng nhập → Đạo lữ (lưới 3 cột × 2 hàng) → Linh khí/Đột phá → Chỉ số → Hôm nay → Truyền âm. Trang cuộn bình thường.
- **Chân trang (gọn một dòng):**
  - Dòng "Rời đi bao lâu cũng vẫn được tính là bế quan."
  - Dòng trạng thái lưu.
  - Nút **Sao lưu** và nút **Tu lại từ đầu**.
- Các ô đạo lữ, "Chỉ số & bí tịch", Truyền âm và bảng debug có nút thu gọn ▾/▸, nhớ trạng thái.
- Có thông báo nổi (toast). **Không có nhật ký sự kiện** (đã bỏ theo yêu cầu, mọi sự kiện chỉ báo bằng toast).
- **Ưu tiên khi chật (chế độ một màn hình):** Tầng 1 luôn được giữ chiều cao, các phần phụ phải tự nhường chỗ:
  - Dải gợi ý sticker hiện ra thì khung tin nhắn Truyền âm tự thấp đi đúng bằng chiều cao dải (khoảng 30px, tối thiểu còn 34px), nên Tầng 1 không bị co khi đang gõ.
  - Bảng debug và toast là lớp nổi (`position: fixed`), không chiếm chỗ trong bố cục.
  - Muốn thêm chỗ cho Tầng 1 thì thu gọn ô Truyền âm bằng nút ▾. Chỉ khi vẫn thiếu chỗ thì cột phải mới tự cuộn bên trong.
- **Bảng debug ẩn:** bấm 5 lần nhanh vào tiêu đề để bật. Bảng có các nút:
  - 100% linh khí, Ép thất bại, Sang ngày mới, **Offline +25h** (lùi `lastSaveTs` 25 giờ và gọi đúng hàm tính bế quan/reset `7:00` để kiểm thử cả 2 nhánh: còn treo máy và qua 7:00 mở lại).
  - Nhảy tới Luyện Khí tầng 2, Trúc Cơ, Kết Đan, Hồng Mông.
  - Song tu lại, Thiện cảm 90%, bật/tắt từng ấn.

Màu chủ đạo: nền tím than sẫm, viền vàng kim nhạt, chữ sáng. Bo góc mềm. Đồng bộ 1 kiểu icon (`stroke`) và padding cho các nút phụ.

## 2. Cảnh giới (vô hạn)

| Giới | Đại cảnh giới |
|---|---|
| **Nhân giới** | Luyện Khí (**13 tầng**) → Trúc Cơ → Kết Đan → Nguyên Anh → Hóa Thần |
| **Linh giới** | Luyện Hư → Hợp Thể → Đại Thừa → Độ Kiếp |
| **Tiên giới** | Chân Tiên → Huyền Tiên → Kim Tiên → Thái Ất Ngọc Tiên → Đại La → Chuẩn Thánh → Thánh Nhân → Hỗn Nguyên → Đạo Tổ |
| **Sau Đạo Tổ** | "Hồng Mông cảnh thứ 1, 2, 3…", không có điểm dừng |

- Từ Trúc Cơ trở đi, mỗi đại cảnh giới có **4 kỳ: Sơ kỳ, Trung kỳ, Hậu kỳ, Viên mãn**.
- Chỉ số bậc `s`:
  - `s < 13`: Luyện Khí tầng `s+1`.
  - Còn lại: đại cảnh giới `m = floor((s-13)/4)+1`, kỳ `k = (s-13)%4`.
- Lượng linh khí cần cho bậc `s`: `30 × 1,55^s`.

## 3. Hấp thu linh khí và bế quan

- **Nhịp tick nền (cố định):** mỗi **10 giây** hấp thu đúng **0,01%** lượng linh khí của bậc hiện tại. Không có yếu tố nào làm nhanh hoặc đổi nhịp 10 giây này. Mỗi bậc mất khoảng 28 giờ nếu chỉ dựa vào tick nền.
- **Nguồn cộng thêm trực tiếp (tách khỏi nhịp tick nền):** quà đăng nhập, đan dược, bí tịch tụ linh, Tụ Linh Trận, quà đạo lữ, quà bí cảnh và thưởng bế quan của Huyền Hoàng Ấn.
- **Đột phá tiểu cảnh giới** (trong cùng đại cảnh giới) chắc chắn thành công và **luôn tự động**.
- **Bế quan offline:** thời gian tắt game hoặc ẩn tab được tính **không giới hạn**.
  - Tự lên các tiểu cảnh giới.
  - Gặp bình cảnh đại cảnh giới thì dừng, chờ người chơi tự đột phá.
  - **Quy tắc qua ngày có treo máy:** ngày game reset lúc `7:00` sáng theo giờ máy. Mọi khoảng thời gian nằm trong ngày bị treo máy (`failedGameDay`) đều **không** được tính hấp thu. Nếu người chơi offline vượt qua mốc `7:00` sáng của ngày kế tiếp, chỉ tính phần thời gian hợp lệ kể từ sau mốc `7:00` sáng gần nhất (của ngày hết treo) đến thời điểm quay lại (`now`).
  - Khi quay lại, game báo "Bế quan X ngày Y giờ: hấp thu N lần, lên …".

## 4. Đột phá đại cảnh giới

- Tỉ lệ thành công khi lên đại cảnh giới `m`:
  - Tỉ lệ cơ bản (m = 1…8): 85%, 70%, 60%, 50%, 45%, 40%, 35%, 30%.
  - Từ m = 9: `max(15%, 30% − 1%×(m−8))`.
- Cộng thêm vào tỉ lệ (tách biến rõ ràng):
  - `failBonus`: +5% mỗi lần đã thất bại trước đó (giữ vĩnh viễn tới khi đột phá thành công).
  - `incenseCount` (Phá chướng hương): +5% mỗi nén (tối đa 3 nén), **đốt hết về 0 sau mỗi lần thử** (dù thành hay bại).
  - **Phần cộng từ tu vi, tính theo bậc** (bậc `b` = đại cảnh giới hiện tại, Luyện Khí = 0, tính tối đa tới Đạo Tổ = 17; sau Đạo Tổ giữ như Đạo Tổ):
    - Mỗi +1% cần `round(10 × 1,15^b)` tu vi (Luyện Khí 10, Đại Thừa 27, Hồng Mông 108).
    - Tối đa `min(50%, 20% + 2% × b)` (Luyện Khí 20%, Đại Thừa 34%, từ Đạo Tổ 50%).
    - Tooltip ghi rõ "Bậc X: mỗi 1% cần N tu vi · tối đa +Y% (đủ ở Z tu vi)".
  - +1% mỗi Tàn Quyển Phá Cảnh.
  - Từ Độ Kiếp trở đi (thiên kiếp): cộng thêm phần từ thể chất (mỗi +1% cần `max(1, round(10 × 1,15^b / 2))` thể chất, cùng mức tối đa như tu vi) và +1% mỗi Tàn Quyển Độ Kiếp.
- Tỉ lệ tối đa là **95%**.
- Từ **Độ Kiếp** trở đi, mỗi lần đột phá đại cảnh giới có hiệu ứng sét đánh (thiên kiếp).
- **Thất bại:**
  - Nhân vật bị **"treo máy"** tới **7:00 sáng hôm sau**: không hấp thu, không đột phá, không đổi sách, không xây động phủ, không song tu.
  - **Phạt thêm theo giới (cảnh giới càng cao ngã càng đau, không bao giờ rơi khỏi đại cảnh giới đã đạt):**
    - Nhân giới (tới Hóa Thần): không phạt thêm.
    - Linh giới từ Luyện Hư tới Đại Thừa: mất 30% linh khí đang có ("bình cảnh lung lay").
    - Từ Độ Kiếp trở đi: lùi từ Viên mãn về Hậu kỳ, linh khí còn 50% ("cảnh giới lung lay"). **Thanh Minh Ấn** giữ vững cảnh giới 1 lần mỗi ngày.
    - **Nguyên khí hộ thể** (từ Nguyên Khí Đan, giữ tối đa 3 lần): mỗi lần thất bại tiêu 1 lần để miễn phạt theo giới (không mất 30%, không lùi kỳ). Thanh Minh Ấn được dùng trước, nên không phí lần hộ thể. Vẫn bị treo máy như thường. Nhân giới không có phạt nên không tiêu lần nào.
    - **Thứ tự che chắn khi thất bại (một dòng):** **Thanh Minh Ấn** (1 lần/ngày: miễn thu hồi `0,1%` đăng nhập; từ Độ Kiếp còn giữ vững kỳ) → **Nguyên khí hộ thể** (miễn phạt theo giới: không mất 30% ở Luyện Hư–Đại Thừa, không lùi kỳ/không còn 50% từ Độ Kiếp; Nhân giới không tiêu) → **Định Tâm Trận** (phần phạt nào còn lại thì chỉ chịu một nửa: mất 15%, hoặc lùi kỳ nhưng còn 75%). Cái trước đã che hết phạt thì cái sau giữ nguyên, không bị tiêu. Treo máy và các phần thu hồi khác vẫn áp dụng.
  - **Quy tắc thu hồi quà đăng nhập của ngày hôm đó (clamp mọi chỉ số về 0, tuyệt đối không âm):**
    - Thu lại `0,1%` linh khí đăng nhập (trừ khi đã dùng lượt miễn trừ 1 lần/ngày của **Thanh Minh Ấn**).
    - Thu lại đan dược đăng nhập (nếu Đan Phòng nhân đôi thì thu cả hai viên): lấy lại từ Túi đan nếu viên đó còn trong túi, đã dùng rồi thì trừ lại tác dụng, clamp về `0`.
    - Thu lại `1` tàn trang, ngày chuỗi đăng nhập, quà ngày 7 (nếu có) và quà đạo lữ của ngày đó (lưu log `dailyRewardSnapshot` để thu hồi chính xác 1 lần/ngày).
  - **Không** thu lại: song tu, nhiệm vụ đạo lữ, bí tịch đã đổi, thần thông, quà bí cảnh, đan đã luyện, và mọi thứ của **Thiên Cơ Bàn** (lệnh, phù, KN, bảo vật, tinh phách, phần thưởng đã quay; xem mục 10d).
- **Thành công:** lĩnh ngộ 1 thần thông (xem mục 9).

## 5. Ngày game và đăng nhập

- **Ngày game bắt đầu lúc 7:00 sáng** theo giờ máy người chơi (xác định bằng chuỗi ngày `YYYY-MM-DD` đã dịch lùi 7 giờ).
- Mỗi ngày mới hiện **hộp đăng nhập**. Người chơi phải tự bấm **Đăng nhập** (không tự nhận). Phần thưởng:
  - **+0,1% linh khí.**
  - **1 đan dược ngẫu nhiên, vào Túi đan** (không cộng ngay, xem mục 10b). Tỉ lệ: nhóm linh khí 30%, nhóm tu vi 30%, nhóm thể chất 25% (mỗi nhóm: 60% loại thường, 30% loại khá, 10% loại quý), Tẩy Tủy Đan 10%, **Nguyên Khí Đan 5%**.

    | Nhóm | Thường (60%) | Khá (30%) | Quý (10%) |
    |---|---|---|---|
    | Linh khí | Tụ Khí Đan +0,05% | Thiên Linh Quả +0,1% | Cửu Chuyển Kim Đan +0,2% |
    | Tu vi | Bồi Nguyên Đan +2 | Huyền Sâm Quả +1 | Ngộ Đạo Trà +4 |
    | Thể chất | Luyện Cốt Đan +2 | Long Huyết Quả +1 | Kim Cương Quả +4 |
    | (riêng) | Tẩy Tủy Đan: tu vi +1, thể chất +1 | | |
    | (riêng) | **Nguyên Khí Đan**: thể chất +2 và **+1 lần nguyên khí hộ thể** (ổn định căn cơ, xem mục 4) | | |

    Số trong bảng là **Nhất phẩm**. Xem phẩm đan ngay dưới đây.
  - **Phẩm đan (Nhất → Cửu phẩm):** mỗi viên rơi ra mang phẩm theo cảnh giới đã tới: `phẩm = 1 + round(min(m,17) × 8/17)`, 10% may mắn cao hơn 1 phẩm (tối đa Cửu). Tức là Luyện Khí Nhất phẩm, khoảng mỗi 2 đại cảnh giới lên 1 phẩm, từ Hỗn Nguyên là Cửu phẩm. Phẩm nhân sức đan:
    - Tu vi, thể chất: ×1, 2, 3, 4, 5, 6, 7, 9, 11 (Nhất → Cửu), gần với mức tu vi mà mỗi bậc đòi cho 1%.
    - Linh khí: ×(1 + 0,25 × (phẩm − 1)), tức ×1 tới ×3 (vốn đã tính theo % của bậc).
    - Lần nguyên khí hộ thể không đổi theo phẩm (luôn +1).
    - Tên hiện kèm phẩm, ví dụ "Kim Cương Quả · Lục phẩm (thể chất +24)".

  - **1 tàn trang bí tịch.**
  - **+1 Thiên cơ lệnh** (ngày thứ 7 của chuỗi +2) và +1 vào bộ đếm Thiên cơ phù (xem mục 10d).
  - Linh khí cộng thêm từ bí tịch tụ linh, Tụ Linh Trận và bảo vật.
- Ngày nào không bấm đăng nhập: chỉ nhận **0,01%**.
- **Chuỗi đăng nhập 7 ngày (hiện trong ô "Hôm nay"):** 7 chấm vàng, chấm thứ 7 hình thoi. Đăng nhập liền mỗi ngày. Bỏ một ngày thì tính lại từ đầu; ngày bị treo máy chỉ tạm dừng chuỗi. Cứ mỗi ngày thứ 7 (14, 21…) được **quà lớn**:
  - 1 bí tịch chưa có (của cảnh giới đã tới). Hết bí tịch thì +1 nén Phá chướng hương. Hương đã đủ 3 thì +0,15% linh khí.
  - **Thêm 1 viên đan quý** vào Túi đan (Cửu Chuyển Kim Đan, Ngộ Đạo Trà hoặc Kim Cương Quả), phẩm theo cảnh giới.
- **Tàn trang:**
  - Số trang cần để ghép được giấu, hiển thị dạng "N/?".
  - Luyện Khí, Trúc Cơ, Kết Đan: cần ngẫu nhiên 3–9 trang.
  - Từ Nguyên Anh, mỗi đại cảnh giới cộng thêm 3 vào số nhỏ nhất và 6 vào số lớn nhất, không giới hạn.
  - Đủ trang thì ghép thành **Tàn Quyển Phá Cảnh** (+1% đột phá đại cảnh giới) hoặc **Tàn Quyển Độ Kiếp** (+1% độ kiếp).

## 6. Ba ấn Prime (vĩnh viễn, nhận lặng lẽ, giữ cả khi Tu lại từ đầu)

| Ấn | Cách nhận (cơ duyên) | Hiệu quả |
|---|---|---|
| **Thanh Minh Ấn** | 0,5% mỗi lần bấm Đăng nhập, hoặc chuỗi đăng nhập đạt 14 ngày | Mỗi ngày miễn thu hồi `0,1%` đăng nhập 1 lần khi đột phá thất bại (các phần khác vẫn xử lý theo quy tắc thu hồi); từ Độ Kiếp, mỗi ngày giữ vững cảnh giới 1 lần khi thất bại |
| **Huyền Hoàng Ấn** | Đột phá đại cảnh giới thành công khi tỉ lệ ≤ 25%, hoặc có từ 3 đạo lữ | Mỗi lần bế quan từ 1 giờ trở lên được thêm `0,01%` linh khí; hào quang ánh kim |
| **Hồng Mông Ấn** | 0,2% mỗi lần bấm Đăng nhập, hoặc chuỗi đăng nhập đạt 30 ngày | Xem trước dung mạo đạo lữ kế tiếp; khung tối thượng cho thẻ đạo lữ |

## 7. Đạo lữ

- **Đạo lữ đầu tiên** xuất hiện khi vượt qua Luyện Khí tầng 1/13. Mỗi đại cảnh giới mở thêm 1 người.
- Khi gặp, hiện hộp chọn: **1 trong 84 bức chân dung**, đặt tên, rồi bấm "Kết làm đạo lữ". Bức đã có người dùng thì bị khóa; từ người thứ 85 trở đi dùng hình vẽ. Sau này có thể **Đổi tên** và đổi chân dung.
  - 1–10: `dao-lu-1.jpg` … `dao-lu-10.jpg`.
  - 11–30: cắt từ bảng `tam-thap.jpg` theo **lưới 6 cột × 5 hàng**.
  - 31–50: cắt từ bảng `dao-lu-mat.jpg` (1344×756, 20 khuôn mặt nhìn thẳng, **lưới 5 cột × 4 hàng**).
  - 51–54: `dao-lu-51.jpg` … `dao-lu-54.jpg` (540×960, mỗi bức một người; đã xóa dấu ✦ của công cụ tạo ảnh).
  - 55–84: cắt từ bảng `tien-co.jpg` (756×1344, 30 thẻ, **lưới 5 cột × 6 hàng**, đọc từ trái sang phải, trên xuống dưới; thẻ cột c hàng r nằm ở x = 15 + 146c, y = 19 + 219,1r, cỡ 139×210, mắt cách mép trên thẻ 73).
  - Mọi chân dung đặt sao cho **đường mắt ở y = 100, giữa mặt ở x = 100** trong khung 200×240, nên mọi kiểu cắt (ô lưới, thẻ lớn, nút chọn tròn) đều thấy mặt ở cùng chỗ. Trong lưới màn hình chính, ảnh 11–30 dùng cả dải tranh của thẻ và ảnh 55–84 dùng khung rộng (từ đầu tới ngực) để không vỡ hạt.
- Tên và danh hiệu mặc định theo chân dung:
  1. Hạ Vân Khê (Tiên tử thanh tao)
  2. Tô Thanh Dao (Kiếm tu lam bạc)
  3. Huyền Cơ Tử (Tinh hà tử kim)
  4. Mộc Thanh Y (Dược sư lục y)
  5. Viêm Linh Nhi (Hỏa tu hồng y)
  6. Hàn Tuyết Nương (Băng tu bạch phát)
  7. Cầm Mộng Dao (Cầm sư tử phấn)
  8. Lôi Diệu Quân (Lôi tu tử điện)
  9. Liên Hoa (Liên hoa hồng phấn)
  10. Liệp Cung (Liệp cung thanh lục)
  11. Bạch Vũ Cơ (Linh hồ hóa hình) · 12. Diệp Thu Hà (Trận sư thanh trúc) · 13. Thủy Vô Ưu (Thủy tu bích hải)
  14. Phượng Linh Nguyệt (Chu tước linh tu) · 15. Triệu Tinh Diệp (Khí tông bảo khí) · 16. Khương Nguyệt Thiền (Nguyệt cung tiên tử)
  17. Lưu Ly Tiên (Đan đạo tông sư) · 18. Hạc Linh Nương (Tiên hạc bạch y) · 19. Ngu Cẩm Sương (Độc y ngự cổ)
  20. Tịch Dao Cơ (Kiếm thánh phong hoa) · 21. Vân Diệu Tâm (Vân phong tiên tử) · 22. Mộc Lan Chân (Thần mộc thông linh)
  23. Minh Dạ Sương (Ám dạ tinh linh) · 24. Tử Nguyệt Cơ (Tử vân kiếm tiên) · 25. Kim Tuyền Đình (Kim linh thiên nhạc)
  26. Thanh Điệp Vũ (Tiên vũ phi thiên) · 27. Phong Tâm Tuyết (Phong tu thanh ảnh) · 28. Bảo Linh Nhi (Đa bảo linh tu)
  29. Nhạc Lam Y (Đàn hương tiên nữ) · 30. Thiên Ngọc Cơ (Ngọc dung kiếm phách)
  31. Sương Ngưng Hoa (Băng phách tiên cơ) · 32. Hồng Loan (Phượng quan hồng y) · 33. Bích Ngọc Dao (Ngọc trâm bích y)
  34. Lăng Kiếm Tâm (Kiếm các thủ tọa) · 35. Đào Yêu Yêu (Đào hoa tiên tử) · 36. Thư Mặc Nhiên (Thư viện học sĩ)
  37. Dạ U Lan (U lan ám hương) · 38. Châu Mạn Thanh (Minh châu tử y) · 39. Xích Diễm Cơ (Xích diễm vũ cơ)
  40. Thảo Nhi (Bách thảo linh đồng) · 41. Lam Khê Nguyệt (Lam khê thủy kính) · 42. Hoàng Kim Ngọc (Hoàng kim quý nữ)
  43. Nguyệt Hàn Y (Hàn nguyệt tinh tế) · 44. Tinh Lạc (Tinh tú chiêm sư) · 45. Thúy Vi (Thúy liễu khinh phong)
  46. A Lục (Sơn dã vu nữ) · 47. Tuyết Vô Ngân (Tuyết sơn ẩn tu) · 48. Liên Tâm (Tịnh liên thánh nữ)
  49. Tử Lôi Cơ (Tử lôi kiếm cơ) · 50. Mặc Bạch (Hắc bạch kỳ thủ)
  51. Vân Thanh Lạc (Vân sơn bích y) · 52. Mộ Thanh Liên (Liên kiếm tiên tử) · 53. Điệp Mộng Hàm (Phù điệp tinh dạ) · 54. Ngọc Tịnh Từ (Liên đài thiền tọa)
  55. Bạch Thanh Nghi (Bạch y ngọc quan) · 56. Liên Nhược Thủy (Thanh y bái liên) · 57. Tử Tiêu Âm (Tử y tiêu khách)
  58. Lam Tinh Ngưng (Lam quang chỉ pháp) · 59. Anh Đào Nguyệt (Anh hoa tiên tử) · 60. Hồng Liên Diễm (Xích y kim diễm)
  61. Kim Nhật Dao (Kim quang thần nữ) · 62. Tử Vân Yên (Tử khí lưu vân) · 63. Ngân Hà Cơ (Tinh dạ ngân quan)
  64. Bích Điệp Nhi (Bích điệp linh tu) · 65. Chu Phù Dung (Chu sa phù sư) · 66. Hoàng Phù Ngọc (Hoàng phù thiên sư)
  67. Lam Ngọc Tiêu (Ngọc tiêu thanh âm) · 68. Dạ Tinh Hồn (Tinh dạ huyền y) · 69. Lục Kim Điệp (Thanh y kim điệp)
  70. Trúc Hồng Ảnh (Trúc lâm phấn y) · 71. Thanh Trúc Tiêu (Trúc địch thanh y) · 72. Mai Tử Huyên (Tử y hoa ấn)
  73. Hồng Phù Tâm (Tháp phù chu y) · 74. Lam Điệp Vân (Lam điệp trúc ảnh) · 75. Tố Tâm Nhi (Tố y tịnh ấn)
  76. Tử Điệp Hà (Tử y kim điệp) · 77. Thủy Liên Quang (Bích liên linh quang) · 78. U Lam Hỏa (Tinh dạ lam diễm)
  79. Kim Châu Nghi (Minh châu tháp ảnh) · 80. Bạch Điệp Sương (Bạch y điệp ảnh) · 81. Trúc Thanh Âm (Thanh trúc ẩn sĩ)
  82. Băng Lam Tâm (Băng lam ấn quyết) · 83. San Hô Nguyệt (Kim quang hồng y) · 84. Phấn Vân Tịch (Phấn y vân tịch)
- Save cũ còn tên mặc định cũ của 6–8 (Bạch Tuyết Ngưng, Liễu Như Yên, Lôi Tử Yên) thì tự đổi sang tên mới; tên người chơi tự đặt thì giữ nguyên.
- **Hệ thống Đạo Lữ (N/84):** mở khi bấm ô thứ 6 của lưới đạo lữ ở màn hình chính. Đầu bảng ghi "Đã kết duyên N/84". Bảng có 5 phần (đạo lữ đã kết duyên, rồi 4 nhóm chân dung):
  - **Đạo lữ đã kết duyên:** thẻ đầy đủ, gọn: chân dung lớn, tên, danh hiệu, quà hôm nay, **thanh thiện cảm**, nút **✉ Tin nhắn** (lời nhắn gập lại, bấm mới mở, bấm lại "✉ Thu lại"; chỉ có khi thiện cảm 100%) và nút **Đổi tên / Đổi chân dung**. Bấm chân dung để hiện/ẩn. **Không** hiện số ngày đồng hành (vẫn đếm ngầm).
  - **Tam Thập Đại Đạo Lữ** (1–30), **Nhị Thập Tân Đạo Lữ** (31–50), **Tứ Cảnh Tiên Duyên** (51–54) và **Tam Thập Tiên Cơ** (55–84): người đã kết duyên hiện màu, tên và danh hiệu; người đạt thiện cảm 100% có viền sáng vàng; người chưa gặp là bóng mờ xám, ghi "Chưa kết duyên". Mỗi thẻ hiện một dải ảnh ngang quanh mắt (tỉ lệ 177:82).
- Liên Hoa và Liệp Cung **có sẵn thiện cảm 100% khi mới gặp** và trái tim ♥. Đổi tên hay đổi chân dung không đặt lại thiện cảm.
- **Quản lý hiển thị (1 nguồn sự thật):**
  - Tối đa **5 người đang hiện** (ảnh màu = hiện, ảnh xám = ẩn, không ghi chữ). Chỉ người đang hiện mới tặng quà, cùng song tu và giao nhiệm vụ.
  - Trên màn hình chính, lưới `2 × 3` **chỉ render khuôn mặt** (5 ô đạo lữ + ô Hệ thống Đạo Lữ).
  - **Chọn 5 người cho lưới (khi có hơn 5 đạo lữ):** người đang hiện **luôn có ô**; ô còn thừa lấy người đang ẩn theo thứ tự gặp. Người vừa bị bấm ẩn **giữ nguyên ô** (chuyển ảnh xám) để bấm lại là hiện ngay; ô đó chỉ nhường cho người khác khi có người mới được bật hiện (từ "Xem tất cả" hoặc Hệ thống Đạo Lữ). Các ô xếp theo thứ tự gặp.
  - Ảnh 11–30 trong lưới dùng **cả dải tranh của thẻ** trên `tam-thap.jpg` (như mục Tam Thập), không phóng to mặt nhỏ, để ảnh không bị vỡ hạt.
  - Dòng cuối khung: "Đạo lữ thứ N xuất hiện khi …"; nếu đã tới cảnh giới mà chưa kết duyên thì ghi "Đạo lữ thứ N đang chờ kết duyên".
- **Đổi tên:** để trống ô tên rồi bấm Lưu thì giữ tên cũ (không bị đổi sang tên khác). Khi kết duyên mới mà để trống thì dùng tên mặc định của chân dung đã chọn. Hộp "Đạo lữ xuất hiện" luôn mở từ trên cùng (thấy tiêu đề và ảnh lớn).
- **Quà mỗi lần đăng nhập** (mỗi người đang hiện tặng 1 món):
  - 45%: Linh quả +0,05% linh khí.
  - 30%: Phá chướng hương (+5% lần đột phá đại cảnh giới kế tiếp, giữ tối đa 3 nén; đủ 3 thì đổi sang Linh quả).
  - 25%: một lời nhắn.
- **Song tu:** mỗi ngày 1 lần, với những người đang hiện.
  - Mỗi người +10% thiện cảm.
  - Người đã đạt 100% thì mỗi lần song tu cho +1 tu vi và +1 thể chất.
  - Linh khí chỉ cộng khi có từ 2 người hiện trở lên: +0,01% mỗi người.
  - **Khóa khi đang treo máy**, có dòng giải thích. Không bao giờ bị thu lại.
- **Nhiệm vụ đạo lữ mỗi ngày (hiện trong ô "Hôm nay"):** mỗi lần đăng nhập, một đạo lữ đang hiện nhờ một việc nhỏ, ghi theo giọng nàng:
  - "Hôm nay song tu cùng ta nhé." (song tu khi nàng đang hiện)
  - "Ở lại tu luyện bên ta 15 phút." (mở game, tab đang xem, không treo máy; hiện "N/15 phút")
  - "Dùng một viên đan dược trong Túi đan."
  - "Luyện một lò đan ở Động phủ." (chỉ giao khi túi có đủ 3 viên cùng loại luyện được)
  - "Vào Tàng Kinh Các, mở xem một cuốn bí tịch cùng ta." (chỉ tính khi **bấm xem 1 cuốn bí tịch** trong Tàng Kinh Các; mở rồi đóng ngay thì không tính)
  - Làm xong tự hoàn thành, có dấu ✓: **thiện cảm +20%**. Đạo lữ đã 100% thì cho tu vi +2, thể chất +2. Không bị thu lại khi đột phá thất bại.
  - Chưa đăng nhập thì ghi "Đăng nhập để nhận nhiệm vụ hôm nay."
- **Lời nhắn hằng ngày:** chỉ có khi thiện cảm 100%, gập sau nút ✉ Tin nhắn. Mỗi đạo lữ có 4 câu (11–84: 3 câu) hợp tính cách, mỗi sáng 7:00 đổi một câu, các đạo lữ đổi lệch nhau.

## 8. Tàng Kinh Các: mục Bí tịch (58 cuốn)

- Có màu = đã học, xám = chưa học, "Mở ở …" = chưa tới cảnh giới. Bấm vào cuốn nào thì hiện mô tả, tác dụng, cách nhận.
- **Bộ lọc nhanh** (hàng nút nhỏ ngay trên lưới, kèm số lượng): **Tất cả** · **Chưa học** (chưa học và đã tới cảnh giới) · **Đổi được** (chưa học, đã tới cảnh giới, đủ 50% linh khí, không bị treo máy). Mục Thần thông có bộ lọc riêng: **Tất cả** · **Đã lĩnh ngộ** · **Chờ cơ duyên** (đã tới cảnh giới nhưng chưa có). Mỗi tab nhớ bộ lọc riêng trong lúc chơi. Nếu cuốn đang mở bị lọc mất thì tự mở cuốn đầu tiên còn hiện; lọc ra rỗng thì ghi một dòng giải thích (ví dụ "Chưa đủ linh khí để đổi bí tịch nào"). Bộ lọc chỉ ẩn ô, không đổi luật nhận.
- **Cách nhận:**
  - Quà lớn ngày 7 của chuỗi đăng nhập.
  - Bí cảnh (hiếm).
  - **Đổi bằng 50% linh khí** của bậc hiện tại (chỉ khi đã tới cảnh giới của sách và không bị treo máy).
- **Danh sách** (cảnh giới mở · tác dụng):
  - **Luyện Khí:** Thanh Tâm Quyết (tv+5), Kim Cương Quyết (tc+5), Tử Hà Thần Công (tv+10), Cửu Chuyển Luyện Thể (tc+10), Thái Ất Huyền Kinh (tv+8, tc+4), Tụ Linh Tâm Pháp (+0,02% linh khí mỗi lần đăng nhập), Vạn Xuân Dưỡng Nguyên Công (tv+2, tc+4), Dẫn Khí Nhập Thể Pháp (tv+3), Thiết Bì Công (tc+3)
  - **Trúc Cơ:** Trúc Cơ Bảo Điển (tv+6), Thanh Phong Kiếm Quyết (tv+5), Hỗn Nguyên Trúc Cơ Thiên (tc+5)
  - **Kết Đan:** Kim Đan Chân Quyết (tc+6), Ngũ Hành Luân Chuyển Kinh (tv+6, tc+3), Đan Tâm Kinh (tv+7)
  - **Nguyên Anh:** Nguyên Anh Hộ Thể Kinh (tv+8, tc+4), Thiên Diễn Thần Thức Quyết (tv+9), Anh Hồn Ngưng Luyện Pháp (tv+7, tc+3)
  - **Hóa Thần:** Hóa Thần Chân Giải (tv+12), Huyết Ma Thánh Thể Công (tc+10), Thần Du Thái Hư Kinh (tv+10)
  - **Luyện Hư:** Luyện Hư Cốt Pháp (tc+12), Lôi Âm Thập Nhị Biến (tv+6, tc+6), Hư Không Tàng Thân Quyết (tv+4, tc+9)
  - **Hợp Thể:** Hợp Thể Đạo Điển (tv+10, tc+6), Trấn Ngục Huyền Sát Công (tc+12), Vạn Tượng Quy Nguyên Điển (tv+12, tc+4)
  - **Đại Thừa:** Đại Thừa Tâm Kinh (tv+15), Vạn Kiếm Trận Đồ (tv+12), Đại Thừa Kim Thân Quyết (tc+14)
  - **Độ Kiếp:** Độ Kiếp Lôi Thể (tc+15), Lưu Quang Độn Pháp (tv+5, tc+10), Cửu Kiếp Bất Diệt Thể (tc+16)
  - **Chân Tiên:** Bách Luyện Phân Thân Thuật (tv+10, tc+8), Chân Tiên Ngọc Điệp (tv+14, tc+6, +0,01%/đăng nhập)
  - **Huyền Tiên:** Phá Huyễn Linh Đồng (tv+14), Huyền Tiên Đạo Kinh (tv+16, +0,01%)
  - **Kim Tiên:** Kim Tiên Bất Hoại Thân (tv+6, tc+16, +0,01%), Kim Quang Hộ Đạo Quyết (tv+12, tc+6)
  - **Thái Ất Ngọc Tiên:** Thái Ất Ngọc Thanh Kinh (tv+18, +0,01%), Ngọc Hư Luyện Cốt Thiên (tc+16)
  - **Đại La:** Đại La Chu Thiên Đồ (tv+16, tc+8, +0,01%), Đại La Vô Lượng Kiếm Kinh (tv+18)
  - **Chuẩn Thánh:** Chuẩn Thánh Đạo Tâm Ký (tv+20, +0,01%), Bán Thánh Luyện Thân Lục (tv+8, tc+16)
  - **Thánh Nhân:** Thánh Nhân Vô Cấu Thể (tc+20, +0,01%), Thánh Đạo Minh Tâm Kinh (tv+22)
  - **Hỗn Nguyên:** Hỗn Nguyên Nhất Khí Kinh (tv+18, tc+10, +0,01%), Hỗn Độn Khai Thiên Quyết (tv+12, tc+14)
  - **Đạo Tổ:** Đạo Tổ Thiên Thư (tv+25, tc+10, +0,02%)
  - **Hồng Mông** (cảnh càng về sau càng thưa, để giai đoạn vô hạn vẫn có sách để tìm):
    - Cảnh thứ 1: Hồng Mông Sơ Khai Lục (tv+26, tc+10, +0,01%)
    - Cảnh thứ 2: Tử Khí Đông Lai Kinh (tv+28)
    - Cảnh thứ 4: Vô Cực Thánh Thể (tc+30)
    - Cảnh thứ 6: Thái Sơ Đạo Chương (tv+24, tc+14, +0,01%)
    - Cảnh thứ 9: Chư Thiên Vạn Giới Đồ (tv+32)
    - Cảnh thứ 12: Bất Hủ Đạo Cốt Kinh (tc+34)
    - Cảnh thứ 16: Vĩnh Hằng Đạo Tâm Quyết (tv+30, tc+16, +0,01%)
    - Cảnh thứ 21: Nguyên Thủy Chân Kinh (tv+40, tc+20, +0,02%)
- Mỗi cuốn có một câu mô tả ngắn theo tên.

## 9. Tàng Kinh Các: mục Thần thông (55 thần thông)

- **Chỉ nhận theo cơ duyên:** mỗi lần đột phá đại cảnh giới thành công, lĩnh ngộ ngẫu nhiên 1 thần thông chưa có, trong số những thần thông mà cảnh giới đã cho phép. Không đổi được bằng linh khí.
- **Tác dụng:** tu vi hoặc thể chất `+ (1 + floor(m/4))`.
- **Danh sách theo cảnh giới** (đủ 55: 3 + 4 + 5 + 4 + 5 + 4 + 3 + 3 + 3 + 4 + 3 + 3 + 2 + 3 + 3 + 2 + 1). Không có nhóm Hồng Mông: mỗi lần đột phá chỉ nhận 1 thần thông, nên tới Đạo Tổ mới có khoảng 17/55. Phần còn lại tiếp tục rơi ở các cảnh Hồng Mông (khoảng 38 cảnh nữa mới đủ). Khi đã đủ 55 thì đột phá thành công không còn thần thông mới.
  - **Trúc Cơ:** Dẫn Lực Thuật, Hỏa Cầu Thuật, Độn Thổ Thuật
  - **Kết Đan:** U Tuyền Khai Khiếu Quyết, Hấp Linh Thuật, Luyện Hồn Thuật, Kích Linh Thuật
  - **Nguyên Anh:** Hoang Thần Luyện Thể Quyết, Lôi Tâm Thuật, Súc Địa Thành Thốn, Hô Phong, Hoán Vũ
  - **Hóa Thần:** Vô Sinh Chỉ, Nhập Ma Chỉ, Quang Mạc Thuẫn, Định Thân Thuật
  - **Luyện Hư:** Cửu U Chỉ, Đại Na Di, Tát Đậu Thành Binh, Địa Liệt, Sơn Băng
  - **Hợp Thể:** Thiên Nhãn Khai, Âm Hồn Dẫn Lộ, Phiên Thiên Ấn, Thần Tốc Quyết
  - **Đại Thừa:** Tinh Hà Lưu Chuyển, Vô Cương Ấn, Ngưng Thần Tụ Hình
  - **Độ Kiếp:** Phệ Linh Đoạt Thể Đại Pháp, Vạn Pháp Quy Nhất, Nguyệt Hạ Tình Ti
  - **Chân Tiên:** Thất Chuyển Hóa Tiên Quyết, Hộ Tiên Linh Vệ, Bích Mộc Tiên Trận
  - **Huyền Tiên:** Huyết Chiến Tiên Quyết, Chu Tước Phần Thiên Biến, Chuyển Linh Ấn, Niệm Khởi Lôi Minh
  - **Kim Tiên:** Đoạn Tinh Quyết, Âm Dương Sinh Diệt Ấn, Hư Thực Đạo
  - **Thái Ất Ngọc Tiên:** Đạo Hóa U Tuyền, Duyên Nghiệp Ấn, Thất Sắc Đạo Kích
  - **Đại La:** Cổ Đạo Chuyển Mệnh Thuật, Bất Diệt Đạo Chỉ
  - **Chuẩn Thánh:** Liệt Giới Hỏa Tán, Hồn Biến Đạo, Huyễn Mộng Đạo
  - **Thánh Nhân:** Vô Thượng Cổ Đạo, Nguyệt Lưu Quang, Vĩnh Dạ
  - **Hỗn Nguyên:** Thủy Tổ Nhất Chỉ, Cửu Cực Tiên Đạo
  - **Đạo Tổ:** Nhất Bộ Đăng Thiên
- Mỗi thần thông có một câu mô tả ngắn theo công dụng.

## 10. Động phủ

- Ba công trình, mỗi cái tối đa **9 cấp**.
- **Giá nâng cấp:** `(20% + 10% × cấp hiện có)` linh khí của bậc hiện tại, tức 20%, 30%, … tới 100%.
- Không xây được khi đang treo máy.

| Công trình | Mỗi cấp |
|---|---|
| **Tụ Linh Trận** | +0,01% linh khí mỗi lần đăng nhập |
| **Đan Phòng** | +3% cơ hội đan dược đăng nhập được nhân đôi (đột phá thất bại thì thu lại cả hai viên theo quy tắc mục 4); +5% cơ hội luyện đan ra 2 viên |
| **Linh Điền** | Ngay lúc nâng cấp: tu vi +2, thể chất +2 |

## 10b. Túi đan và Luyện đan (trong Động phủ)

- Mở bằng nút **Túi đan** trong ô "Hôm nay" (mở Động phủ, cuộn tới mục "Luyện đan · Túi đan").
- Đan dược đăng nhập và đan quý ngày 7 **vào Túi đan**, dùng lúc nào cũng được. Túi lưu theo **loại + phẩm** (ví dụ "Bồi Nguyên Đan · Tam phẩm ×2"); xếp theo dòng linh khí, tu vi, thể chất, rồi Tẩy Tủy, Nguyên Khí, phẩm cao lên trước. Mỗi dòng: tên · phẩm ×số viên, tác dụng, loại luyện ra, nút **Dùng**, **Dùng hết**, **Luyện 3→1**.
- Túi đan cũ (trước khi có phẩm) tự chuyển thành Nhất phẩm, không mất viên nào.
- Đan linh khí không dùng được khi thanh linh khí đã đầy hoặc đang treo máy (để khỏi phí). "Dùng hết" dừng lại khi thanh đầy.
- **Luyện đan:** 3 viên **cùng loại, cùng phẩm** thành 1 viên **loại trên trong cùng dòng, giữ nguyên phẩm** (mạnh gấp đôi). Luyện không nâng phẩm, vì phẩm chỉ tăng khoảng ×1,35 mỗi bậc nên nâng phẩm bằng luyện sẽ luôn lỗ; phẩm chỉ tăng bằng cách lên cảnh giới. **3 Tẩy Tủy Đan thành 1 Nguyên Khí Đan** cùng phẩm. **Mỗi lò** có `50% + 5% × cấp Đan Phòng hiện có` (tối đa 95%) ra 2 viên. Cấp Đan Phòng cộng cho **mọi lò**, kể cả lò đầu tiên; mỗi lò tung xúc xắc riêng. "Không lỗ" là **kỳ vọng dài hạn**: 3 viên giá trị 3 phần đổi lấy 1 viên giá trị 2 phần, 50% thành 2 viên, nên trung bình được 3 phần (bằng hòa) ở Đan Phòng cấp 0 và tới khoảng 3,9 phần ở cấp 9. Từng lò vẫn có thể xui (chỉ ra 1 viên, hụt 1/3), dòng giải thích trong game ghi rõ điều này.
  - Linh khí: Tụ Khí Đan → Thiên Linh Quả → Cửu Chuyển Kim Đan.
  - Tu vi: Huyền Sâm Quả → Bồi Nguyên Đan → Ngộ Đạo Trà.
  - Thể chất: Long Huyết Quả → Luyện Cốt Đan → Kim Cương Quả.
  - Đan quý và Tẩy Tủy Đan không luyện tiếp được.
- Túi trống thì ghi "Túi đan trống. Mỗi lần đăng nhập nhận 1 viên đan dược vào đây."

## 10c. Trận pháp (trong Động phủ, mục ngay trên Luyện đan)

- **Trận pháp chỉ hiện khi có sự kiện, không phải lúc nào cũng có.** Mỗi trận gắn với một sự kiện. Chỉ khi sự kiện đang xảy ra, trận đó mới hiện trong mục Trận pháp để học trận đồ hoặc bày. Ngoài lúc đó, mục chỉ ghi "Hiện chưa có sự kiện nào để bày trận" (cùng các trận đang bày). Trận đã bày thì vẫn đứng tới khi hết hiệu lực, dù sự kiện đã qua.

  | Sự kiện | Khi nào | Trận hiện ra |
  |---|---|---|
  | Bình cảnh xuất hiện | Đủ 100% linh khí trước một đại cảnh giới | Phá Chướng Trận, Định Tâm Trận, Chu Thiên Tinh Đấu Trận |
  | Thiên kiếp đang tụ | Như trên, và đại cảnh giới sắp vào là Độ Kiếp hoặc cao hơn (thiên kiếp đầu tiên là lúc Đại Thừa Viên mãn đột phá lên Độ Kiếp) | Hộ Kiếp Đại Trận |
  | Thiên tượng "Uyên ương giao hội" | Ngẫu nhiên (xem dưới) | Uyên Ương Trận |
  | Thiên tượng "Địa hỏa phun trào" | Ngẫu nhiên | Địa Hỏa Đan Trận |
  | Thiên tượng "Bảo quang xung thiên" | Ngẫu nhiên | Tụ Bảo Trận |
  | Thiên tượng "Linh mạch chấn động" | Ngẫu nhiên | Tầm Bảo Trận |

- **Thời điểm sự kiện: hai loại.**
  - **Cố định cho trận đột phá** (bình cảnh, thiên kiếp): luôn có khi đủ điều kiện, vì đột phá đại cảnh giới quan trọng, không để may rủi quyết định.
  - **Lúc có lúc không cho trận phụ (thiên tượng):**
    - Tối đa **1 thiên tượng mỗi ngày game**.
    - **Chỉ xuất hiện lúc đang mở game** (tab đang xem, không treo máy), trung bình khoảng 1,5 giờ chơi gặp một lần.
    - Kéo dài **1 giờ thời gian chơi**. Ẩn tab, tắt game hay treo máy thì đồng hồ dừng, mở lại chạy tiếp.
    - Chỉ chọn trong các trận đã tới cảnh giới. Ở Luyện Khí và Trúc Cơ chưa có trận phụ nào nên chưa có thiên tượng.
    - Khi xuất hiện, game báo bằng toast "Thiên tượng xuất hiện: … · trong 1 giờ có thể bày …". Hết giờ báo "Thiên tượng đã tan".
    - 1 giờ chỉ là khoảng thời gian **được phép bày**; trận vẫn chỉ dùng một lần như bảng dưới, nên thời gian dài hay ngắn quyết định dễ bắt hay dễ lỡ, không làm mạnh hơn.
    - Bảng debug có nút **Thiên tượng** để gọi ngay một thiên tượng khi kiểm thử.

- Khi có sự kiện, ô **"Hôm nay"** hiện thêm dòng **Trận pháp**, ví dụ "Bình cảnh xuất hiện: Phá Chướng Trận, Định Tâm Trận (chưa có trận đồ)", kèm nút **Bày trận** mở thẳng tới mục Trận pháp. Hết sự kiện thì dòng này ẩn đi. Đang treo máy thì không có sự kiện nào.
- **Trận đồ:** học một lần, giữ mãi (làm lại khi Tu lại từ đầu). Có 2 cách: đổi bằng **40% linh khí** của bậc hiện tại khi đã tới cảnh giới của trận **và đang có sự kiện của trận đó**, hoặc nhặt trong bí cảnh (3%).
- **Bày trận:** mỗi lần tốn **10% linh khí**. Chi phí này chính là giới hạn chống đổi trận liên tục, **không có cooldown**. Thu trận thì không hoàn lại.
- **Trận nhãn** (số trận bày cùng lúc): Nhân giới 1, Linh giới 2, Tiên giới 3.
- Không bày, không học khi đang treo máy. **Không trận nào làm nhanh nhịp hấp thu 10 giây.**
- Trận đang bày hiện thành chip nhỏ "☷ Tên trận" ở góc trên trái khung tu luyện (tooltip ghi tác dụng và thời hạn còn lại). Hai trận có bộ đếm thì ghi luôn phần còn lại trên chip, để không nhầm với các trận tan theo sự kiện:
  - Tầm Bảo Trận: giờ chơi còn lại, ví dụ "☷ Tầm Bảo Trận · 2g29". Bộ đếm **dừng khi ẩn tab, tắt game hoặc treo máy**, nên con số trên chip đứng yên lúc đó.
  - Địa Hỏa Đan Trận: số lò còn lại, ví dụ "☷ Địa Hỏa Đan Trận · 2 lò".
  - Các trận khác chỉ ghi tên (tan theo sự kiện, tooltip ghi "tan sau …").
- **Tránh trận tính giờ cho đột phá**, vì game treo máy, người chơi hay vắng mặt. Mỗi trận tan theo đúng sự kiện của nó:

| Trận | Mở từ | Tác dụng | Hết hiệu lực |
|---|---|---|---|
| Phá Chướng Trận | Trúc Cơ | +3% đột phá đại cảnh giới | Tan sau 1 lần đột phá đại cảnh giới (thành hay bại) |
| Uyên Ương Trận | Kết Đan | Song tu: mỗi đạo lữ thêm +5% thiện cảm | Tan sau lần song tu kế tiếp |
| Địa Hỏa Đan Trận | Nguyên Anh | Luyện đan: thêm +10% cơ hội ra 2 viên | Dùng được 3 lò |
| Tầm Bảo Trận | Hóa Thần | Bí cảnh hiện nhanh gấp đôi, tối đa 4 lần/ngày | 3 giờ, chỉ tính lúc đang mở game (tab đang xem, không treo máy) |
| Định Tâm Trận | Luyện Hư | Đột phá thất bại chỉ chịu nửa phần phạt theo giới (mất 15% thay vì 30%; từ Độ Kiếp vẫn lùi kỳ nhưng còn 75% linh khí) | Giữ tới lần thất bại kế tiếp **có bị phạt** (dùng sau Thanh Minh Ấn và nguyên khí hộ thể) |
| Hộ Kiếp Đại Trận | Đại Thừa (để kịp bày cho thiên kiếp đầu tiên lên Độ Kiếp) | +5% độ thiên kiếp | Tan sau 1 lần đột phá đại cảnh giới |
| Tụ Bảo Trận | Chân Tiên | Đan đăng nhập 15% rơi cao hơn 1 phẩm (thay vì 10%) | Tan sau lần đăng nhập kế tiếp |
| Chu Thiên Tinh Đấu Trận | Đại La | +3% đột phá đại cảnh giới và +3% độ thiên kiếp | Tan sau 1 lần đột phá đại cảnh giới |

- Uyên Ương Trận và Tụ Bảo Trận tan theo **sự kiện** (lần song tu / đăng nhập kế tiếp) chứ không theo mốc 7:00, nên bày lúc nào trong ngày cũng không phí.
- Tụ Linh Trận vẫn là công trình của Động phủ (mục 10), không thuộc hệ thống này.

## 10d. Thiên Cơ Bàn (vòng quay đăng nhập, biết tăng cấp)

- **Nguyên tắc gốc:** lượt quay **chỉ có được bằng cách bấm Đăng nhập**. Không có nguồn nào khác: không bí cảnh, không nhiệm vụ, không trận pháp, không đạo lữ, không nút debug. Lên cấp, đổi tinh phách hay trúng thưởng cũng **không bao giờ** cho thêm lượt hoặc phù.
- **Mở ở đâu:** nút nhỏ **"☸ Thiên Cơ Bàn"** trong ô "Hôm nay", kèm số lượt đang có (ví dụ "☸ Thiên Cơ Bàn · 2"), phát sáng nhẹ khi còn lượt. Bấm vào mở bảng riêng (như Tàng Kinh Các); màn hình chính không thêm gì khác.
- **Đang treo máy:** bảng vẫn mở để xem, nhưng hai nút quay bị khóa và ghi "Đạo tâm chấn động, chưa thể xem thiên cơ". Lượt và phù vẫn giữ.

### Lượt quay

| | **Quay x1** | **Quay hiếm x10** |
|---|---|---|
| Tốn | 1 **Thiên cơ lệnh** | 1 **Thiên cơ phù** |
| Có từ | Mỗi lần bấm Đăng nhập +1; ngày thứ 7 (14, 21…) của chuỗi đăng nhập +2 | Mỗi **10 lần bấm Đăng nhập** (không cần liên tiếp) +1 |
| Giữ tối đa | 3 | 3 |
| Bảng thưởng | Bảng thường | Bảng hiếm |
| Bảo đảm | Bảo hiểm 30 lần | Mỗi lần x10 chắc chắn có ít nhất 1 bảo vật, và là **bảo vật chưa có** (nếu còn) |
| Kinh nghiệm | +20 KN | +250 KN |

- Ngày không bấm Đăng nhập (kể cả ngày treo máy) thì không có lệnh, bộ đếm phù cũng không tăng.
- Lệnh và phù không mất khi qua ngày. Đang giữ 3/3 mà đăng nhập thì phần vượt không được cộng; hộp đăng nhập phải báo trước "Thiên cơ lệnh đã đầy 3/3, hãy quay bớt để không phí" (tương tự với phù).
- Hộp đăng nhập ghi thêm dòng thưởng "+1 Thiên cơ lệnh" và bộ đếm "Thiên cơ phù 7/10".
- **Đột phá thất bại không thu lại gì của Thiên Cơ Bàn:** không thu lệnh, phù, KN, bảo vật, tinh phách, hay phần thưởng đã quay (kể cả đan quay ra đang nằm trong Túi đan). `dailyRewardSnapshot` không ghi các thứ này.

### Cấp (12 cấp, 6 bậc)

- Thanh kinh nghiệm trong bảng: "Cấp 3 · Bạc I · 128/200 KN (64%)". **Chỉ lên cấp khi đầy 100%**, phần dư chuyển sang cấp sau; một lần x10 có thể lên liền nhiều cấp (hiện lần lượt từng cấp).
- **Không bao giờ tụt cấp:** không trừ KN, không giảm bậc, bỏ chơi bao lâu cũng giữ nguyên.

  | Cấp | Bậc | KN lên cấp kế | Mở bộ bảo vật |
  |---|---|---|---|
  | 1 | Đồng I | 100 | (chưa có) |
  | 2 | Đồng II | 150 | Thanh Phong |
  | 3 | Bạc I | 200 | Bích Thủy |
  | 4 | Bạc II | 260 | Thanh Mộc |
  | 5 | Vàng I | 330 | Xích Hỏa |
  | 6 | Vàng II | 410 | Hổ Phách |
  | 7 | Ngọc I | 500 | Bích Ngọc |
  | 8 | Ngọc II | 600 | Tinh Quang |
  | 9 | Tinh Tú I | 720 | Nguyệt Hoa |
  | 10 | Tinh Tú II | 850 | Lưu Tinh |
  | 11 | Thiên Hà I | 1000 | Thiên Hà |
  | 12 | Thiên Hà II | Tối đa | Tinh Vân |

- **Diện mạo theo bậc:** Đồng nâu đồng ấm; Bạc bạc lạnh có vạch khắc; Vàng có hạt đèn chạy quanh viền; Ngọc xanh ngọc bích trong; Tinh Tú xanh tím đêm, nền ô lấm tấm sao; Thiên Hà tím hồng chuyển sắc như tinh vân. Cấp II của mỗi bậc thêm một vòng viền sáng thứ hai.
- **Lên cấp:** hộp "Thiên Cơ Bàn lên Bạc I!", bàn đổi diện mạo, rồi lộ diện **bộ 3 bảo vật hoàn toàn mới** của cấp đó (3 thẻ lật lần lượt, bay vào ổ của bộ trên viền bàn).

### Bảng thưởng

- Bàn chia **8 ô**, kim chỉ trên đỉnh. **Viền bàn có 11 ổ**, mỗi ổ là một bộ bảo vật: chưa mở thì tối và có ổ khóa; đã mở thì hiện biểu tượng món đầu bộ, kèm 3 vạch sáng theo số món đã có; đủ 3/3 thì ổ có quầng sáng.
- **Đan quay ra** dùng đúng phẩm của đan đăng nhập (`phẩm = 1 + round(min(m,17) × 8/17)`, 10% may mắn cao hơn 1 phẩm), vào **Túi đan**. Đan thường/khá chọn nhóm linh khí, tu vi, thể chất mỗi nhóm 1/3; đan quý là Cửu Chuyển Kim Đan, Ngộ Đạo Trà hoặc Kim Cương Quả.
- **Linh khí quay ra** tính theo % của bậc hiện tại. Thanh linh khí đã đầy thì đổi thành 1 Tụ Khí Đan (cùng phẩm) vào Túi đan, không phí.
- **Phá chướng hương** khi đã đủ 3 nén thì đổi thành +0,1% linh khí (theo luật trên).

**Bảng thường (Quay x1):**

| Ô | Phần thưởng | Tỉ lệ |
|---|---|---|
| 1 | +0,03% linh khí | 26% − phần tăng của ô 8 |
| 2 | 1 đan thường | 22% |
| 3 | 1 tàn trang | 16% |
| 4 | 1 đan khá | 12% |
| 5 | 1 nén Phá chướng hương | 8% |
| 6 | **Song đan phù** (lần đăng nhập kế tiếp nhận 2 viên đan; giữ tối đa 1, trúng thêm thì đổi thành 1 đan khá) | 7% |
| 7 | 1 đan quý | 7% |
| 8 | **Bảo vật** (ô phát sáng) | 2% + 0,25% × (cấp − 1) |

**Bảng hiếm (mỗi kết quả trong 10 kết quả của Quay hiếm x10):**

| Phần thưởng | Tỉ lệ |
|---|---|
| +0,06% linh khí | 22% |
| 1 đan khá | 25% |
| 1 tàn trang | 20% |
| 1 đan quý | 15% |
| 1 nén Phá chướng hương | 10% |
| **Bảo vật** | 8% |

- Nếu 9 kết quả đầu không có bảo vật thì kết quả thứ 10 chắc chắn là bảo vật. Bảo vật bảo đảm của mỗi lần x10 (bảo vật tự nhiên đầu tiên, hoặc kết quả thứ 10) luôn là món chưa có nếu kho còn.
- **Bảo hiểm:** đếm số kết quả liên tiếp không ra bảo vật (mỗi kết quả trong x10 tính 1). Đủ 30 thì kết quả kế tiếp chắc chắn là bảo vật, rồi về 0. Hiện "Bảo hiểm 12/30".
- **Ở cấp 1 (chưa mở bộ nào):** trúng ô bảo vật thì nhận 1 đan quý thay thế.
- **Công khai tỉ lệ:** nút "ⓘ Tỉ lệ" mở cả hai bảng, tỉ lệ bảo vật theo cấp hiện tại.

### Cách quay

- **x1:** trừ 1 lệnh → chọn kết quả theo trọng số → **lưu ngay** kết quả, phần thưởng, KN → mới chạy hiệu ứng (4–6 vòng, chậm dần khoảng 4 giây, dừng giữa ô đã chọn, lệch nhỏ cho tự nhiên) → hộp kết quả → hộp lên cấp nếu có.
- **x10:** trừ 1 phù → chọn và **lưu ngay** cả 10 kết quả cùng KN → bàn đổi viền vàng, quay nhanh 1 lần (khoảng 2,5 giây) → lưới 10 thẻ úp (2 × 5) lật lần lượt, bảo vật lật sau cùng với ánh sáng theo độ hiếm, có nút "Lật hết" → tổng kết (bảo vật lần đầu có ghi "MỚI") → hộp lên cấp nếu có.
- Trong lúc quay: khóa hai nút quay, chặn bấm đúp. Tải lại trang giữa chừng không mất thưởng, không được quay lại; mở lại thì hiện lại kết quả đang xem dở (`pending`).

### Bảo vật (33 món, mỗi cấp mở 1 bộ 3 món hoàn toàn mới)

- Bảo vật không mở hết từ đầu: mỗi lần lên cấp mở thêm **một bộ 3 món chưa từng xuất hiện**. Từ lúc mở mới trúng được; các bộ cũ vẫn trúng được.
- **Chọn món khi trúng bảo vật:**
  1. Kho còn món đã mở mà chưa có thì **50%** chắc chắn chọn một món chưa có (theo trọng số độ hiếm, chỉ tính các món chưa có).
  2. 50% còn lại (hoặc khi đã có hết): chọn độ hiếm theo trọng số **Hiếm 70, Sử thi 25, Huyền thoại 5** (chỉ tính các độ hiếm đã mở, quy về 100%), rồi chọn đều một món trong độ hiếm đó; có thể là món đã có.
  3. Bảo vật bảo đảm của x10 luôn là món chưa có (nếu còn).
- **Trúng món đã có:** nhận **1 tinh phách** và đồ an ủi theo độ hiếm: Hiếm 1 tàn trang, Sử thi 1 đan khá, Huyền thoại 1 đan quý. Ghi rõ "Đã có → +1 tinh phách, +1 đan khá".
- **Đổi tinh phách:** trong mục Bảo vật, chọn một món **đã mở mà chưa có**: Hiếm 4, Sử thi 7, Huyền thoại 10 tinh phách. Không đổi được món chưa mở hay món đã có; tinh phách không đổi ra lệnh hay phù.
- **Hiệu ứng vĩnh viễn** (có từ lần đầu sở hữu, cộng riêng như một nguồn của bảo vật, không cộng thẳng vào chỉ số gốc, nên tính lại đúng sau khi Tu lại từ đầu):

  | Cấp | Bộ | Độ hiếm | 3 món và hiệu ứng |
  |---|---|---|---|
  | 2 | Thanh Phong | Hiếm | Thanh Phong Phiến (tu vi +3) · Phong Linh Trâm (thể chất +3) · Ngự Phong Hà Bội (+0,005% linh khí mỗi lần đăng nhập) |
  | 3 | Bích Thủy | Hiếm | Bích Thủy Châu (tu vi +3) · Thủy Nguyệt Hoàn (thể chất +3) · Triều Âm Loa (+0,005%/đăng nhập) |
  | 4 | Thanh Mộc | Hiếm | Thanh Mộc Như Ý (tu vi +3) · Ngân Hạnh Diệp (thể chất +3) · Linh Chi Bồn (+0,005%/đăng nhập) |
  | 5 | Xích Hỏa | Hiếm | Xích Hỏa Lô (tu vi +3) · Hỏa Vân Hoàn (thể chất +3) · Liệt Diễm Đăng (+0,005%/đăng nhập) |
  | 6 | Hổ Phách | Sử thi | Hổ Phách Ngọc Bình (+0,01%/đăng nhập) · Hoàng Hôn Mật Hồ (+2% đan đăng nhập nhân đôi) · Kim Điệp Bội (tu vi +6, thể chất +6) |
  | 7 | Bích Ngọc | Sử thi | Bích Ngọc La Bàn (+3% luyện đan ra 2 viên) · Thanh Lưu Ngọc Bình (+0,01%/đăng nhập) · Lục Ngọc Trâm (tu vi +6, thể chất +6) |
  | 8 | Tinh Quang | Sử thi | Tinh Quang Chủng (+0,01%/đăng nhập) · Ngân Hà Huỳnh Đăng (+2% đan nhân đôi) · Tinh Lạc Hoa Đăng (+3% luyện đan ra 2 viên) |
  | 9 | Nguyệt Hoa | Sử thi | Tân Nguyệt Kính (tu vi +6, thể chất +6) · Ngọc Thố Bội (+2% đan nhân đôi) · Nguyệt Sương Cầm (+3% luyện đan ra 2 viên) |
  | 10 | Lưu Tinh | Huyền thoại | Lưu Tinh Quan (+1% đột phá đại cảnh giới) · Lưu Tinh Tiễn (+1% độ thiên kiếp) · Tinh Lạc Bào (+0,02%/đăng nhập) |
  | 11 | Thiên Hà | Huyền thoại | Thiên Hà Môn (+1% đột phá) · Ngân Hà Chu (+1% độ thiên kiếp) · Vũ Trụ Lậu Khắc (+0,02%/đăng nhập) |
  | 12 | Tinh Vân | Huyền thoại | Tinh Vân Tâm (+1% đột phá) · Tinh Vân Liên (+1% độ thiên kiếp) · Vân Long Ấn (+0,02%/đăng nhập) |

- **Đủ 33 món:** tu vi +30, thể chất +30, +0,11% linh khí mỗi lần đăng nhập (ngang quà đăng nhập gốc 0,1%), +6% đan đăng nhập nhân đôi, +9% luyện đan ra 2 viên, +3% đột phá đại cảnh giới, +3% độ thiên kiếp. Đủ để thấy rõ mà không phá nhịp: vẫn nhỏ hơn Tàn Quyển tích lũy lâu dài và không đụng nhịp tick 10 giây. Tỉ lệ đột phá vẫn tối đa 95%; luyện đan ra 2 viên vẫn tối đa 95%.
- **Mọi thứ sinh ra từ Thiên Cơ Bàn đều không bị thu khi đột phá thất bại**, kể cả phần linh khí đăng nhập cộng thêm từ bảo vật, viên đan nhân đôi nhờ bảo vật và viên thứ hai của Song đan phù. Ghi riêng các phần này trong `dailyRewardSnapshot` để quy tắc thu hồi mục 4 bỏ qua chúng (phần gốc của quà đăng nhập vẫn thu như cũ). Bản thân bảo vật không bao giờ bị thu.
- Tooltip chỉ số tu vi, thể chất, tỉ lệ đột phá ghi rõ phần cộng "từ bảo vật".
- **Mục Bảo vật** (tab trong bảng Thiên Cơ Bàn): 11 hàng theo bộ (tên bộ, cấp mở). Món đã có: biểu tượng, tên, độ hiếm, hiệu ứng, số lần có. Món đã mở mà chưa có: bóng mờ kèm giá tinh phách. Bộ chưa mở: 3 ô khóa "Mở ở cấp N". Đủ 3/3 thì hàng có viền sáng. Biểu tượng tự vẽ bằng SVG, 3 món cùng bộ chung tông màu.
- **Nhịp chơi dự kiến** (đăng nhập đủ mỗi ngày, mô phỏng 200 lượt chơi): lên cấp 12 khoảng ngày 110; nửa bộ (17 món) khoảng ngày 120; đủ 33 món khoảng ngày 220–280.

### Giao diện bảng

- Đầu bảng: cấp và bậc, thanh KN, "Thiên cơ lệnh N/3", "Thiên cơ phù N/3", "Tinh phách N", "Song đan phù" nếu có.
- Giữa: Thiên Cơ Bàn với 11 ổ trên viền; nút **Quay x1** và **Quay hiếm x10** (x10 nổi bật, viền vàng); "ⓘ Tỉ lệ"; "Bảo hiểm N/30".
- Hai tab: **Lịch sử** (20 lần gần nhất, x10 gộp một dòng bấm mở được) và **Bảo vật**.
- Hết lệnh: nút x1 mờ, ghi "Đăng nhập để nhận Thiên cơ lệnh". Chưa có phù: nút x10 mờ, ghi "Đăng nhập đủ 10 ngày để nhận phù (7/10)".
- Màn hẹp (`≤ 900px`): bàn rộng tối đa 90% màn hình, các phần xếp dọc, lưới 10 thẻ 2 hàng × 5.

### Lưu trữ

- Lưu trong bản lưu chính, khóa con `tcb`: cấp, KN, lệnh, phù, bộ đếm phù, bảo hiểm, tinh phách, Song đan phù, bảo vật đã có (số lần có từng món), kết quả đang xem dở, lịch sử. Bộ bảo vật đã mở suy ra từ cấp.
- **Mã sao lưu** mang theo toàn bộ `tcb`.
- Save cũ chưa có `tcb`: bắt đầu cấp 1, 0 lệnh, 0 phù, không mất gì khác.
- **Tu lại từ đầu giữ nguyên toàn bộ `tcb`** (như ấn Prime và đạo lữ); hiệu ứng bảo vật tự cộng lại vào cảnh giới mới.

## 11. Bí cảnh cơ duyên

- Khi đang mở game (tab đang xem, không treo máy), trung bình khoảng **45 phút** một lần, nút **"✦ Bí cảnh"** phát sáng ở góc phải trên khung tu luyện.
- Nút chỉ tồn tại **3 phút**. Mỗi ngày game tối đa **3 lần** (Tầm Bảo Trận: nhanh gấp đôi, tối đa 4 lần).
- **Quà khi bấm:**
  - 2%: 1 bí tịch chưa có.
  - 3%: 1 trận đồ chưa có (của cảnh giới đã tới).
  - 7%: 1 nén Phá chướng hương (nếu chưa đủ 3).
  - 30%: 1 tàn trang (đủ thì tự ghép Tàn Quyển).
  - Còn lại: +0,05% linh khí.
- Quà bí cảnh **không bị thu lại**.

## 12. Lưu và sao lưu

- **Tự lưu** vào trình duyệt mỗi vài giây và khi rời trang.
- **Không lưu theo tài khoản, không có tên đăng nhập hay mật khẩu.** Tiến độ chỉ nằm trong trình duyệt đang chơi.
- **Đổi máy:** chỉ **mã sao lưu** mang được tiến độ sang máy khác, giữ nguyên mọi thứ (kể cả thiện cảm đạo lữ và Túi đan). **Không có mã thì chơi lại từ đầu.**
- Chân trang ghi: "Tiến độ chỉ lưu trên trình duyệt này; đổi máy cần mã sao lưu, không có mã là chơi lại từ đầu."
- **Nút Sao lưu:** hộp có 2 mục tách riêng. Kèm cảnh báo rõ: *"Mã sao lưu chứa khóa riêng tin riêng — không chia sẻ cho người khác."*
  - **Mục 1, "Mã của máy này":**
    - Ô chỉ đọc, hiện mã `TSTD2:<8 ký tự hex kiểm tra>:<base64 của bản lưu UTF-8>`.
    - Dòng ghi độ dài mã và 6 ký tự cuối, để người chơi kiểm tra đã dán đủ.
    - Nút **Chép mã**: thử clipboard API trước. Nếu bị chặn thì bôi đen bằng `setSelectionRange`, cách này chạy được cả trên iPhone. Chỉ báo "Đã chép" khi chép thật sự thành công; không thì hướng dẫn bấm giữ để chép tay.
  - **Mục 2, "Khôi phục từ mã của máy khác":**
    - Ô dán **để trống**, kèm nút **Khôi phục từ mã** và nút **Xóa ô**.
    - Mở hộp **không** tự đặt con trỏ vào ô nào. Chữ trong ô 16px, để iPhone không tự phóng to.
  - **Đọc mã dễ tính:**
    - Tự bỏ khoảng trắng, xuống dòng và ký tự ẩn (dấu cách không ngắt dòng, ký tự vô hình) mà app nhắn tin chèn vào.
    - Bỏ chữ thừa đứng trước mã. Nếu dán dính 2 mã thì lấy mã sau cùng.
    - Mã cũ `TSTD1:` vẫn khôi phục được.
  - **Xác nhận ghi đè:**
    - Bấm lần thứ hai để xác nhận. Nếu đổi sang mã khác thì phải xác nhận lại.
    - Dán đúng mã của chính máy đó thì báo "mã của chính máy này", không ghi đè.
  - **Báo lỗi rõ ràng:**
    - Sai số kiểm tra: "Mã bị thiếu hoặc sai một đoạn".
    - Không phải mã của game: "Đây không phải mã sao lưu".
    - Kèm số lần thử còn lại. Tiến độ không đổi.
  - **Ghi đè thất bại** (bộ nhớ đầy, chế độ riêng tư): báo lỗi, không tải lại trang, tiến độ đang chơi giữ nguyên.
  - **Đếm lần sai:**
    - Ô trống không tính là sai. Lần sai cũ quá 1 giờ thì tự quên.
    - **Sai 3 lần:** khóa nút khôi phục **10 phút**. Tải lại trang không mở khóa sớm. Hết giờ thì tự mở lại.
  - Chỉ bấm **Khôi phục từ mã** với mã sai mới bị đếm. Sao lưu và chép mã không bao giờ bị đếm.
  - **Số lần sai được nhớ cả khi tắt game** (lưu trong khóa UI). Số lần sai về 0 khi dán đúng mã, khi hết 10 phút khóa, hoặc khi lần sai gần nhất đã quá 1 giờ.
- **Tu lại từ đầu** (có hộp xác nhận):
  - Làm lại: cảnh giới, linh khí, tu vi, thể chất, bí tịch, thần thông, động phủ, tàn trang, Túi đan, nguyên khí hộ thể, trận đồ và trận đang bày.
  - Giữ nguyên: đạo hiệu, đạo lữ, ấn Prime, Thiên Cơ Bàn (cấp, lệnh, phù, bảo vật, tinh phách), cặp khóa `S.pk`, đồng hồ ngày, chuỗi đăng nhập, nhiệm vụ đạo lữ hôm nay, và `failedGameDay` (nếu đang bị treo máy thì vẫn hết hạn đúng mốc `7:00` sáng của ngày treo đó, không kẹt vĩnh viễn).
- Bản lưu có số phiên bản để tự chuyển đổi khi cấu trúc cảnh giới thay đổi, giữ đúng đại cảnh giới và % linh khí.

## 12b. Ô Truyền âm (Full-width, gọn & Gợi ý Sticker tu tiên)

- Khung "Truyền âm" nằm ở **Tầng 2 (full-width ngay trên chân trang)**, thu gọn được. Trên máy tính ô cuộn tin cao `clamp(64px, 13vh, 150px)` để cả trang vừa một màn hình. Có ô nhập (tối đa 200 ký tự), **nút mở bảng Sticker (😊)** và nút **Gửi** (Enter cũng gửi). Gửi cách nhau ít nhất 3 giây.
- **Gợi ý sticker tu tiên khi soạn tin:**
  - Có bộ sticker dạng thẻ chữ cổ phong / icon SVG thuần (không cần tải ảnh ngoài), ví dụ: *Chào đạo hữu*, *Đa tạ đạo hữu*, *Bế quan đây*, *Chúc độ kiếp thành công*, *Xin chút linh khí*, *Treo máy rồi…*, *Cười ngất*, *Đợi sang ngày mới*.
  - Khi người chơi gõ các từ khóa liên quan (VD: `chúc`, `đột phá`, `treo`, `bế quan`, `cảm ơn`, `linh khí`), hiện một dải gợi ý sticker gọn ngay phía trên ô nhập để bấm chọn gửi nhanh.
- Mỗi tin hiện: **đạo hiệu nhân vật** của người gửi (không có thì ghi "Đạo hữu vô danh"), cảnh giới lúc gửi, giờ và ngày gửi, nội dung. **Không bao giờ hiện tên tài khoản.** Tin của chính mình có viền vàng bên trái. Hiện 80 tin mới nhất và tự cuộn xuống khi có tin mới (trừ khi người chơi đang cuộn lên đọc tin cũ).
- **Cơ chế kết nối & fallback:** chạy bằng kho dữ liệu chung của artifact (`db`) nếu môi trường hỗ trợ, cùng `user` ẩn danh (không đọc tên tài khoản). Nếu không có `db`, chưa đăng nhập, chỉ có quyền xem, hoặc quá 10 giây chưa kết nối được, ô vẫn hiện kèm dòng thông báo trạng thái ngoại tuyến — game vẫn chơi bình thường.
  - Mỗi người giữ đúng một tài liệu `chat/<mã người chơi>` chứa 30 tin gần nhất của mình, đạo hiệu và cảnh giới hiện tại. Người chơi chỉ được ghi tài liệu của chính mình (gửi tin và xóa tin của mình), không sửa được gì khác.
  - Chưa đặt đạo hiệu mà bấm Gửi thì mở hộp đặt đạo hiệu, báo "Đặt đạo hiệu trước khi truyền âm."
  - Đổi đạo hiệu thì tin cũ của mình cũng hiện tên mới.
  - **Xóa tin:** nút ✕ nhỏ ở góc tin. Bấm lần 1 hiện "Xóa?" (3 giây), bấm lần 2 thì xóa hẳn. Người chơi chỉ thấy ✕ trên tin của chính mình. (Nếu môi trường có cờ quyền quản trị/chủ game từ `user`, chủ game thấy ✕ trên mọi tin).
- **Hai thẻ ở đầu khung:** "Phòng chung" và "Tin riêng". Có tin riêng chưa đọc thì thẻ ghi "Tin riêng (N)" màu hồng.
- **Tin riêng (nhắn 1–1, mã hóa đầu-cuối):**
  - Bấm vào tên một đạo hữu trong Phòng chung để mở khung "Nhắn riêng với <tên>". Có nút "‹ Tin riêng" để quay lại.
  - Mở cuộc trò chuyện là coi như đã đọc. Mốc đã đọc lưu trong khóa UI (`pmRead`).
  - Tin riêng mới đến khi đang chơi mà không mở đúng cuộc trò chuyện đó thì hiện toast "Tin riêng từ <tên>: …", mỗi tin một lần.
  - **Mã hóa đầu-cuối (E2EE):** mỗi người chơi có cặp khóa ECDH P-256 lưu trong bản lưu (`S.pk`). Chỉ khóa công khai đưa lên `pm/<mã người chơi>`.
  - Mỗi tin mã hóa AES-GCM bằng khóa chung của hai người, lưu dạng `{t, to, iv, c, kx, mx}` (`kx`, `mx` là 10 ký tự đầu khóa công khai người nhận và người gửi).
  - **Xử lý lỗi giải mã an toàn:** bắt buộc kiểm tra khớp `kx`/`mx` và bọc `try/catch` khi giải mã; nếu lỗi hoặc lệch khóa thì hiển thị `"🔒 Không mở được tin này (khóa đã đổi)"`, không làm treo app.
  - Người kia chưa có khóa thì không gửi được, kèm dòng báo nhờ họ mở lại game.
- Mọi nội dung tin nhắn và tên đều gán bằng `textContent`.

## 12c. Đạo hiệu nhân vật (khung tên)

- Khung tên hình thẻ bài màu ngà, hai đầu vát nhọn, có dấu ✎, nằm ngay trên tên cảnh giới ở góc dưới bên trái ảnh tu sĩ.
- Chưa đặt thì ghi "Đặt đạo hiệu" (chữ nghiêng, nhạt). Bấm vào khung mở hộp "Đạo hiệu nhân vật" để tự đặt tên: 2–16 ký tự, khoảng trắng thừa tự gộp lại, Enter hoặc Lưu để xác nhận.
- Đạo hiệu nằm trong bản lưu (`S.name`), đi theo mã sao lưu, và **giữ nguyên khi Tu lại từ đầu**.

## 13. Yêu cầu kỹ thuật

- Một file `index.html`, kèm các ảnh đặt cùng thư mục:
  - `nhan-vat.jpg`, `dao-lu-1.jpg` … `dao-lu-10.jpg`.
  - `tam-thap.jpg` (bảng đạo lữ 11–30, 1344×756, cắt theo **lưới 6 cột × 5 hàng**).
  - `dao-lu-mat.jpg` (bảng đạo lữ 31–50, 1344×756, 20 khuôn mặt, cắt theo **lưới 5 cột × 4 hàng**).
- **Crop chân dung từ bảng ảnh:**
  - **Chân dung chính (lưới màn hình chính, thẻ đạo lữ, hộp gặp gỡ):** dùng SVG `<image>` đặt bảng ảnh theo **đúng kích thước gốc** (1344×756), mỗi ô có tọa độ riêng: `tam-thap.jpg` ô rộng 224 × cao 151,2 (6×5); `dao-lu-mat.jpg` ô rộng 268,8 × cao 189 (5×4). `viewBox` chọn vùng mặt của ô đó để căn mắt/mặt vào giữa khung dọc `200×240` mà không cắt cụt đỉnh đầu hay cằm. Ô lưới ở màn hình chính dùng `preserveAspectRatio="xMidYMid slice"` để mặt luôn lấp đầy ô.
  - **Ô nhỏ trong bảng Tam Thập / Nhị Thập (ảnh nền CSS):** cố ý dùng `background-size: <N>% auto` (giữ đúng tỷ lệ ảnh, không méo) rồi đặt `background-position` theo cột và dòng để lấy **dải mặt** của ô, không lấy nguyên ô. **Không** dùng `500% 400%` hay `600% 500%`, vì khung ô nhỏ có tỷ lệ khác ô gốc nên ảnh sẽ bị kéo méo.
- **Ảnh dự phòng:** mở file HTML một mình, thiếu ảnh cũng không bị trống. Khung tu luyện có sẵn một cảnh vẽ bằng SVG (trời sao, dải ngân hà, tu sĩ áo trắng ngồi thiền) nằm dưới ảnh thật. Ảnh đạo lữ nào tải lỗi thì tự chuyển sang chân dung vẽ SVG.
- Mọi chữ do người chơi nhập (tên đạo lữ, đạo hiệu, mã sao lưu, tin nhắn) phải gán bằng `textContent`, không chèn HTML.
- Có `aria-label` và trạng thái `aria-pressed` cho nút; hộp thoại có `role="dialog"`.
- Số hiển thị theo kiểu Việt Nam: dấu phẩy thập phân (0,01%), K/M cho số lớn.
