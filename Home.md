Welcome to the Dlink-dwa-131-installation-on-ubuntu-16.04.02 wiki!
Referencia do stackoverflow [aqui](https://askubuntu.com/questions/693500/dlink-dwa-131-wireless-adapter-not-working-on-ubuntu-15-10)

Executar esta sequencial de comandos no terminal.

sudo apt-get install git build-essential
git clone https://github.com/Mange/rtl8192eu-linux-driver.git
cd rtl8192eu-linux-driver
sudo make
sudo make install