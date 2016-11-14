
## Add service
* Open `/etc/bluewhale/services.xml`
* Add service:
 * eg.: `<service ip="" port="6080" ssl="false" protocol="HTTP" />`

## Add backend
* Open `/etc/bluewhale/backedns.xml`
* Add backend:
 * eg.: `<backend ip="127.0.0.1" port="5080" ssl="false" protocol="HTTP" gate=":6080"/>`

### Architecture
![Bluewhale deployment](https://raw.githubusercontent.com/uplusware/bluewhale/master/deployment.png)
