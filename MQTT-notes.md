# MQTT #

## Relevant Conda packages ##

 - [x] Package Windows 10 64-bit `emqttd v2.1.2` as Conda package (**see [here][win-emqttd]**)
 - [x] Package Python `paho-mqtt` as Conda package (**see [here][py-paho-mqtt]**)
 
## Notes ##

 - [`retain` flag][retain] can be used to deliver message to new clients subscribing after message is published
 - [`persistent` sessions][persistent] can save values between broker restarts
 - EMQTTD supports **access control list security** through plugins
     * For example, see the [`auth-mysql` plugin][auth-mysql]:
 
            CREATE TABLE `mqtt_acl` (
              `id` int(11) unsigned NOT NULL AUTO_INCREMENT,
              `allow` int(1) DEFAULT NULL COMMENT '0: deny, 1: allow',
              `ipaddr` varchar(60) DEFAULT NULL COMMENT 'IpAddress',
              `username` varchar(100) DEFAULT NULL COMMENT 'Username',
              `clientid` varchar(100) DEFAULT NULL COMMENT 'ClientId',
              `access` int(2) NOT NULL COMMENT '1: subscribe, 2: publish, 3: pubsub',
              `topic` varchar(100) NOT NULL DEFAULT '' COMMENT 'Topic Filter',
 - Refresh `paho.mqtt.client.Client` with all **retained** messages:
 
        client.loop_stop()
        client.reconnect()
        client.loop_start()
 - **Consider URL route registrations for registering MQTT topic callback functions/methods**
     * **Python**:
         - Consider [**Flask URL Route Registrations**][flask] as idea for registering MQTT topic callback functions/methods
         - See also a description of how `app.route` works for [**static URLs**][app.route] and [**dynamic URL patterns**][app.route2].
     * **Javascript**: Consider [**Crossroads javascript routes system**][crossroads] as idea for registering MQTT topic callback functions/methods
 
[retain]: http://www.hivemq.com/blog/mqtt-essentials-part-8-retained-messages
[persistent]: http://www.hivemq.com/blog/mqtt-essentials-part-7-persistent-session-queuing-messages
[auth-mysql]: http://emqtt.io/docs/v2/plugins.html#emq-auth-mysql-mysql-auth-acl-plugin
[win-emqttd]: https://github.com/wheeler-microfluidics/emqttd-recipe
[py-paho-mqtt]: https://github.com/wheeler-microfluidics/paho-mqtt-recipe
[flask]: http://flask.pocoo.org/docs/0.12/api/#url-route-registrations
[crossroads]: https://millermedeiros.github.io/crossroads.js/#route-match
[app.route]: https://ains.co/blog/things-which-arent-magic-flask-part-1.html
[app.route2]: https://ains.co/blog/things-which-arent-magic-flask-part-2.html

--------------------------

