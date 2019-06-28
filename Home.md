# メモ
## 概要
真面目に実装するかもしれないときのためのメモ。

## ECMA-48の読み方
例えば、`\e[2K` の場合は、以下のように見ればよい。

1. エスケープシーケンスの開始
   * `\e` は、ESCAPEキー。
   * 4.2.39 Escape sequence に記載されているように、ESCAPEが来たらエスケープシーケンス。
     * A string of bit combinations that is used for control purposes in code extension procedures. The first of these bit combinations represents the control function ESCAPE.

2. Table 2a (p.23)
   * `[` は、2進法で 0101 1011 となる。
   * Table 2を参照すると、\e は CSI (Control Sequence Introducer) ということがわかる。
     * 前半4bitの 0b0101(=5) が Column Number。
     * 後半4bitの 0b1011(=11) が Row Number。
   * 表は、7bit版と8bit版があるが、7bit版でいいのか？

3. Table 3 - Final Bytes of control sequences without Intermediate Byte (p.25)
   * `K` は、2進法で 0100 1011 となる。
   * Table 3を参照すると、K は EL ということがわかる。
     * 前半4bitの 0b0100(=4) が Column Number
     * 後半4bitの 0b1011(=11) が Row Number 
   * 2Kの場合、Intermediate Byteが2になるはずだから、Table 4を参照すべきな気がするがよくわからない。
     * 2は、Parameter Byteかも。

4. 8.3.41 EL - ERASE IN LINE
   * `EL` の定義をみると、パラメータの2は、
     all character positions of the line are put into the erased state ということがわかる。

## 参考文献
* [ECMA-48]: [Standard ECMA-48 Control Functions for Coded Character Sets 5th edition (June 1991)](http://www.ecma-international.org/publications/standards/Ecma-048.htm)
* xterm
  * https://invisible-island.net/xterm/manpage/xterm.html
  * https://invisible-island.net/xterm/ctlseqs/ctlseqs.html
  * charproc.cとVTPrsTbl.cが参考になる。
