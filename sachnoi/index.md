---
title: Chính sách quyền riêng tư – Sách Nói Hay
---

# Chính sách quyền riêng tư của ứng dụng Sách Nói Hay

*Có hiệu lực từ ngày 28/12/2026.* [English version below](#privacy-policy-english).

Chính sách này giải thích ứng dụng Android **Sách Nói Hay** (mã ứng dụng `com.hadoso.sachnoi`)
do **HaDoSolution** phát triển (sau đây gọi là "chúng tôi") thu thập, sử dụng và chia sẻ dữ liệu
nào khi bạn dùng ứng dụng. Chính sách chỉ áp dụng cho ứng dụng này.

## 1. Tóm tắt

- Ứng dụng **không có tài khoản** và **không hỏi** tên, email hay số điện thoại của bạn.
- Danh sách nghe gần đây, chỗ đang nghe dở, dấu trang và tốc độ phát **lưu trên máy của bạn**.
  Firebase Analytics nhận sự kiện bắt đầu nghe, thời lượng đã nghe, lỗi phát và nghe hết chương,
  kèm mã sách và số chương, như mô tả ở mục 4.2.
- Ứng dụng **có quảng cáo** do Unity LevelPlay (gồm ironSource Ads và Unity Ads) cung cấp. Unity
  và Google Firebase thu một số dữ liệu thiết bị, như mã quảng cáo (Advertising ID), như mô tả ở
  mục 4.
- Chúng tôi **không bán** dữ liệu của bạn.

## 2. Dữ liệu lưu trên máy của bạn

Những dữ liệu sau được lưu trong bộ nhớ của ứng dụng trên máy bạn, **không gửi về máy chủ của
chúng tôi**, trừ những chỗ ghi rõ:

- Danh sách sách đã nghe gần đây, chương và vị trí đang nghe dở, phần trăm đã nghe.
- Dấu trang và ghi chú bạn tự viết cho dấu trang.
- Tốc độ phát và các lựa chọn trong màn Cài đặt.
- Bản lưu danh mục và danh sách sách, để mở ứng dụng nhanh hơn.
- Mã truy cập (token) dùng để gọi máy chủ của ứng dụng.
- Danh sách sách bạn đã yêu cầu và tiến độ của từng yêu cầu, cùng một mã cài đặt ngẫu nhiên. Mã này
  được gửi về máy chủ khi bạn yêu cầu sách, như mô tả ở mục 3.

Nếu bạn bật sao lưu của Android, hệ điều hành có thể đưa các dữ liệu trên (trừ mã truy cập, danh
sách yêu cầu và mã cài đặt) vào bản sao lưu trong tài khoản Google của chính bạn. Gỡ ứng dụng hoặc
chọn "Xoá dữ liệu" trong phần cài đặt ứng dụng của Android sẽ xoá toàn bộ dữ liệu này.

## 3. Dữ liệu gửi tới máy chủ của chúng tôi

Để hiển thị và phát sách, ứng dụng kết nối tới máy chủ của chúng tôi. Các yêu cầu này gồm:

- **Nội dung bạn xem:** danh mục, danh sách sách, chi tiết sách và các chương bạn mở.
- **Từ khoá tìm kiếm** bạn nhập vào ô tìm kiếm.
- **Yêu cầu sách mới:** tên sách, tác giả và người đọc mà bạn điền vào form "Yêu cầu sách mới".
  Form này không hỏi thông tin cá nhân. Mỗi lần bạn bấm Gửi, yêu cầu mang thêm một mã ngẫu nhiên
  riêng cho lần gửi đó, để bấm "Thử lại" không tạo ra yêu cầu trùng.
- **Mã cài đặt ngẫu nhiên:** ứng dụng tự sinh mã này khi bạn yêu cầu sách lần đầu, gửi kèm yêu cầu
  cùng số phiên bản ứng dụng, và gửi lại khi hỏi tiến độ, để báo cho bạn biết khi sách đã có. Mã
  không lấy từ phần cứng hay tài khoản của bạn, không dùng cho quảng cáo và không chia sẻ cho bên
  thứ ba. Gỡ ứng dụng hoặc xoá dữ liệu ứng dụng thì mã trên máy bạn mất, và lần sau là một mã khác;
  các yêu cầu đã gửi vẫn được lưu trên máy chủ kèm mã cũ.

Như mọi kết nối Internet, máy chủ nhận được **địa chỉ IP** của bạn và ghi nhật ký truy cập (thời
gian, đường dẫn, địa chỉ IP) để vận hành, chống lạm dụng và xử lý sự cố. Nhật ký chỉ được giữ
trong thời gian ngắn. Mọi yêu cầu ứng dụng gửi tới máy chủ đều kèm số phiên bản của ứng dụng, để
máy chủ biết bản nào cần cập nhật. Ứng dụng không gửi kèm tên, email hay danh bạ của bạn.

Mọi kết nối tới máy chủ đều được mã hoá bằng HTTPS. Đường dẫn âm thanh có chữ ký và hết hạn sau
một thời gian ngắn.

## 4. Dịch vụ của bên thứ ba

### 4.1. Quảng cáo: Unity LevelPlay (ironSource Ads, Unity Ads)

Ứng dụng hiển thị quảng cáo banner và quảng cáo toàn màn hình qua **Unity LevelPlay**, thuộc Unity
Technologies. LevelPlay chọn quảng cáo từ hai mạng của Unity là **ironSource Ads** và **Unity
Ads**. Để chọn, đo lường quảng cáo và chống gian lận quảng cáo, các thư viện này có thể thu:

- Mã quảng cáo Android (Advertising ID), khi có, và các mã thiết bị khác của thư viện (như App
  set ID).
- Địa chỉ IP và vị trí gần đúng suy ra từ địa chỉ IP. Ứng dụng **không xin quyền vị trí**, nên
  không có vị trí chính xác.
- Thông tin thiết bị (hãng, model, phiên bản Android, ngôn ngữ, nhà mạng) và tương tác với quảng
  cáo (lượt hiển thị, lượt bấm).
- Thời gian bạn dùng ứng dụng, để đo mức quay lại và chọn quảng cáo phù hợp hơn.
- Thông tin về ứng dụng đã cài trên máy: Unity Ads kiểm máy có những chợ ứng dụng nào (như Google
  Play, Samsung Galaxy Store), để đo lượt cài đặt từ quảng cáo.
- Dữ liệu chẩn đoán và hiệu năng của thư viện, để sửa lỗi.

Ở Khu vực Kinh tế châu Âu (EEA), Vương quốc Anh và Thuỵ Sĩ, ứng dụng **không hiển thị quảng cáo**
và không khởi động thư viện quảng cáo nào, vì ở đó cần sự đồng ý của bạn mà ứng dụng chưa có cách
hỏi. Ứng dụng nhận biết vùng từ thẻ SIM, nhà mạng, cài đặt vùng và múi giờ của máy, chỉ trên máy
của bạn. Ứng dụng không bao giờ tự đồng ý thay bạn. Cách Unity xử lý dữ liệu được mô tả trong
[chính sách quyền riêng tư của Unity](https://unity.com/legal/privacy-policy).

### 4.2. Phân tích, báo lỗi và cấu hình: Google Firebase

- **Firebase Analytics** thu mã phiên bản cài đặt (app-instance ID), mã quảng cáo Android, vị
  trí gần đúng suy ra từ IP và các sự kiện sử dụng: mở ứng dụng, màn hình đã xem, phiên dùng;
  sách bạn bắt đầu nghe và chương bạn nghe hết (mã sách, số chương); mốc thời lượng bạn đã nghe một
  sách (1, 5, 15 phút, kèm mã sách); lần một sách không phát được (mã sách, nhóm nguyên nhân) hay danh
  sách sách không tải được (nhóm nguyên nhân); số kết quả của một lần tìm
  kiếm (không gửi từ khoá bạn gõ); việc gửi một yêu cầu sách; lần ứng dụng mời bạn đánh giá; và
  sự kiện quảng cáo (khởi tạo, tải, hiển thị, doanh thu ước tính của lượt hiển thị).
  Chúng tôi dùng chúng để biết tính năng nào được dùng và cải thiện ứng dụng. Ở EEA, Vương quốc
  Anh và Thuỵ Sĩ, Firebase Analytics **bị tắt**, như quảng cáo ở mục 4.1.
- **Firebase Crashlytics** thu thông tin khi ứng dụng bị lỗi: nội dung lỗi, trạng thái ứng dụng
  lúc lỗi, thông tin thiết bị và mã cài đặt của Crashlytics (Crashlytics installation ID, một mã
  khác với mã cài đặt ngẫu nhiên ở mục 3). Chúng tôi dùng chúng để sửa lỗi.
- **Firebase Remote Config** cho phép chúng tôi đổi cấu hình của ứng dụng, như cách sắp xếp
  quảng cáo, mà không cần phát hành bản mới. Khi tải cấu hình, thư viện gửi mã cài đặt Firebase
  (Firebase installation ID), mã quốc gia, ngôn ngữ, múi giờ, phiên bản Android và phiên bản ứng
  dụng. Việc này diễn ra ở mọi vùng, kể cả EEA, Vương quốc Anh và Thuỵ Sĩ; ở các vùng đó
  Firebase Analytics bị tắt nên Remote Config không nhận dữ liệu phân tích nào.

Google xử lý dữ liệu này theo [chính sách quyền riêng tư của Google](https://policies.google.com/privacy)
và [điều khoản về dữ liệu của Firebase](https://firebase.google.com/support/privacy).

## 5. Góp ý qua email

Khi bạn chọn "Góp ý" trong ứng dụng, ứng dụng mở ứng dụng email trên máy bạn và điền sẵn phiên
bản Android, phiên bản ứng dụng, hãng và model máy, để chúng tôi hỗ trợ dễ hơn. Bạn có thể xem và
xoá các thông tin này trước khi gửi. Email chỉ được gửi khi bạn bấm gửi. Chúng tôi dùng email đó
để trả lời bạn và không dùng vào mục đích khác.

## 6. Quyền trên thiết bị

| Quyền | Dùng để |
|---|---|
| Internet, trạng thái mạng | Tải danh sách sách và phát âm thanh |
| Thông báo, dịch vụ nền phát nhạc, giữ máy thức | Điều khiển phát từ thanh thông báo và tiếp tục phát khi tắt màn hình |
| Mã quảng cáo (`AD_ID`), App set ID và các quyền quảng cáo của Android | Quảng cáo và phân tích, như mục 4 |

Ứng dụng không xin quyền vị trí, danh bạ, micro, máy ảnh hay quyền đọc ảnh và tệp trên máy.

## 7. Chia sẻ dữ liệu

- Chúng tôi **không bán** dữ liệu cá nhân.
- Dữ liệu chỉ được chia sẻ với các bên ở mục 4, đúng mục đích đã nêu.
- Chúng tôi có thể cung cấp dữ liệu khi cơ quan nhà nước có thẩm quyền yêu cầu theo quy định
  pháp luật.

## 8. Lựa chọn của bạn

- **Đặt lại hoặc xoá mã quảng cáo:** vào Cài đặt Android > Google > Quảng cáo (tên mục có thể
  khác tuỳ máy). Sau khi xoá, quảng cáo không còn được cá nhân hoá theo mã đó.
- **Xoá dữ liệu trên máy:** gỡ ứng dụng hoặc chọn "Xoá dữ liệu" trong phần cài đặt ứng dụng.
- **Yêu cầu khác về dữ liệu:** gửi email tới địa chỉ ở mục 11. Với dữ liệu do các bên quảng cáo
  thu, bạn cũng có thể liên hệ trực tiếp Unity qua privacy@unity3d.com.

## 9. Trẻ em

Ứng dụng không dành cho trẻ em dưới 13 tuổi, và chúng tôi không cố ý thu dữ liệu của trẻ em. Nếu
bạn biết một trẻ em đã cung cấp dữ liệu cho chúng tôi, hãy liên hệ để chúng tôi xoá.

## 10. Thay đổi chính sách

Khi chính sách thay đổi, chúng tôi cập nhật trang này và ngày hiệu lực ở đầu trang. Những thay đổi
quan trọng sẽ được thông báo trong ghi chú phát hành của ứng dụng.

## 11. Liên hệ

HaDoSolution, email: **hadosolution@gmail.com**

---

<a id="privacy-policy-english"></a>

# Privacy Policy – Sách Nói Hay (English)

*Effective 28 December 2026.* This policy covers the Android app **Sách Nói Hay**
(`com.hadoso.sachnoi`), developed by **HaDoSolution**. This summary follows the Vietnamese
version above, which prevails if they differ.

- **No account.** The app does not ask for your name, email or phone number.
- **Kept on your device:** listening history, playback position, bookmarks and notes,
  playback speed, settings, a cached catalogue, an API access token, and your book requests with a
  random installation ID. Android backup may include these (except the token, the requests and the
  installation ID) in your own Google account backup. Uninstalling or clearing
  the app's data removes them. Firebase Analytics receives listening events by book ID and
  chapter number, as described below.
- **Sent to our servers** (over HTTPS): what you browse and play, search terms, and book requests (title, author, narrator).
  Every request to our servers carries the app version, so the server knows which versions need an
  update. A book request also carries a random ID for that one submission, so that retrying does not
  create a duplicate, and a random installation ID that the app creates at your
  first request; the app sends the ID again to check progress, so it can tell you when the book is
  available. The ID is not derived from your device or account, is not used for ads and is not shared
  with third parties. Clearing the app's data or uninstalling removes it from your device; requests
  already sent stay on our servers with the old ID.
  Servers receive your IP address and keep short-lived access logs for operation and abuse
  prevention.
- **Advertising – Unity LevelPlay (ironSource Ads, Unity Ads):** banner and full-screen ads through
  LevelPlay, which picks ads from Unity's two networks, ironSource Ads and Unity Ads. Their SDKs may
  collect the Android Advertising ID and other SDK device IDs (such as the App set ID), IP address and coarse location derived from it (the app requests no
  location permission), device information, ad interactions, app usage time, which app stores are installed on the device (Unity
  Ads, to attribute installs) and SDK diagnostics, for ad delivery, measurement and fraud
  prevention. In the EEA, the UK and
  Switzerland the app shows no ads, starts no ad SDK and turns Firebase Analytics off, because
  consent is required there and the app has no way to ask yet; the region is inferred on your
  device from the SIM, network operator, region setting and time zone. The app never consents on
  your behalf. See the [Unity privacy policy](https://unity.com/legal/privacy-policy).
- **Analytics, crash reporting and configuration – Google Firebase:** Analytics collects an app-instance ID,
  the Advertising ID, coarse location from IP and usage events (app opens, screens, sessions;
  the book you start and the chapters you finish, as book ID and chapter number; how long you have
  listened to a book (1, 5 and 15 minute marks, with the book ID); a book that fails to play (book ID and
  a general cause) or a book list that fails to load (a general cause); the number of
  search results, never the search terms; book requests sent; review prompts; ad events such as
  loads, impressions and estimated revenue); Crashlytics collects crash
  traces, app state, device information and a Crashlytics installation ID (a different identifier
  from the random installation ID above). Remote Config lets us
  change app settings, such as ad ordering, without a new release; when fetching them it sends the
  Firebase installation ID, country code, language, time zone, Android version and app version.
  This happens in every region, including the EEA, the UK and Switzerland, where Analytics stays
  off so Remote Config receives no analytics data. See the
  [Google Privacy Policy](https://policies.google.com/privacy).
- **Feedback email:** the app pre-fills your Android version, app version and device model in
  your own email app; you can edit it before sending.
- **We do not sell personal data.** Data is shared only with the providers above for the stated
  purposes, or when required by law.
- **Your choices:** reset or delete your Advertising ID in Android settings; clear the app's data;
  email us for other requests, or contact Unity at privacy@unity3d.com.
- **Children:** the app is not directed to children under 13.
- **Contact:** HaDoSolution, hadosolution@gmail.com
