
#### Create a new instance

- Select a g1-small 1 CPU 1.7 GB RAM
- Make sure it is on the gdg-x network
- Use the pre-built Ubuntu 15.04 LTS image

#### Software Configuration

- SSH into the new instance
- Make sure that the latest security patches are installed via `sudo apt-get update` and `sudo apt-get upgrade`
- Make sure that tmux is installed via `sudo apt-get install tmux`
- Install Node.js v0.12.x. Instructions [here](https://nodesource.com/blog/nodejs-v012-iojs-and-the-nodesource-linux-repositories).
- Install npm via `sudo apt-get install npm`
- Install bower and grunt-cli `sudo npm install bower grunt-cli -g`
- Install the libraries needed by the [PhantomJS Launcher](https://github.com/karma-runner/karma-phantomjs-launcher/issues/31) `sudo apt-get install libfontconfig`

#### Hub Installation

1. `cd /opt`
1. `sudo git clone https://github.com/gdg-x/hub.git`
1. `chown -R <your user name> hub/`
1. `cd hub`
1. `npm install`
1. `bower install`
1. `grunt`

#### Hub Configuration

1. Setup the keys in `lib/config/keys.js`

#### Run the Hub

1. Open Tmux `tmux`
1. Setup iptables forwarding of port 80 to 3000 (should only be needed once for a new server). `npm runScript configProd`
1. Run the Hub `npm runScript startProd`
1. Detach from Tmux `Ctrl-B` then `d`

To get back into Tmux after detaching or a fresh login, `tmux a`.
