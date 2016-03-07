#### How to use AppleALC
The only task you need to accomplish if your codec is [supported](https://github.com/vit9696/AppleALC/wiki/Supported-codecs) is to load the kernel extension and see if it works. You can use your bootloader for that but remember to load AppleALC earlier than AppleHDA (see `sudo kextstat` output for more detail).  

Follow an easy-to-use [guide](https://github.com/vit9696/AppleALC/wiki/Adding-codec-support) to add your codec support if it is not here yet. Please share your successful results afterwards.  

**Note 1**: AppleALC does not deal with `layout-id` values, it expects you to provide a correct DSDT(SSDT).  
**Note 2**: AppleALC does not deal with `HDA Hardware Config Resource` `IOKitPersonalities`(yet), it expects you to provide the necessary `IOKitPersonalities` in a separate kext.

#### How to control AppleALC
AppleALC accepts different boot arguments to control its behaviour:
- `alc_off` — to disable itself;
- `alc_dbg` — to print the debugging information;
- `-x` or `-s` will also disable AppleALC.