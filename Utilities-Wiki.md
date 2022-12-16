## Welcome to the Utilities wiki!

This is a wiki for utilities-cs and contains every command and how to use them.

After reading the wiki, if you are still confused then you can contact me on discord [here.](#Got-any-Doubts)

## Notes:
Here are just some quick notes for you to read before you start playing around and going ham with utilities.

1. **Avoid** playing around with file paths and renaming files. Utilities will not work properly if file names are different.

2. Bugs. If you find a bug, you are very much requested to post it on the [issues](https://github.com/prokenz101/utilities-cs/issues) page of the repository. I'll try and fix it as soon as possible, but no promises.

<br />

## Some Common Problems
utilities-cs was not written by an expert programmer, so it can certainly have some common issues that you may have to face.

These are some of the common problems (and their solutions) that users often face.

### 1. utilities-cs does not open at all.
Check if you have downloaded the correct version. Only those with the dotnet runtime will be able to use the Framework Dependent version (utilities-cs-fd), whereas those who don't have it will have to use the self-contained version (utilities-cs-sc).

You may have actually already opened utilities-cs without realizing it. If so, check your system tray if you see any U-CS logo.

### 2. I cannot see any notifications.
Open windows search and type "notification" until it shows "Notification & action settings", or something similar. Open that (it should open the Settings app) and find utilities-cs in the list of apps that show notifications. **Enable "Show notification banners" and "Show notification banners in notification centre".**

These may vary based on your windows version, but use a bit of logic to figure it out.

### 3. The Ctrl + F8 hotkey isn't working.
**Try Ctrl + Fn + F8.**

**An explanation:** On some laptops, function keys will have a specific action tied to them; like how F2 and F3 can decrease/increase brightness. Now, USUALLY, to trigger these special actions, we would need to press Fn + Function Key. So, to increase our brightness, we would need to press Fn + F3. The thing is, on some laptops, its inverted. So, we only press F3 to increase brightness. This means that for doing an actual Function command task, we need to use the Fn key. So for doing the Ctrl + F8 task of running utilities-cs, we need to press the Fn key before F8, which results in us doing Ctrl + Fn + F8.

<br />

## Use:
Type your command in PowerToys Run, or Windows Search, or Notepad, or whatever you're using, and then press Ctrl + F8 to trigger utilities-cs.

<br />

## Current Utilities:
| Utility                                         | Summary                                                                    |
| ----------------------------------------------- | -------------------------------------------------------------------------- |
| [Google Search](#google-search)                 | Searches google.                                                           |
| [Youtube Search](#youtube-search)               | Searches youtube.                                                          |
| [Google Images Search](#google-images-search)   | Searches google images.                                                    |
| [Translate](#translate)                         | Translates text via google translate.                                      |
| [All](#all)                                     | Gives you every form of text that you can get in utilities-cs.             |
| [Get-Alias](#get-alias)                         | Gets all aliases of a command.                                            |
| [Sarcasm](#sarcasm)                             | Randomly switches case, lIkE ThIs                                          |
| [Spoilerspam](#spoilerspam)                     | Turns each induvidual letter into a spoiler. (For Discord)                 |
| [Shuffle](#shuffle)                             | Randomly shuffles the letters of a string.                                 |
| [Permutations](#permutations)                   | Gets every permutation of a string.                                        |
| [Copypaste](#copypaste)                         | Copies annoying-to-get characters to the clipboard.                            |
| [Emojify](#emojify)                             | Turns each letter into an emoji (For Discord)                              |
| [Randchar](#randchar)                           | Generates a set number of random characters.                               |
| [UrlEncode](#urlencode)                         | Encodes text to be used in URL.                                            |
| [Binary](#binary)                               | Turns text into binary characters and vice versa.                          |
| [Hexadecimal](#hexadecimal)                     | Turns text into hexadecimal and vice versa.                                |
| [ASCII](#ascii)                                 | Turns text into its corresponding ASCII number.                            |
| [Base64](#base64)                               | Encodes and decodes text into Base64.                                      |
| [IsBase64](#isbase64)                           | Checks if a string is Base64 encoded.                                      |
| [Base32](#base32)                               | Encodes and decodes text into Base32.                                      |
| [Base85](#base85)                               | Compresses and Decompresses text into Base85.                              |
| [GZip](#gzip)                                   | Compresses and Decompresses text into GZip.                                |
| [SHA1](#shahashing)                             | Hashes text into SHA1.                                                     |
| [SHA256](#shahashing)                           | Hashes text into SHA256.                                                   |
| [SHA384](#shahashing)                           | Hashes text into SHA384.                                                   |
| [SHA512](#shahashing)                           | Hashes text into SHA512.                                                   |
| [MD5](#md5)                                     | Hashes text into MD5.                                                      |
| [Morse](#morse)                                 | Turns text into morse code, and vice versa.                                |
| [Autoclick](#autoclick)                         | An autoclicker.                                                            |
| [Spam](#spam)                                   | A spammer bot.                                                             |
| [Notification](#notification)                   | Allows you to send a Windows Toast Notification.                           |
| [Reverse](#reverse)                             | Reverses text, like this ⇒ siht ekil                                       |
| [Length](#length)                               | Returns the length of a string.                                            |
| [CharacterDistribution](#characterdistribution) | Returns the distribution of characters in a string.                        |
| [CharacterCount](#charactercount)               | Counts the number of times a specific character shows up in a string.      |
| [Factors](#factors)                             | Gets the factors of a number like 10 = 1, 2, 5                             |
| [PrimeFactors](#primefactors)                   | Gets the prime factors of a number like 10 = 2, 5                          |
| [Bubble](#bubble)                               | Turns text into bubbletext ⇒ ⓛⓘⓚⓔ ⓣⓗⓘⓢ                                     |
| [DoubleStruck](#doublestruck)                   | Converts letters into doublestruck ⇒ 𝕙𝕖𝕝𝕝𝕠                                 |
| [Cursive](#cursive)                             | Converts letters into cursive ⇒ 𝓱𝓮𝓵𝓵𝓸                                      |
| [Creepy](#creepy)                               | Converts letters into "creepy" text ⇒ h̴̜̕ḗ̸̫̽l̸͔̠̝̪̯͇͐̓͆l̸͔̠̝̪̯͇͐̓͆o̵̧̜̖͈̲͔͂͋́͝                                |
| [WingDings](#wingdings)                         | Converts letters into WingDings. "hello world" ⇒ "♒︎♏︎●︎●︎□︎ ⬥︎□︎❒︎●︎♎︎"             |
| [Piglatin](#piglatin)                           | Converts words into Piglatin. "hello" ⇒ "ellohay"                          |
| [Flip](#flip)                                   | Flips text. hello ⇒ ollǝɥ                                                  |
| [Exponent](#exponent)                           | Turns numbers and letters into exponents.                                  |
| [Raise](#raise)                                 | Raises a number to another number.                                         |
| [MathItalic](#mathitalic)                       | Turns letters into math italic letters. xyz ⇒ 𝑥𝑦𝑧                          |
| [Remind](#remind)                               | A basic reminder.                                                          |
| [Escape](#escape)                               | Escapes the characters of a string.                                        |
| [Replace](#replace)                             | Replaces a specific string with another string in a string.                |
| [Title](#title)                                 | Turns Each First Letter Into Capital Letter.                               |
| [Uppercase](#uppercase)                         | TURNS EVERY LETTER INTO UPPERCASE!!!                                       |
| [Lowercase](#lowercase)                         | turns every uppercase letter into lowercase...                             |
| [Snakecase](#snakecase)                         | converts_text_into_snake_case                                              |
| [Camelcase](#camelcase)                         | convertsTextIntoCamelCase                                                  |
| [PascalCase](#pascalcase)                       | ConvertsTextIntoPascalCase                                                 |
| [Percentage](#percentage)                       | Finds `n` percentage of a number.                                          |
| [Average](#average)                             | Finds the average of n amount of numbers.                                  |
| [Divide](#divide)                               | Divides two numbers and returns quotient and remainder.                    |
| [Root](#root)                                   | Finds the nth root of a number, or returns a fancy unicode root symbol.    |
| [Cube Root](#cube-root)                         | Finds cube root of a number.                                               |
| [HCF](#hcf)                                     | Finds HCF of numbers.                                                      |
| [LCM](#lcm)                                     | Finds LCM of numbers.                                                      |
| [Fraction](#fraction)                           | Does fraction magic, or generates a fraction. 1/2 ⇒ ¹⁄₂ OR 1/2 + 1/2 = 2/2 |
| [Reciprocal](#reciprocal)                       | Finds the reciprocal of number.                                            |
| [Randnum](#randnum)                             | Generates a random number from two start and end points.                   |
| [Factorial](#factorial)                         | Finds the factorial of a number.                                           |
| [CommaSeperator](#CommaSeperator)               | Adds commas to every 3rd digit of a number. 120000 ⇒ 120,000               |
| [Pi](#pi)                                       | Returns a specific number of digits of pi.                                 |
| [Lorem](#lorem)                                 | Returns a specfic number of Lorem Ipsum words.                             |
| [Exit](#exit)                                   | Exits utilities.                                                           |
| [Help](#help)                                   | Opens up this page, on a specific command if specified.                    |

<br />

## Managing Utilities Settings

### All modes of the main `settings` command:
There are many modes of the settings command, they are:
- `modify` This allows you to modify a setting. More info on modifying settings is shown below.
- `reset` Resets all settings back to default.
- `list` Lists all the settings that you can change.
- `open` Opens the settings.json file where all the settings are stored.
- `refresh` Refreshes the program's settings when you make changes to the settings.json file. (You can also just re-open utilities-cs for the same effect.)

You can right click the utilities-cs in your system tray to open the settings.json file

### All settings (these are case-sensitive):
- `disableNotifications` Prevents utilities-cs from sending any toast notifications at all. Not recommended. Default Value: **false**.
- `disableClipboardManipulation` Prevents utilities-cs from copying any text to the clipboard, this makes commands like `cursive` completely useless. **Not at all recommended**. Default Value: **false**.
- `permutationsCalculationLimit` This denotes the maximum character count for the [Permutations](#permutations) command. Default Value: **6**.
- `escapeBase85OutputText` This denotes whether or not to escape the Base85 output text, for example: BQ&);@<,p%H#IgJA8c1"B-;&"D? is returned outputted when this setting is false, but when it is true, BQ&\\*9+DGp?B5\\_L%B-;&\\"D? is returned with backslashes. Default Value: **true**.
- `copyingHotkeyDelay` This denotes how long utilities-cs waits when you press the Ctrl + F8 hotkey. It goes like: {Wait for n milliseconds} then press Ctrl + A {Wait for n milliseconds} then press Ctrl + C, setting this to a low value can make the copying so fast that it copies nothing and just errors. Default Value: **25**.
- `autoPaste` Makes utilities-cs automatically paste anything that it copies. If you run cursive then it will instantly paste the text that is converted to cursive. This works very well with `pressEscape`. Default value: **false**.
- `pressEscape` This denotes if utilities-cs will press the escape key when Ctrl + F8 is ran. Utilities commands were mostly designed to run in [PowerToys](https://github.com/microsoft/powertoys), so when a command was run, it would automatically close the PowerToys Run search bar. Default Value: **true**.
- `allCommandHideNames` This denotes if the `all` command will show what command mode is being used before the text. Like instead of `Cursive: 𝓱𝓮𝓵𝓵𝓸` it will only show `𝓱𝓮𝓵𝓵𝓸`. It basically just hides the `cursive`.

### Changing a setting:
Syntax: `settings modify <setting> <value>`

Example: `settings modify autoPaste true` or `settings modify pressEscape false`

**Mutually Exclusive settings:** `autoPaste` and `disableClipboardManipulation` cannot be true at the same time, as there is nothing to automatically paste if the program cannot copy anything. You can try to make them both true, but utilities-cs should just prevent you from doing it and give you a notification should you try to.

**Warning:** This feature is sort of experimental and might bug out and cause utilities-cs to stop working entirely. If you find that nothing in utilities-cs works at all, try navigating to your %appdata% folder and deleting the `utilities-cs` folder. This will reset all settings.

There are no aliases for the `settings` command.

<br />

## Forcing a command
This paragraph shows you how you Force a command. This is hard to explain in words so I'll use an example.

If I "force" the `cursive` command like `force cursive`, then whenever I run utilities-cs, I need not type the command name.

So I can just do `hello world` and run it and it will return "hello world" in cursive, because cursive was "forced".

Forcing commands only works for FormattableCommands (commands that copy something to the clipboard), so you cannot run `force autoclick`.

Forcing commands only works for the specific runtime, so if you close utilities-cs and re-open it, it will forget what you forced.

To Un-force a command, run `unforce` or `un-force` (alias).

<br />

## Handling Updates:
utilities-cs will automatically check for updates when it is opened. If there is an update, it should prompt you to download it with a notification (with buttons).

You can also manually check for notifications using `update check`.

**This will not work if you are not connected to the internet.** (For obvious reasons)

<br />
<br />

# How to use all of the utilities:

## Google Search 
A simple utility that searches google.

Example: `gs hello world` opens ["hello world"](https://www.google.com/search?q=hello+world) in google.

There are no aliases for this utility.

<br />

## Youtube Search
A utility which searches youtube, similar to google search.

Example: `youtube youtube rewind 2018` searches [that](https://www.youtube.com/watch?v=dQw4w9WgXcQ) in youtube.

Aliases: `yt`

<br />

## Google Images Search
A utility which searches google images.

Example: `images landscape` opens google images with landscape in the search bar.

There are no aliases for this utility.

<br />

## Translate
A utility which searches google translate. Prefix is `translate`.

Syntax: `translate <language> <query>`

Example: `translate french Hello.` which opens [that](https://translate.google.com/?sl=en&tl=fr&text=Hello.&op=translate) in google translate.

List of languages:
```
english, french, spanish, japanese, chinese, arabic
```

There are no aliases for this utility.

<br />

## All
A utility that gives you every form of text that is possible within utilities-cs.

### Syntax:
`all <mode> <text>`

### Modes:
- everything
- encodings
- fancy

**Example:** `all encodings hello world` will give you:

```
"Binary: 01101000 01100101 01101100 01101100 01101111 00100000 01110111 01101111 01110010 01101100 01100100

Hexadecimal: 68 65 6c 6c 6f 20 77 6f 72 6c 64

(the rest...)
```

**Example 2:** `all fancy hello world` will give you:

```
"Spacer: h e l l o   w o r l d

UpperCase: HELLO WORLD

LowerCase: hello world

(the rest...)
```

There are no aliases for this utility.

<br />

## Get-Alias
A utility that gives you the all the alias of a command.

Example: `get-alias cursive` will give you just "cursive" because cursive has no aliases.

Example 2: `get-alias fraction` returns "fraction, fc".

Aliases: `aliases`, `getaliases`, `getalias`, `get-alias`, `get-aliases`

<br />

## Spacer
A utility that spaces out your text.

Example: `spacer hello world` returns "h e l l o   w o r l d".

There are no aliases for this utility.

<br />

## Sarcasm
Utility which alternates your text from uppercase to lowercase.

Example: `sarcasm hello world!` returns "hElLo wOrLd!"

There are no aliases for this utility.

<br />

## Spoilerspam
Utility which adds || before and after a letter to turn it into a spoiler turning each individual letter into its own spoiler.

This is mostly used in discord to "troll" or annoy your friends.

Example: `spoilerspam hello world` returns "||h||||e||||l||||l||||o|||| ||||w||||o||||r||||l||||d||".

Or this image:

<img src="https://github.com/prokenz101/utilities-cs/blob/main/media/spoilerspamexample.png"/>

In this image, we can see that each induvidual letter is its own spoiler.

There are no aliases for this utility.

<br />

## Shuffle
A utility that randomly shuffles the letters of a string.

Example: `shuffle hello world` CAN return "lwhrde ollo" (but is completely random).

There are no aliases for this utility.

<br />

## Permutations
A utility that gets every permutation of a string.

Example: `permutations abc` will return
```
abc
acb
bac
bca
cba
cab
```

There is a maximum character limit of 6 characters for this command, because very high character counts increase the number of permutations exponentially. (Number of permutations = Factorial of length of string)*

However, this maximum character limit can be changed from 6 to any number you want using the `permutationsCalculationLimit` setting. You can check that out [here](#managing-utilities-settings).

Aliases: `getpermutations`, `get-permutations`

<br />

## Copypaste
A utility used to set your clipboard to characters that are more annoying to get.

Example: `cp divide` (the divison symbol) copies ÷ to your clipboard.

Copypaste is most useful for getting french letters without a french keyboard.

List of all strings in copypaste: (I'm too lazy to type it all out so you can just have the dictionary.)
```
{ "aigu e", "é" },
{ "aigu E", "É" },
{ "grave a", "à" },
{ "grave e", "è" },
{ "grave u", "ù" },
{ "grave A", "À" },
{ "grave E", "È" },
{ "grave U", "Ù" },
{ "chapeau a", "â" },
{ "chapeau e", "ê" },
{ "chapeau i", "î" },
{ "chapeau o", "ô" },
{ "chapeau u", "û" },
{ "chapeau A", "Â" },
{ "chapeau E", "Ê" },
{ "chapeau I", "Î" },
{ "chapeau O", "Ô" },
{ "chapeau U", "Û" },
{ "trema e", "ë" },
{ "trema i", "ï" },
{ "trema u", "ü" },
{ "bullet", "•" },
{ "trema E", "Ë" },
{ "trema I", "Ï" },
{ "trema U", "Ü" },
{ "cedille c", "ç" },
{ "cedille C", "Ç" },
{ "3164", "ㅤ" },
{ "hangul filler", "ㅤ" },
{ "divison", "÷" },
{ "divide", "÷" },
{ "multi", "×" },
{ "!=", "≠" },
{ "congruence", "≅" },
{ "greater than or equal to", "≥" },
{ ">=", "≥" },
{ "lesser than or equal to", "≤" },
{ "<=", "≤" },
{ "shrug", @"¯\_(ツ)_/¯" },
{ "trademark", "™️" },
{ "tm", "™️" },
{ "registered", "®" },
{ "rtm", "®" },
{ "copyright", "©️" },
{ "music", "♩♪♫♬" },
{ "therefore", "∴" },
{ "<==", "⇐" },
{ "==>", "⇒" },
{ "<-", "⭠" },
{ "->", "⭢" },
{ "<<-", "↞" },
{ "->>", "↠" },
{ "int16maxvalue", 32767 },
{ "int32maxvalue", 2147483647 },
{ "int64maxvalue", 9223372036854775807 }
```

Aliases: `cp`

<br />

## Emojify
A utility which converts all your text into emojis on discord.

Example: `emojify hello world!` returns 
```
:regional_indicator_h: :regional_indicator_e: :regional_indicator_l: :regional_indicator_l: :regional_indicator_o: :black_large_square: :regional_indicator_w: :regional_indicator_o: :regional_indicator_r: :regional_indicator_l: :regional_indicator_d: :exclamation:
```

Or this image:

<img src="https://github.com/prokenz101/utilities-cs/blob/main/media/emojifyexample.png"/>

Copypasting that into discord will show all the letters as their own emoji.

There are no aliases for this utility.

<br />

## Leet
A utility that converts all text into leet/1337.

Example: `leet hello world` returns "H3LL0 W0RLD".

Aliases: `numberise`, `numberize`

<br />

## Randchar
A utility that generates a set amount of random characters.

Example: `randchar 15` will generate 15 random characters. Like: QIDsmpmIpQSVvgG

There are no aliases for this utility.

<br />

## UrlEncode
A utility that encodes text so that it can be used in a URL.

Example: `urlencode I love C# and C++` returns "I+love+C%23+and+C%2b%2b".

There are no aliases for this utility.

<br />

## Binary
A utility that converts text into binary and vice versa.

This utility detects if the text is binary or not and then changes it accordingly.

Example: `binary 1101000 1100101 1101100 1101100 1101111 00100000 1110111 1101111 1110010 1101100 1100100` returns "hello world".

Example 2: `binary hello world` returns "1101000 1100101 1101100 1101100 1101111 00100000 1110111 1101111 1110010 1101100 1100100".

There are no aliases for this utility.

<br />

## Hexadecimal
A utility that converts text into hexadecimal and vice versa.

This utility detects if all text is 2 letters, starts with a number and ends with a letter from `a` to `f`. If all conditions listed are met, then the utility will convert the hexadecimal into regular text. And if not, then you will get hexadecimal.

Example: `hexadecimal hello world` returns "68 65 6c 6c 6f 20 77 6f 72 6c 64".

Example 2: `hexadecimal 68 65 6c 6c 6f 20 77 6f 72 6c 64` returns "hello world".

Aliases: `hex`

<br />

## ASCII
A utility that converts text into its respective ASCII value, and back.

This utility will detect if the text given is already in just ASCII values, if it is, then it will convert it back to regular text, else it will convert it to ASCII.

Example: `ascii hello world` returns "104 101 108 108 111 32 119 111 114 108 100".

Example 2: `ascii 116 104 105 115 32 105 115 32 97 110 32 101 120 97 109 112 108 101` returns "this is an example".

There are no aliases for this utility.

<br />

## Base64
A utility that encodes text into Base64, and also decodes Base64 into regular ASCII text.

This utility will detect if the text is Base64 by itself. It does not need to be told if the text that is given is Base64.

Example: `base64 hello world` will return "aGVsbG8gd29ybGQ=", 

Example 2: `base64 VGhpcyBpcyBqdXN0IGFuIGV4YW1wbGU=` will return "This is just an example.".

There are no aliases for this command.

<br />

## IsBase64
A utility that checks if a string is Base64.

Example: `isbase64 hello world` sends a notification saying that the text is NOT Base64.

Example 2: `isbase64 aGVsbG8gd29ybGQ=` sends a notification saying that the text IS Base64.

There are no aliases for this utility.

<br />

## Base32
A utility that encodes text into Base32, and also decodes Base32 into regular ASCII text.

This utility cannot detect if the text given is Base32 by itself. So it will have to be provided with what it is supposed to do.

### Modes:
- `to` Encodes ASCII text to Base32.
- `from` Decodes Base32 into ASCII text.

Syntax: `base32 \<mode\> <text/base32>

Example 1: `base32 to hello world` returns "NBSWY3DPEB3W64TMMQ"

Example 2: `base32 from KRUGS4ZANFZSA2TVON2CAYLOEBSXQYLNOBWGKLQ` returns "This is just an example."

There are no aliases for this utility.

<br />

## Base85
A utility that compresses text into Base85, and also decodes Base85 into regular ASCII text.

This utility cannot detect if the text given is Base85 by itself; it will have to be provided with what it is supposed to do.

### Modes:
- `to` Compresses ASCII text to Base85.
- `from` Decompresses Base85 into ASCII text.

Syntax: `base85 \<mode\> <text/base85>

Example 1: `base85 to hello world` returns "BOu!rD]j7BEbo7".

Example 2: `base85 from <+oue+DGm>C3=T>+CT.1AU%X#E,9)<` returns "This is just an example."

Base85 will return strings that have escape characters by default, like \\" instead of ".

You can change this using the `escapeBase85OutputText` setting. More on that [here](#managing-utilities-settings).

There are no aliases for this utility.

<br />

## GZip
This utility compresses and decompresses text into GZip and from GZip.

This utility cannot detect if the text given is already GZip. So it will have to be provided with what it is supposed to do.

### Modes:
- `to` Compresses text to GZip.
- `from` Decompresses text from GZip.

Example: `gzip to hello world` returns "CwAAAB+LCAAAAAAAAArKSM3JyVcozy/KSQEAAAD//wMAhRFKDQsAAAA=".

Example 2: `gzip from CwAAAB+LCAAAAAAAAArKSM3JyVcozy/KSQEAAAD//wMAhRFKDQsAAAA=` returns "hello world".

There are no aliases for this utility.

<br />

## SHAHashing
This utility hashes text into the various SHA forms.

### Modes:
- SHA1
- SHA256
- SHA384
- SHA512

Example: `sha256 hello world` returns "b94d27b9934d3e08a52e52d7da7dabfac484efe37a5380ee9088f7ace2efcde9".

Example 2: `sha384 hello world` returns "fdbd8e75a67f29f701a4e040385e2e23986303ea10239211af907fcbb83578b3e417cb71ce646efd0819dd8c088de1bd".

There are no aliases other than the main modes for this utility.

<br />

## MD5
Hashes text into MD5.

Example: `md5 hello world` returns "5EB63BBBE01EEED093CB22BB8F5ACDC3".

There are no aliases for this utility.

<br />

## Morse
This utility converts text into morse code and morse code back to text.

Example: `morse hello world` returns ".... . .-.. .-.. --- / .-- --- .-. .-.. -..".

Example 2: `morse .... . .-.. .-.. --- / .-- --- .-. .-.. -.. ` will give you "hello world" back.

There are no aliases for this utility.

<br />

## Autoclick
An interesting utility.

This utility uses the mouse and clicks at a set interval, for a set amount of times.

If you want to stop the autoclicker, press Ctrl + F7.

The syntax of the autoclicker is similar to a command-line (it uses a command-line parser).

### Syntax:
Values:
- `mousebutton`: "left/right/middle" (Required)
- `--interval` or `--i`: any integer in milliseconds (Not required, Default value: 0)
- `--count` or ``-c`: any integer below the 32 bit integer limit (Not required, Default value: Infinite)

Example: `autoclick left --interval 100 --count 10` will click the left mouse button every 100 milliseconds, 10 times.

Note: If you do not want an interval, then leave that blank, and if you do not have a set count and want to click forever, then leave that blank as well. For example, if you want the fastest possible autoclicker clicking forever, you can type `autoclick left`.

There are no aliases for this utility.

<br />

## Spam
A utlility that spams a certain amount of text, a certain number of times, at a certain typing speed, waiting a certain number of seconds in between each spam, and also possibly pressing enter in between each spam.

This utility is ENTIRELY dependent on notifications, if you can't see the notifications for some reason, please read [this](#2-i-cannot-see-any-notifications).

### Spam Configuration Order
1. **Text (string)**: The text that is going to be spammed.
2. **Count (int)**: The number of times that the text is going to be spammed.
3. **Interval (int)**: The delay in between each spam.
4. **Typing Speed (int)**: The delay in between each keypress.
5. **Press Enter (bool)**: Denotes whether the spambot will press enter in between each spam.

The toast notifications will come sequentially collecting all of this information.

After all the data for the spammer is collected, you can choose to Start the spambot, or Save the configuration.

### Saving configurations
First, the spammer will ask for a name for the spam configuration. This will be the name that defines the configuration, and is basically a key for you to run it later.

Second, you can choose to either run the spammer, or just save it and use it for later.

Saved spam configurations only last for the current instance of utilities-cs.

**This means that if you close utilities-cs and re-open it, your spam configurations will be gone.**

### Alternative Values for Certain Data
For some values like `count`, `interval`, and `typingspeed`, instead of inputting an integer, there are some preset values.

For `count`, you can replace it with `"infinite"` which results in the spambot spamming for eternity.

For `interval`, you can also put `0` which results in a 0 interval period, i.e., there will be no delay in between Spams.

For `typingspeed`, you can also put `0` which results in an extremely fast typing speed due to there being no delay in between each keypress.

There are no aliases for this utility.

### Using subcommands

There are two subcommands for the spam command.

They are: **list** and **clear**.

`**list**`: Copies a list of all currently registered spam configurations to the clipboard.

`**clear**`: Clears all registered spam configurations. (Basically the same as restarting the app.)

<br />

## Send
A utility that sends specific text to your keyboard at high speed.

Example: `send hello world` types "hello world" to your keyboard.

Special words:
```
"next": media next track,
"skip": media next track,
"prev": media prev track,
"previous": media prev track,
"play": media play/pause,
"pause": media play/pause,
```

**Warning:** You cannot use special characters like `()` or `[]` in your text.

There are no aliases for this utility.

<br />

## Notification
A utility that allows you to send your own Windows Toast Notification.

Syntax: `"<title>" "<subtitle>" <duration>`

Example: `notification "hello world" "this is a test notification" 5`

If you send a notification that is longer than ~8 seconds, then it will not stay on screen for 8 seconds, but instead will go to the action center, where it will be removed after the amount of time you set, or you can get rid of it yourself.

Aliases: `notify`, `notif`

<br />

## Reverse
Another simple utility which reverses text.

Example: `reverse hello world` returns "dlrow olleh".

There are no aliases for this utility.

<br />

## Length
A utility that returns the length of text.

Example: `length this is an example` returns a notification with the words:

```
Character count: 18
Word count: 4
```

Aliases: `len`.

<br />

## CharacterDistribution
A utility that returns the character distribution of text.

Example: `characterdistribution hello world` returns a string:

```
 : 1
d: 1
e: 1
h: 1
l: 3
o: 2
r: 1
w: 1
```

(The " : 1" is for spaces)

Aliases: `chardistr`, `chardistribution`, `characterdistr`

<br />

## CharacterCount
A utility that counts how many times a specific character is in a string.

Syntax: `charactercount <character> in <text>`

Example: `charactercount a in how are you doing` returns "a: 1".

Aliases: `charcount`

<br />

## Factors
Gets the factors of a number, like the factors of 10 are 1, 2, and 5.

Example: `factors 300` returns "1, 2, 3, 4, 5, 6, 10, 12, 15, 20, 25, 30, 50, 60, 75, 100, 150".

Aliases: `factorise`

<br />

## PrimeFactors
Prime factorises a number, like the prime factorisation of 300 is 2 × 2 × 3 × 5 × 5.

Example: `primefactors 500` returns "2 × 2 × 5 × 5 × 5".

Aliases: `primefactorise`

<br />

## Bubble
Another simple utility which turns all letters and numbers into bubbles.

Example: `bubble hello world 12345` returns ⓗⓔⓛⓛⓞ ⓦⓞⓡⓛⓓ ①②③④⑤.

There are no aliases for this utility.

<br />

## Doublestruck
A utility similar to bubbletext. This utility turns all letters into their doublestruck form.

Example: `doublestruck hello world!` returns 𝕙𝕖𝕝𝕝𝕠 𝕨𝕠𝕣𝕝𝕕!

Aliases: `dbs`

<br />

## Cursive
Another utility similar to bubbletext and doublestruck. This one turns all letters into cursive letters.

Example: `cursive hello world!` returns 𝓱𝓮𝓵𝓵𝓸 𝔀𝓸𝓻𝓵𝓭!

There are no aliases for this utility.

<br />

## Creepy
Another utility similar to cursive, doublestruck etc. This one turns all letters into creepy letters..?

Example: `creepy hello world!` returns h̴̜̕ḗ̸̫̽l̸͔̠̝̪̯͇͐̓͆l̸͔̠̝̪̯͇͐̓͆o̵̧̜̖͈̲͔͂͋́͝ w̸͉͂̈́̅̌̊o̵̧̜̖͈̲͔͂͋́͝r̶͍̎l̸͔̠̝̪̯͇͐̓͆d̸͉͛̈́̊̍͘!

There are no aliases for this utility.

<br />

## WingDings
A utility that converts text into wingdings.

Example: `wingdings hello world` returns "♒︎♏︎●︎●︎□︎ ⬥︎□︎❒︎●︎♎︎".

Aliases: `wd`

<br />

## Piglatin
Converts words into Piglatin.

Example: `piglatin hello world` returns "ellohay orldway".

There are no aliases for this utility.

<br />

## Flip
This utility flips letters. There's not much more to it than that.

Example: `flip do a flip!` returns !dᴉlɟ ɐ op. (It also reverses the text.)

Aliases: `flipped`, `upside-down`

<br />

## Exponent
A utility that converts text into its superscript form.

Mostly used for exponents in math, like x². It is the same thing as x^2, but looks fancier.

Syntax: `exponent {text or numbers}`

Example: `exponent hello world 12345` returns ʰᵉˡˡᵒ ʷᵒʳˡᵈ ¹²³⁴⁵.

Aliases: `ep`

<br />

## Raise
A utility that raises a number to another.

Syntax: `raise <base> to <exponent>`

Example: `raise 12 to 48` returns 6319748715279270675921934218987893281199411530039296.

There are no aliases for this utility.

<br />

## MathItalic
A utility that converts text into its math italic form.

Example: `mathitalic x + y = z` returns 𝑥 + 𝑦 = 𝑧.

Aliases: `mai`

<br />

## Remind
A utility that sends a reminder in the form of a notification.

Units:
```
"s" = second
"m" = minute
"h" = hour
```

Syntax: `remind {time} {text}`

Example: `remind 15s hello world` gives me a notification in 15 seconds.

Note: If you do not specify text, the utility will still work; instead telling you that the time is up.

There are no aliases for this utility.

<br />

## Escape
A utility that escapes characters in a string.

Example: `escape "man I like \ characters so much >>>"` returns \\"man I like \\\\ characters so much \\>\\>\\>\\"

There are no aliases for this utility.

<br />

## Replace
A utility that replaces a string with another string in a string.

Syntax: `replace "<old>" to "<new>" in "<text>"`

Example: `replace "ab" to "cd" in "abcdef"` returns cdcdef.

There are no aliases for this utility.

<br />

## Title
A very simple utility that turns the first letter of text to uppercase.

Example: `title hello how are you doing` returns "Hello How Are You Doing"

There are no aliases for this utility.

<br />

## Uppercase
An extremely simple utility that turns all lowercase text into uppercase.

Example: `uppercase hello world` returns "HELLO WORLD".

Aliases: `upper`

<br />

## Lowercase
Another extremely simple utility that converts all uppercase text into lowercase.

Example: `lowercase HELLO WORLD` returns "hello world".

Aliases: `lower`

<br />

## Snakecase
A utility that converts tesxt into snakecase.

Example: `snakecase hello world` returns "hello_world".

There are no aliases for this utility.

<br />

## Camelcase
A utility that converts text to camelcase.

Example: `camelcase hello world` returns "helloWorld".

There are no aliases for this utility.

<br />

## PascalCase
A utility that converts text to pascal case.

Example: `pascalcase hello world` returns "HelloWorld".

Aliases: `pascal`

<br />

## Format
A utility that formats utilities commands inside curly braces to their respective outputs.

This one is a bit difficult to explain so I'll just use an example.

Example: `format {cursive hello} {doublestruck world}`

We can see in the example that two seperate commands are given in the same sentence, so utilities formats the sentence and turns it into "𝓱𝓮𝓵𝓵𝓸 𝕨𝕠𝕣𝕝𝕕".

Format only reads commands that are inside curly braces, if you put something inside curly braces that IS NOT a utilities command, then the program will return a string with "errored" substrings.

This is especially useful when typing out mathematical expressions with several exponents. Like
```bash
format x{ep 2} + y{ep 3} {cp divide} z{ep 4}
```
will turn into: x² + y³ ÷ z⁴.

This utility **MIGHT** take a bit longer to run than the others, due to it having to run several other functions and overall just doing a lot of things, so you will have to be patient while running it.

There are no aliases for this utility.

<br />

## Percentage
A utility that handles percentages.

There are two different modes for this utility.

### Modes:
- It can find the number x from n percent of another number. Example 5% of 15 = 0.75
- It can find how much percent one number is to another. Example 12 is **80%** of 15.

Syntax for mode 1: `percentage <n>% of <num>`

Example: `percentage 23% of 400` returns 92.

The % after the first number and the `of` are required. Without them, the function will not run.

Syntax for mode 2: `percentage get <num1> and <num2>`

Example: `percentage get 12 and 51` returns 23.529411

Yes, the `and` is required. Without it, the function will not run.

Aliases: `percent`, `%`

Example with alias: `% 50% of 971` returns 485.5

<br />

## Average
This utility finds the percentage of a list of numbers.

Example: `average <num1>, <num2>, <num3>, <num4>...` (Can go on infinitely.)

The comma seperating the numbers is not required, but a space between each number is definitely required.

Aliases: `avg`

<br />

## Divide
A utility that divides two numbers, but instead of returning a decimal number, it will return the quotient as well as the remainder.

Example: `divide 12 7` will return "Answer: 1 and Remainder: 5".

Example 2: `divide 15 5` will return "Answer: 3".

There are no aliases for this utility.

<br />

## Root
A utility that finds the nth root of any number, or returns a fancy unicode symbol.

Modes:
- `get` which returns a fancy unicode root symbol.
- `calc` which calculates a root.

**Get:**

Syntax: `root get <num>`.

Example: `root get 2` returns √

Example 2: `root get 15` returns ¹⁵√

<br />

**Calc:**

Syntax: `root calc <n>st|nd|rd|th root of <num>`

Example: `root calc 2nd root of 12` finds the square root of 12, or the 2nd root of 12, which is 3.4641016151377544

Example 2: `root calc 3rd root of 729` finds the cube root of 729, which is 9.

<br />

There are no aliases for this utility.

<br />

## Cube Root
A utility which finds the cube root of a number, sends the answer as a notification and copies it to your clipboard.

Example: `cuberoot 729` returns 9.0

Aliases: `cbrt`

<br />

## HCF
A utility that finds the HCF of any amount of numbers.

**Note:** Numbers must be seperated with spaces, and no commas.

Example: `hcf 12 48 96` returns the HCF of those numbers, which is 12.

Aliases: `gcd`

<br />

## LCM
A utility that finds the LCM of any amount of numbers.

Similar to HCF, numbers must be seperated with spaces, and no commas.

Example: `lcm 12 128 256` returns the LCM of those numbers, which is 768.

There are no aliases for this utility.

<br />

## Fraction
A more complex utility which can do several functions that involve fractions.

### Modes:
- `get` returns a fraction form with fancy unicode, such as: 1/2 -> ¹⁄₂
- `add`/`subtract`/`multiply`/`divide` can be used to add/subtract/multiply/divide two fractions.
- `simplify` can be used to simplify a fraction to its lowest form.
- `convert` can convert a fraction into various forms.
- `check` can check if a fraction is of a certain type.

**Get:**

Converts a fraction into fancy unicode.

Example: `fraction get 12/24` returns ¹²⁄₂₄

The / is required in between the fraction. If it is not there, then the function will not run.

This mode does work with letters; however, some letters are not there in subscript form, so you will be greeted by an error if you use them. For example: doing `fraction 1/b` will give you an error, because the letter b is not available in subscript form.

List of letters that are not available in subscript:
```
b, c, d, f, g, w, y and z
```
<br />

**Add:**

Adds two fractions together. You can add a fraction and a fraction, or a mixed fraction and a mixed fraction.

Example: `fraction add 11/2342 and 112/4123` returns 43951/1379438. (Example with Fraction)

Example 2: `fraction add 1098 11/2342 and 302984 112/4123` returns 304082 43951/1379438. (Example with Mixed Fraction)

And yes, the `and` is required. If it is not there, then the function will not run.

<br />

**Subtract:**

Subtracts two fractions. You can subtract a fraction and a fraction, or a mixed fraction and a mixed fraction.

Example: `fraction subtract 123/1235 and 1987/128774` returns 13385257/159035890. (Example with Fraction)

Example 2: `fraction subtract 95687 123/1235 and 23749 1987/128774` returns 71938 13385257/159035890. (Example with Mixed Fraction)

<br />

**Multiply:**

Multiplies two fractions. You can multiply a fraction and a fraction, or a mixed fraction and a mixed fraction.

Example: `fraction multiply 28374/19872 and 23874/19287` returns 818117/462888. (Example with Fraction)

Example 2: `fraction multiply 12124 28374/19872 and 1297381 23874/19287` returns 15731314703 6528575/21292848. (Example with Mixed Fraction)

<br />

**Divide:**

Divides two fractions. You can divide a fraction and a fraction, or a mixed fraction and a mixed fraction.

Example: `fraction divide 48658/30632 and 76347/57440` returns 349364440/292332663. (Example with Fraction)

Example 2: `fraction divide 12 123/2135 and 123 123/534621` returns 0 45874026/468049645. (Example with Mixed Fraction)

<br />

**Simplify:**

Simplifies a fraction to its simplest form.

Example: `fraction simplify 5/10` returns 1/2.

<br />

**Convert:**

Converts a fraction to various forms.

Forms:
- `decimal`
- `percentage`/`percent`
- `mixed` (if fraction is already a mixed fraction, this will not work)
- `improper` (if fraction is already an improper fraction, this will not work)

Example: `fraction convert 1/2 to decimal` returns 0.5.

Example 2: `fraction convert 1/2 to percentage` returns 50%

The `to` is required.

**Check:**

Checks if a fraction is proper, or improper.

Syntax: `fraction check if <fraction> is <proper>|<improper>`

Example: `fraction check if 5/8 is improper` -> False.

**This mode does not support mixed fractions.**

<br />

Aliases: `fc`

<br />

## Reciprocal
A simple utility that finds the reciprocal of a number/

Example: `reciprocal 2132` returns 0.00046904315196998124.

There are no aliases for this utility.

<br />

## Randnum
A utility that generates a random number, similar to the [random number generator](https://www.google.com/search?q=random+number+generator) that you find on google.

Syntax: `randnum <first number>, <second number>`

Example: `randnum 1, 5` generates a random number from 1 to 5.

**Note:** A comma is necessary for seperating the two numbers.

Aliases: `randint`

<br />

## Factorial
A utility that finds the factorial of a number. If you don't know what a factorial is, then read [this](https://en.wikipedia.org/wiki/Factorial).

Syntax: `factorial <number>`

Example: `factorial 15` returns 1307674368000.

This utility makes use of the `factorial()` function in the `math` module.

There are no aliases for this utility.

<br />

## CommaSeperator
A utility that adds commas to a number. This follows the international system of numbers where commas are placed every 3 numbers.

Example: `commaseperator 123456789` returns 123,456,789.

This utility also supports numbers with decimals in it.

For example, `commaseperator 123456789.123` returns 123,456,789.123

Aliases: `cms`

<br />

## Pi
A utility that returns a specific number of digits of pi. (Max 10,000 Digits)

Example: `pi 3` returns "3.141".

There are no aliases for this utility.

<br />

## Lorem
A utility that returns a specific number of Lorem Ipsum words. (Max 10,000 words)

Example: `lorem 10` returns "Lorem ipsum dolor sit amet, consectetur adipiscing elit. Suspendisse quis".

Aliases: `loremipsum`.

<br />

## Exit
Exits utilities.

This will not give any sort of notification when it exits, it will just leave.

Example: `exit` will close utilities.

There are no aliases for this utility.

<br />

## Help
Opens up this wiki.

Usage: `help` or `help <a command>`.

Example: `help cursive` which opens the help section for cursive

Example 2: `help` just to open the main page.

There are no aliases for this utility.

<br />

## Got any Doubts?
Feel free to contact me on discord.

```
prokenz101#1035
```
And also if there were any typos, please DM me on discord.