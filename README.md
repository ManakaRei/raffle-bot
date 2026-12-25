# Read Me

These are C# scripts that can be implemented in streamerbot commands for a Raffle System. Allows smooth integration for twitch/youtube dual streaming as well!

## Commands

**!clearcooldowns** [specific user]
> User just enter it as !clearcooldowns which will wipe out the entire cooldown list.
> If you want to clear a specific user, enter their twitch/youtube name


!openraffle [seconds]
default is 30 seconds but can specify a specific time window in seconds. Will also direct users to type !enter [gamer tag] to join!

**!closeraffle** 
> Will close the raffle (if you need to manually close the raffle for any reason)

!reroll [num of winners]
will reroll for [num of winners] amount of people. Will not do it if the queue is empty

!draw [num of winners]
will draw randomly from the queue [num of winners]. Can also do the specific commands

!draw1
!draw2
!draw3

This will print out Our [x] Winner(s): @ (yt) [gamer tag] , @  (twitch) [gamer tag]

!enter [gamer tag]
Allows users from twitch and youtube to enter the queue with or without their gamer tag.

## How to implement them with streamerbot
