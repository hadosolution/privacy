<!--
Nội dung chính sách quyền riêng tư tác giả đăng tại
https://hadosolution.github.io/privacy/spotmyname/ (quyết định 34). App mở URL đó, không đọc file này.
Sửa ở đây rồi đăng lại khi app thu thập thêm dữ liệu hoặc thêm SDK, và đổi ngày hiệu lực. Chỉ nêu
những gì bản phát hành đang có (conventions.md § Chính sách quyền riêng tư): tính năng chưa bật
thì thêm vào lúc bật.
-->

# Chính sách quyền riêng tư — SpotMyName

*Hiệu lực từ: 01/01/2027*

SpotMyName ("ứng dụng") do Hadoso phát triển. Trang này nói rõ ứng dụng dùng dữ liệu gì,
vì sao, và bạn kiểm soát nó thế nào.

## Camera và hình ảnh

- Ứng dụng dùng camera để đọc chữ trên backdrop và tìm tên bạn nhập.
- Mọi việc nhận dạng chữ chạy **ngay trên máy**. Hình ảnh từ camera không được gửi đi, không
  được lưu lại, và chúng tôi không xem được.
- Ảnh chỉ được lưu khi bạn bấm **Chụp ảnh**: ảnh vào Thư viện ảnh của máy bạn. Ứng dụng chỉ
  xin quyền *thêm* ảnh, không đọc ảnh có sẵn của bạn.

## Tên bạn nhập

Danh sách tên và hai tuỳ chọn so khớp được lưu **trên máy bạn** để lần sau mở lại không phải
nhập lại. Chúng không được gửi đến chúng tôi hay bên nào khác. Gỡ ứng dụng là xoá hết.

## Quảng cáo

Ứng dụng miễn phí và hiện một banner quảng cáo ở đầu màn hình. Quảng cáo đến từ **Google AdMob**
(Google) trước; khi AdMob không có quảng cáo thì đến từ **Unity LevelPlay** (Unity, trước đây là
ironSource), vốn lấy quảng cáo từ mạng của chính nó và từ **Unity Ads**, cũng của Unity.

Theo khai báo của Google và Unity, các SDK này có thể thu thập:

- mã nhận dạng thiết bị dùng cho quảng cáo (Advertising ID và App set ID trên Android; trên iOS
  là mã riêng của nhà phát triển, vì ứng dụng không xin quyền theo dõi);
- vị trí ước lượng suy ra từ địa chỉ IP (ứng dụng không có quyền vị trí);
- quảng cáo nào được hiển thị và tương tác của bạn với quảng cáo;
- thông tin thiết bị (hãng, đời máy, hệ điều hành, ngôn ngữ, loại kết nối) và dữ liệu hiệu năng,
  chẩn đoán của SDK và của ứng dụng (gồm nhật ký sự cố, thời gian mở ứng dụng);
- trên Android, danh sách một số ứng dụng chợ ứng dụng có trên máy, để ghi nhận lượt cài từ quảng
  cáo.

Google và Unity dùng dữ liệu này để hiển thị quảng cáo, đo lường, phân tích và chống gian lận.

- Cách Google dùng dữ liệu từ ứng dụng của đối tác: https://policies.google.com/technologies/partner-sites
- Cách Unity xử lý dữ liệu: https://unity.com/legal/game-player-and-app-user-privacy-policy

Ứng dụng **không** xin quyền theo dõi (App Tracking Transparency) trên iOS, nên không mạng nào
đọc được IDFA của bạn.

Ở Khu vực Kinh tế châu Âu, Vương quốc Anh và Thụy Sĩ, ứng dụng hỏi lựa chọn của bạn bằng form
đồng ý của Google (**Google User Messaging Platform**) trước khi hiện quảng cáo, và không khởi động
thư viện quảng cáo nào trước khi bạn trả lời. Để biết có cần hỏi hay không, form này gửi địa chỉ IP
của bạn tới Google. Bạn đổi lựa chọn bất cứ lúc nào ở **Cài đặt › Lựa chọn quyền riêng tư quảng
cáo**. Từ chối thì bạn vẫn có thể thấy quảng cáo, loại không cá nhân hoá.

Trong ba ngày đầu sau khi cài, ứng dụng không hiện quảng cáo và không khởi động thư viện quảng cáo.

Cấu hình quảng cáo (mạng nào được dùng, bật hay tắt) được tải qua **Firebase Remote Config**
(Google), kèm mã cài đặt Firebase, quốc gia, ngôn ngữ, múi giờ và phiên bản hệ điều hành. Dữ liệu
này không dùng cho quảng cáo.

## Báo cáo sự cố

Khi ứng dụng gặp lỗi và phải đóng, ứng dụng gửi một báo cáo sự cố qua **Firebase Crashlytics**
(Google) để chúng tôi tìm và sửa lỗi. Báo cáo gồm:

- thông tin về lỗi (vị trí trong mã nguồn, thời điểm);
- loại thiết bị, phiên bản hệ điều hành, phiên bản ứng dụng, bộ nhớ và dung lượng còn trống;
- một mã cài đặt ngẫu nhiên của Firebase (Firebase installation ID), không gắn với danh tính
  của bạn và đổi khi bạn cài lại ứng dụng.

Báo cáo không chứa tên bạn nhập, hình ảnh camera hay ảnh đã chụp, và không dùng cho quảng cáo.
Google lưu báo cáo sự cố trong 90 ngày. Cách Google xử lý dữ liệu Firebase:
https://firebase.google.com/support/privacy

## Trẻ em

Ứng dụng không dành cho trẻ dưới 13 tuổi tự sử dụng và không cố ý thu thập dữ liệu của trẻ em.

## Liên hệ

Câu hỏi về quyền riêng tư: hadosolution@gmail.com

---

# Privacy Policy — SpotMyName

*Effective: January 1, 2027*

SpotMyName ("the app") is made by Hadoso. This page explains what data the app uses, why, and
how you control it.

## Camera and images

- The app uses the camera to read text on a backdrop and find the names you enter.
- All text recognition runs **on your device**. Camera images are never sent anywhere, never
  stored, and we cannot see them.
- A photo is saved only when you tap **Take photo**, into your device's photo library. The app
  asks only for permission to *add* photos and never reads your existing photos.

## Names you enter

Your list of names and the two matching options are stored **on your device** so you don't have
to type them again. They are not sent to us or anyone else. Deleting the app deletes them.

## Advertising

The app is free and shows one banner ad at the top of the screen. Ads come from **Google AdMob**
(Google) first; when AdMob has no ad they come from **Unity LevelPlay** (Unity, formerly
ironSource), which serves ads from its own network and from **Unity Ads**, also by Unity.

According to Google's and Unity's disclosures, these SDKs may collect:

- your device's advertising identifiers (Advertising ID and App set ID on Android; on iOS the
  developer-scoped identifier, because the app does not ask for tracking permission);
- approximate location derived from your IP address (the app has no location permission);
- which ads are shown and how you interact with them;
- device information (manufacturer, model, operating system, language, connection type) and
  performance and diagnostics data of the SDK and the app (including crash logs and app launch
  time);
- on Android, a list of some app-store apps on the device, to attribute installs from ads.

Google and Unity use this data to serve ads, measure and analyse them, and prevent fraud.

- How Google uses data from its partners' apps: https://policies.google.com/technologies/partner-sites
- How Unity handles data: https://unity.com/legal/game-player-and-app-user-privacy-policy

The app does **not** ask for tracking permission (App Tracking Transparency) on iOS, so no ad
network can read your IDFA.

In the European Economic Area, the UK and Switzerland the app asks for your choice with Google's
consent form (**Google User Messaging Platform**) before showing ads, and starts no ads library
before you answer. To know whether it has to ask, the form sends your IP address to Google. You can
change your choice at any time under **Settings › Ad privacy choices**. If you decline you may
still see ads, of the non-personalised kind.

For the first three days after installing, the app shows no ads and does not start any ads library.

The ad configuration (which networks are used, on or off) is fetched through **Firebase Remote
Config** (Google), together with a Firebase installation ID, country, language, time zone and
operating system version. This data is not used for advertising.

## Crash reports

When the app hits an error and has to close, it sends a crash report through **Firebase
Crashlytics** (Google) so we can find and fix the bug. A report contains:

- details about the error (where in the code, when it happened);
- device model, operating system version, app version, free memory and storage;
- a random Firebase installation ID that is not tied to your identity and changes when you
  reinstall the app.

Reports never contain the names you enter, camera images or photos you took, and are not used
for advertising. Google keeps crash reports for 90 days. How Google handles Firebase data:
https://firebase.google.com/support/privacy

## Children

The app is not meant for children under 13 to use on their own and does not knowingly collect
children's data.

## Contact

Privacy questions: hadosolution@gmail.com
