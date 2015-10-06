This part of the wiki explains the general architecture of modula-player. Here is a graphical representation of the architecture:

[[images/arch.jpg]]

org.bragi.api is the module which contains the interfaces and other helper classes (only POJOs and enums no other implementation-specific things). When you decide to implement one of the other modules make sure you only program against the interfaces provided by this module!

org.bragi.engine is the „heart“ of the system. Modules implementing this contract are responsible for playback related things like starting the playback, pausing, stopping... In order to prevent tight coupling to engine-modules, implementers must make sure they use the EventAdmin-service to post engine-related events. The topics of relevant events are defined as constants. An implementation can be seen in org.bragi.engine.vlcj.provider, which is an implementation based on VLCJ.

As the name suggests org.bragi.playlist is responsible for managing a playlist. In order to do so the implementer must provide functions to add media to the playlist, remove media, insert media, save the playlist to a file, load the playlist from a file again... Additionally the user of a playlist-module should be able to filter the playlist. To accomplish this the a dsl for querying was defined. org.bragi.playist.provider is a simple list-based implementation of this contract. Once again the implementer of a playlist-module has to make sure he propagates information about various internal state changes through the EventAdmin-service to interested parties.

The purpose of org.bragi.metadata is to extract the metadata of a track and return it to the caller. Additionally the metadata of some file-formats might also contain pictures (e.g. the album artwork) and there is also a method to retrieve this information from a track. org.bragi.metadata.jaudiotagger.provider is an exemplary implementation which uses jaudiotagger to retrieve the metadata from the files.