The packet structure for arduino -> surface will be as so:

1 byte    [ HEAD ]
1 byte    [ Index ]
2 byte(s) [ DATA ]

The head will be defined as 0xFC
Index will be determined later. For testing purposes, please use 0x01.
Data will be determined by the sensors. For testing purposes, please use 0xDEAD. 