As Nexus comes with a powerful chat system, there is also an option to enable chat channels. To have a clear chat you can customize the **chat.conf** file (found in server/config/nexus/chat.conf) to fit all your needs. This is what the default **chat.conf** file looks like:

###Chat.conf file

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


##Channel configuration

To enable chat channels you got to set **channels** to **true**. Also, don't forget to pick a default channel at **defaultchannel** where your players will talk in by default. So lets have a closer look on what a channel contains:

**format** - This is the format of the message which allows you to use the following variables:

* %player - the player's name
* %world - the world's name
* %message - the message
* %prefix - prefix of the player's group
* %suffix - suffix of the player's group
* %cprefix - the channel's prefix
* %csuffix - the channel's suffix

**name** - The name of the channel (supports color codes).

**prefix/suffix** - The prefix/suffix of the channel.

**trigger** - You can specify a trigger for the channel here. Lets say you're currently speaking in the global channel but want to tell your staff something really quick. In this example, the staff channel trigger is " * ". So what you do is write a message starting with " * ". Example:

`*hey guys have an eye on randomguy123! i think he theft at the market place..`

This will send a message to the staff channel even if your active channel is the global channel.

**range** - Here you can pick one of three options.

1. global - Will send your message to the entire server.
2. world - Will send your message to the entire world.
3. 0-9999 - Instead of global/world you could also give this option a number. This will send your message to all players who are a maximum of X blocks arround you.

##Permissions

    nexus.channel.join.<channel>
    nexus.channel.autojoin.<channel>
    nexus.channel.leave.<channel>
    nexus.channel.info.<channel>
    nexus.channel.speak.<channel>
    nexus.channel.receive.<channel>
    nexus.channel.list

**Note:** When granting the `nexus.channel.autojoin.<channel>` permission to members, don't forget that your moderators who inherit all the members permissions will autojoin that channel as well. As the owner of a server who probably got all permissions you might run into the same trouble. Anyways, there's a simple way to solve this as you basically just remove the permission from yourself/the group which is causing conflicts by adding a dash (-) in front of the permission.