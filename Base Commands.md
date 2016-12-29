# Base LCD Commands
These functions handle the byte communication between pictor and the display.
***
### Commands
```C
inline void pictorCmdWrite(const uint8_t Cmd);
```
Sends a command byte to the screen.

Parameters:

1. `Cmd` - The 8-bit command byte for the screen (see ILI9341 datasheet).

#
```C
inline void pictorByteWrite(const uint8_t Data);
```
Sends a data byte to the screen.

Parameters:

1. `Data` - The 8-bit data byte.

#
```C
inline void pictorWordWrite(uint16_t Value);
```
Sends two data bytes to the screen.

Parameters:

1. `Value` - The 16-bit data word.

#
```C
inline uint8_t pictorByteRead();
```
Returns a data byte read from the screen.

Return Value:
+ 8-bit data byte from the screen.

#
```C
inline uint16_t pictorWordRead();
```
Returns a word from two data bytes read from the screen.

Return Value:
+ 16-bit data word from the screen.

#
```C
void pictorBacklightState(const int8_t State);
```
Sets the state of the backlight.

Parameters:

1. `State` - Backlight state (1 = ON, 0 = OFF, -1 = TOGGLE).
