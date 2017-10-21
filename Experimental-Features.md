Xcode Simulator Automation
==========================
* Run AppMon Sniffer in Listen Mode (suitable for Xcode Simulator automation)

```shell
git clone https://github.com/dpnishant/appmon
cd appmon && git checkout LISTEN_MODE
python appmon.py -mode listen

curl "http://127.0.0.1:5000/connect/?a=Gadget&spawn=0&p=iossim&s=scripts/iOS&ls=0&report=test"
```


