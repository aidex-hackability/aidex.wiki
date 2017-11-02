# What is the difference between Alexa Service, Alexa Enabled Device, and Smart Home Device?

First of all, what is Internet of Things (IoT)?

>The internet of things refers to the concept in which physical objects are connected to a network, provided them with an IP address for internet connectivity and thus enabling communication between these devices and related internet connected systems.
[Base Techologies](https://www.2basetechnologies.com/internet-of-things)

>The broad idea behind these buzzwords is that a whole constellation of inanimate objects is being designed with built-in wireless connectivity, so that they can be monitored, controlled and linked over the Internet via a mobile app.
[Recode](https://www.recode.net/2015/1/15/11557782/a-beginners-guide-to-understanding-the-internet-of-things)

Amazon provides hardware and software solution to *IoT*. For *AIDex*, replace  *mobile app* above with *Voice Control Interface*.

## Definition

*Alexa Service* is a *Cloud-based* service that provides Natural Language Process (NLP), Automatic Language Detection (ALD) and Artificial Intelligence (AI) to Alexa enabled devices.

*Alexa Enabled Device*, or device with Alexa, is a hardware device that provides access to Alexa service, such as Amazon Echo. Third party can develop Alexa enabled device using the [Alexa Voice Service Device SDK](https://github.com/alexa/avs-device-sdk).

*Smart Home Device*, or IoT device, an Internet ready hardware device, such as [WeMo smart plugs](http://www.wemo.com/), or software program that is accessible via HTTP API (e.g. GET, POST, etc.) One can connect smart home device to Alexa service using an Alexa enable device (e.g. Echo) and cloud-based [Smart Home Skills](http://www.wemo.com/). A *Device Cloud* is required for each smart home device that interfaces the Alexa service. At a minimum the device cloud should authenticate the ownership of the device using OAuth2 protocol.

*Endpoint*, a physical device, virtual device, group or cluster of devices or a software component used in smart home / custom skills.