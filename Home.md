Welcome to the RevEng_PAJ7620 wiki!

### Data Sheets ###

Reference materials for the PAJ7620U2 (and F2) device can be found here.

[PAJ7620U2 Datasheet: v1.0](https://raw.githubusercontent.com/wiki/acrandal/RevEng_PAJ7620/files/PAJ7620U2-PixArt.pdf "PAJ7620U2 Datasheet v1.0")

[PAJ7620F2 Datasheet: v1.0](https://raw.githubusercontent.com/wiki/acrandal/RevEng_PAJ7620/files/PAJ7620F2.pdf)

[PAJ760U2 Datasheet: v0.8](https://raw.githubusercontent.com/wiki/acrandal/RevEng_PAJ7620/files/PAJ7620U2_Datasheet_V0.8_20140611.pdf)

This is (mostly) in Chinese, but it does have a few points of clarity for some registers:

[Alientek ATK-PAJ7620](https://raw.githubusercontent.com/wiki/acrandal/RevEng_PAJ7620/files/PAJ7620u2UserHelp.pdf)


### Game Mode ###

I contacted PixArt about 'game mode'. They told me to set these values:

* Normal Mode: R_IDLE_TIME, Bank 1, Address 0x65, Value 0xAC, FPS 120
* Gaming Mode: R_IDLE_TIME, Bank 1, Address 0x65, Value 0x30, FPS 240
