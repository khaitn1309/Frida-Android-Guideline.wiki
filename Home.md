Welcome to the Frida-Android-Guideline wiki!

1. Prepare Frida tools
- Python3 should be installed on your computer.
- Install package Frida: `pip install frida-tools`
- Install package Objection: `pip install objection`. For details, please visit [here](https://github.com/sensepost/objection/wiki/Installation#prerequisites).
- Download Frida server for android devices at this link: https://github.com/frida/frida/releases
*Note: Make sure the Frida server has the same version as the frida-tool on your computer. You can use `frida --version` to check.
- Push Frida Server to the android device:
> *	adb push frida-server-<version> /data/local/tmp
> *	adb shell
> *	cd data/local/tmp
> *	chmod 777 frida-server-<version>

2. Run Frida
- Open adb console and run Frida server:
> *	adb shell
> *	cd data/local/tmp
> *	./frida-server-<version> &

3. Run Objection and bypass cert pinning
- Connect the android device with your computer by a USB cable (You can skip this step if use simulator).
- You can find your app name: `frida-ps -Ua` 
- Run objection to hook into your app: `objection -g <your.app.name> explore`
- In Objection console, run `android sslpinning disable` to bypass cert pinning.
*Note: Objection can only bypass some common sslpinning lib like: OkHTTP, Traditional HttpsURLConnection, Retrofit (Wraps OkHTTP), ...

