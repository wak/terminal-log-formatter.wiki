# メモ
## 概要
真面目に実装するかもしれないときのためのメモ。

## ECMA-48の読み方
### bit combinationの読み方
例えば、`\e[2K` の場合は、以下のように見ればよい。

1. Table 1 (p.22)
   * `\e` は、2進法で 0101 1100 となる。
   * 前半4bitの 0b0101(=5) が、？ に相当する。
   * 後半4bitの 0b1100(=12) が、？ に相当する。
   * Table 1を参照すると、\e は ESC ということがわかる…らしい。

2. Table 2a (p.23)
   * `[` は、2進法で 0101 1011 となる。
   * Table 2を参照すると、\e は CSI ということがわかる。
     * 前半4bitの 0b0101(=5) が Column Number。
     * 後半4bitの 0b1011(=11) が Row Number。

## 参考文献
* [ECMA-48]: [Standard ECMA-48 Control Functions for Coded Character Sets 5th edition (June 1991)](http://www.ecma-international.org/publications/standards/Ecma-048.htm)
