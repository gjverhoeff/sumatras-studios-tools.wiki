### Get VLC Status

Gives VLC Status information about the currently played media of VLC over HTTP. Make sure that HTTP Interface is enabled for VLC and that it is reachable over the network. For more information about the HTTP interface and setting this up within VLC check [THIS LINK](https://hobbyistsoftware.com/vlcsetup-win-manual-2).

Information includes:
* Title (String)
* Artist (String)
* Album Art Media URL (String) that can be used with the native Download Image node to use as a texture
* Media Lenght (Integer) in Seconds
* Media Postion (Float) from 0 to 1 where 0 is the beginning and 1 is the end

[YouTube Tutorial](https://www.youtube.com/watch?v=-38ac533eJ8)

![GetVLCStatus](https://github.com/gjverhoeff/sumatras-studios-tools/blob/main/images/VLCStatus.png?raw=true)


***