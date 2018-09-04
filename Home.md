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




