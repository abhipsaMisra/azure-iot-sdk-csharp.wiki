## Concepts and design

The idea of an authentication provider is that it's an object that is given to the client by the user, and the client can query the authenticate provider for credentials whenever it needs them. In case of token-based authentication (as opposed to certificate-based authentication) the authentication provider can also tell the client when a new token is available for it to use.

Azure IoT Hub supports 2 types of authentication mechanism for devices: 
- [Security tokens](https://docs.microsoft.com/en-us/azure/iot-hub/iot-hub-devguide-security#security-tokens)
- [x509 certificates](https://docs.microsoft.com/en-us/azure/iot-hub/iot-hub-devguide-security#supported-x509-certificates) 

To learn more, read about [Azure IoT Hub security](https://docs.microsoft.com/en-us/azure/iot-hub/iot-hub-devguide-security).

When using security tokens, authentication can be done by:
- Providing [your own SAS token](https://docs.microsoft.com/en-us/azure/iot-hub/iot-hub-devguide-security#authentication), or
- Giving the device keys to the SDK (using the device connection string) and letting it create the SAS tokens for you (this is the most usual authentication method).

As mentioned in the articles above, SAS tokens have an expiration time. The Azure IoT SDK connection then generates and sends new SAS tokens periodically to the IoT Hub to keep the connection authenticated.

The internal behavior is different depending on the transport protocol used:

|**Transport**|**Behavior**|
|-|-|
|MQTT|SAS tokens are valid for 1 hour, and a new one is sent every **51 minutes**. Every time a new SAS token needs to be sent, the client will disconnect from the Azure IoT Hub and reconnect.|
|AMQP|SAS tokens are valid for 1 hour, and a new one is sent every **51 minutes**. Client is not disconnected when a new SAS token is sent.|
|HTTP|There is no persistent connection; a new SAS token (valid for 1 hour) is created and sent with each request to the Azure IoT Hub.|

_Note: X509 certificates can expire too but their renewal is usually not nearly as frequent as security tokens. By default, security tokens are renewed every hour, whereas certificates have days, weeks or even years before expiry._

