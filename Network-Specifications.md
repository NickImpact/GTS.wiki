Starting with 6.0.0, GTS was redesigned to focus on networks of servers. While GTS can still be run in with just a single server in mind, the functionality of the plugin is structured to handle both cases!

When installing GTS across a network of servers, the same general installation rules apply!

<hr>

## Prerequisites
**In order for GTS to work correctly across a network, all instances of GTS must be using the same storage type and messaging type!** 

In terms of storage options, you are limited to:
* MySQL
* MariaDB
* MongoDB
* PostgreSQL
Note: You must have each system read from the same database!

### BungeeCord / Waterfall / Velocity

GTS tracks player information via their UUID's. The UUID of a player is provided by the server implementation, but this ID can be altered depending on the state of the `online-mode` setting. 

When using a server proxy service (one of the names indicated by this section), it's **absolutely critical** that you establish the proxy service's IP forwarding system. 

We will assume you know how to do this. If not, please refer to your proxy service's configuration guidelines.

<hr>

## Installing GTS across your Network

Installing GTS on your network is fairly straight-forward. However, you will need to adjust a few configuration options based on the type of server GTS is being installed on, as well as for general communication.

As for installing GTS on a single server instance, you can refer to the general [Installation](https://github.com/NickImpact/GTS/wiki/Installation) guide. If you are installing GTS with cross-server communication in mind, then please see the below information to understand what exactly you need to alter to establish communication.

[**`storage-method`**](https://github.com/NickImpact/GTS/wiki/)
Mentioned during the [Prerequisites](https://github.com/NickImpact/GTS/wiki/_new#prerequisites), you are limited to a set of storage methods if you wish for data to sync between instances. 

Ensure you set your `storage-method` to one of those options, as well as that you are using the same connection settings for all instances.

