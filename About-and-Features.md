## Yowsup opened Whatsapp service under platforms!

## About Whatsapp
According to [Whatsapp.com](http:/www.whatsapp.com):

WhatsApp Messenger is a cross-platform mobile messaging app which allows you to exchange messages without having to pay for SMS. WhatsApp Messenger is available for iPhone, BlackBerry, Android, Windows Phone and Nokia and yes, those phones can all message each other! Because WhatsApp Messenger uses the same internet data plan that you use for email and web browsing, there is no cost to message and stay in touch with your friends.

In addition to basic messaging WhatsApp users can create groups, send each other unlimited images, video and audio media messages.

<a id="about" />
## About Yowsup
Yowsup is a cross platform python library that allows you to do all the previous in your own app. Yowsup allows you to login and use the Whatsapp service and provides you with all capabilities of an official Whatsapp client, allowing you to create a full-fledged custom Whatsapp client.

A solid example of Yowsup's usage is [Wazapp](https://github.com/tgalal/wazapp).  Wazapp is full featured Whatsapp client that is being used by hundreds of thousands of people around the world. Yowsup is born out of the Wazapp project. Before becoming a separate project, it was only the engine powering Wazapp. Now that it matured enough, it was separated into a separate project, allowing anyone to build their own Whatsapp client on top of it. Having such a popular client as Wazapp, built on Yowsup, helped bring the project into a much advanced, stable and mature level, and ensures its continuous development and maintaince.

Yowsup also comes with a cross platform command-line frontend called [yowsup-cli](https://github.com/tgalal/yowsup/wiki/yowsup-cli). yowsup-cli allows you to directly jump into connecting and using Whatsapp service directly from command line.

<a id="features" />
## Yowsup Features
### Flexibility for developers
Not only Yowsup is cross platform, it also provides you with a DBus interface you can communicate with. This means, you can use Yowsup within the language of your choice.

### Flexibility for normal users
If you are not a developer or want to directly jump into using Yowsup, Yowsup comes with a front-end application (yowsup-cli) that allows you to immediately connect to Whatsapp service to read and send messages.
If you already have your phone number setup to use Whatsapp on a Nokia, iPhone, or an Android, you can use the same exact number to login without affecting your current Whatsapp setup on phone.
If you do not have a Whatsapp setup, or are using an unsupported phone, Yowsup allows you to easily register your phone number as well. Read more about [yowsup-cli](https://github.com/tgalal/yowsup/wiki/yowsup-cli).

### Up-to-date and Secure
Yowsup always keeps up with latest changes in Whatsapp protocol. Currently it implements the latest Whatsapp protocol version (1.2), providing encryption of messages.

### Simple and Straight forward
Yowsup handles all message parsing for you. You don't need to bother with any of the protocol internals. The event-driven architecture provides you with ease and flexibility in designing your application, specially if you are building a Graphical Interface.

### Yowsup Features:
Yowsup makes all Whatsapp features available at your hands. Using Yowsup you can:

* Registration
* Text send/ receive
* Media send/receive (images, videos, audio, location, contact cards)
* Groups(create, leave, join, update picture, updating subject)
* Fetch user profile picture
* Fetch user status
* Set profile picture
* Set group icon
* Set status and others