As Nexus comes with a powerful chat system, there is also an option to enable chat channels. To have a clear chat you can customize the **chat.conf** file (found in server/config/nexus/chat.conf) to fit all your needs. This is what the default **chat.conf** file looks like:

    channels {
        global {
            format="%cprefix%prefix&7%player%suffix%csuffix&8: &7%message"
            name="&6Global"
            prefix="&7[&6G&7] "
            range=global
            suffix=""
            trigger="!"
        }
        help {
            format="%cprefix%prefix&7%player%suffix%csuffix&8: &a%message"
            name="&2Help"
            prefix="&7[&2Help&7] "
            range=global
            suffix=""
            trigger="?"
        }
        local {
            format="%cprefix%prefix&7%player%suffix%csuffix&8: &f%message"
            name="&eLocal"
            prefix="&7[&eLocal&7] "
            range="100"
            suffix=""
            trigger="."
        }
        staff {
            format="%cprefix%prefix&7%player%suffix%csuffix&8: &b%message"
            name="&3Staff"
            prefix="&7[&3Staff&7] "
            range=global
            suffix=""
            trigger="*"
        }
        world {
            format="&7[&e%world&7] %prefix&7%player%suffix&8: &7%message"
            name="&eWorld"
            prefix=""
            range=world
            suffix=""
            trigger="+"
        }
    }
    chat {
        channels=false
        defaultchannel=global
        defaultformat="%prefix%player%suffix&8: &f%message"
        nickprefix="&7*"
        use=true
    }
    version=1


To enable chat channels you got to set **channels** to **true**. So lets have a closer look on what a channel contains:

1. **format** - This is the format of the message which allows you to use the following variables:

* %player - the player's name
* %world - the world's name
* %message - the message
* %prefix - prefix of the player's group
* %suffix - suffix of the player's group
* %cprefix - the channel's prefix
* %csuffix - the channel's suffix

2. **name** - the name of the channel (supports color codes).

**prefix/suffix** - the prefix/suffix of the channel.

**trigger**

@Plugin(id = "example", name = "example plugin", dependencies = "required-after:Nexus")

Thats it! You can find all the API functions [here](https://github.com/CuebyteGit/Nexus/tree/master/src/main/java/me/cuebyte/nexus/api)