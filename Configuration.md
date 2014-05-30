The spirit behind BigIO configuration is default settings that "just work," but control if you need it. The Parameters class provides access to the BigIO configuration structure. It loads any file in the "config" directory of the installation that ends in .properties. It will also put all properties into the System configuration i.e., System.getProperties("your.property") will return a valid result. The configuration options for BigIO are as follows:

io.bigio.protocol - can be "tcp" or "udp" - 
io.bigio.port.gossip - the port number used to gossip cluster state, the 