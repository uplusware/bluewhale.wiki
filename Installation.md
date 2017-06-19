* Run _release.sh_ to generate the installation files package.
 * `./release.sh 0.1 beta ubuntu`
* run _intsall.sh_ in installation package.
 * `sudo ./ubuntu-bluewhale-bin-beta-x86_64-linux/install.sh`
* configure _/etc/bwgated/bwgated.conf_. Pelease refer to the [example](https://github.com/uplusware/bluewhale/wiki/bwgated.conf-example)
* [Deploy the services and backends](https://github.com/uplusware/bluewhale/wiki/Deploy-the-services-and-backends) 
* Restart bluewhale
 * `sudo /etc/init.d/bwgated start`