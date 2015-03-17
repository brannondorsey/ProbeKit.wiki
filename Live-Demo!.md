![](http://brannondorsey.com/hidden/github_images/butterflies_live_demo.png)

I've managed to get a live demo going as [this commit](https://github.com/brannondorsey/SSIDButterflyCollection/tree/ecc0f7612313dd88f37213960d524eea9af230c5). Its:

1. Configuring a wireless device into monitor mode and hopping channels 1-12 listening for probe requests
2. Streaming probes them to `data/probes.csv`
2. Setting up a Webserver at localhost:3000
3. Piping all probes to the web client via socket.io

Furthermore, the client parses the `data/probes.csv` that it loads via ajax on `$(document).ready` exactly the same way that it parses the probes received via websockets guaranteeing that it's data will remain in sync with page refreshes.

To run this demo you must have be running linux with nodejs version 0.12.x and tshark installed.

```
git clone https://github.com/brannondorsey/SSIDButterflyCollection.git
cd SSIDButterflyCollection/node
npm install
sudo node server.js --interface=wlan0 # use your own interface
```