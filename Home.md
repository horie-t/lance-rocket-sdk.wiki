# Lance Rocketのソフトウェア開発キット wikiへようこそ!

## KOZOS on RISC-V

[kozos](https://github.com/horie-t/lance-rocket-sdk/tree/kozos) ブランチにて、KOZOSを、RISC-Vへ移植中です。

以下、移植作業メモ

### 1st〜6thステップ

LanceRocketの[Wiki](https://github.com/horie-t/lance-rocket/wiki)ページを参照してください。

### 7thステップ

本ステップが、移植の最難関だと思う。割込み関連のハードウェアの仕様が全く違うので、かなり調査が必要だった。移植にあたっての調査内容は、[[KOZOSのRISC-Vへの移植調査メモ|KOZOS-porting-research]]を参照してください。

RISC-Vの場合、mtvecレジスタに割込みベクタを設定すればよいので、OS側で全ての割込みの処理をできる。それ故、ブート・ローダの修正は不要だった。

実装にあたっては、bsp(Boad Support Package)のコードを参考にしながら、実装。

移植結果は、[KOZOS-7th-step](https://github.com/horie-t/lance-rocket-sdk/tree/KOZOS-7th-step)の通り。

### 8thステップ

なんだかんだで、ここも苦戦。本のレビューとかを見ても、このステップが一番難しいので、当然ですが。

格好をつけて、7thステップで、mtvecの設定をVectoredモードでやってしまったので、システムコールのトラップハンドラをどうやって設定すればいいのかの調査に時間がかかってしまった。他にも、本のコードから外れる部分が多くなってしまって、単純な移植の勉強という意味ではちょっと失敗したかも。Directモードなら、本と同様に1つのハンドラで全部やるので、簡単にできたはず。

「3.1.12 Machine Trap-Vector Base-Address Register (mtvec)」の「all synchronous exceptions into machine mode cause thepcto be set to the address in the BASE field」をちゃんと読んでいなくて、BASEのアドレスは、「user-mode soft-ware interrupts」の時にpcにセットされるものだと思いこんでしまった。

この仕様は変だとは、RISC-V財団も思っているようで、コメントの部分で言い訳している。まあ、ハードの実装が楽なのは理解できるが、それをソフト屋さんに押し付けるのはどうなんだろう。

移植結果は、[KOZOS-8th-step](https://github.com/horie-t/lance-rocket-sdk/tree/KOZOS-8th-step)の通り。

### 9thステップ

8thステップで、バグを仕込んでしまっていて、苦戦。

ecall命令を実行した後は、ハンドラ側で、mepcを1命令分進めないといけなかった。でないと、戻った後にもecallを実行してします。
Freedom E SDKで、ecallを使っいるサンプルプログラムを見て気付く。

移植結果は、[KOZOS-9th-step](https://github.com/horie-t/lance-rocket-sdk/tree/KOZOS-9th-step)の通り。

### 10thステップ

CPUのアーキテクチャ依存の話はないので、写経でOK。

しかし、K&Rの『[プログラミング言語C 第2版 ANSI規格準拠](https://www.amazon.co.jp/dp/4320026926)』で、mallocとfreeの仕方を解説していたとは、すっかり忘れていた。プログラミング言語の解説書のはずなのに、乱数の生成の実装方法とか、メモリ管理の仕方とかの実践的な例を使って、コーディング方法を説明しているなんて、理論と具体例のバランスが凄すぎる。

移植結果は、[KOZOS-10th-step](https://github.com/horie-t/lance-rocket-sdk/tree/KOZOS-10th-step)の通り。

### 11thステップ

ここもCPUのアーキテクチャ依存の話はないので、写経。

移植結果は、[KOZOS-11th-step](https://github.com/horie-t/lance-rocket-sdk/tree/KOZOS-11th-step)の通り。

### 12thステップ

ここで、ドハマり。

外部割込みがあった時は、PLIC(Platform Level Interruput Controller)のClaim/Completeレジスタを読み書きしないと、再度同じ割込みが来てしまうのに気付けなかった。Freedom E SDKのサンプル・コードを見て気付く。こんな事、どこにも書いていないような...

割込みがあった時、レジスタを全部退避しないと上手く行かない時があるみたい。commandスレッドがreceiveの後で正常に動かなくなってしまう。

移植結果は、[KOZOS-12th-step](https://github.com/horie-t/lance-rocket-sdk/tree/KOZOS-12th-step)の通り。
