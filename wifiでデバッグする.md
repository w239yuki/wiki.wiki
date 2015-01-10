`
adb tcpip 5555
adb connect 192.168.0.3
`

上記を行うと、Android側にUSBデバッグの許可ダイアログがでると思います。
「このPCを常に許可する」のチェックボックスをONにしてからOKを押して下さい。
そうしないとadb deviesしてもunauthorizedとなって繋がりません。