Welcome to the routina wiki!

## electronおぼえがき

メインプロセス側（内部的にはnode.js）と
描画側（内部的にはChromiumブラウザ）に分けられる。


- *main process*
  - アプリを開始・終了したり
  - ウィンドウの定義をしたり
  - Chromiumだけではできないファイルアクセスや
  - nativeなパッケージを使ったプログラムを動かしたりする
- *renderer*
  - chromiumで動いていて
  - ブラウザと同じようにHTML・CSS・JSで動作する
  - 一部、electron独自のパッケージを使える（remote、ipcとか）

二つは「ipc」を使って非同期的・同期的に通信できる。
（inter process connectionでプロセス間通信？）
たとえばこんなことができる

- レンダラー側でボタンを押したら、メインプロセスで何かする
- メインプロセスの状態が変わったら、レンダラー側で表示を変える！

以下サンプル
    
    main process --------main-says----> renderer
    main process <---renderer-says----- renderer

```
// in renderer
var ipc = require('ipc');
ipc.on('main-says', function (event, arg/* ='hello' */) {
  event.sender.send('renderer-says', 'hola');
});

// in main process
var ipc = require('ipc');
ipc.on('renderer-says', function (event, arg) {...});
ipc.send('main-says', 'hello');
```