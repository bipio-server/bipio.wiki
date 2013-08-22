Pods are federated containers of a single domain function.  For example, sending/receiving email and managing pop3/imap connnections would be part of the 'email' pod.  Everything Facebook related would be in the 'facebook' pod etc.

The actions and emitters a Pod provides are called Channels.  Channels are interfaces which have been denormalized to 4 simple to understand characteristics :

 - **action name** A named identifier for the action or emitter.
 - **imports** The set of data attributes expected by a channel to be able to perform its function
 - **exports** The set of data attributes which are resultant of its function.
 - **config** Account or instance specific configuration, such as default imports, static flags etc.

