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
