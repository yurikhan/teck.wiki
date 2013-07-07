The base disassembly is of the model 209 version 3 firmware.

## Model 207, version 3

In both v3 and v2, the code is the same for 209 and 207, minor differences in data:

<table><tr><th colspan="2">Address</th><th rowspan="2">Feature</th><th rowspan="2">209</th><th rowspan="2">207</th><th rowspan="2">Comment</th></tr>
<tr><th>v2</th><th>v3</th></tr>
<tr><td>0115<br />0122</td><td>011D<br />012A</td><td>DIP4</td><td><kbd>Euro2</kbd>→<kbd>Yen</kbd></td><td>→<kbd>Tab</kbd></td><td></td></tr>
<tr><td>056C</td><td>0743</td><td>PC layout Right blank key</td><td><kbd>Ro</kbd></td><td><kbd>Henkan</kbd></td><td rowspan="2">Physically absent</td></tr>
<tr><td>05EB</td><td>0768</td><td>PC layout Left blank key</td><td><kbd>Kana</kbd></td><td><kbd>Muhenkan</kbd></td></tr>
<tr><td>066D</td><td>07EA</td><td>Mac layout Right Alt key</td><td><kbd>RAlt</kbd></td><td><kbd>RCtrl</kbd></td><td></td></tr>
</table>

## Models 104/105/109 vs 209 in version 2

Differences in firmwares for 209 and 109 are mostly explained by different default layouts and different function of DIP switch #4 (209: turns <kbd>Euro2</kbd> into <kbd>Yen</kbd>; 109: swaps <kbd>RAlt</kbd>↔<kbd>RCtrl</kbd>).

Also, 109 firmware reports USB/HID version 1.0 while 209 reports 1.11.

104-105 and 109 are practically the same save for one key and DIP switch #1 handling (104/105: only controls <kbd>Euro2</kbd>/<kbd>Del</kbd> translation; 109: also whether <kbd>K−</kbd> is on <kbd>-_</kbd> or <kbd>0)</kbd>).

Mechanically, in 104/105 the <kbd>-_</kbd> is located at the top left, <kbd>-_</kbd> and <kbd>=+</kbd> are double-width keys. It is strange that the <kbd>-_</kbd> key uses the same key matrix position in both models — meaning it is connected to the same lines despite different location.

<table><tr><th>Key</th><th>209</th><th>109</th><th>104-105</th></tr>
<tr><td><kbd>Fn</kbd>+<kbd>F5</kbd></td><td><kbd>AL Calculator</kbd></td><td colspan="2"><kbd>Ins</kbd></td></tr>
<tr><td>Left of <kbd>Fn</kbd></td><td><kbd>Caps Lock</kbd>/<kbd>Ins</kbd></td><td colspan="2"><kbd>LGUI</kbd>/<kbd>LCtrl</kbd>/<kbd>Caps Lock</kbd></td></tr>
<tr><td>Right of <kbd>Fn</kbd></td><td><kbd>Int Num Lock</kbd>/<kbd>PrtScr</kbd></td><td colspan="2"><kbd>PrtScr</kbd>/<kbd>RAlt</kbd>/<kbd>Int Num Lock</kbd></td></tr>
<tr><td>Top left</td><td><kbd>Euro2</kbd>/<kbd>Yen</kbd></td><td colspan="2"><kbd>Kana</kbd></td></tr>
<tr><td>Top 2nd left</td><td><kbd>`~</kbd></td><td colspan="2"><kbd>Yen</kbd></td></tr>
<tr><td>Top middle</td><td><kbd>LGUI</kbd></td><td colspan="2"><kbd>`~</kbd></td></tr>
<tr><td>Second middle</td><td><kbd>Henkan</kbd>/<kbd>Muhenkan</kbd>/<kbd>Del</kbd></td><td><kbd>Ro</kbd>/<kbd>Del</kbd></td><td><kbd>Euro2</kbd>/<kbd>Del</kbd></td></tr>
<tr><td>Bottom left</td><td><kbd>Kana</kbd>/<kbd>LCtrl</kbd></td><td colspan="2"><kbd>Muhenkan</kbd>/<kbd>LCtrl</kbd></td></tr>
<tr><td>Bottom 2nd right</td><td><kbd>RAlt</kbd></td><td colspan="2"><kbd>RCtrl</kbd>/<kbd>RAlt</kbd></td></tr>
<tr><td>Bottom right</td><td><kbd>Ro</kbd>/<kbd>RCtrl</kbd></td><td colspan="2"><kbd>Henkan</kbd></td></tr>
</table>

## Conclusion

The variations between firmwares of the same version for different models are not that significant, and are mostly due to accommodate layout changes. I’m led to believe the modded firmware can be flashed in any model, with appropriate configuration.