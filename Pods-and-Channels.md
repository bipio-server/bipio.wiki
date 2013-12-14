### Pods

Pods are federated containers which provide a range of function across a single domain [of concern](http://en.wikipedia.org/wiki/Concern_Manipulation_Environment#Multi-Dimensional_Separation_of_Concerns.2C_Hyper.2FJ_and_the_Concern_Manipulation_Environment).  For example, sending/receiving email would be part of the 'email' pod.  Everything Facebook related would be in the 'facebook' pod etc.  'related' means things like authentication management : OAuth, or 3rd party API Tokens, namespaced data sources or file access separated from all other system concerns, contained and self-managed.  The methods (actions/emitters) a Pod provides are called Channels.  Channels are the methods of a Pod which can be instantiated and arranged into a graph, where the export of one channel becomes the import of the next in a <a href="http://en.wikipedia.org/wiki/Pipeline_(software)">pipeline</a>.  In the object oriented sense, think of Pods as Objects, and Channels (actions/emitters) as pointer instances to object methods.

A [boilerplate sample](https://github.com/bipio-server/bip-pod) is contained in the bip-pod repository for reference.  This will be updated with more complex examples and can act as a working tutorial for building your own pods.

### Channels

A Channel is an instance of a Pod's method, with an interface denormalized to 4 simple to understand characteristics :

 - **action name** A named identifier for the action or emitter. This is the symbolic pointer to a Pods method.
 - **imports** The set of data attributes expected by a channel to be able to perform its function
 - **exports** The set of data attributes which are resultant of its function.
 - **config** Account or instance specific configuration, such as default imports, static flags etc.
 - **renderers** Channel level renderers can answer requests about their internal state or potentially serve stored data to authenticated clients.  There is no standard around renderers other than they answer some type of local or remote request.

For some Channels, it makes no sense to have two instances of the same kind present at any time.  These channels are marked as `singleton`.  The system doesn't prohibit multiple instances of singleton's, but use this flag as a guide when creating channels in an automated fashion.

#### Channel Renderers

#### OAuth


#### Issuer Tokens


