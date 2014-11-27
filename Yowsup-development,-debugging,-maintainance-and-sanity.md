## Yowsup development, maintainance and sanity

Previosuly the project maintainance was a joke. There was no guidelines, roadmaps, unit tests, nothing. This resulted in the piling up of issues in the issue tracker, lots of ignored pull requests and other problems. With the project now getting bigger, more people using it, and in addition to WhatsApp pouring in new features, project maintainance must be taken seriously. 


### Development cycle

There is going to be a version update at least once every 2 weeks. If you send any patches/ pull requests which are tested and working before Saturday on the second week, I guarantee it being in master and the new release the following Monday.

### Patches/ Pull requests

If there is one thing I regret, it's not being so responsive with developers sending in patches or pull requests. This is changing now. If you send in a patch, you will get a feedback from me within at most 48 hours.


### Unit tests

Yowsup now has unit tests. I'd appreciate it very much if you sends tests along with your code. If not, then please bare in mind it will take me time to implement those tests, which in turn delays merging in your code.


### Demos

Feel free to send more demos to include in [yowsup-cli](https://github.com/tgalal/yowsup/wiki/yowsup-cli-2.0)

### Some development guidelines
 
 - Yowsup supports python 2.6+ and 3.0+, and it must remain that way
 - Therefore use print function, not the statement
 - Actually use logging instead of print when appropriate
 - Write clean, easy to read code
 - Write unit tests when possible

### Debugging
#### yowsup-cli

[yowsup-cli](https://github.com/tgalal/yowsup/wiki/yowsup-cli-2.0) is your friend. Add in the --debug switch and you can see all sent and received stanza data

#### Deeper debugging

Because of the layer approach yowsup is architectured, you can throw in a YowLoggerLayer anywhere in your stack ([see stacks and layers](https://github.com/tgalal/yowsup/wiki/Yowsup-2.0-Architecture#stacks-and-layers)). If you want to check the bytes received from the network layer, put a YowLoggerLayer on top of it. If you want to see sent and received stanza bytes before and after encryption, throw one below YowCryptLayer and one above of it. Simple.
