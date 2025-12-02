there are several types of ways minecraft stores data for entities:

(if you want examples of how these are implemented, check BaseGolem.java)

# SynchedEntityData (EntityDataAccessor)
- stuff the server keeps authoritative & mirrors to clients while entity is loaded
- requires a data accessor & serializer, and only certain serializers are allowed (INT, FLOAT, BOOLEAN, etc.)
- should not be arbitrarily complex (this is mostly solved by the serializer type restrictions)
- NOT PERSISTENT between reloads automatically.

what sort of data needs to be synced?:
- anything that the client needs to know to display your guy properly
- the client needs to know about anything that affect what the player sees, hears, or interacts with
- that means the state machine (for animations), and any data that the visuals depend on (like the golem's current charge level, which determines the state)
- anything the renderer needs that can't be inferred/derived from other synced data

# NBT (addAdditionalSaveData)
- stuff that MUST persist between reloads, the long term memory of your guy
- anything that your guy needs to pick up where he left off when you log back in
- can be arbitrarily complex (UUIDs, inventories, names, positions, timers, etc.)
- NOT auto-synced to clients


# So what needs to be saved in BOTH places?:
- biggest one to think of is the state machine, because both animations (client) and behavior (server) need to know about them
- anything that can't be derived to help the state machine (like the golem's charge level)

# What about memories and behaviors?
- IMPORTANT: BEHAVIORS ARE NOT PERSISTENT. all behaviors reset when you reload, so keep that in mind. behaviors will easily restart if their start conditions are still valid on reload; just a design consideration (i made this mistake already gamers)
- some memories ARE persistent & automatically store NBT data when active. this isn't something you as the programmer have to hook up (WALK_TARGET, LOOK_TARGET, shit like that)
- BUT if you create a custom memory and want it to save to NBT, you DO have to give it a codec (literally on my todo list for golem home point saving. stay posted gamers)

