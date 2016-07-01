# Manual Install / Update
You can get a copy of **po-util** at [the Github repository](http://github.com/nrobinson2000/po-util).  The easiest way is to download `po-util.sh` from [this link](https://raw.githubusercontent.com/nrobinson2000/po-util/master/po-util.sh) and run:
```
./po-util.sh install
```
To setup po-util and install dependencies.

Alternatively, you can clone po-util with git:
```
git clone https://github.com/nrobinson2000/po-util
cd po-util
./po-util.sh install
```

When installing po-util, an alias is added to your `.bashrc` that allows you to run `po` from anywhere to use po-util.


# Quick Install / Update
```
cd ~
curl -fsSLO https://raw.githubusercontent.com/nrobinson2000/po-util/master/po-util.sh
chmod +x po-util.sh
./po-util.sh install
```
Copy and paste this into your terminal.  

Note: We download  everything from well known locations and Github.  While we believe this is a reasonable method as a quick start, it's always a good idea to know what is going on under the hood.  [The install script can be found on GitHub if you want to manually download and run it.](https://github.com/nrobinson2000/po-util/blob/master/download-po-util.sh)

