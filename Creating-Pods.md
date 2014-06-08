Pods are service containers which contain definitions, capabilities and implementations for a range of related actions.  The actions you define in Pods are instantiated to create 'Channels', which can be arranged on a Bip's graph (aka: hub).  Creating a Pod is actually pretty simple but there's a few concepts to keep in mind, so I'm going to take you step-by-step through how to create a basic sample pod you can mess with.

## Getting Started

The <a href="https://github.com/bipio-server/bip-pod">Pod repository</a> contains a boilerplate structure which you can use as the basis for creating new Pods.  From the BipIO server root, to use this scaffolding, call init-boilerplate :

    cd /path/to/bipio
    ./tools/init-boilerplate.sh sample

Calling the boilerplate initializer will create a new directory in node modules, prepended with `bip-pod` :

    cd node_modules/bip-pod-sample
    ls

What you should find in this directory are files like :

```
README.md          Simple service description, installation instructions
boilerplate.png    32x32 service icon
gpl-3.0.txt        GPLv3 license
index.js           Pod entry point
package.json       npm package definition
simple.js          A simple action
```

## index.js explained

index.js is the entry point for a pod and describes the overarching service behaviors (schema) for a pod, and can provide generic service methods for child actions.  Lets take a look : 

```
var Pod = require('bip-pod'),
    Boilerplate = new Pod({
        name : 'boilerplate', // pod name (action prefix)
        description : 'Boilerplate', // short description
        description_long : 'A basic template for creating pods of your own' // long description
    });

// Include any actions
Boilerplate.add(require('./simple.js'));

// -----------------------------------------------------------------------------
module.exports = Boilerplate;
```



