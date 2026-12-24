*Bản tiếng Việt trước, bản tiếng Anh ngay sau — English version below.*

# Chính sách quyền riêng tư của Lời Vọng Cổ

Có hiệu lực từ 28/10/2026. Cập nhật lần cuối ngày 24/12/2026.

Lời Vọng Cổ là ứng dụng tra cứu lời vọng cổ, cải lương xem được khi không có mạng, do
**HaDoSolution** phát hành trên Google Play. Chính sách này nói rõ app lưu gì trên máy bạn, gửi gì
ra ngoài, gửi cho ai, và bạn thay đổi điều đó bằng cách nào.

Chính sách áp dụng cho **phiên bản 3.0.0 trở đi**. Một số máy còn
chạy phiên bản 2.6; chỗ nào phiên bản 2.6 làm khác, chính sách ghi rõ ở đó. Phiên bản
3.1.0 đổi mạng quảng cáo và cách làm ở châu Âu (mục 2); chỗ nào các bản 3.0.x làm khác, chính sách
cũng ghi rõ. Bạn xem phiên bản đang dùng ở *Cài đặt → Thông tin ứng dụng → Phiên bản*.

## Tóm tắt

- App **không có tài khoản** và không bao giờ hỏi tên, email, số điện thoại hay bất kỳ thông tin
  nào để nhận ra bạn.
- Bài yêu thích, lịch sử xem, lịch sử tìm kiếm và cài đặt **nằm trên máy bạn**. Chúng tôi không có
  bản sao nào.
- App hiện **quảng cáo** của Unity LevelPlay (Google AdMob có thể được bật lại), gửi **số liệu sử
  dụng** cho Google Analytics for Firebase, **báo cáo sự cố** cho Firebase Crashlytics, và lấy
  **cấu hình quảng cáo** từ Firebase Remote Config.
- **Ở Khu vực Kinh tế Châu Âu, Vương quốc Anh và Thuỵ Sĩ, app không hiện quảng cáo** và đặt Google
  Analytics ở trạng thái từ chối (mục 2, 3).
- Khi bạn **gửi yêu cầu bài hát**, nội dung bạn gõ được gửi về máy chủ của chúng tôi, kèm một mã
  ngẫu nhiên của lần cài để app báo cho bạn khi bài đã có (mục 5).
- App **tải dữ liệu bài hát mới** từ máy chủ của chúng tôi hoặc từ GitHub; việc tải không gửi
  mã nào nhận ra bạn (mục 6).
- Chúng tôi **không bán** dữ liệu của bạn cho ai.

## 1. Dữ liệu lưu trên máy bạn

App lưu trong bộ nhớ riêng của nó trên máy:

- bộ lời bài hát đi kèm app, và các bản dữ liệu mới app đã tải về (mục 6);
- bài bạn đánh dấu yêu thích, và các bài bạn đã mở cùng thời điểm mở;
- các từ khoá bạn đã tìm;
- các yêu cầu bài hát bạn đã gửi, trạng thái máy chủ báo về, và bước nào app đã báo cho bạn;
- cài đặt: cỡ chữ, số bài hiển thị, hiện hay ẩn nút yêu cầu bài hát, tự tải dữ liệu mới.

Những dữ liệu này không được gửi cho chúng tôi. Bạn xoá lịch sử tìm kiếm và lịch sử đã xem ở màn
*Cài đặt*. Muốn xoá hết, hãy gỡ app hoặc vào *Cài đặt Android → Ứng dụng → Lời Vọng Cổ → Bộ nhớ →
Xoá dữ liệu*.

**Sao lưu khi đổi máy.** Nếu bạn bật sao lưu của Android (*Cài đặt Android → Google → Sao lưu*),
Android tự sao lưu bài yêu thích, lịch sử, các yêu cầu bài hát đã gửi và cài đặt của app vào tài
khoản Google **của bạn**, và chép chúng sang máy mới khi bạn chuyển máy. Bản sao lưu do Google lưu
giữ theo cài đặt của bạn; chúng tôi không đọc được nó. Bộ lời bài hát không được sao lưu vì máy mới
tải lại cùng app.

*Phiên bản 2.6:* không dùng sao lưu của Android. Mục *Sao lưu* trong màn Cài đặt ghi danh sách bài
yêu thích ra một tệp ở thư mục gốc của bộ nhớ chung — nơi ứng dụng khác có quyền đọc bộ nhớ cũng
đọc được; tệp chỉ chứa danh sách bài. Từ Android 10 trở đi, Android không cho app ghi vào đó nữa,
nên mục này không còn tạo ra tệp nào.

## 2. Quảng cáo — Unity LevelPlay, Google AdMob

App hiện một dải quảng cáo ở cuối danh sách bài và màn xem lời, và một quảng cáo toàn màn hình
trước khi mở màn *Yêu cầu bài hát*. Quảng cáo đến từ **Unity LevelPlay**, nền tảng quảng cáo của
Unity; từ phiên bản 3.2.0, LevelPlay lấy quảng cáo từ hai mạng của Unity là ironSource Ads và Unity
Ads. **Google AdMob** có thể được bật lại thay cho LevelPlay mà không cần bản cập nhật. SDK của một
mạng chỉ khởi động khi tới lượt mạng đó. Để hiện và đo quảng cáo, SDK của mạng đang dùng **tự thu
thập** và gửi cho bên cung cấp mạng:

- địa chỉ IP, có thể dùng để ước đoán vị trí chung (quốc gia, thành phố);
- mã quảng cáo Android (Advertising ID) và mã App set ID;
- tương tác với app và với quảng cáo: mở app, chạm, lượt xem quảng cáo, thời gian dùng app;
- thông tin chẩn đoán về hiệu năng của app và của SDK;
- thông tin về ứng dụng đã cài trên máy (Unity Ads, từ phiên bản 3.2.0): máy có cài một số chợ ứng
  dụng hay không, như Google Play, Samsung Galaxy Store, Xiaomi GetApps, Huawei AppGallery, để mở
  quảng cáo đúng chợ và đo quảng cáo. Từ Android 11, hệ điều hành chỉ cho SDK thấy những ứng dụng nó
  được phép thấy; trên Android 10 trở xuống, SDK có thể thấy mọi ứng dụng đã cài.

App không có quyền vị trí, nên không mạng nào lấy được vị trí chính xác của bạn.

Các bên này dùng dữ liệu để hiện quảng cáo, đo hiệu quả quảng cáo và chống gian lận, và có thể chia
sẻ tiếp cho nhà quảng cáo và đối tác quảng cáo của họ. Cách họ xử lý dữ liệu nằm ở [Chính sách quyền
riêng tư cho người chơi và người dùng ứng dụng của
Unity](https://unity.com/legal/game-player-and-app-user-privacy-policy) và [Cách Google sử dụng
thông tin từ các trang web hoặc ứng dụng sử dụng dịch vụ của
Google](https://policies.google.com/technologies/partner-sites).

**Nếu bạn ở Khu vực Kinh tế Châu Âu, Vương quốc Anh hoặc Thuỵ Sĩ**, từ phiên bản 3.1.0 app không
hiện quảng cáo và không khởi động SDK quảng cáo nào, nên không gửi dữ liệu nào ở mục này; Google
Analytics for Firebase được đặt ở trạng thái từ chối (mục 3). App nhận ra bạn đang ở đó qua quốc gia
của SIM, quốc gia của mạng di động, vùng cài trong máy và múi giờ, **không dùng vị trí**, và xét lại
mỗi khi bạn mở app hoặc quay lại app. Chỉ cần một trong các dấu hiệu đó chỉ vào các nơi này, app coi
như bạn đang ở đó.

*Phiên bản 3.0.x:* quảng cáo chỉ đến từ Google AdMob. Ở Khu vực Kinh tế Châu Âu, Vương quốc Anh và
Thuỵ Sĩ, lần đầu mở app hiện biểu mẫu của Google để bạn đồng ý hoặc từ chối quảng cáo cá nhân hoá
trước khi quảng cáo được tải; bạn đổi lựa chọn ở *Cài đặt → Quyền riêng tư quảng cáo*, và lựa chọn
được chuyển cho Google Analytics for Firebase.

**Ở mọi nơi**, bạn có thể đặt lại hoặc xoá mã quảng cáo ở *Cài đặt Android → Google → Quảng cáo*
(tên mục khác nhau đôi chút giữa các máy); khi mã quảng cáo bị xoá, quảng cáo không còn được cá nhân
hoá theo mã đó.

*Phiên bản 2.6:* quảng cáo chỉ đến từ Google AdMob, không có biểu mẫu đồng ý; cách đặt lại mã quảng
cáo ở trên là cách tắt quảng cáo cá nhân hoá.

## 3. Số liệu sử dụng, báo cáo sự cố và cấu hình từ xa — Google Analytics for Firebase, Firebase Crashlytics, Firebase Remote Config

**Số liệu sử dụng.** Để biết app được dùng thế nào, SDK Google Analytics for Firebase tự gửi cho
Google:

- mã cài đặt ngẫu nhiên (app-instance ID) mà Firebase tự tạo cho mỗi lần cài, và mã quảng cáo
  Android;
- vị trí gần đúng, do Google suy ra từ địa chỉ IP;
- các sự kiện tự động: lần đầu mở app, phiên sử dụng, màn hình đã mở, cập nhật app;
- một lần duy nhất sau khi nâng cấp lên 3.0.0: **số** bài yêu thích và số bài đã xem được chuyển sang
  bản mới, và việc chuyển có thành công không (hỏng thì kèm loại lỗi) — không có tên bài;
- từ bản 3.0.6, khi bạn mở một bài, bấm tìm hay chạm một kết quả tìm, gửi yêu cầu bài hát, hay app
  tải được dữ liệu bài hát mới: chỉ **loại thao tác** — bài mở từ danh sách nào, tìm theo kiểu nào
  (soạn giả, lời, tên bài) và có ra bài không, số bản dữ liệu — không có tên bài hay từ khoá;
- từ bản 3.1.0, diễn biến của quảng cáo: mạng nào được thử, quảng cáo có tải được và được hiện không,
  vì sao một quảng cáo bị bỏ qua, và doanh thu ước tính của mỗi lượt hiển thị.

App không gửi tên bài bạn xem hay từ khoá bạn tìm. Các sự kiện này không chứa tên, email hay bất cứ
thứ gì nhận ra bạn. Chúng tôi chỉ xem chúng ở dạng tổng hợp.

Từ phiên bản 3.1.0, nếu bạn ở Khu vực Kinh tế Châu Âu, Vương quốc Anh hoặc Thuỵ Sĩ (nhận ra như ở mục
2), app báo cho Google Analytics for Firebase rằng bạn **không đồng ý** cho lưu trữ phân tích, lưu
trữ quảng cáo, dữ liệu người dùng cho quảng cáo và quảng cáo cá nhân hoá (chế độ đồng ý — *consent
mode* — của Google), kể cả khi trước đó bạn đã dùng app ở nơi khác. Google xử lý dữ liệu đó theo chế
độ ấy.

*Phiên bản 2.6* gửi thêm: khi bạn mở một bài — tên bài, tên soạn giả và phiên bản app; khi một lần
tìm **không ra bài nào** và từ khoá dài từ 7 ký tự trở lên — từ khoá đó và phiên bản app. Phiên bản
2.6 cũng gửi **số đo hiệu năng** cho Firebase Performance Monitoring: thời gian khởi động và vẽ màn
hình, thời gian và kích thước các lần app gọi mạng (địa chỉ được gọi, mã phản hồi), thông tin thiết
bị (hãng, đời máy, phiên bản Android, loại kết nối) và một mã cài đặt ngẫu nhiên. Phiên bản 3.0.0
không còn Performance Monitoring.

**Báo cáo sự cố.** Khi app gặp lỗi và bị đóng đột ngột, SDK Firebase Crashlytics gửi cho Google một
báo cáo sự cố để chúng tôi tìm và sửa lỗi ấy. Báo cáo gồm:

- dấu vết lỗi (stack trace): đoạn code nào đang chạy lúc lỗi xảy ra;
- thông tin thiết bị: hãng và đời máy, phiên bản Android, bộ nhớ và dung lượng còn trống, hướng
  màn hình, máy đã root hay chưa;
- một mã cài đặt ngẫu nhiên mà Crashlytics tạo cho mỗi lần cài, để đếm bao nhiêu máy gặp cùng một
  lỗi.

Báo cáo không chứa bài yêu thích, từ khoá tìm kiếm hay bất cứ thứ gì bạn gõ.

Đi kèm Crashlytics, SDK Firebase Sessions gửi cho Google một thông báo khi một phiên dùng app bắt đầu,
để tính tỉ lệ phiên không gặp lỗi: tên gói và phiên bản app, phiên bản Android, hãng và đời máy, loại
kết nối mạng, và thời điểm app được mở lên màn hình.

**Cấu hình từ xa.** Từ phiên bản 3.1.0, mỗi khi app khởi động, SDK Firebase Remote Config hỏi Google
cấu hình quảng cáo mới nhất — mạng nào được thử trước — để chúng tôi đổi được cấu hình đó mà không
cần bản cập nhật. Để trả lời, SDK tự gửi cho Google:

- mã quốc gia, do Google suy ra từ địa chỉ IP (hoặc lấy từ Google Analytics for Firebase), ngôn ngữ
  và múi giờ của máy;
- phiên bản Android, tên gói và mã ứng dụng Firebase của app, phiên bản SDK;
- một mã cài đặt ngẫu nhiên (Firebase installation ID) mà Firebase tạo cho mỗi lần cài.

Việc này diễn ra ở mọi nơi, kể cả Khu vực Kinh tế Châu Âu, Vương quốc Anh và Thuỵ Sĩ, vì nó không
hiện hay cá nhân hoá quảng cáo nào. App không dùng Remote Config cho việc gì khác.

## 4. Quyền trên máy

App xin quyền truy cập Internet và trạng thái mạng (để hiện quảng cáo, gửi yêu cầu bài hát và tải dữ
liệu bài hát mới), quyền rung (khi nhấn giữ một bài để lưu yêu thích), và quyền dùng mã quảng cáo
(cho mục 2). SDK quảng cáo khai thêm các quyền quảng cáo của Android (Privacy Sandbox: mã quảng cáo,
đo lường, chủ đề quan tâm). Thư viện chạy việc nền của Android thêm quyền giữ máy thức trong lúc một
lần tải dữ liệu đang chạy, và quyền chạy dịch vụ tiền cảnh mà app không dùng tới. Google Analytics
for Firebase khai quyền đọc nguồn cài đặt từ Google Play (Install Referrer) — app được cài qua đường
dẫn hay chiến dịch nào — để đo nguồn cài đặt. App **không** xin quyền vị trí, quyền đọc bộ nhớ
chung, quyền thông báo hay quyền đọc trạng thái điện thoại, và không đọc số điện thoại, mã IMEI hay
danh bạ của bạn.

*Phiên bản 2.6* xin thêm quyền ghi bộ nhớ chung cho mục sao lưu cũ ở mục 1.

## 5. Yêu cầu bài hát và góp ý

**Yêu cầu bài hát.** Khi bạn bấm *Gửi* ở màn Yêu cầu bài hát, app gửi về máy chủ của HaDoSolution
đúng những gì bạn điền — tên bài, tác giả, ca sĩ, thể loại — cùng tên và phiên bản app, qua
kết nối mã hoá HTTPS. Kèm theo là một **mã ngẫu nhiên app tạo cho mỗi lần cài**, chỉ dùng để tra
trạng thái các yêu cầu bạn đã gửi.

Khi bạn mở app, nếu còn yêu cầu đang được xử lý, app hỏi máy chủ theo mã đó (tối đa mỗi giờ một
lần) yêu cầu nào đã sang bước mới — đã tiếp nhận, đang soạn lời, đã có bài hay không thực hiện được
— rồi báo cho bạn ngay trong app. App **không** gửi thông báo đẩy và không xin quyền thông báo.

Mã này không chứa tên, email hay số điện thoại của bạn; gỡ rồi cài lại app là có mã mới (trừ khi
Android khôi phục bản sao lưu ở mục 1, khi đó máy mới dùng tiếp mã cũ để bạn vẫn theo dõi được yêu
cầu đã gửi). Máy chủ nhận thêm địa chỉ IP của bạn như mọi kết nối Internet. Chúng tôi dùng yêu cầu
để chọn bài bổ sung vào app và báo lại trong app khi bài đã có. Đừng ghi thông tin cá nhân vào các
ô này.

**Góp ý qua email.** Mục góp ý mở ứng dụng email của bạn, với phiên bản Android, phiên bản app, hãng và
đời máy điền sẵn ở cuối thư; bạn xoá được chúng trước khi gửi. Khi bạn gửi, chúng tôi nhận được địa chỉ
email và nội dung thư, và chỉ dùng chúng để trả lời bạn.

**Mời chấm sao.** Sau khi bạn dùng app một thời gian, app có thể nhờ Google Play mở hộp thoại đánh giá.
Hộp thoại đó là của Google Play: điểm và lời bạn viết gửi thẳng cho Google Play, app không nhận được và
không biết bạn có đánh giá hay không.

**Tìm bằng giọng nói.** Nút micro ở ô tìm mở ứng dụng nhận dạng giọng nói có sẵn trên máy bạn. Ứng dụng
đó nghe và xử lý giọng nói theo chính sách của nó; app chỉ nhận lại chữ, dùng như chữ bạn gõ, và không
xin quyền ghi âm.

## 6. Tải dữ liệu bài hát mới

*Từ phiên bản 3.0.0.* Để có bài mới mà không phải chờ bản cập nhật trên Google Play, app kiểm tra
mỗi ngày một lần khi máy có Wi-Fi — hoặc khi bạn bấm *Cập nhật dữ liệu* trong Cài đặt — xem có bản
dữ liệu bài hát mới không, rồi tải về. Bạn tắt việc tự tải ở *Cài đặt → Tự động tải dữ liệu mới*.

Dữ liệu được tải từ máy chủ của HaDoSolution (`api.code2smile.com`), hoặc từ GitHub khi máy chủ của
chúng tôi không trả lời. Đây là các tệp tĩnh: app chỉ xin tệp, **không gửi mã nào về bạn**. Như mọi
kết nối Internet, máy chủ trả tệp — của chúng tôi, hoặc của GitHub, Inc. — nhận địa chỉ IP của máy
bạn, kèm tên và phiên bản app, phiên bản Android và đời máy; GitHub xử lý dữ liệu đó theo [Tuyên bố quyền riêng tư của
GitHub](https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement).
Dữ liệu tải về được ký số và kiểm tra trước khi dùng.

## 7. Chia sẻ dữ liệu

Dữ liệu ở mục 2 đi tới bên cung cấp mạng quảng cáo đang hiện quảng cáo cho bạn — Unity hoặc Google —
và họ có thể chia sẻ tiếp theo chính sách đã dẫn ở đó. Dữ liệu ở mục 3 đi tới Google,
bên cung cấp các dịch vụ ấy. Yêu cầu bài hát và thư góp ý chỉ tới
chúng tôi. Ngoài những gì GitHub nhận khi app tải dữ liệu (mục 6), chúng tôi không gửi dữ liệu
của bạn cho ai khác và không bán nó.

## 8. Bảo mật

Mọi dữ liệu mà các SDK quảng cáo và Firebase gửi đi, mọi yêu cầu bài hát và mọi lần tải dữ liệu bài
hát đều đi qua kết nối mã hoá: app không cho phép kết nối không mã hoá.

## 9. Trẻ em

Lời Vọng Cổ không nhắm tới trẻ em dưới 13 tuổi. Chúng tôi không cố ý thu thập dữ liệu của trẻ dưới
13 tuổi.

## 10. Quyền của bạn

Vì app không có tài khoản, chúng tôi không có cách nào gắn dữ liệu ở mục 2 và 3 với một người cụ
thể. Chúng tôi không cung cấp cách yêu cầu xoá dữ liệu, kể cả yêu cầu bài hát và thư góp ý đã gửi
(mục 5). Bạn vẫn kiểm soát được: xoá lịch sử hoặc toàn bộ dữ liệu trên máy (mục 1), đặt lại mã quảng
cáo (mục 2), tắt tự tải dữ liệu (mục 6). Muốn hỏi Unity hay Google về dữ liệu họ giữ, hãy
dùng cách liên hệ trong chính sách của họ (mục 2). Có câu hỏi về chính sách này, hãy viết cho chúng
tôi theo địa chỉ ở mục 12.

## 11. Thay đổi chính sách

Khi chính sách này đổi, chúng tôi cập nhật trang này và ngày cập nhật ở đầu trang.

## 12. Liên hệ

HaDoSolution — hadosolution@gmail.com

---

# Lời Vọng Cổ Privacy Policy

Effective 28 October 2026. Last updated 24 December 2026.

Lời Vọng Cổ is an offline lyrics app for Vietnamese vọng cổ and cải lương opera songs, published on
Google Play by **HaDoSolution**. This policy explains what the app stores on your device, what it
sends out, who receives it, and how you can change that.

This policy covers **version 3.0.0 and later**. Some devices still run
version 2.6; wherever version 2.6 behaves differently, the policy says so. Version 3.1.0
changes the ad networks and what happens in Europe (section 2); wherever the 3.0.x versions behave
differently, the policy says so too. You can see your version under *Settings → App information →
Version*.

## In short

- The app has **no accounts** and never asks for your name, email, phone number or anything else
  that identifies you.
- Your favourite songs, viewing history, search history and settings **stay on your device**. We
  keep no copy.
- The app shows **ads** from Unity LevelPlay (Google AdMob may be switched back on), sends **usage
  statistics** to Google Analytics for Firebase and **crash reports** to Firebase Crashlytics, and
  fetches its **ad configuration** from Firebase Remote Config.
- **In the European Economic Area, the United Kingdom and Switzerland the app shows no ads** and
  sets Google Analytics to denied (sections 2 and 3).
- When you **request a song**, what you type is sent to our server, with a random per-install code
  the app uses to tell you when the song is ready (section 5).
- The app **downloads new song data** from our server or from GitHub; downloading sends no
  code that identifies you (section 6).
- We **do not sell** your data to anyone.

## 1. Data stored on your device

The app keeps, in its own private storage on your device:

- the lyrics that ship with the app, and any newer song data it has downloaded (section 6);
- the songs you mark as favourites, and the songs you opened and when;
- the words you searched for;
- the song requests you sent, the status the server reported, and which step the app has already
  told you about;
- your settings: text size, number of songs shown, showing or hiding the song request button,
  downloading new data automatically.

None of this is sent to us. You can clear your search history and viewing history in the *Settings*
screen. To erase everything, uninstall the app or go to *Android Settings → Apps → Lời Vọng Cổ →
Storage → Clear data*.

**Backup when you change phones.** If you turn on Android backup (*Android Settings → Google →
Backup*), Android backs up the app's favourites, history, sent song requests and settings to **your**
Google account, and copies them to your new phone when you switch. Google keeps that backup according
to your settings; we cannot read it. The lyrics are not backed up, because the new phone downloads
them with the app.

*Version 2.6:* does not use Android backup. Its *Backup* option in the settings screen writes your
list of favourite songs to a file at the root of shared storage, where other apps allowed to read
storage can read it too; the file holds only the list of songs. From Android 10 onwards Android no
longer lets the app write there, so this option no longer creates any file.

## 2. Ads — Unity LevelPlay, Google AdMob

The app shows a banner at the bottom of the song lists and the lyrics screen, and one full-screen ad
before the *Request a song* screen opens. The ads come from **Unity LevelPlay**, Unity's ad
platform; from version 3.2.0 LevelPlay sources ads from two Unity networks, ironSource Ads and Unity
Ads. **Google AdMob** may be switched back on in place of LevelPlay without an app update. A
network's SDK only starts when that network's turn comes. To serve and measure ads, the SDK of the
network in use **automatically collects** and sends to that network's provider:

- your IP address, which may be used to estimate your general location (country, city);
- your Android advertising ID and app set ID;
- interactions with the app and with ads: app launches, taps, ad views, time spent in the app;
- diagnostic information about the performance of the app and the SDK;
- information about apps installed on your device (Unity Ads, from version 3.2.0): whether certain
  app stores are installed, such as Google Play, Samsung Galaxy Store, Xiaomi GetApps or Huawei
  AppGallery, to open an ad in the right store and to measure ads. From Android 11 the operating
  system only lets the SDK see the apps it is allowed to see; on Android 10 and earlier the SDK can
  see every installed app.

The app has no location permission, so no network can get your precise location.

These providers use the data to serve ads, measure them and prevent fraud, and may share it further
with advertisers and their advertising partners. How they handle it is described in [Unity's Game
Player and App User Privacy Policy](https://unity.com/legal/game-player-and-app-user-privacy-policy)
and [How Google uses information from sites or apps that use our
services](https://policies.google.com/technologies/partner-sites).

**If you are in the European Economic Area, the United Kingdom or Switzerland**, from version 3.1.0
the app shows no ads and starts no ad SDK, so none of the data in this section is sent; Google
Analytics for Firebase is set to denied (section 3). The app recognises that you are there from your
SIM's country, the mobile network's country, the device's region setting and its time zone — **not
from your location** — and checks again each time you open or return to the app. If any one of those
points to these places, the app treats you as being there.

*Version 3.0.x:* ads come only from Google AdMob. In the European Economic Area, the United Kingdom
and Switzerland, the first time you open the app it shows Google's form so you can accept or refuse
personalised ads before any ad is loaded; you can change that choice in *Settings → Quyền riêng tư
quảng cáo* (ad privacy), and it is passed on to Google Analytics for Firebase.

**Everywhere**, you can reset or delete your advertising ID in *Android Settings → Google → Ads* (the
exact menu name varies slightly between devices); once it is deleted, ads are no longer personalised
by that ID.

*Version 2.6:* ads come only from Google AdMob, with no consent form; resetting your advertising ID
as above is how you turn off personalised ads.

## 3. Usage statistics, crash reports and remote configuration — Google Analytics for Firebase, Firebase Crashlytics, Firebase Remote Config

**Usage statistics.** To learn how the app is used, the Google Analytics for Firebase SDK
automatically sends Google:

- a random app-instance ID that Firebase creates for each installation, and your Android
  advertising ID;
- your approximate location, which Google derives from your IP address;
- automatic events: first open, sessions, screens viewed, app updates;
- once, after upgrading to 3.0.0: the **number** of favourite songs and of viewed songs carried over
  to the new version, and whether the move succeeded (if not, the type of error) — no song titles;
- from version 3.0.6, when you open a song, run a search or tap a search result, send a song request,
  or the app downloads new song data: only the **kind of action** — which list the song was opened
  from, which kind of search (lyricist, lyrics, title) and whether it found a song, the data release
  number — with no song titles or search words;
- from version 3.1.0, what happens with ads: which network was tried, whether an ad loaded and was
  shown, why an ad was skipped, and the estimated revenue of each impression.

The app does not send the titles of songs you read or the words you search for. These events contain
no names, email addresses or anything that identifies you. We only look at them in aggregate.

From version 3.1.0, if you are in the European Economic Area, the United Kingdom or Switzerland
(recognised as in section 2), the app tells Google Analytics for Firebase that you **do not consent**
to analytics storage, ad storage, user data for ads and ad personalisation (Google's *consent mode*),
even if you used the app elsewhere before. Google handles that data according to that mode.

*Version 2.6* also sends: when you open a song, its title, its lyricist and the app version; when a
search **finds no song** and the search text is at least 7 characters long, that text and the app
version. Version 2.6 also sends **performance measurements** to Firebase Performance Monitoring:
start-up and screen rendering times, the duration and size of the app's network requests (the
address called and the response code), device information (make, model, Android version, connection
type) and a random installation ID. Version 3.0.0 no longer uses Performance Monitoring.

**Crash reports.** When the app hits an error and closes unexpectedly, the Firebase Crashlytics SDK
sends Google a crash report so that we can find and fix the problem. The report contains:

- a stack trace: which part of the code was running when the error happened;
- device information: make and model, Android version, memory and free storage, screen
  orientation, and whether the device is rooted;
- a random installation ID that Crashlytics creates for each installation, used to count how many
  devices hit the same error.

The report contains no favourites, searches or anything you type.

Alongside Crashlytics, the Firebase Sessions SDK tells Google when a session of using the app starts, to
work out the share of sessions without errors: the app's package name and version, the Android version,
the device's make and model, the type of network connection, and when the app came to the screen.

**Remote configuration.** From version 3.1.0, each time the app starts, the Firebase Remote Config
SDK asks Google for the latest ad configuration — which network to try first — so that we can change
it without an app update. To answer, the SDK automatically sends Google:

- a country code, which Google derives from your IP address (or takes from Google Analytics for
  Firebase), and the device's language and time zone;
- the Android version, the app's package name and Firebase app ID, and the SDK version;
- a random installation ID (Firebase installation ID) that Firebase creates for each installation.

This happens everywhere, including the European Economic Area, the United Kingdom and Switzerland,
because it neither shows nor personalises any ad. The app uses Remote Config for nothing else.

## 4. Device permissions

The app asks for internet and network-state access (to show ads, send song requests and download new
song data), vibration (when you long-press a song to save it as a favourite), and access to the
advertising ID (for section 2). The ad SDKs add Android's advertising permissions (Privacy Sandbox:
advertising ID, attribution, topics). Android's background-work library adds permission to keep the
device awake while a data download is running, and permission to run a foreground service, which the
app does not use. Google Analytics for Firebase declares access to the Google Play install referrer
— which link or campaign the app was installed from — to measure where installs come from. The app
does **not** ask for location, shared-storage, notification or phone-state access, and does not read
your phone number, IMEI or contacts.

*Version 2.6* also asks for write access to shared storage, for the old backup in section 1.

## 5. Song requests and feedback

**Song requests.** When you tap *Send* on the song request screen, the app sends HaDoSolution's
server exactly what you filled in — title, composer, singer, genre — together with the app
name and version, over an encrypted HTTPS connection. With it goes a **random code the app creates
once per install**, used only to look up the status of the requests you sent.

When you open the app and some requests are still being handled, the app asks the server for that
code (at most once an hour) which requests have moved on — accepted, lyrics being written, song
available, or not possible — and tells you inside the app. The app sends **no** push notifications
and does not ask for notification permission.

The code holds nothing about you — not your name, email or phone number — and reinstalling the app
creates a new one (unless Android restores the backup in section 1, in which case the new phone keeps
the old code so you can still follow your requests). Like any internet connection, the server also
sees your IP address. We use requests to choose which songs to add and to tell you in the app when a
song is available. Please do not put personal information in these fields.

**Feedback by email.** The feedback option opens your email app, with the Android version, the app
version and the device's make and model already filled in at the end; you can delete them before sending.
When you send a message we receive your email address and the message, and we use them only to reply to
you.

**Rating invitation.** After you have used the app for a while, it may ask Google Play to open its rating
dialog. That dialog belongs to Google Play: your stars and any review go straight to Google Play, and the
app neither receives them nor knows whether you rated it.

**Voice search.** The microphone button in the search box opens the speech recognition app already on your
device. That app listens to and processes your voice under its own policy; our app only gets the text
back, treats it like text you type, and does not ask for permission to record audio.

## 6. Downloading new song data

*From version 3.0.0.* So that new songs arrive without waiting for an update on Google Play, the app
checks once a day while the device is on Wi-Fi — or when you tap *Update data* in Settings — whether
a newer set of song data exists, and downloads it. You can turn automatic downloads off in *Settings
→ Download new data automatically*.

The data comes from HaDoSolution's server (`api.code2smile.com`), or from GitHub when our server does
not answer. These are static files: the app only asks for the file and **sends no code about you**.
Like any internet connection, the server delivering the file — ours, or GitHub, Inc.'s — sees your
device's IP address, along with the app name and version, the Android version and the device model;
GitHub handles it under the [GitHub General Privacy
Statement](https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement).
Downloaded data is digitally signed and checked before it is used.

## 7. Sharing

The data in section 2 goes to the provider of the ad network serving your ads — Unity or Google —
which may share it further under the policy linked there. The data in section 3 goes to
Google, which provides those services. Song requests and feedback
emails reach only us. Apart from what GitHub sees when the app downloads data (section 6),
we send your data to no one else, and we do not sell it.

## 8. Security

All data sent by the ad SDKs and Firebase, every song request and every song data download travel
over encrypted connections: the app does not allow unencrypted connections.

## 9. Children

Lời Vọng Cổ is not directed at children under 13. We do not knowingly collect data from children
under 13.

## 10. Your rights

Because the app has no accounts, we have no way to link the data in sections 2 and 3 to a particular
person. We do not offer a way to request that data be deleted, including song requests and feedback
emails already sent (section 5). You stay in control: clear your history or all data on your device
(section 1), reset your advertising ID (section 2), and turn off automatic downloads (section 6). To
ask Unity or Google about the data they hold, use the contact details in their policies
(section 2). For any question about this policy, write to us at the address in section 12.

## 11. Changes to this policy

When this policy changes, we update this page and the "last updated" date at the top.

## 12. Contact

HaDoSolution — hadosolution@gmail.com
