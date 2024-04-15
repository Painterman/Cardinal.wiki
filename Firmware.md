# Uploading firmware

By default Cardinal uses ZMK firmware.

To make your own firmware the first thing is to make a fork of either my built [firmware repository]( https://github.com/Painterman/zmk-config-cardinal) or follow the [guide provided by ZMK]( https://zmk.dev/docs/development/new-shield) to make your own fork from scratch [using my definitions]( https://github.com/Painterman/zmk-config-cardinal/tree/main/boards/shields), this is only recommended if you know how pin definitions and ZMK works, or your are interest in learning how its defined.

With your repository configured, the main way to compile the firmware will be with github actions, should be already set and once you make a commit the firmware will be automatically built.

In your own repository the first thing you should look at is at /config/cardinal.conf , here activate (y) or deactivate (n) the use of encoders and display accordingly. 

Next, if you are using a Nice!View you need to add to your build.yaml nice_view as shields, it should look like this: 
```
include:
  - board: nice_nano_v2
    shield: cardinal_left nice_view
  - board: nice_nano_v2
    shield: cardinal_right nice_view
```

Finally on /config/cardinal.keymap is the keymap you will be using. To customize your keymap use the reference provided by the [ZMK docs]( https://zmk.dev/docs) and don’t be afraid to ask around, the first time using ZMK is intimidating but should be manageable.

Some specifics when building the firmware: 

- The 5-way swtich is defined just under the normal shape of the keymap, if you aren’t using any of the 5-way switch you should set all of this to &none
- Sensor-bindings contains the actions of the rotary encoder, in order starting with lower left, under Pro Micro left, under Pro Micro right and lower right.
- If you are intimidated by coding your own keymap you can also try using the amazing [ZMK Keymap Editor]( https://nickcoutsos.github.io/keymap-editor/) by [nickcoutsos]( https://github.com/nickcoutsos), it’s a great tool and I did use it when building my keymap.

Once you have your firmware built you can flash you Pro Micro by resetting it 2 times quickly and coping the firmware onto it and you should be done, Congrats again!
