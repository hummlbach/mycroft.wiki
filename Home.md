Welcome to the mycroft on ubports wiki!

# Getting the sources
```
mkdir ~/mycroft
cd mycroft
git clone https://github.com/cmusphinx/pocketsphinx
git clone https://github.com/MycroftAI/adapt
git clone https://github.com/MycroftAI/mimic
git clone https://github.com/MycroftAI/mycroft-core
```

# Abusing ubuntu-sdk-16.04 clickable docker container
`docker run -v ~/mycroft:/root/mycroft -it clickable/ubuntu-sdk:16.04-armhf bash`

# Building mimic
```
apt-get install libtool
./dependencies.sh --prefix="/usr/arm-linux-gnueabihf/" --host=arm-linux-gnueabihf
export PULSEAUDIO_LIBS="-L/usr/lib/arm-linux-gnueabihf -lpulse -lpulse-simple"
export PKG_CONFIG_PATH=/usr/arm-linux-gnueabihf/lib/pkgconfig/
./configure --with-audio=pulseaudio --host=arm-linux-gnueabihf --prefix=~/mycroft/arm-linux-gnueabihf
make
```

# Building pocketsphinx
```
apt-get install libpython-dev:armhf
apt-get install swig2.0
apt-get install bison
export PKG_CONFIG_PATH=/usr/lib/arm-linux-gnueabihf/pkgconfig/
cd ../sphinxbase
./configure --host=arm-linux-gnueabihf --prefix=~/mycroft/arm-linux-gnueabihf
make
cd ../pocketsphinx
./autogen.sh --host=arm-linux-gnueabihf --prefix=~/mycroft/arm-linux-gnueabihf
make
```