Since [e871bdb4](https://github.com/s-macke/jor1k/commit/e871bdb4c2622c2d66c21c19059a1a820050a378) a network device has been implemented which sends Ethernet frames via web socket to another server. The web server has to handle the packets, e. g. send it to a Linux tap device. For example by using these scripts:

* https://github.com/benjamincburns/websockproxy

More information can be found in Ben Burns blog posting: [jor1k ethmac support](http://www.benjamincburns.com/2013/11/10/jor1k-ethmac-support.html)

An alternative implementation in Go exists:

* https://github.com/gdm85/go-websockproxy

It has some experimental optional features (like authentication).