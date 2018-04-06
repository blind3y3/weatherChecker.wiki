#### Как билдить под Windows. Итак, приступим:
##### Для начала понадобится [MinGW](https://sourceforge.net/projects/mingw-w64/). У меня x64, так что я качал, соответственно, MinGW64.
##### Запускаем, выбираем разрядность и устанавливаем, больше ничего не меняя. Добавляем путь до папки bin в %PATH%. Например, у меня вышел следующий путь: ```C:\Program Files\mingw-w64\x86_64-7.3.0-posix-seh-rt_v5-rev0\mingw64\bin```
##### Далее выполняем ```go get github.com/zserge/webview```
##### И, наконец, вставляем свой api ключ и билдим: ```go build -ldflags="-H windowsgui" -o wcGUI.exe gui.go```