## Dappley Installation instructions - Ubuntu

### Install Go Language
#### Option 1: Official Go Installation Instruction
*Ref: https://golang.org/doc/install*

1. Update package list from repositories and apply latest updates to system
```bash
sudo apt-get update
sudo apt-get -y upgrade
```

2. Download Go binary archive file (you may check [golang download page](https://golang.org/dl/) for the latest 1.10 version.
```bash
wget https://dl.google.com/go/go1.10.3.linux-amd64.tar.gz
```

3. Extract the downloaded archive and install it
```bash
sudo tar -xvf go1.10.3.linux-amd64.tar.gz
sudo mv go /usr/local
```

4. Setup Go environment
```bash
export GOROOT=/usr/local/go
export PATH=$PATH:$GOROOT/bin
```
> Tips: To make the `PATH` variable permanent, add `export PATH=$PATH:/usr/local/go/bin` to the bottom of the `~/.profile` file.

5. Verify Go installation
```bash
go version

# Expected output:
go version go1.10.3 linux/amd64
```
```bash
go env

# Output should contain:
GOROOT="/usr/local/go"
```

#### Option 2: Install Go from Ubuntu repository
> Note: This may install a slightly older version of Go. Please make sure it installs version 1.10.1 or higher.

1. Install Go with Apt package manager
```bash
sudo apt-get install golang-go
```

2. Verify Go installation
```bash
go version

# Expected output:
go version go1.10.1 linux/amd64
```

### Setup Go Workspace and Install `dep`
*Ref: https://golang.github.io/dep/docs/installation.html*

1. Set up the path to Go workspace
```bash
go env GOPATH

# Expected output:
/path/to/go/workspace

# Run the following if NOTHING showed up in the output:
export GOPATH=/path/to/go/workspace
```

2. Install the binary for `dep` (the dependency management tool for the Go language)
```bash
curl https://raw.githubusercontent.com/golang/dep/master/install.sh | sh
```

3. Make sure `dep` command is available.
```bash
which dep

# Expected output:
/path/to/go/workspace/bin/dep

# Run the following if NOTHING showed up in the output:
export PATH=$PATH:$(go env GOPATH)/bin
```
> Tips: To make the `PATH` variable permanent, add `export PATH=$PATH:/path/to/go/workspace/bin` to the bottom of the `~/.profile` file.

### Download and Run dappley in Go Workspace

1. Make sure `GOPATH` is set correctly. The following command should return the path:
```bash
go env GOPATH

# Expected output:
/path/to/go/workspace

# Run the following if NOTHING showed up in the output, or you want to change the path:
export GOPATH=/path/to/go/workspace
```

2. Get the Go project from github
```bash
go get -u -v github.com/dappley/go-dappley
```

3. Check, install dependencies and run tests.
```bash
cd /path/to/go/workspace/src/github.com/dappley/go-dappley
make
```
4. Try to run it!
```bash
cd dapp
./dapp

# Output should contain similar messages as follow:
INFO[0000] Full Address is /ip4/127.0.0.1/tcp/37297/ipfs/QmbvPuDp447S4BDJpohsaYdctuk2KjUoKxUTKXRkt6xi8C
INFO[0000] Miner Address is 121yKAXeG4cw6uaGCBYjWk9yTWmMkhcoDD
Usage:
  createwallet
  getbalance -address ADDRESS
  addbalance -address ADDRESS -amount AMOUNT
  listaddresses
  printchain
  send -from FROM -to TO -amount AMOUNT
  setListeningPort -port PORT
  addPeer -address FULLADDRESS
  sendMockBlock
  syncPeers
  setLoggerLevel -level LEVEL
  addProducer -address PRODUCERADDRESS
  setMaxProducers -max MAXPRODUCERS
  exit
Enter command: INFO[0000] Dpos Starts...
```

5. To stop the program, type `exit` then press "Enter".

### Run a Test Network of dappley Nodes
1. Run a seed node
```bash
cd /path/to/go/workspace/src/github.com/dappley/go-dappley/dapp
./dapp -f conf/seed.conf
```

2. Write down the full address from console output. e.g. If you see:
```bash
INFO[0000] Full Address is /ip4/127.0.0.1/tcp/37297/ipfs/QmbvPuDp447S4BDJpohsaYdctuk2KjUoKxUTKXRkt6xi8C
```
Then write down `/ip4/127.0.0.1/tcp/37297/ipfs/QmbvPuDp447S4BDJpohsaYdctuk2KjUoKxUTKXRkt6xi8C`

3. On a new terminal, edit `conf/node.conf` file.
```bash
# On the new terminal
cd /path/to/go/workspace/src/github.com/dappley/go-dappley/dapp
nano conf/node.conf
```

4. Replace the `seed` configuration in `nodeConfig` with the full address you wrote down. Save the file after editting.
```javascript
// In `conf/node.conf`, look for:
nodeConfig{
  seed: "/ip4/127.0.0.1/tcp/37297/ipfs/QmbvPuDp447S4BDJpohsaYdctuk2KjUoKxUTKXRkt6xi8C"
  /*...some more configs*/
}
```

5. Run another dapplet node. Check if the 2 nodes are connected.
```bash
./dapp -f conf/node.conf

# You should find the following messages in the output
INFO[0000] Stream Connected! Peer Addr:/ip4/127.0.0.1/tcp/12345
```

6. Try out the following commands on both nodes by typing it then press "Enter":
* `syncPeers` (synchronize the blockchain from peers)
* `createwallet`
* `addbalance -address WALLETADDRESS`
* `getbalance -address WALLETADDRESS`
* `send -from WALLETADDRESS1 -to WALLETADDRESS2 -amount 1`


### (Optional) Download GoLand IDE
1. Navigate to [JetBrains GoLand download page](https://www.jetbrains.com/go/download/) using your favourite browser.
2. Click the "Download" button
3. Unpack the `GoLand-WHATEVER.VERSION.tar.gz` file using the following command:
```bash
tar -xzf GoLand-WHATEVER.VERSION.tar.gz
# Move the extracted folder to a desired locations
mv GoLand-WHATEVER.VERSION /path/to/goland
```
4. Run `GoLand.sh` from the `bin` subdirectory.
```bash
cd /path/to/goland/bin
./GoLand.sh
```
5. (Optional) If you are using the default GNOME desktop, you may add GoLand in the launcher by using the following commands:
```bash
nano ~/.local/share/applications/jetbrains-goland.desktop
```
Then paste the following contents to the file:
```ini
[Desktop Entry]
Version=1.0
Type=Application
Name=JetBrains GoLand
Icon=/path/to/goland/bin/goland.png
Exec="/path/to/goland/bin/goland.sh" %f
Comment=GoLand IDE
Categories=Development;IDE;
Terminal=false
StartupWMClass=jetbrains-goland
```works
