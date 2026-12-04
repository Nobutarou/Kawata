# 変わた？

ウェブサイトの変化を確認して、自分にメールを送信する

# 仕組み

``urllist.txt`` に書かれた url のリスト先を curl で取得して、変化があったら mailtrap.io の
curl API で自分にメールを出す。

なので、mailtrap.io のアカウントが必要、もしくは、何かそこは自分に知らせるためのサービスな
りスクリプトを用意すること。

``kawata`` 自体はずっと動き続けるデーモンではないので、systemd タイマーなり、crontab 等で
必要なだけ叩くこと。

一応 ``kawata.timer`` と ``kawata.service`` も用意はした。

