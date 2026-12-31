---
title: Chính sách quyền riêng tư – Lời Vọng Cổ
---

# Chính sách quyền riêng tư – Lời Vọng Cổ

*Có hiệu lực từ ngày 30/10/2026, cập nhật ngày 31/12/2026. English version at the end of this page.*

Ứng dụng **Lời Vọng Cổ** cho iPhone và iPad (sau đây gọi là "ứng dụng") do
Luan Vo phát triển và phát hành. Chính sách này giải thích ứng dụng
xử lý dữ liệu của bạn như thế nào.

## Tóm tắt

- Ứng dụng **không có tài khoản**, không yêu cầu tên, email, số điện thoại
  hay bất kỳ thông tin cá nhân nào.
- Lời bài, danh sách yêu thích và thiết lập của bạn **nằm trên máy của bạn**,
  không được gửi đi đâu.
- Ứng dụng hiển thị **quảng cáo** từ các mạng Unity LevelPlay (kèm Unity Ads)
  và Google AdMob. Các mạng này có thể thu thập một số dữ liệu thiết bị để hiển
  thị và đo lường quảng cáo, như mô tả bên dưới.
- Khi ứng dụng gặp lỗi và phải đóng, một **báo cáo sự cố** được gửi qua
  Firebase Crashlytics (Google) để chúng tôi sửa lỗi. Báo cáo không chứa thông
  tin về bạn.
- Ứng dụng gửi **thống kê sử dụng ẩn danh** qua Google Analytics for Firebase
  (số lần mở, màn hình đã xem) để chúng tôi biết ứng dụng được dùng ra sao.
- Ứng dụng **không theo dõi bạn** qua các ứng dụng và trang web khác, và không
  xin quyền truy cập mã nhận dạng quảng cáo (IDFA).

## Dữ liệu nằm trên máy của bạn

Toàn bộ danh sách lời bài được đóng gói sẵn trong ứng dụng và đọc được khi không có
mạng. Những gì bạn tạo ra trong ứng dụng được lưu ngay trên thiết bị:

- danh sách bài yêu thích;
- những từ khoá bạn đã tìm và những bài bạn đã mở (xoá được trong Thiết lập);
- danh sách yêu cầu bài hát bạn đã gửi và mã cài đặt (mục "Yêu cầu bài hát" bên dưới);
- thiết lập (số kết quả tìm kiếm, cỡ chữ lời bài);
- trạng thái hoạt động của ứng dụng.

Chúng tôi không nhận được các dữ liệu này. Xoá ứng dụng là xoá toàn bộ chúng.

## Kết nối mạng của ứng dụng

Ngoài quảng cáo, cấu hình quảng cáo, báo cáo sự cố và thống kê sử dụng, ứng dụng chỉ dùng mạng trong bốn trường hợp:

1. **Kiểm tra máy chủ.** Khi mở, ứng dụng có thể gửi một yêu cầu tới máy chủ
   của chúng tôi để kiểm tra trạng thái của máy chủ.
   Yêu cầu này không mang mã thiết bị, tên hay bất kỳ thông tin nào về bạn. Như mọi máy
   chủ web, máy chủ thấy địa chỉ IP của kết nối để trả lời.
2. **Mở trang lời bài.** Chạm vào một bài có thể mở trang lời bài trên trình
   duyệt của bạn. Đường dẫn chỉ chứa số thứ tự của
   bài, thời điểm mở và một chữ ký chống giả mạo; không chứa thông tin về bạn.
3. **Tải dữ liệu bài mới.** Mỗi ngày tối đa một lần (khi có Wi-Fi), hoặc khi
   bạn bấm "Cập nhật dữ liệu" trong Thiết lập, ứng dụng hỏi máy chủ của chúng
   tôi (dự phòng là GitHub) xem có bộ lời bài mới không
   và tải về nếu có. Yêu cầu chỉ mang tên và phiên bản ứng dụng, không mang mã
   thiết bị hay thông tin về bạn.
4. **Yêu cầu bài hát.** Khi bạn gửi một yêu cầu bài hát, ứng dụng gửi tới máy
   chủ của chúng tôi những gì bạn điền (tên bài, tác
   giả, nghệ sĩ, thể loại), tên và phiên bản ứng dụng, và một **mã cài đặt**:
   chuỗi ngẫu nhiên ứng dụng tạo ra một lần, lần đầu bạn dùng tính năng yêu
   cầu bài hát. Mã
   này không gắn với tên, email hay thiết bị của bạn; nó chỉ để máy chủ biết
   những yêu cầu nào là của lần cài này. Ứng dụng dùng mã đó để hỏi bước biên
   soạn của các yêu cầu, khi bạn mở "Yêu cầu của tôi" và mỗi giờ tối đa một
   lần khi mở ứng dụng nếu còn yêu cầu chưa xong. Gỡ rồi cài lại ứng dụng là
   có mã mới, và yêu cầu cũ không còn tra được. Chúng tôi chỉ dùng yêu cầu để
   biên soạn bài mới cho ứng dụng.

## Báo cáo sự cố (Firebase Crashlytics)

Khi ứng dụng gặp lỗi và phải đóng, ứng dụng gửi một báo cáo sự cố qua
**Firebase Crashlytics** (Google) để chúng tôi tìm và sửa lỗi. Báo cáo gồm:

- thông tin về lỗi (vị trí trong mã nguồn, thời điểm);
- loại thiết bị, phiên bản hệ điều hành, phiên bản ứng dụng, bộ nhớ và dung
  lượng còn trống;
- một mã cài đặt ngẫu nhiên của Firebase (Firebase installation ID), không gắn
  với danh tính của bạn và đổi khi bạn cài lại ứng dụng.

Báo cáo không chứa danh sách yêu thích hay từ khoá bạn tìm, và không dùng cho
quảng cáo. Google giữ báo cáo sự cố trong 90 ngày. Cách Google xử lý dữ liệu
Firebase: <https://firebase.google.com/support/privacy>.

## Thống kê sử dụng (Google Analytics for Firebase)

Ứng dụng dùng **Google Analytics for Firebase** (Google) để đếm số người dùng,
số phiên, màn hình được xem và độ ổn định của từng phiên bản. Dữ liệu gồm:

- một mã ngẫu nhiên cho mỗi lần cài (app instance ID), không gắn với tên,
  email hay mã quảng cáo của bạn, và đổi khi bạn cài lại ứng dụng;
- sự kiện sử dụng: lần mở đầu, phiên dùng, màn hình được xem; mở một bài;
  một lần tìm kiếm, chỉ kèm loại tìm kiếm (theo tên, tác giả, lời…) và có ra
  bài hay không; gửi được một yêu cầu bài hát; lời mời đánh giá ứng dụng;
- sự kiện quảng cáo: mạng quảng cáo nào được hỏi, có quảng cáo hay không,
  quảng cáo nào được hiển thị và doanh thu ước tính của lượt hiển thị đó;
- loại thiết bị, phiên bản hệ điều hành, phiên bản ứng dụng, ngôn ngữ;
- vị trí ước lượng (quốc gia, thành phố) suy ra từ địa chỉ IP, không dùng GPS.

Ứng dụng không gửi lên Analytics danh sách yêu thích, từ khoá bạn tìm hay nội
dung yêu cầu bài hát. Cách Google xử lý dữ liệu Firebase:
<https://firebase.google.com/support/privacy>.

## Cấu hình quảng cáo (Firebase Remote Config)

Ứng dụng tải cấu hình quảng cáo — mạng quảng cáo nào được dùng, theo thứ tự
nào, cách nhau bao lâu — qua **Firebase Remote Config** (Google), để chúng tôi
đổi được cấu hình mà không cần ra bản cập nhật. Yêu cầu mang mã cài đặt ngẫu
nhiên của Firebase (Firebase installation ID), không gắn với danh tính của bạn,
để chọn cấu hình trả về. Cấu hình chỉ chứa thiết lập quảng cáo, không chứa
thông tin về bạn. Cách Google xử lý dữ liệu Firebase:
<https://firebase.google.com/support/privacy>.

## Quảng cáo

Ứng dụng hiển thị banner và quảng cáo toàn màn hình qua các mạng quảng cáo
dưới đây. Mỗi lần ứng dụng chỉ hỏi một mạng; mạng tiếp theo chỉ được hỏi khi
mạng trước không có quảng cáo. Mạng nào được dùng và theo thứ tự nào có thể
thay đổi qua cấu hình ở mục trên.

Ứng dụng **không** xin quyền App Tracking Transparency, nên không mạng nào đọc
được mã nhận dạng quảng cáo (IDFA) của bạn. Ứng dụng cũng không xin quyền vị
trí, nên các mạng không dùng được GPS.

### Unity LevelPlay (Unity, trước đây là ironSource)

Theo khai báo của Unity, SDK có thể thu thập:

- mã nhận dạng thiết bị dùng cho quảng cáo;
- dữ liệu quảng cáo và tương tác với quảng cáo (quảng cáo nào được hiển thị,
  được chạm);
- dữ liệu hiệu năng.

Kèm theo là thư viện Unity Ad Quality, dùng mã nhận dạng thiết bị, dữ liệu
hiệu năng và chẩn đoán để kiểm chất lượng quảng cáo hiển thị.

LevelPlay lấy quảng cáo từ mạng Unity Ads, cũng của Unity. Theo khai báo của
Unity, Unity Ads SDK có thể thu thập:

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

Google dùng dữ liệu này để hiển thị quảng cáo, đo lường hiệu quả quảng cáo và
phân tích.

Tìm hiểu thêm:

- [Chính sách quyền riêng tư của Google](https://policies.google.com/privacy?hl=vi)
- [Cách Google sử dụng dữ liệu từ các ứng dụng dùng dịch vụ của Google](https://policies.google.com/technologies/partner-sites?hl=vi)

### Khu vực Kinh tế Châu Âu, Vương quốc Anh và Thuỵ Sĩ

Với người dùng ở các khu vực này, ứng dụng hỏi ý bạn bằng một bảng lựa chọn của
Google (User Messaging Platform) ở lần mở đầu tiên. Trước khi bạn trả lời, ứng
dụng không hiển thị quảng cáo và không khởi động bộ công cụ quảng cáo nào. Bạn
đồng ý thì quảng cáo có thể được cá nhân hoá; bạn từ chối thì ứng dụng vẫn hiển
thị quảng cáo, nhưng không cá nhân hoá. Firebase Analytics theo đúng lựa chọn đó,
và chạy ở chế độ không được đồng ý cho tới khi bạn chọn. Bạn đổi lựa chọn bất cứ
lúc nào ở dòng "Quyền riêng tư" trong menu của ứng dụng. Google xác định bạn có ở
các khu vực này hay không từ địa chỉ IP của thiết bị. Ứng dụng cũng tự nhận biết
khu vực từ quốc gia của tài khoản App Store, vùng và múi giờ cài trên thiết bị, để
tắt được quảng cáo ở đó khi không hỏi được ý bạn; ứng dụng không dùng vị trí.

## Trẻ em

Ứng dụng không hướng đến trẻ em dưới 13 tuổi, và chúng tôi không cố ý thu thập
dữ liệu của trẻ em.

## Quyền của bạn

Chúng tôi không lưu dữ liệu cá nhân của bạn, nên không có gì để chúng tôi
cung cấp, sửa hay xoá. Với dữ liệu quảng cáo do Unity hay Google xử
lý, bạn có thể dùng các công cụ của từng bên ở các liên kết bên trên, hoặc đặt
lại mã nhận dạng quảng cáo trong Cài đặt của iPhone/iPad. Mọi câu hỏi, hãy liên hệ chúng tôi.

## Thay đổi chính sách

Khi ứng dụng thay đổi cách xử lý dữ liệu, chính sách này sẽ được cập nhật tại
cùng địa chỉ, kèm ngày hiệu lực mới.

## Liên hệ

Luan Vo — email: [hadosolution@gmail.com](mailto:hadosolution@gmail.com)

Dòng "Gửi phản hồi" trong Thiết lập mở ứng dụng thư của bạn với một thư soạn
sẵn tới địa chỉ trên, kèm phiên bản ứng dụng, phiên bản iOS và đời máy để
chúng tôi hỗ trợ dễ hơn. Ứng dụng không tự gửi thư: bạn xem, sửa và quyết
định gửi hay không. Thư bạn gửi chỉ dùng để trả lời bạn.

---

# Privacy Policy – Lời Vọng Cổ (English)

*Effective October 30, 2026, updated December 31, 2026.*

**Lời Vọng Cổ** for iPhone and iPad (the "app") is developed and published by
Luan Vo. This policy explains how the app handles your data.

## Summary

- The app has **no accounts** and never asks for your name, email, phone
  number or any other personal information.
- Lyrics, your favourites and your settings **stay on your device**.
- The app shows **ads** from the Unity LevelPlay (with Unity Ads) and Google
  AdMob networks. These networks may collect some device data to serve and measure
  ads, as described below.
- When the app hits an error and has to close, a **crash report** is sent
  through Firebase Crashlytics (Google) so we can fix it. Reports contain no
  information about you.
- The app sends **anonymous usage statistics** through Google Analytics for
  Firebase (launches, screens viewed) so we can see how the app is used.
- The app **does not track you** across other companies' apps and websites,
  and does not request access to the advertising identifier (IDFA).

## Data stored on your device

The full song list is bundled with the app and works offline. What you create in the
app is stored on your device only: your favourite songs, the keywords you
searched for and the songs you opened (you can clear both in Settings), the
song requests you sent and the installation code (see "Song requests" below), your settings
(number of search results, lyric text size) and the app's own status.
We never receive this data. Deleting the app deletes it.

## Network use by the app

Apart from ads, ad configuration, crash reports and usage statistics, the app uses the network in four cases only:

1. **Server check.** On launch, the app may send a request to our server
   to check the server's status. The request carries no device identifier, name or any information about you. Like any
   web server, it sees the connection's IP address in order to reply.
2. **Opening a lyric page.** Tapping a song may open its lyric page in your
   browser. The link contains only the song number, the time it was opened and an anti-tampering signature.
3. **Downloading new song data.** At most once a day (on Wi-Fi), or when you
   tap "Cập nhật dữ liệu" in Settings, the app asks our server
   (with GitHub as a fallback) whether a newer lyric set
   exists and downloads it if so. The request carries only the app's name and
   version, no device identifier or information about you.
4. **Song requests.** When you send a song request, the app sends our server
   what you entered (song title, author, artist,
   genre), the app's name and version, and an **installation code**: a random
   string the app creates once, the first time you use song requests. The code is
   not tied to your name, email or device; it only lets the server know which
   requests belong to this installation. The app uses it to ask for the
   progress of your requests, when you open "Yêu cầu của tôi" and at most once
   an hour at launch while a request is still open. Reinstalling the app
   creates a new code, and earlier requests can no longer be looked up. We use
   requests only to add new songs to the app.

## Crash reports (Firebase Crashlytics)

When the app hits an error and has to close, it sends a crash report through
**Firebase Crashlytics** (Google) so we can find and fix the bug. A report
contains:

- details about the error (where in the code, when it happened);
- device model, operating system version, app version, free memory and
  storage;
- a random Firebase installation ID that is not tied to your identity and
  changes when you reinstall the app.

Reports never contain your favourites or what you search for, and are not
used for advertising. Google keeps crash reports for 90 days. How Google
handles Firebase data: <https://firebase.google.com/support/privacy>.

## Usage statistics (Google Analytics for Firebase)

The app uses **Google Analytics for Firebase** (Google) to count users,
sessions, screens viewed and the stability of each version. The data
includes: a random ID for each installation (app instance ID) that is not
tied to your name, email or advertising identifier and changes when you
reinstall the app; usage events (first open, sessions, screens viewed;
opening a song; a search, with only its type (by name, author, lyrics…) and
whether it found songs; a song request sent; the prompt to rate the app); ad
events (which ad network was asked, whether it had an ad, which ad was
shown and its estimated revenue); device model, operating system version, app version and language;
and approximate location (country, city) derived from the IP address, no
GPS. The app never sends your favourites, the words you search for or the content of
your song requests to Analytics.
How Google handles Firebase data: <https://firebase.google.com/support/privacy>.

## Ad configuration (Firebase Remote Config)

The app downloads its ad configuration — which ad networks are used, in what
order and how far apart — through **Firebase Remote Config** (Google), so we
can change it without releasing an update. The request carries a random
Firebase installation ID, not tied to your identity, used to pick the
configuration to return. The configuration holds only ad settings and no
information about you. How Google handles Firebase data:
<https://firebase.google.com/support/privacy>.

## Advertising

The app shows banner and full-screen ads through the ad networks below. It
asks one network at a time; the next network is asked only when the previous
one has no ad. Which networks are used, and in what order, can change through
the configuration described above.

The app does **not** request App Tracking Transparency permission, so no
network can read your advertising identifier (IDFA). The app does not request
location permission either, so no network can use GPS.

### Unity LevelPlay (Unity, formerly ironSource)

According to Unity's disclosure, the SDK may collect: device identifiers used
for advertising, advertising and ad interaction data (which ads were shown or
tapped), and performance data. It comes with the Unity Ad Quality library,
which uses device identifiers, performance and diagnostic data to check the
quality of the ads shown.

LevelPlay gets ads from the Unity Ads network, also run by Unity. According to
Unity's disclosure, the Unity Ads SDK may collect: country-level approximate
location, device and user identifiers, advertising, ad interaction and other
usage data, purchase history (this app sells nothing in the app), performance
data such as the SDK's start-up speed and energy use, device information
(language, make, model, screen size, connection type), and what you send if
you report an ad. Unity uses this data for advertising, analytics and to run
the SDK.

Learn more: [Unity Game Player and App User Privacy Policy](https://unity.com/legal/game-player-and-app-user-privacy-policy)

### Google AdMob

According to Google's disclosure, the Google Mobile Ads SDK (AdMob) may
collect: approximate location derived from the IP address, device identifiers
used for advertising, ad interaction data (which ads were shown or tapped),
and diagnostic data (crashes, performance). Google uses this data for
advertising, ad measurement and analytics.

Learn more: [Google Privacy Policy](https://policies.google.com/privacy) ·
[How Google uses information from apps that use its services](https://policies.google.com/technologies/partner-sites)

### The EEA, the UK and Switzerland

For users in these regions the app asks for your choice with a Google consent
form (User Messaging Platform) on first launch. Until you answer, the app shows
no ads and starts no advertising SDK. If you consent, ads may be personalised;
if you do not, the app still shows ads, but not personalised ones. Firebase
Analytics follows the same choice, and runs with consent denied until you
choose. You can change your choice at any time under "Quyền riêng tư" (Privacy)
in the app menu. Google determines whether you are in these regions from the
device's IP address. The app also infers the region from the App Store account
country and the region and time zone set on the device, so that ads can be
turned off there when you cannot be asked; the app does not use location.

## Children

The app is not directed at children under 13, and we do not knowingly collect
data from children.

## Your rights

We do not store your personal data, so there is nothing for us to provide,
correct or delete. For advertising data processed by Unity or Google, use
each party's tools linked above or reset your advertising identifier in your
device's Settings. For any question, contact us.

## Changes

If the way the app handles data changes, this policy will be updated at the
same address with a new effective date.

## Contact

Luan Vo — email: [hadosolution@gmail.com](mailto:hadosolution@gmail.com)

"Send feedback" in Settings opens your mail app with a message to that
address, prefilled with the app version, the iOS version and the device model
to help us support you. The app never sends it by itself: you review, edit and
decide whether to send it. We use the emails you send only to reply to you.
