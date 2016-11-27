The Zeo clock sends out events and data on the serial port accessible on the back.

Data is sent out in packets which together form a slice.  One slice is sent every second.  All values are little-endian.  Each packet starts with an 11-byte header:

 Offset | Datatype | Label      | Value / Meaning
-------:|---------:|:-----------|-----------------
       0|     char | magic      | `== 'A'`
       1|     char | version    | `== '4'`
       2|  uint8_t | checksum   | sum of all 'length' data bytes calculated % 256, to detect corruption
       3| uint16_t | length     | length of data
       5| uint16_t | lengthInv  | `== ~length` to detect corruption prior to over-reading data
       7|  uint8_t | seconds    | unix time % 256
       8| uint16_t | subseconds | fractional portion of unix time, * 65536
      10|  uint8_t | seqNum     | packet number, always increases, but not always by 1

Following the header are 'length' data bytes, and then another packet.
The first data byte is the data type, of which there are ten:

 Value  | Label    
-------:|:---------
    0x00| Event    
    0x02| SliceEnd
    0x03| Version
    0x80| Waveform
    0x83| FrequencyBins
    0x84| SQI
    0x8a| ZeoTimestamp
    0x97| Impedance
    0x9c| BadSignal
    0x9d| SleepStage

# Version
Version packets contain a `uint32_t` equal to `3`.  The data length is 5.

# Waveform
Waveform packets contain 128 `int16_t`s of waveform data recorded over the last second.  Note that these are not sent strictly synchronously with the rest of the per-second slice data; two or none may be sent over the course of a given second.  The data length is 257.

# ZeoTimestamp
ZeoTimestamp packets contain a `uint32_t` equal to the complete unix time.  The data length is 5.