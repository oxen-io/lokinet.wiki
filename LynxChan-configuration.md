install lokinet and make sure it's bootstrapped (`./lokinet-bootstrap`)

it's like tor but instead of an IP, you get a whole network card. So you'll have a new private IP address on this virtual network card, and then you just bind lynxchan/nginx to it.

in ~/.lokinet/lokinet.ini add:
```
[services]
lynxchan_hs=/root/.lokinet/lynxchan_hs.ini
```

and in ~/.lokinet create lynxchan_hs.ini
```
[endchan_section]
keyfile=/root/.lokinet/lynxchan_hs.private
ifaddr=10.10.0.1/16
ifname=lynxhs0
```
the private file doesn't need to exist and will be made on first run. Don't lose this file after it's made, back it up, it holds the keys to your address.

Then just restart lynxchan, it should bind to ports on this new network card, so your standard ports will work on your .loki address

`service start lokinet`