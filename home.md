## Aggregator Decoder
The AggregatorDecoder is a library for decoding and parsing data transmitted from BSN SoC for Aggregator application in [ASSIST project](https://assist.ncsu.edu/). The wireless comminucation between SoC and aggregator uses Ultra-wide band (UWB) radio to achive lower energy comsumption in short range, and the data is modulated using OOK. An FPGA board is used to demodulate data from receiver antenna, and send the 256 bits out to an IOIO board. Then the raw data is further decoded and parsed using this library to obtain calibrated sensor data (acceleration, ECG, voltage of a super-capacitor).
![Functional block](https://github.com/fandw06/AggregatorDecoder/blob/master/AggregatorDecoder/resource/decoder.png)

## Packet Type
The packet in the communication contains a header indicating data type, a payload and a trailer (now it is fixed as 0xffff for all packet types).
#### SAP_ACC = <I>0x5322</I>
<table>
<tr>
<th>Header</th>
<td>0x00</td>
<td>0xax</td>
<td>0x00</td>
<td>0xay</td>
<td>0x00</td>
<td>0xaz</td>
<td>0x00</td>
<td>0x00</td>
<td>0x00</td>
<td>0x00</td>
<td>Trailer</td>
</tr>
</table>
#### SAP_ACC_VOL = <I>0x5C22</I>
<table>
<tr>
<th>Header</th>
<td>0x00</td>
<td>0xax</td>
<td>0x00</td>
<td>0xay</td>
<td>0x00</td>
<td>0xaz</td>
<td>0x00</td>
<td>0xva</td>
<td>0x00</td>
<td>0xvb</td>
<td>Trailer</td>
</tr>
</table>
va = 00 + the 6 most significant bits of the vol sample, <p>
vb = 2 least significant bits of the vol sample + 000000
#### SAP_ACC_ECG = <I>0x532D</I>
<table>
<tr>
<th>Header</th>
<td>0x00</td>
<td>0xax</td>
<td>0x00</td>
<td>0xay</td>
<td>0x00</td>
<td>0xaz</td>
<td>0x00</td>
<td>0xva</td>
<td>0x00</td>
<td>0xvb</td>
<td>Trailer</td>
</tr>
</table>
va = 00 + the 6 most significant bits of the vol sample, <p>
vb = 2 least significant bits of the vol sample + 000000
#### SAP_ALL = <I>0x5C2D</I>
<table>
<tr>
<th>Header</th>
<td>0x00</td>
<td>0xax</td>
<td>0x00</td>
<td>0xay</td>
<td>0x00</td>
<td>0xaz</td>
<td>0x00</td>
<td>0xvl</td>
<td>0x00</td>
<td>0xeg</td>
<td>Trailer</td>
</tr>
</table>
