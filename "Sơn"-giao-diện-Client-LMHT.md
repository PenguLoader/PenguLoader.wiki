<br>

**League Loader** đã được đổi tên thành **Pengu Loader**. Phần hướng dẫn này có thể không hoạt động, vui lòng nhập hội Discord cùng chúng tôi để tải bản mới nhất và nhận các thông báo cập nhật cũng như giải đáp về các thắc mắc của bạn.

👉 [Discord](https://chat.pengu.lol)<br>
👉 [Homepage](https://pengu.lol)

---
<br>

Tương tự như mod skin, việc thay đổi/tinh chỉnh giao diện Client chỉ bạn có thể nhìn thấy.<br>
Tuy nhiên nó thực sự hữu ích cho những ai thích cá nhân hóa, hay chơi trực tiếp cùng bạn bè... 😎

Bạn cứ xem Client như là một trang web, và ta chỉ cần dùng **CSS** là có thể thay đổi giao diện dễ dàng. Nếu bạn không biết CSS là gì? không sao, hãy sử dụng các theme có sẵn. Nhưng mình vẫn khuyến khích bạn nên tìm hiểu về nó, nó có liên quan đến lập trình và có thể giúp bạn chơi game giỏi hơn đấy 🐧

Đây là các theme tìm được:
- https://github.com/nomi-san/league-loader/issues/4
- https://github.com/PrincessAkira/league-launcher-theme
- https://github.com/rumi-chan/Irelia-Theme

<br>

## Chuẩn bị

Tải file ZIP bản mới nhất của **League Loader** [tại đây](https://github.com/nomi-san/league-loader/releases).

Giải nén file và chạy **League Loader.exe**

> Nếu bị Windows Defender hoặc Antivirus chặn thì bạn nên thêm nó vào loại trừ (exclusion).

Tiếp theo chọn thư mục đến Client LMHT.

> Nếu bạn mở sẵn Client thì nó tự động nhận biết đường dẫn.

Nhấn INSTALL để tích hợp plugins vào là xong.

<p align="center">
  <img src="https://i.imgur.com/mDihNl7.png">
</p>

Ngoài ra tool cũng hỗ trợ tiếng Việt, bạn chỉ cần nhấn vào chữ **[Tiếng Việt]** bên góc.

<br>

> Ta có 2 cách làm khác nhau, mỗi cái có ưu điểm riêng nhưng nên chọn cách 1 cho dễ thực hiện.

## Cách 1 - Thêm CSS vào thư mục plugins

Okay, mình sẽ ví dụ với file theme này: https://webdevtestbutch.000webhostapp.com/assets/Noxius.css

Bạn tải nó về và đổi tên thành **`theme.css`**.
> Lưu ý nếu mở trên trình duyệt và chỉ hiện nội dung của file thì hãy nhấn Ctrl+S để lưu.

Đầu tiên bạn copy file **theme.css** lúc nãy vào thư mục **plugins**.

Tiếp theo tạo một file có tên là **theme.js** rồi dán đoạn code sau:

```js
function insertCss(css) {
    const style = document.createElement('style')
    style.textContent = css
    document.body.append(style)
}

window.addEventListener('load', () => {
    insertCss(require('./theme.css'))
})
```

Lưu code xong và chỉ việc chạy Client để nó tải theme.

<br>
<p align="center">
  <img src="https://i.imgur.com/8QzeZcS.png">
</p>
<br>

Nếu bạn muốn dùng file CSS khác, bạn chỉ cần sửa trong đoạn `require('./theme.css')`.

<br>

## Cách 2 - Host CSS trên server

> Ưu điểm của cách này là dành cho nhưng ai muốn update theme lâu dài.

Đầu tiên bạn chỉ việc đưa file theme CSS của bạn lên một hosting bất kỳ hỗ trợ host file tĩnh. Mình sẽ không hướng dẫn chi tiết phần này, bạn có thể Google để tìm hiểu nhé.

Sau khi host xong, ta sẽ có được link đến file theme, tại đây dùng file theme ở cách trên, nó có sẵn link rồi<br>https://webdevtestbutch.000webhostapp.com/assets/Noxius.css.

Tiếp theo tạo một file **theme.js** và thêm đoạn code sau vào:

```js
function addCss(filename) {
  const style = document.createElement('link')
  style.href = filename
  style.type = 'text/css'
  style.rel = 'stylesheet'
  document.body.append(style)
}

window.addEventListener('load', () => {
  addCss('https://webdevtestbutch.000webhostapp.com/assets/Noxius.css')
})
```

Lưu code và chạy Client là xong.

<br>

## Chèn hình ảnh, âm thanh, video, phông chữ...

> Những thứ này được gọi là tài nguyên hay resources.

Trong theme ví dụ trên, các tài nguyên được người làm theme tạo sẵn và host trên máy chủ của họ. Bạn hoàn toàn có thể thay thế chúng bằng cái khác theo ý thích.

Để sử dụng nhanh hình ảnh, bạn có thể copy nội dung hình ảnh và dán nó vào **Imgur** hay bất kỳ dịch vụ lưu trữ ảnh tương tự.

<br>
<p align="center">
  <img src="https://user-images.githubusercontent.com/38210249/212792017-92b03178-088e-45d4-8082-343870a5640b.png" />
</p>
<br>

Đối với các tài nguyên được lưu trữ trên **GitHub**, bạn nên sử dụng thông qua [RawGitHack](https://raw.githack.com/) để tránh bị chặn.

<br>

Từ phiên bản **0.5a** trở trở lên, bạn hoàn toàn có thể sử dụng trực tiếp resources trong máy.

1. Đầu tiên hãy tạo một thư mục có tên là **assets** ngay cạnh thư mục **plugins**.
2. Cho các tài nguyên mà bạn mong muốn vào.
3. Sử dụng link `//assets/<file-tài-nguyên>`

Ví dụ với thay đổi ảnh nền bằng thuộc tính `background` trong CSS. Mình có file `background.png` và cho nó vào thư mục `assets`. Và mình thêm vào CSS:
```css
.loot-backdrop .lol-uikit-video-content {
  background: url(//assets/background.png);
}
```

<br>

## Bonus: dành cho những ai thích vọc vạch

League Loader hỗ trợ mở DevTools có sẵn trong Client, đây là công cụ cực mạnh hỗ trợ tùy chỉnh mọi thứ trên giao diện web (giống với F12 trên trình duyệt vậy).

Bạn chỉ việc nhấn tổ hợp **`Ctrl Shift I`** hoặc phím **`F12`** trên Client. Nếu nó không mở (thường là do bạn vừa click vào các event trên trang chủ) thì sử dụng nút **Show DevTools** trong cài đặt nhé.

<br>

<p align="center">
  <img src="https://i.imgur.com/7zKYBZP.png">
</p>

<br>

Chỉ cần nhấn mũi tên trong DevTools và đi chuột vào các thành phần giao diện trên Client rồi click vào là có thể thay đổi nội dung nhanh chóng.
Kết hợp với kiến thức JavaScript và CSS, bạn có thể tự tạo thêm một plugin mới để tự động hóa việc tùy biến theme.

<br>

<p align="center">
  <img src="https://user-images.githubusercontent.com/38210249/212450305-2822ef64-dfb6-4e23-a568-48836f7099ba.png">
</p>

<br>

### Chúc bạn thành công!

<br>