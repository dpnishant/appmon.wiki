* Open a Terminal and change type `cd appmon/ipa_installer` and next when you type `python ipa_installer.py`, you shall see the following help message
```
usage: ipa_installer.py [-h] [-ipa IPA_PATH]
                        [-mobileprovision MOBILEPROVISION_PATH]
                        [-identity DEV_IDENTITY] [-uuid UUID] [-v]

optional arguments:
  -h, --help            show this help message and exit
  -ipa IPA_PATH         (Absolute) Path to IPA
  -mobileprovision MOBILEPROVISION_PATH
                        (Absolute) Path to embedded.mobileprovision (OPTIONAL)
  -identity DEV_IDENTITY
                        Developer Identity Hash (OPTIONAL)
  -uuid UUID            Device UUID (OPTIONAL)
  -v                    show program's version number and exit
```
* If you have created the developer profile (exactly as mentioned [here](https://github.com/dpnishant/appmon/wiki/4.b.i-Creating-a-iOS-Developer-Profile) and on the same Mac on which you shall be running the AppMon IPA Installer, then all you need to provide the script is the IPA's absolute path 
* Open a Terminal and just type `python ipa_installer.py -ipa <path of IPA>`, the script takes care of the rest of the things by itself 
* If still not sure, watch this [Tutorial Video](https://www.youtube.com/watch?v=8nzsihF2yMo)