The purpose of this project is to replant ESP-32 brains into a long-dead (and not easily fixable) [Soviet-era programmable calculator MK-52](https://en.wikipedia.org/wiki/Elektronika_MK-52).

The body in my graveyard was born in April 1991 and had rested in peace (RIP) since about 2010, after its wonderful lime-on-green vacuum fluorescent display was busted. Apparently these parts are still available... but looking for them is a pain, soldering one in is not much of a challenge, and the calculator itself is a bit dated. I have preserved the original board rested in pieces (RIP) - if someone interested.

The decision was to frankenstein the MK-52 body with ESP-32 for a brain and an ILI-9341 240x320 TFT screen for a display - both fit almost natively into the original plastic shell. The keyboard parts are being reused. The machine will not be an exact replica of the original MK-52, but rather a programmer fantasy of what the MK-52 could have been if there were no hardware limitations. It should be able to execute the standard MK-52 / MK-61 code, except the "undocumented features" [ЕГГОГологии](https://ru.wikipedia.org/wiki/%D0%95%D0%B3%D0%B3%D0%BE%D0%B3%D0%BE%D0%BB%D0%BE%D0%B3%D0%B8%D1%8F)

The technical solutions will be used in more ambitious [Retro Calculator project] (https://github.com/ptravnik/Retro_CALC) with Terminal BASIC.

The software development path is as following:

1. Build quick, but fully functional prototype on C# without any hardware considerations, but with extensive automated testing capability. Document in Wiki as you go.
1. With Visual Studio, convert base classes into C++ for porting into ESP32. Update documentation in Wiki as you go.
1. Develop the hardware drivers on ESP-32 and test the actual hardware.
1. Port C++ classes and release ESP-32 solution.
1. Release the simulator if someone interested.
1. ???
1. PROFIT (have fun)
