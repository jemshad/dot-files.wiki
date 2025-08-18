Setup shortcuts on extra mouse buttons

### xbindkeys setup
* for mapping microsoft sculpt mouse scroll wheel buttons (tilt left and tilt right)
#### Dependencies
* `xev`
* `xbindkeys`
* `xdotool`

`sudo apt install -y x11-utils xbindkeys xdotool`

#### Steps
1. Run `xev -event button` to make sure all mouse buttons are recognized and also to get the numbers that correspond to the buttons. Scroll wheel left and right seems to be `button 6` and `button 7`. 

NOTE: This seem to appear undetected when there is already an existing mapping.
1. In `~/.xbindkeysrc`, add lines for button 6 and button 7
```
"xdotool key Left"  # left arrow key on mouse scroll wheel tilt left
  b:6

"xdotool key Right"  # right arrow key on mouse scroll wheel tilt right 
  b:7
```
3. Force config reload xbindkeys if not automatically reloading `killall -HUP xbindkeys`
4. Assign show-clipboard shortcut ([parcelite](https://github.com/rickyrockrat/parcellite))
```
"xdotool key --clearmodifiers alt+g"
  b:8
```
5. Add shortcut to [switch audio output device](https://github.com/jemshad/switch-audio-device)
```
"$HOME/bin/switch-audio.py"
  shift+control+s
```
