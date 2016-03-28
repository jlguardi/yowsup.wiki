# Motivation
This is a temporal fork of tgalal/yowsup while @tgalal cames back to integrate all patches developed since <https://github.com/tgalal/yowsup>/ issues #1335, #1398 and #1400 and most of the reported since March 03 2016. 

Oficial documentation is available in @tgalal/yowsup but minor changes that we will report here. 

# Current state:
Env uses Android 2.12.440 so ,we have some protocol changes that we need to adapt. The most advanced branch is master now:

1. Encrypted Media receive:
 1. Images -> done
 1. Video -> not encrypted so done!
 1. Audio -> not encrypted so done!
 1. Location -> done
 1. Vcard -> done
 1. Url -> encryption done but missing media layer
 1. Documents -> encryption done but missing media layer
1. Encrypted media send -> done
1. Encrypted group text/media recieve -> done
1. Encrypted group text/media send -> missing but disabled, so you can send unencrypted messages
