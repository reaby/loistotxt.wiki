## 1. Download and install latest OBS-websocket
Click [here](https://github.com/Palakis/obs-websocket/releases) to visit OBS-websocket github page.
You wish to download for windows the .exe flavoured installer.

Run the installer.


## 2. Start OBS and setup the plugin

At obs go to `Tools` --> `Websocket server options`
![1](https://github.com/reaby/loistotxt/raw/master/resources/obs/1.jpg)

Setup the port and credentials.
![1](https://github.com/reaby/loistotxt/raw/master/resources/obs/2.jpg)

## 3. Edit loistoTXT config-file.

set Enabled to `true` and fill in your ip, port and credentials. You can set at this point the scenes to `"*"`

## 4. Start services 

Always first start OBS and then loistoTXT.
If loistoTXT server loses the connection to obs, you have to restart loistoTXT again to reconnect.

## 5. Using the scene switcher
OBS Scenes are sent right away to the right column.
To switch scenes, `Double click` the `Play` icon.
Active scene is highlighted with green background color.

![1](https://github.com/reaby/loistotxt/raw/master/resources/obs/3.jpg)
