# A Tour of Chrysalis

This will be a short tour of Chrysalis, showing what it can do, and how. It's not an exhaustive tour, and may not be entirely up to date either, but it provides more information than a single screenshot in the README.

## Selecting a keyboard

![Selecting a keyboard](https://user-images.githubusercontent.com/17243/186128432-585e8b90-24e8-4634-ab79-b2bb5515330b.png)

When Chrysalis starts up, it will look for supported keyboards, and will display a menu of available ones. If no supported keyboards are connected, it will say so, too.

## The main menu

![Screenshot from 2022-08-23 11-54-46](https://user-images.githubusercontent.com/17243/186129313-cd0e1779-e43e-4fc5-9043-8d15963a8ca8.png)

Just for reference, the main menu on the left side. Some of the items on the menu require a connected keyboard, and are not shown unless connected.

## Preferences

Before diving into the more interesting parts, lets get the simpler things out of the way, starting with preferences.

### User Interface

![Screenshot from 2022-08-23 11-55-52](https://user-images.githubusercontent.com/17243/186129484-24be3ac2-5d01-4e34-91b8-66f74c535f50.png)

![Screenshot from 2022-08-23 11-56-15](https://user-images.githubusercontent.com/17243/186129540-1c5b9648-ea87-4031-8c41-29d27ddb2c2d.png)

In the User Interface part of Preferences, we can customise the look of Chrysalis, like switching between Light and Dark mode (there'll be a dark mode screenshot later), enabling automatic updates (of Chrysalis itself, and the firmware files separately), choosing the layout used on the operating system side, and a couple of other things. The descriptions should be pretty self explanatory.

### My Keyboard

The My Keyboard part of Preferences deal with settings stored on your keyboard, and as such, require a connected keyboard. These are settings that aren't strictly tied to the key- or colormap, such as LED brightness, LED Idle time, the default layer, and so on. These are settings you can tweak that don't translate to keymap changes.

![Screenshot from 2022-08-23 11-59-01](https://user-images.githubusercontent.com/17243/186130143-a17d777d-7cc0-4a27-a922-ce635a1a4957.png)

### Developer Tools

In most cases, you won't need to visit the developer tools sub-page. Verbose logs are enabled by default, and the developer console can also be opened with `Control+Shift+I` (or `Command+Option+I` on macOS).

![Screenshot from 2022-08-23 11-59-21](https://user-images.githubusercontent.com/17243/186130223-1fc7e26e-b0d0-4b6b-9ce4-dee46b74e79c.png)

## Firmware update

![Screenshot from 2022-08-23 12-00-35](https://user-images.githubusercontent.com/17243/186130524-c6416a08-f9bf-4910-9910-cd32ea574648.png)

The Firmware update screen is for - as the name implies - updating firmware. It displays your current firmware version (if that information is available), the latest firmware version Chrysalis shipped with (or downloaded), and offers a way to flash custom firmware too. The screen also allows you to view the changelog of the latest firmware.

## Layout Cards

![Screenshot from 2022-08-23 12-02-09](https://user-images.githubusercontent.com/17243/186130878-d4393d80-d26b-4813-b92d-6cca31363b8c.png)

The screenshot doesn't really do this justice. The goal of this screen is to print it, and hang it on the wall to aid in learning a new layout.

## Layout & Colormap Editor

The primary screen of Chrysalis, where most time will likely be spent. This is the screen we land on when connecting to a keyboard.

![Screenshot from 2022-08-23 12-03-06](https://user-images.githubusercontent.com/17243/186131084-b0e6a0a8-6794-496e-aaf6-ebb70e5589a2.png)

![Screenshot from 2022-08-23 12-14-45](https://user-images.githubusercontent.com/17243/186133373-e8f824f7-7081-4f3f-ad4d-387e2981e25d.png)

The keyboard is displayed in the main area, with a floating, draggable key picker at the bottom, and a sidebar of available keys on the right side. By default, features not available in the running firmware are hidden from the sidebar, but this can be changed in Preferences.

Changes are not saved immediately. They are only committed to the keyboard's EEPROM when you press the save button in the lower left corner of Chrysalis. Changes can be discarded by clicking the "X" button on the top bar. The "X" replaces the hamburger menu button when there are unsaved changes, screenshots will below will show this, too.

### Augmenting a key with a modifier

You can augment any of the standard keys with modifiers - even multiple modifiers, without the use of macros, right from Chrysalis. This lets you create keys that input, say, `!` or similar symbols, and put them on a symbol layer. Or as in this screenshot below, on the top row. Or anywhere else you wish to. You can create a `Ctrl+Alt+L` or `Super+L` key to lock your screen easily, for example.

![Screenshot from 2022-08-23 12-03-57](https://user-images.githubusercontent.com/17243/186131328-b93e991f-7b81-4672-8661-05ce585712c9.png)

If the selected key is a modifier key, this section lets you turn it into a Sticky (OneShot) modifier, too:

![Screenshot from 2022-08-23 12-40-29](https://user-images.githubusercontent.com/17243/186138202-6116739f-10d5-43c2-a163-08852841e0e9.png)

### Secondary actions

Secondary actions lets you configure different behaviour for a single key depending on whether it was tapped, or if it is held. This allows you to put modifiers on the home row: you simply need to hold them. It also allows you to have them work as a layer shift when held. Both are shown in screenshots below.

![Screenshot from 2022-08-23 12-05-19](https://user-images.githubusercontent.com/17243/186131583-a2581fdb-99ab-4981-9726-1b7eaba2ba08.png)

![Screenshot from 2022-08-23 12-05-54](https://user-images.githubusercontent.com/17243/186131702-e1a16dd0-7fd5-4982-827e-9524058e57fb.png)

![Screenshot from 2022-08-23 12-06-18](https://user-images.githubusercontent.com/17243/186131752-38e83367-2490-40f4-ab49-8ccf1711fe89.png)

### Colors

On keyboards that have LEDs, you can edit at 16-color palette, and assign colors to each key. You can select a color from the palette, and use the selector below to configure which color should be used for the selected palette entry. When you select a key on the main keyboard and click a color in the palette, the key will be assigned the clicked palette entry.

![Screenshot from 2022-08-23 12-06-45](https://user-images.githubusercontent.com/17243/186131840-3da3060d-ef40-4e0e-8649-271ec42a6587.png)
N.B. for these colours to be active, you need to be in LED mode 14. You can either select this in Preferences/My Keyboard/LEDs/Default led mode, or press the "led" key 14 times on the keyboard. 

### Layers & keymaps

Shifting, Locking to, moving to layers? Those are all right here, along with OneShot layers, which Chrysalis labels as "Layer shift for next action", to not require prior knowledge of terminology.

![Screenshot from 2022-08-23 12-07-23](https://user-images.githubusercontent.com/17243/186131947-5c851ef8-d7e5-4287-bcb4-a56074c7616d.png)

### Brightness, Volume, and Media Control

![Screenshot from 2022-08-23 12-08-01](https://user-images.githubusercontent.com/17243/186132395-e78712e6-a21d-4c36-a4ef-869bb0dcc09a.png)

### Mouse Control

Your keyboard can act as a mouse too, so your hands never need to leave the comfort of the keyboard. You can even do a binary search over your screen using Mouse Warp keys! These do not entirely replace the need for a pointing device, but they do make it possible to reach out to one less often.

![Screenshot from 2022-08-23 12-10-09](https://user-images.githubusercontent.com/17243/186132478-f22f96b0-e017-4b4b-96de-fb090e0cb5ff.png)

### Dynamic Macros

Dynamic Macros are macros that are stored in the EEPROM of your keyboard, macros that are editable directly from within Chrysalis. They are more limited than firmware macros, which can execute arbitrary code too, but they can be quite powerful nevertheless.

![Screenshot from 2022-08-23 12-10-43](https://user-images.githubusercontent.com/17243/186132592-9e95ce85-688f-4c84-b98f-b0bbc0927b44.png)

#### Macro Editor

![Screenshot from 2022-08-23 12-12-23](https://user-images.githubusercontent.com/17243/186132897-57a29f30-f6bd-4c03-b8e9-0825cd7363dc.png)

## Dark Mode

![Screenshot from 2022-08-23 12-45-44](https://user-images.githubusercontent.com/17243/186139174-a0133061-b7df-44c3-84f5-804ba9a527ea.png)
