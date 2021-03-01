# MDPin
MDPin is a server and a website. It contains an UI to fake a Android login screen to steal their pin code. It works via a web browser, by going fullscreen.

<p float="left">
  <img src="https://user-images.githubusercontent.com/26277763/108247440-90746d80-714a-11eb-8fa2-265f371a11b6.png" width="240" />
  <img src="https://user-images.githubusercontent.com/26277763/108247444-910d0400-714a-11eb-80b8-0d5e15f0c17e.png" width="240" /> 
  <img src="https://user-images.githubusercontent.com/26277763/108247446-91a59a80-714a-11eb-848a-da732dde1000.png" width="240" />
</p>

## How it works

When the user reaches your webpage, and they try to click on a button (Eg. A fake "Connect to wifi" button), it will trigger fullscreen and launch an interface which tries to mimick as close as possible Android's login screen.

They will be prompted to slide up and enter their password. The password is sent to you by the webpage (which you are hosting) to the Server (which you are hosting too). After then, there is an unlock animation, and the user will be redirected to `https://www.google.com` thinking their device just unlocked.

MDPin now includes a web server to serve the website which makes the Interface. The website will call the Server, which retrieves the device model as well as the collected Password Pin. However, you can also host it yourself on a different server. It can be anything: eg. Wamp, Apache2, Httpd or even an ESP8266/32. All the static files to be served are in the static folder.

## Misc

#### Wallpapers

Wallpapers are chosen automatically for the device model. However, fallback haven't been written yet for when a device brand hasn't been added, so if you encounter a blank page when going fullscreen, make sure to drop an issue in the issue tab for me to fix it.

#### Battery Level

Battery Level is deteected automatically with the browser's API. However, not all browsers may support that feature.


#### Fullscreen

Not all browsers support FullScreen. Some InApp browser do support it though (Eg. visiting a link through Reddit/Instagram etc...). Some of those browser are insecure as they do not prompt the user when they enter fullscreen.
#### Carrier

A new feature will soon come to automatically detect the device's carrier bases on their ISP. This will detect the user's carrier if they are using 3G/4G/5G.
