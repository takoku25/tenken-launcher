# 点検ランチャー

アプリ入りQRコードをスマホのカメラで読み取り、その場で起動するランチャーです。
公開URL: https://takoku25.github.io/tenken-launcher/

- 読み取ったアプリは sandbox 付き iframe で動き、入力データは外部に送信しません。
- 位置情報（緯度・経度・誤差）を測位し、起動したアプリに変数 `L` として渡します。点検アプリはこれと日時を結果に加えます。
- 一度開くと Service Worker でスマホに保存され、オフラインでも起動します。
- QR読み取りに [jsQR](https://github.com/cozmo/jsQR)（Apache License 2.0、`jsQR-LICENSE.txt`）を使っています。
