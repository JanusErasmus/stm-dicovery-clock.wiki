# Wall Clock with RTC and backupbattery
A driver for 7 segment LED displays used in alarm clock radios

## 7 segment LED Display pin out
I found [this page](http://electronics.stackexchange.com/questions/69440/alarm-clock-7-segment-led-display) help full.

### Pin Out
I renamed the pins:

Pin | Name
--- | ---
1 | A
2 | B
3 | C
3 | 0
4 | 1
3 | 2
5 | 3
... | ...

### Segment mapping
Here is the a table with the mapping used to display digits 1 - 4

|             |          Spanning Header (Two Cells)           ||
Header 1 | Header  2| Header 2 |
 ------------ | :-----------: | -----------: |
Content 1      |          *Spanning Cell*        ||



 Number | D1 || D2 || D3 || D4  ||
 | A | B | A | B | A | B | A | B |
 --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
 0 | - | - | 0x68 | 0x70 | 0x380 | 0x680 | 0x3400 | 0x3800