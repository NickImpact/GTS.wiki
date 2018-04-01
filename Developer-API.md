# The GTS API Service

The GTS API Service aids in the development of extensions planning to integrate into the GTS internals. With it, you may add your own types of listings and prices, as well as add tokens that can be parsed by Nucleus for commands and messages.

Details on how to use each component will be listed below.

### Hooking into the Service
As of GTS 3.8.0, you may request the GTS Service from Sponge's ServiceManager, via the call like such:
`gts = Sponge.getServiceManager().provideUnchecked(GtsService.class);`

There is only one gripe with this, and that is that you are fetching the Service expecting it to be present, and in the event things go south, it wont be pleasant. You can either use the optional route, or, go about using the ChangeServiceProvider event directly from your main class. As an example, here's this:
`
@Listener
public void registerServices(ChangeServiceProviderEvent e){
    if(e.getService().equals(GtsService.class)) {
        this.gts = (GtsService) e.getNewProviderRegistration().getProvider();
    }
}`

Once connection with the Service is established, you may then go about doing what you need with GTS.


### Setup
If you need any sort of help along the way, please refer to the **Setup** section on the right. Here, you will find pages detailing the start up process, as well as any future process, when installing and configuring the plugin.

### Can't find something?

If you have any further questions that haven't been answered within this wiki, you can contact me in a number of ways.

* Shoot me a PM on Discord (Please don't spam me)
* Main Pixelmon Discord
* Pixelmon Server Owner's Discord (Unofficial) - I'm there typically with the alias NickImpact
* Submit an issue [here on GitHub](https://github.com/NickImpact/GTS/issues) (probably best if you're reporting a bug)

### Some useful links
* [**Javadocs (Coming Soon)**](https://github.com/NickImpact/GTS/issues)