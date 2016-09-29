#### How to use AppleALC
The only task you need to accomplish if your codec is [supported](https://github.com/vit9696/AppleALC/wiki/Supported-codecs) is to load the kernel extension and see if it works. You can use your bootloader for that but remember to load AppleALC earlier than AppleHDA (see `sudo kextstat` output for more detail).  

Follow an easy-to-use [guide](https://github.com/vit9696/AppleALC/wiki/Adding-codec-support) to add your codec support if it is not here yet. Please share your successful results afterwards.  

**Note**: AppleALC does not deal with `layout-id` values, it expects you to provide a correct DSDT(SSDT).  

#### How to control AppleALC
AppleALC accepts different boot arguments to control its behaviour:
- `-alcoff` — to disable itself;
- `-alcdbg` — to print the debugging information (if the extension was compiled in debug mode);
- `-alcbeta` - to enable AppleALC on unsupported systems (usually unreleased or old ones);
- `-alclowmem` — to disable memory consuming functionality (like prelinked kernel decompression);
- `-alcpolicy` — to force TrustedBSD policy-based loading mode;
- `-alciokit` — to force IOService::start-based loading mode;
- `-x` or `-s` will also disable AppleALC.

#### How to extract the debug log
After booting with `-alcdbg` run the following commands in Terminal and save the output.

_10.12 and newer_:  
`log show --predicate 'process == "kernel" AND eventMessage CONTAINS "AppleALC"' --style syslog --source`  
_10.11 and older_:  
`cat /var/log/system.log | grep AppleALC`