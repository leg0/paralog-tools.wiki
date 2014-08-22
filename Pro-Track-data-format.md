[Example data](https://github.com/leg0/paralog-tools/blob/master/example-data/protrack.txt)

### Header
The first line contains constant string "DATA TRACK VER. 1.05".
Second line is "3FC0" which is the number of hex-encoded bytes that will follow (i.e. 16320). Each line that follows contains exactly 200 hexadecimal digits, except the last one which is 40 digits. So, (200 chars/line * 163 lines + 40 chars) / 2 chars/byte = 16320 bytes, this confirms that the second line is indeed the size.

### Data
In the following table the offsets and lengths are in units of 2 hexadecimal digits, or bytes after converting the data to binary.

|offset|length |description |
|-------:|--------:|-------------|
|13   |6  | Serial number. The example data contains 03 0C 0D 21 27 4B, which Paralog interprets as 3-312-13-33-39-75-202. Where the first 3 and 202 in the end come from is unknown. 03 0C => 312, 0D => 13, 21 => 33, 27 => 39, 4B => 75|
|300| 200*30 | Short records of last 200 jumps. |
|6300|10*1000| Long records of last 10 jumps. |
|16300|20| Looks like bunch of 0xFF. Probably nothing interesting. |


### Short record
Example: `04B3 3068 1152 00 31 0A 06 06 07E5 0075 008F 0073 0077 006D 0082 0069 0071 00`


|offset|length|example|description|
|---:|---:|---|----|
| 0 | 2 | 04B3 | Jump number. |
| 2 | 2 | 3068 | Exit altitude in feet. |
| 4 | 2 | 1152 | Opening altitude in feet. |
| 6 | 1 | 00 | ? |
| 7 | 1 | 31 | Delay in seconds. |
| 8 | 1 | 0A | ? |
| 9 | 1 | 06 | Day |
| 10 | 1 | 06 | Month |
| 11 | 2 | 07E5 | ? |
| 13 | 2 | 0075 | Average speed in mph. |
| 15 | 2 | 008F | Maximum speed in mph. |
| 17 | 13 | 00730077006D00820069007100 | ? |

TODO: figure out the format
### Long record

TODO: figure out the format