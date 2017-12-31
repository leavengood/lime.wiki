For completeness/ubuntu-based convenience sake, here's a quickstart to getting developing on ubuntu under the assumption you do not have any go tools installed already. 

```
wget http://golang.org/dl/go1.3.linux-amd64.tar.gz
sudo tar -C /usr/local -xzf go1.3.linux-amd64.tar.gz
mkdir -p ~/src/gospace
```
Add the following to your `~/.zshrc` or `~/.bashrc` or whatever shell you use
```
export GOPATH=~/src/gospace
export PATH=~/src/gospace/bin:$PATH

After you add them, you should shut down the console(make this configuration take effect) 
and restart a new console.
```
Run the following to get the dependencies for developing lime:
```
echo 'yes' | sudo add-apt-repository ppa:deadsnakes
sudo apt-get update -qq
sudo apt-get install -qq libonig-dev mercurial python3.3 python3.3-dev git
sudo wget https://github.com/limetext/rubex/blob/master/oniguruma.pc /usr/lib/pkgconfig
sudo wget https://raw.githubusercontent.com/limetext/rubex/master/oniguruma.pc /usr/lib/pkgconfig
```
Now the app itself and the submodules:
```
cd ~/src/gospace
git clone https://github.com/limetext/lime.git
cd lime
go get github.com/limetext/lime/frontend/termbox
cd $GOPATH/src/github.com/limetext/lime
git submodule update --init
```
Ensure that everything worked out by running some tests: 
```
go test github.com/limetext/lime/backend/...
go test github.com/limetext/lime/frontend/termbox/...
```