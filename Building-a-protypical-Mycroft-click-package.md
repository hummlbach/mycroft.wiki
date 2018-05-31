### Getting the sources
```
mkdir ~/mycroft
cd ~/mycroft
git clone https://github.com/MycroftAI/mimic
git clone --depth=1 https://github.com/MycroftAI/mycroft-core
git clone https://github.com/hummlbach/mycroft utmycroft
```

### Building mimic
```
docker run -v ~/mycroft:/root/mycroft -it clickable/ubuntu-sdk:16.04-armhf bash
cd ~/mycroft/mimic
apt-get install libtool
./dependencies.sh --prefix="/usr/arm-linux-gnueabihf/" --host=arm-linux-gnueabihf
export PULSEAUDIO_LIBS="-L/usr/lib/arm-linux-gnueabihf -lpulse -lpulse-simple"
export PKG_CONFIG_PATH=/usr/arm-linux-gnueabihf/lib/pkgconfig/
./configure --with-audio=pulseaudio --host=arm-linux-gnueabihf --prefix=~/mycroft/arm-linux-gnueabihf
make
make install
exit
```

### Building mycroft-core 
Due to our lack of knowledge and time we've built mycroft-core on a phone with root partition mounted rw:

```
adb shell mkdir -p /home/phablet/.local/share/mycroft.hummlbach/mycroft-core 
adb push mycroft-core /home/phablet/.local/share/mycroft.hummlbach/mycroft-core 
adb shell
sudo mount -o remount,rw /
cd .local/share/mycroft.hummlbach/mycroft-core 
sudo apt-get update
./dev_setup.sh -sm
exit
```

### Building the click
```
mkdir -p ~/mycroft/utmycroft/dist/mycroft-core
mkdir -p ~/mycroft/utmycroft/dist/mycroft-dependencies
cd ~/mycroft/utmycroft/
adb pull /home/phablet/.local/share/mycroft.hummlbach/mycroft-core dist/mycroft-core
cd dist/mycroft-core
chmod a+x *.sh scripts/*
patch -p1 < ../../patches/mycroft_core_changes.patch
cd ~/mycroft/utmycroft/
cp -r ~/mycroft/arm-linux-gnueabihf/* dist/mycroft-dependencies/
clickable -k 16.04
```

Hoooray!