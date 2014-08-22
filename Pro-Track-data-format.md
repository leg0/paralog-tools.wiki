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
TODO: figure out the format
### Long record

TODO: figure out the format