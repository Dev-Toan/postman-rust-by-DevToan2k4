# Rustman by DevToan

**Ứng dụng gọi và thử API cho Windows 11: mở trong chớp mắt, khoảng 50 MB RAM, một file duy nhất.**

Viết bằng Rust, vẽ giao diện trực tiếp bằng card đồ họa, không kèm trình duyệt. Không cần tài khoản, không đồng bộ lên cloud: mọi thứ nằm trên máy bạn.

### [⬇ Tải về rustman-by-devtoan.exe](https://github.com/Dev-Toan/postman-rust-by-DevToan2k4/raw/main/rustman-by-devtoan.exe)

Không cần cài đặt, không cần quyền quản trị. Tải về, bấm đúp là dùng. Đang dùng Postman? [Mang collection sang](#chuyển-từ-postman-sang) chỉ mất một phút.

Gặp lỗi hoặc muốn có thêm tính năng? [Gửi góp ý tại đây](https://devtoan2k4.vercel.app/toolhub#gop-y=rustman).

![Gửi request và xem kết quả JSON](images/gui-request.png)

## Nhẹ hơn bao nhiêu?

Đo trên cùng một máy (Ryzen 7 5700U, 16 GB RAM, Windows 11), so với Postman 12.38.6:

| | Rustman | Postman |
| --- | --- | --- |
| RAM khi vừa mở | **50 MB** | 916–1.185 MB |
| Số tiến trình | **1** | 5 |
| Thời gian hiện cửa sổ | **khoảng 0,3 giây** | 1,7–2,2 giây |
| Dung lượng trên đĩa | **27 MB** | 548 MB |

Đây là số đo tham khảo: lúc đo, Postman mở sẵn nhiều tab hơn Rustman. Kết quả trên máy bạn có thể khác.

## Có gì hay

- **Dán lệnh cURL là xong**: dán vào ô URL, app tự điền method, header, body và auth. Copy ngược thành cURL cũng được.
- **Import từ Postman**: collection và environment, kèm script. Export ngược lại khi cần.
- **Tự lấy token**: đăng nhập một lần, app lưu token trong kết quả vào biến để các request sau dùng luôn.
- **Script và test `pm.*`** quen thuộc, viết ở request, thư mục hoặc cả collection.
- **Mở nhanh bằng `Ctrl+P`**, hiểu tiếng Việt: gõ `don hang` là ra `Đơn hàng`.
- **Gửi file dễ dàng**: chọn file cho form-data, hoặc gửi cả file làm body.
- **Token và mật khẩu được mã hóa** trên đĩa bằng tài khoản Windows của bạn.
- **Không mất việc đang làm**: mở lại app là thấy đủ các tab, kể cả phần chưa lưu.
- **Giao diện sáng / tối**, hoàn toàn bằng tiếng Việt.

![Kết quả test sau khi gửi request](images/test.png)

## Tải và mở lần đầu

1. [Tải file exe](https://github.com/Dev-Toan/postman-rust-by-DevToan2k4/raw/main/rustman-by-devtoan.exe).
2. Chuyển file vào một thư mục cố định, ví dụ `D:\Apps\Rustman`. Đừng để trong Downloads vì dễ xóa nhầm.
3. Bấm đúp để mở.
4. Nếu Windows hiện "Windows protected your PC", đó là vì ứng dụng chưa có chữ ký số. Nếu bạn tin tưởng file này, bấm **More info → Run anyway**. Muốn chắc chắn hơn, xem [Kiểm tra file tải về](#kiểm-tra-file-tải-về).
5. Để mở nhanh lần sau: khi ứng dụng đang chạy, bấm chuột phải vào icon của nó trên taskbar rồi chọn **Pin to taskbar**.

## Chuyển từ Postman sang

1. Trong Postman, export collection (chọn dạng **Collection v2.1**) và environment ra file.
2. Trong Rustman, bấm nút **Import** ở góc trên thanh bên trái rồi chọn các file đó.
3. Chọn environment ở góc phải trên.

Nếu collection dùng thứ Rustman chưa hỗ trợ, app sẽ báo ngay khi import. Hiện **chưa có**: chạy cả collection một lượt, OAuth 2.0, AWS Signature, WebSocket, gRPC, và trong script là `pm.sendRequest`, `require`, `CryptoJS`.

## Cách dùng

**Gửi request.** Nhập URL, chọn method rồi nhấn `Enter`. Params, headers, body và auth nằm ở các mục ngay bên dưới. Auth có Bearer, Basic và API Key.

**Dùng biến.** Bấm tên môi trường ở góc phải trên để tạo và sửa biến, rồi viết `{{ten_bien}}` ở bất cứ đâu trong request. Bấm ổ khóa cạnh biến để che và mã hóa giá trị.

**Tự lấy token.** Mở request đăng nhập, vào mục **Trích biến**, thêm một dòng: tên biến `token`, nguồn `data.token`. Từ lần gửi sau, `{{token}}` luôn là token mới nhất. Nguồn có thể là:

| Gõ | Lấy |
| --- | --- |
| `data.token` | Giá trị trong JSON |
| `data.items[0].id` | Phần tử trong danh sách |
| `header:X-Request-Id` | Một header của response |
| `status` | Mã trạng thái |

**Viết test.** Vào mục **Script** của request, kết quả hiện ở tab **Tests**:

```js
pm.test("Trả về 200", () => pm.response.to.have.status(200));
```

**Mạng nội bộ.** Bấm bánh răng để đổi thời gian chờ, proxy, hoặc tắt kiểm tra chứng chỉ SSL với server nội bộ.

## Phím tắt

| Phím | Tác dụng |
| --- | --- |
| `Ctrl+Enter` | Gửi request |
| `Ctrl+S` | Lưu |
| `Ctrl+T` / `Ctrl+W` | Mở / đóng tab |
| `Ctrl+P` | Mở nhanh request |
| `Ctrl+F` | Tìm trong body |

## Dữ liệu của bạn

Mọi thứ được lưu trong `%APPDATA%\rustman` trên máy bạn. App không có tài khoản, không gửi thống kê, chỉ kết nối tới địa chỉ mà bạn gửi request.

Token và mật khẩu ở mục Auth, biến có ổ khóa và các header như `Authorization` được mã hóa trên đĩa. Giá trị gõ thẳng vào URL, body hoặc script thì **không**, nên hãy để chúng trong biến có ổ khóa.

## Cập nhật và gỡ bỏ

**Cập nhật:** đóng ứng dụng, tải file mới rồi chép đè lên file cũ. Dữ liệu vẫn giữ nguyên.

**Gỡ bỏ:** xóa file exe. Muốn xóa cả dữ liệu thì xóa thêm thư mục `%APPDATA%\rustman`.

## Yêu cầu

- Windows 11, 64-bit (x64). Chưa thử trên Windows 10.

## Kiểm tra file tải về

Bước này không bắt buộc, dùng để chắc chắn file bạn nhận đúng là file đăng ở đây, không hỏng và không bị ai sửa. Nên làm nếu bạn lấy file từ nơi khác.

Mở Terminal tại thư mục chứa file rồi chạy:

```powershell
Get-FileHash .\rustman-by-devtoan.exe
```

Dãy ở cột **Hash** phải trùng với dãy dưới đây (chữ hoa hay thường đều được):

```
b9314ffe8f867a843a54f127ac392a91c9b54b99ec28b0596fb1f17b89fdbd44
```

Nếu khác, hãy xóa file đó và tải lại từ trang này.

## Góp ý, báo lỗi và liên hệ

### [💬 Gửi góp ý / báo lỗi](https://devtoan2k4.vercel.app/toolhub#gop-y=rustman)

Bấm vào là form hiện ra ngay, không cần tài khoản. Ghi tiêu đề, mô tả bạn đã làm gì và thấy gì, kèm ảnh chụp màn hình nếu có (nhớ che token và mật khẩu), rồi bấm **Gửi báo cáo**. Mọi góp ý được chuyển thẳng tới DevToan.

Cần trao đổi trực tiếp: Zalo [0773332973](https://zalo.me/0773332973).

---

© 2026 DevToan. Phần mềm được phát hành dưới dạng file chạy, không kèm mã nguồn. Các thư viện mã nguồn mở được dùng: [THIRD-PARTY-LICENSES.txt](THIRD-PARTY-LICENSES.txt).

Rustman là sản phẩm độc lập, không liên kết với Postman, Inc. "Postman" là nhãn hiệu của Postman, Inc.
