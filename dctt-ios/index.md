---
title: Chính sách quyền riêng tư – Đờn Ca Tài Tử (iOS)
---

# Chính sách quyền riêng tư – Đờn Ca Tài Tử

*Có hiệu lực từ ngày phát hành phiên bản 1.0 trên App Store. English version at the end of this page.*

Ứng dụng **Đờn Ca Tài Tử** cho iPhone và iPad (sau đây gọi là "ứng dụng") do
Luan Vo phát triển và phát hành. Chính sách này giải thích ứng dụng xử lý dữ liệu
của bạn như thế nào.

## Tóm tắt

- Ứng dụng **không có tài khoản**, không yêu cầu tên, email, số điện thoại hay bất
  kỳ thông tin cá nhân nào.
- Lòng bản, danh sách đánh dấu, danh sách xem gần đây, lịch sử tìm và thiết lập **nằm trên
  máy của bạn**, không được gửi đi đâu. Thống kê sử dụng (mục bên dưới) có đếm lượt mở bài,
  lượt phát bản thu, và kèm từ khoá của lượt tìm không ra kết quả.
- Bản thu âm được phát từ máy chủ của chúng tôi và lưu tạm trên máy để nghe lại.
- Ứng dụng hiển thị **quảng cáo** từ các mạng Unity LevelPlay (kèm Unity Ads) và Google
  AdMob. Các mạng này có thể thu thập một số dữ liệu thiết bị để hiển thị và đo lường
  quảng cáo, như mô tả bên dưới.
- Khi ứng dụng gặp lỗi và phải đóng, một **báo cáo sự cố** được gửi qua Firebase
  Crashlytics (Google) để chúng tôi sửa lỗi.
- Ứng dụng gửi **thống kê sử dụng** qua Google Analytics for Firebase để chúng tôi biết
  ứng dụng được dùng ra sao.
- Ứng dụng **không theo dõi bạn** qua các ứng dụng và trang web khác, và không xin quyền
  truy cập mã nhận dạng quảng cáo (IDFA).

## Dữ liệu nằm trên máy của bạn

Toàn bộ lòng bản được đóng gói sẵn trong ứng dụng và đọc được khi không có mạng.
Những gì bạn tạo ra trong ứng dụng được lưu ngay trên thiết bị:

- danh sách bài đánh dấu và danh sách xem gần đây;
- những từ khoá bạn đã tìm (xoá được ngay trong ô tìm);
- thiết lập (giữ màn hình sáng, hiện dải yêu cầu bài bản);
- bản thu âm đã nghe, giữ trong bộ nhớ đệm tối đa 200 MB để nghe lại không tốn dữ
  liệu (hệ thống được phép dọn khi thiếu chỗ).

Chúng tôi không nhận được các dữ liệu này. Những gì được gửi riêng để thống kê (lượt mở bài,
lượt phát bản thu, từ khoá của lượt tìm không ra kết quả) ghi ở mục *Thống kê sử dụng*. Xoá ứng
dụng là xoá toàn bộ dữ liệu trên máy.

## Kết nối mạng của ứng dụng

Ngoài quảng cáo, cấu hình quảng cáo, báo cáo sự cố và thống kê sử dụng, ứng dụng chỉ
dùng mạng trong hai
trường hợp:

1. **Nghe bản thu.** Khi bạn bấm phát, ứng dụng tải bản thu từ máy chủ của chúng tôi.
   Yêu cầu không mang mã thiết bị hay thông tin về bạn. Như mọi máy chủ web, máy chủ
   thấy địa chỉ IP của kết nối để trả lời.
2. **Yêu cầu bài bản.** Khi bạn gửi một yêu cầu, ứng dụng gửi tới máy chủ của chúng
   tôi những gì bạn điền (tên bài, tác giả, nội dung khác) cùng tên ứng dụng. Yêu cầu
   không gắn với tên, email hay thiết bị của bạn; chúng tôi chỉ dùng nó để biên soạn
   bài mới cho ứng dụng.

## Báo cáo sự cố (Firebase Crashlytics)

Khi ứng dụng gặp lỗi và phải đóng, ứng dụng gửi một báo cáo sự cố qua **Firebase
Crashlytics** (Google). Báo cáo gồm thông tin về lỗi (vị trí trong mã nguồn, thời
điểm); loại thiết bị, phiên bản hệ điều hành, phiên bản ứng dụng, bộ nhớ và dung
lượng còn trống; và một mã cài đặt ngẫu nhiên của Firebase, không gắn với danh tính
của bạn và đổi khi bạn cài lại ứng dụng. Báo cáo không chứa bài bạn đánh dấu hay từ
khoá bạn tìm, và không dùng cho quảng cáo. Google giữ báo cáo sự cố trong 90 ngày.
Cách Google xử lý dữ liệu Firebase: <https://firebase.google.com/support/privacy>.

## Thống kê sử dụng (Google Analytics for Firebase)

Ứng dụng dùng **Google Analytics for Firebase** để đếm số người dùng, số phiên, màn
hình được xem, bài được mở, bản thu được phát và số kết quả của mỗi lượt tìm. Dữ liệu gồm một mã ngẫu nhiên cho mỗi
lần cài (app instance ID), sự kiện sử dụng, sự kiện quảng cáo (mạng quảng cáo nào được
hỏi, có quảng cáo hay không, quảng cáo nào được hiển thị và doanh thu ước tính của lượt
hiển thị đó), loại thiết bị, phiên bản hệ điều hành và ứng dụng, ngôn ngữ, và vị trí
ước lượng (quốc gia, thành phố) suy ra từ địa chỉ IP, không dùng GPS. Khi một lượt tìm
**không ra kết quả nào**, ứng dụng gửi kèm từ khoá đó (tối đa 40 ký tự) để chúng tôi biết bài
nào người dùng cần mà ứng dụng chưa có; từ khoá ra kết quả thì không được gửi. Ứng dụng không
gửi lên Analytics nội dung yêu cầu bài bản. Ở Khu vực Kinh tế Châu Âu,
Vương quốc Anh và Thuỵ Sĩ, Analytics chạy ở chế độ không được đồng ý (mục bên dưới).

## Cấu hình quảng cáo (Firebase Remote Config)

Ứng dụng tải cấu hình quảng cáo — mạng quảng cáo nào được dùng, theo thứ tự nào, cách
nhau bao lâu — qua **Firebase Remote Config** (Google), để chúng tôi đổi được cấu hình mà
không cần ra bản cập nhật. Yêu cầu mang mã cài đặt ngẫu nhiên của Firebase (Firebase
installation ID), không gắn với danh tính của bạn, để chọn cấu hình trả về. Cấu hình chỉ
chứa thiết lập quảng cáo, không chứa thông tin về bạn. Cách Google xử lý dữ liệu Firebase:
<https://firebase.google.com/support/privacy>.

## Quảng cáo

Ứng dụng hiển thị banner và quảng cáo toàn màn hình qua các mạng quảng cáo dưới đây. Mỗi
lần ứng dụng chỉ hỏi một mạng; mạng tiếp theo chỉ được hỏi khi mạng trước không có quảng
cáo. Mạng nào được dùng và theo thứ tự nào có thể thay đổi qua cấu hình ở mục trên.

Ứng dụng **không** xin quyền App Tracking Transparency, nên không mạng nào đọc được mã
nhận dạng quảng cáo (IDFA) của bạn. Ứng dụng cũng không xin quyền vị trí, nên các mạng
không dùng được GPS.

### Unity LevelPlay (Unity, trước đây là ironSource)

Theo khai báo của Unity, SDK có thể thu thập:

- mã nhận dạng thiết bị dùng cho quảng cáo;
- dữ liệu quảng cáo và tương tác với quảng cáo (quảng cáo nào được hiển thị, được chạm);
- dữ liệu hiệu năng.

Kèm theo là thư viện Unity Ad Quality, dùng mã nhận dạng thiết bị, dữ liệu hiệu năng và
chẩn đoán để kiểm chất lượng quảng cáo hiển thị.

LevelPlay lấy quảng cáo từ mạng Unity Ads, cũng của Unity. Theo khai báo của Unity, Unity
Ads SDK có thể thu thập:

- vị trí ước lượng ở mức quốc gia;
- mã nhận dạng thiết bị và mã nhận dạng người dùng;
- dữ liệu quảng cáo, tương tác với quảng cáo và dữ liệu sử dụng khác;
- lịch sử mua hàng (ứng dụng này không bán gì trong ứng dụng);
- dữ liệu hiệu năng, như tốc độ khởi động và mức dùng năng lượng của SDK;
- thông tin thiết bị: ngôn ngữ, hãng, đời máy, cỡ màn hình, loại kết nối;
- nội dung bạn gửi khi báo cáo một quảng cáo.

Unity dùng dữ liệu này để hiển thị quảng cáo, phân tích và vận hành SDK.

Tìm hiểu thêm: [Chính sách quyền riêng tư cho người dùng ứng dụng của Unity](https://unity.com/legal/game-player-and-app-user-privacy-policy)

### Google AdMob

Theo khai báo của Google, Google Mobile Ads SDK (AdMob) có thể thu thập:

- vị trí ước lượng suy ra từ địa chỉ IP (không dùng GPS);
- mã nhận dạng thiết bị dùng cho quảng cáo;
- dữ liệu tương tác với quảng cáo (quảng cáo nào được hiển thị, được chạm);
- dữ liệu chẩn đoán: lỗi, hiệu năng.

Google dùng dữ liệu này để hiển thị quảng cáo, đo lường hiệu quả quảng cáo và phân tích.

Tìm hiểu thêm:

- [Chính sách quyền riêng tư của Google](https://policies.google.com/privacy?hl=vi)
- [Cách Google sử dụng dữ liệu từ các ứng dụng dùng dịch vụ của Google](https://policies.google.com/technologies/partner-sites?hl=vi)

### Khu vực Kinh tế Châu Âu, Vương quốc Anh và Thuỵ Sĩ

Với người dùng ở các khu vực này, ứng dụng không hiển thị quảng cáo và không khởi động bộ
công cụ quảng cáo nào, nên không gửi dữ liệu nào cho các mạng quảng cáo. Firebase
Analytics chạy ở chế độ không được đồng ý (không lưu dữ liệu phân tích hay quảng cáo trên
thiết bị). Ứng dụng nhận biết khu vực từ quốc gia của tài khoản App Store, vùng và múi giờ
cài trên thiết bị; không dùng vị trí.

## Trẻ em

Ứng dụng không hướng đến trẻ em dưới 13 tuổi, và chúng tôi không cố ý thu thập dữ liệu
của trẻ em.

## Quyền của bạn

Chúng tôi không lưu dữ liệu cá nhân của bạn, nên không có gì để chúng tôi cung cấp,
sửa hay xoá. Với dữ liệu quảng cáo do Unity hay Google xử lý, bạn có thể dùng các công cụ của
họ ở các liên kết bên trên. Mọi câu hỏi, hãy liên hệ chúng tôi.

## Thay đổi chính sách

Khi ứng dụng thay đổi cách xử lý dữ liệu, chính sách này sẽ được cập nhật tại cùng địa
chỉ, kèm ngày hiệu lực mới.

## Liên hệ

Luan Vo — email: [hadosolution@gmail.com](mailto:hadosolution@gmail.com)

Dòng "Góp ý, báo lỗi" trong menu mở ứng dụng thư của bạn với một thư soạn sẵn tới địa
chỉ trên, kèm phiên bản ứng dụng, phiên bản iOS và đời máy để chúng tôi hỗ trợ dễ hơn.
Ứng dụng không tự gửi thư: bạn xem, sửa và quyết định gửi hay không.

---

# Privacy Policy – Đờn Ca Tài Tử (English)

*Effective from the release of version 1.0 on the App Store.*

**Đờn Ca Tài Tử** for iPhone and iPad (the "app") is developed and published by Luan Vo.

- **No accounts.** The app never asks for your name, email, phone number or any other
  personal information.
- **Your data stays on your device**: the music notation, your list of bookmarks, your list
  of recently viewed pieces, search history and settings. Usage statistics (below) count
  the pieces you open and the recordings you play, and include a search term that finds
  nothing. Recordings you play are cached on the
  device (up to 200 MB) so you can listen again without using data.
- **Network use**: recordings are streamed from our server when you press play, and a
  song request sends what you typed (song name, author, other notes) and the app name
  to our server. Neither carries a device identifier.
- **Crash reports** are sent through Firebase Crashlytics (Google) when the app crashes.
  They contain technical details and a random Firebase installation ID, nothing about you.
- **Usage statistics** are sent through Google Analytics for Firebase: a random app
  instance ID, usage events (screens viewed, pieces opened, recordings played, number of
  search results, ads shown), device and app versions, language and an approximate
  location derived from the IP address. When a search finds nothing, the search term (up to
  40 characters) is sent so we can see which pieces are missing; other search terms and song
  requests are not sent.
- **Ad configuration** (which ad networks are used and in what order) is fetched through
  Firebase Remote Config, with a random Firebase installation ID.
- **Ads** are served by Unity LevelPlay (with Unity Ads) and Google AdMob, one network at a
  time. According to their own disclosures these SDKs may collect device identifiers,
  approximate location, ad interaction, usage and performance data, and device information,
  to show and measure ads. See the [Unity privacy policy](https://unity.com/legal/game-player-and-app-user-privacy-policy)
  and the [Google privacy policy](https://policies.google.com/privacy).
- **No tracking.** The app does not ask for App Tracking Transparency permission, so no
  ad network can read your advertising identifier (IDFA), and it does not ask for location
  permission.
- **EEA, UK and Switzerland**: the app shows no ads and starts no ad SDK there, and Firebase
  Analytics runs without consent. The region is inferred from your App Store country and
  the device's region and time zone, not from your location.
- The app is not directed at children under 13.
- Contact: Luan Vo — [hadosolution@gmail.com](mailto:hadosolution@gmail.com)
