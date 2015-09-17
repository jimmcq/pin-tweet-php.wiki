You can connect to the game at 57600 bds, 8 bits, 1 stop, no parity, no stream control

The first command you send should be 'zc ver', and should verify the version number in the response is at least 1.18.

The command "zc mod 0x5c073564 iPlayer" will return the score for the specified user.
iPlayer can be 0, or 1 to 4 (0 means "current player").

You have to check the format of the returned string : [score=xxx]
xxx is the score in hexadecimal.