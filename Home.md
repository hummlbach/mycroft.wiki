# Welcome to the mycroft on ubports wiki!

## Bringing to life and test each component

### Getting the sources
```
mkdir ~/mycroft
cd mycroft
git clone https://github.com/cmusphinx/pocketsphinx
git clone https://github.com/MycroftAI/adapt
git clone https://github.com/MycroftAI/mimic
git clone https://github.com/MycroftAI/mycroft-core
git clone https://github.com/cmusphinx/sphinxbase
```

### Abusing ubuntu-sdk-16.04 clickable docker container
`docker run -v ~/mycroft:/root/mycroft -it clickable/ubuntu-sdk:16.04-armhf bash`

### Building mimic
```
apt-get install libtool
./dependencies.sh --prefix="/usr/arm-linux-gnueabihf/" --host=arm-linux-gnueabihf
export PULSEAUDIO_LIBS="-L/usr/lib/arm-linux-gnueabihf -lpulse -lpulse-simple"
export PKG_CONFIG_PATH=/usr/arm-linux-gnueabihf/lib/pkgconfig/
./configure --with-audio=pulseaudio --host=arm-linux-gnueabihf --prefix=~/mycroft/arm-linux-gnueabihf
make
make install
```

### Building pocketsphinx
```
apt-get install libpython-dev:armhf
apt-get install swig2.0
apt-get install bison
export PKG_CONFIG_PATH=/usr/lib/arm-linux-gnueabihf/pkgconfig/
cd sphinxbase
./configure --host=arm-linux-gnueabihf --prefix=~/mycroft/arm-linux-gnueabihf
make
make install
cd ..
cd pocketsphinx
./autogen.sh --host=arm-linux-gnueabihf --prefix=~/mycroft/arm-linux-gnueabihf
make
make install
```
### Bringing stuff to the phone
`scp -r ~/mycroft/arm-linux-gnueabihf phablet@phablet:~`

### Testing mimic
`~/arm-linux-gnueabihf/bin/mimic -voice slt  "hello, my name is yumi. what do you want me to do, master?"`

### Testing pocketsphinx
```
export LD_LIBRARY_PATH=~/arm-linux-gnueabihf/lib
~/arm-linux-gnueabihf/bin/pocketsphinx_continuous -inmic yes -hmm ~/arm-linux-gnueabihf/share/pocketsphinx/model/en-us/en-us -lm ~/arm-linux-gnueabihf/share/pocketsphinx/model/en-us/en-us.lm.bin -dict ~/arm-linux-gnueabihf/share/pocketsphinx/model/en-us/cmudict-en-us.dict
```

### Installing and testing adapt (on the phone)
```
ssh phablet@phablet
sudo mount -o remount,rw /
sudo apt-get update
sudo apt-get install python3-pip virtualenv git
virtualenv adapt_test
. adapt_test/bin/activate
pip install -e git+https://github.com/mycroftai/adapt#egg=adapt-parser
wget https://raw.githubusercontent.com/MycroftAI/adapt/master/examples/multi_intent_parser.py
python multi_intent_parser.py  "what's the weather like in tokyo"
python multi_intent_parser.py "play some music by the clash"
```
