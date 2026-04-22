# STIGA-HA-MQTT-Bridge Home Assistant Addon

This Home Assistant Addon provides a bridge between a Home Assistant instance and the cloud environment for the STIGA A-series lawn mower.
The integration in Home Assistant is realized using a MQTT broker. Therefore it is necessary to use the HA MQTT integration to connect the robot mower. The devices and entity in Home Assistant will be created using the MQTT discovery functionality of the MQTT integration.

This addon uses the stiga-api provided by [https://github.com/matthewgream/stiga-api](https://github.com/matthewgream/stiga-api).

Alternativly use the integration [https://github.com/mvdberge/stiga_lawn_mower_hacs](https://github.com/mvdberge/stiga_lawn_mower_hacs) which provides direct integration into Home Assistant without detour via MQTT.
