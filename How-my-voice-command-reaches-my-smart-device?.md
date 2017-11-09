# How my voice command reaches my smart home device?

*Update* 
Please refer to this official Amazon developer youtube video [Build Voice-Enabled Devices with Amazon Alexa](https://www.youtube.com/watch?v=t58fUp15YB4&feature=youtu.be) for more detailed information.

For definitions, please refer to this [wiki page](https://github.com/aidex-hackability/aidex/wiki/Alexa-Service,-Alexa-Enabled-Device,-and-Smart-Home-Device)

Assuming your Alexa enabled device has discovered your smart home device. When you starts your, conversation, with your Alexa enabled device (e.g. Alexa, ...), the following happens.

1. The Alexa enabled device process audio inputs with its *Audio Input Processor* before sending the information to the Alexa service in the Cloud.
2. Alexa service process the voice input, and determine which applicable *Skill*, such as [Custom Skill](https://developer.amazon.com/docs/custom-skills/understanding-custom-skills.html) or [Smart Home Skill](https://developer.amazon.com/docs/smarthome/understand-the-smart-home-skill-api.html) should be invoked.
3. Depending on the skill invoked, the user might have a conversation that last for a few turns, and after that Alexa service sends a *directive* specifies actions that the smart home device, or its device cloud, should take (e.g. Kitchen light on), back to the Alexa enabled device.
4. Once the Alexa enabled device received the *directive*, it sends a HTTP/2 request to the smart home device, or its device cloud, to execute the actions. The Alexa enabled device and the smart home device might be in the same vicinity or a few floors away, but as long as they are connected via the Internet it will be fine. 
5. After the smart home device receives the request, it executes the prescribed action. Depending on the smart home skills, it may or may not returns a status back to the Alexa enabled device or the Alexa service in the Cloud.

The scenario described here is the simplified view which the nuisance of device authentication and registration etc. is not discussed.