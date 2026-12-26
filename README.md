<div align="center">

<img src="images/icon.png" width="112" alt="Biểu tượng DriveLin Studio">

# DriveLin Studio

**Chuyển, nén, sao lưu và giao file giữa máy Mac và Google Drive, gọn trong một cửa sổ.**

Miễn phí, không cần key. Làm cho người quay phim, chụp ảnh và dựng phim.

[**⬇ Tải bản mới nhất cho Mac**](https://github.com/lenguyenduylinh29031992-alt/DriveLin-Studio/releases/latest) · [Tất cả phiên bản](https://github.com/lenguyenduylinh29031992-alt/DriveLin-Studio/releases) · [Góp ý, báo lỗi](https://github.com/lenguyenduylinh29031992-alt/DriveLin-Studio/issues)

<img src="images/chuyen-tep.png" alt="Màn hình Chuyển tệp: máy tính bên trái, Google Drive bên phải">

</div>

## Cài đặt

**Cần có:** máy Mac chip Apple (M1 trở lên). Chưa có bản cho Mac Intel và Windows.

1. Mở trang [bản mới nhất](https://github.com/lenguyenduylinh29031992-alt/DriveLin-Studio/releases/latest), tải tệp có đuôi `-arm64.zip`.
2. Nhấp đôi để giải nén, rồi kéo **DriveLin Studio** vào thư mục **Applications**.
3. Mở app. Lần đầu macOS sẽ chặn, vì app chưa đăng ký chứng nhận nhà phát triển với Apple. Vào **Cài đặt hệ thống › Quyền riêng tư & Bảo mật**, kéo xuống dưới và bấm **Vẫn mở**.

Chỉ tải từ trang này. Mỗi phiên bản đều ghi mã SHA-256 để bạn đối chiếu:

```bash
shasum -a 256 ~/Downloads/DriveLin-Studio-1.3.2-arm64.zip
```

App tự tải và cài bản mới khi có. Muốn tắt, mở mục **Cập nhật** trong app.

## Kết nối Google Drive

App dùng khoá Google của riêng bạn, tạo miễn phí và chỉ làm một lần. Các việc trên máy như nén, giải nén, chép thẻ ra ổ cứng thì không cần bước này.

1. Vào [Google Cloud Console](https://console.cloud.google.com/apis/credentials), tạo một dự án và bật **Google Drive API**.
2. Ở màn hình xin quyền (OAuth consent), chọn **External** và thêm Gmail của bạn vào danh sách người dùng thử.
3. Tạo **OAuth client ID** loại **Desktop app**, rồi tải tệp JSON về.
4. Trong DriveLin, mở **Cài đặt** (góc phải trên), nhập tệp JSON đó và đăng nhập.

Muốn gửi email thẳng từ app thì bật thêm **Gmail API**. Trong Cài đặt có hướng dẫn từng bước.

> Khi dự án Google còn ở chế độ thử nghiệm (Testing), Google có thể bắt đăng nhập lại sau 7 ngày.

## Tính năng

### Chuyển tệp và nén
- Tải lên, tải về, sao chép giữa hai thư mục Drive hoặc giữa hai ổ cứng.
- Rớt mạng thì app chờ, có mạng lại thì chạy tiếp từ chỗ đang dở. Tải xong có so mã MD5.
- Nén ZIP, 7Z, TAR.GZ, TAR: gộp một gói hoặc nén riêng từng mục. Giải nén hàng loạt, đọc được cả RAR.
- Xếp nhiều việc vào hàng chờ, app chạy lần lượt.

### Sao lưu thẻ nhớ
- Chép nhiều thẻ một lượt, mỗi thẻ một thư mục, lưu vào máy hoặc Google Drive.
- Chép vào máy có so mã SHA-256. Nếu cần, nén mỗi thẻ thành một gói.

<img src="images/the-nho.png" alt="Sao lưu hai thẻ nhớ vào ổ cứng">

### Giao file cho khách
- Tải lên Drive, mở quyền xem, gửi link qua email, rồi tự khoá link sau số ngày bạn đặt.
- Xem lại các lần đã giao để gia hạn, khoá ngay hoặc gửi lại.

<p align="center"><img src="images/giao-file.png" width="620" alt="Cửa sổ giao file cho khách"></p>

### Sao lưu tự động
- Đẩy thư mục trên máy lên Drive theo giờ và ngày, chỉ tải tệp mới hoặc đã sửa.
- Lỡ giờ thì app chạy bù khi bạn mở lại. Máy cần đang bật và DriveLin đang mở.

<p align="center"><img src="images/sao-luu-tu-dong.png" width="620" alt="Danh sách thư mục sao lưu tự động"></p>

### Dọn dẹp
- Sắp xếp thư mục theo loại hoặc theo tháng, trên máy và trên Drive. Xem trước được, hoàn tác được.
- Tìm tệp lớn nhất và tệp trùng trên Drive.

### Giao diện sáng và tối, tiếng Việt và tiếng Anh

<img src="images/toi.png" alt="Giao diện tối">

## Lưu ý

- Hãy tự đối chiếu bản sao lưu trước khi format thẻ nhớ.
- Luôn giữ ít nhất hai bản của dữ liệu quan trọng.

## Dữ liệu của bạn

App làm việc thẳng giữa máy bạn và Google, không qua máy chủ trung gian. Mã truy cập tài khoản Google chỉ lưu trên máy bạn, được mã hoá bằng Keychain của macOS.

## Góp ý

Báo lỗi hoặc đề xuất tính năng tại [Issues](https://github.com/lenguyenduylinh29031992-alt/DriveLin-Studio/issues), hoặc viết tới lenguyenduylinh29031992@gmail.com. Bạn có cần bản cho Windows không? Hãy cho mình biết.

## Giấy phép

DriveLin Studio miễn phí sử dụng. Kho này chỉ phát hành gói cài, chưa kèm mã nguồn. Thành phần của bên thứ ba: xem [THIRD_PARTY.md](THIRD_PARTY.md).

DriveLin Studio là sản phẩm độc lập, không thuộc Google. Google Drive và Gmail là nhãn hiệu của Google LLC.

---

<details>
<summary><b>English</b></summary>

**DriveLin Studio** is a free macOS app (Apple silicon) for moving files between your Mac and Google Drive. It uploads and downloads with resume, compresses and extracts archives, backs up several memory cards at once, uploads folders on a schedule, and delivers files to clients with links that lock themselves after a set number of days. The interface is available in Vietnamese and English.

**Install:** download the `-arm64.zip` from the [latest release](https://github.com/lenguyenduylinh29031992-alt/DriveLin-Studio/releases/latest), unzip it and drag the app to Applications. The app is not notarized by Apple, so on first launch go to **System Settings › Privacy & Security** and click **Open Anyway**.

**Google Drive:** the app uses your own free Google OAuth client (type: Desktop app). Import its JSON file in Settings.

</details>
