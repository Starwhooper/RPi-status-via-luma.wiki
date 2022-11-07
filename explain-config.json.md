# The File itself:
## copy of current config file
```
{
   "luma":{
      "demo_opts.py":{
         "folder":"/opt/luma.examples/examples"
      }
   },
   "display":{
      "width":128,
      "height":160
   },
   "backgroundcolor":"BLACK",  -> htmlcode color of background
   "boxmarginleft":27,         -> count of pixel from left border of display to left border of Text
   "fontcolor":"WHITE",        -> default color of font
   "imagerefresh":0.2,         -> sleeptime of image refesh. 0.2 means that it paused 200ms. Or with other words: 0.2 = 5fps, 0.1 = 10 fps, 0.4 = 2.5fps
   "components":[              -> as follow the components that should be displayed. You can remove or reorder the components.
      "hostname",              -> shows name of host as title
      "currentdatetime",       -> current date and time
      "cpu",                   -> cpu usage
      "ram",                   -> ram usage and size; information about GPU RAM reservation
      "ipping",                -> current ip, and connection check to local and remote destinations
      "uptime",                -> system uptime
      "board",                 -> which Raspberry Board it used
      "temperatur",            -> CPU temperatur
      "drives",                -> drive usage and sizes
      "lastbackupimage",       -> last created image backup (i recommend to create backups with this tool: https://github.com/Starwhooper/RPi-backup)
      "os",                    -> Version of Raspbian or Raspberry OS
      "version",               -> Version of this script
      "helloworld"             -> Hello World string
   ],
   "component_drive":{         -> configures the component drive (in case is used above)
      "drive":[              
         "/",                  -> path of one drive
         "/mnt/drive2"         -> path of another drive
      ]
   },
   "component_hostname": {     -> configures the component hostname (in case is used above)
    "font": {
      "default": false,
      "ttffile": "/opt/luma.examples/examples/fonts/code2000.ttf", -> TTF File for pretty title
      "size": 16               -> size of font
    }
   },
   "component_ipping":{
      "localpingdestination":"", -> destination of local ping. Fallback: local ip ends with .1
      "pingintervall":300,
      "remotepingdestination":"8.8.8.8"  -> destination of remote ping. the goole DNS
   },
   "component_lastbackupimage":{
      "checkforlatestfile":"/mnt/%HOSTNAME%/*.img" -> path to backup image
   },
   "pushover":{
      "messages":1,   -> 1 in case you with get messages
      "apikey":"",    -> pushover apikey
      "userkey":""    -> pushover userkey
   }
}
```
