_Note: this is just a draft of proposal, and anything new can be suggested inside this framework_

***

# XPgraph Gamified Experience

__An interactive exploration experience based on space-related news, articles and scientific concepts__

Open discussion about this document [here](https://github.com/SpaceAppsXploration/xpgraph-experience/issues/1)

#### Objective:
* Leverage semantic data represented in a graph structure to let people explore information
* Based on Chronos' datastore (25K nodes with approximately 5 properties each, with an average of 1 outgoing property; major entities and their properties are taken from popular repositories).

#### A simple graph:
Example of directed graph

![In computer science, a graph is an abstract data type that is meant to implement the undirected graph and directed graph concepts from mathematics.](https://upload.wikimedia.org/wikipedia/commons/thumb/a/a2/Directed.svg/188px-Directed.svg.png)

#### Vocabulary:
We establish a vocabulary for the purpose of the design of this game, and as a standard to talk among designers and developers involved:
* A *graph* is [a popular data-structure](https://en.wikipedia.org/wiki/Graph_%28abstract_data_type%29) used in computer science, here is used to describe semantic relations between language entities. These entities with their connections are stored in Chronos' datastore.
* Each *node* of the graph can be an article, a keyword (aka concept) or an entity (in general we can refer to all these different kinds as entities).  
* Each *edge* of the graph is a property of a node, pointing to another internal node or to an external resources (nodes in other datasets). A property is semantically a "predicate", something that says something about the "being" of the entities that connects. The starting entity is the "subject", the ending entity is the "object".
* A "inner property" is a property that describes the node itself (i.e. this article entity's title is SomeTitle)
* An "outgoing property" is more similar to an edge, because it connects a node to its neighbours (i.e. this article entity is related to this keyword entity) 

## User Scenarios:
The app will give different ways to explore the data:

1. the user can explore the graph _"by-nose"_ starting from any (or a fixed, or a random) node in the map
2. other kinds of graph exploration to come...

## Scenario .1: Explore by-nose
### Entrypoint:
The graph-data-structure from the datastore is a __(SVG-based) map in the browser window__. The user is in a starting state on a given node of the graph (choosed by the user or given). The map displays:
* the actual node, 
* edges pointing out or pointing in this given node, 
* neighbours nodes, 
* edges of neighbouring nodes. 
Best example of visualization for a partial graph is a [force-directed graph](http://bl.ocks.org/mbostock/4062045).

User can "walk" or "travel" this map, exploring knowledge "by-nose", node-by-node, surfing edge-by-edge.

The rest of the map is hidden, only when the user decide to move on a neighbour node, new nodes are displayed and the ones left behind hidden (technical note: basically because we need to free client's memory, only a prototype can tell us about memory management).

The whole experience is based on objects, graphics, sounds, concepts, atmosphere related to __space missions__. Basic concepts: spacecraft, star system, planets, void space traveling, celestial bodies, space exploration, spaceflight.

### User Experience
As a general idea of the version 1.0 of this game, I would it to be quite similar to table-top or paper&pencil or text-based learning game. The user moves his/her placeholder, enjoying the map. 

#### Nodes and Properties:
In the gamified experience every node and property is represented as part of a __simulated semantic universe__, a universe in which proximity of matter is not defined by only physical laws but by semantic correlation:  
* Each cluster of connected nodes (concepts, articles, entities) is a star system. Each node/property (details of implementation to be defined) describing the node itself is a celestial body in the star system (note: mapping properties > celestial bodies to come), there can be different bodies, from planets to asteroids.
Example of a node: an article has a title, an abstract, a publishing date (inner properties) but also one or more or none related concept/s (pointing properties) referencing another node. 
* Each properties pointing to another node (outgoing properties) is a "space tunnel" or a "worm-hole" (note: mapping properties > space tunnels to come) depending on the best definition we find to scientifically explain this "gates" to other semantic-star-systems.

#### Graphics:
* the user state and traveling on the map is held by a geometrical shape representing his/her spacecraft. A spacecraft is her/his placeholder on the map.
* the nodes and properties are represented by their own geometrical representations, accordingly to artists' design. A edge can be a arrow, or a celestial body can be a circle or a square, the spacecraft can be a triangle, just to give a basic idea. 
* Use of "hyperstars" as in Francesco's concept (see project's Drive)
* Use of graphic design as in Pablo's concept (see project's Drive)

#### Movement of the player:
* the user decide to move on the map, at each node he/she can read/retrieve the information related to that entity, read its properties and know where its properties lead to. The user can decide to follow any property, or visit an external link (a webpage to read a full article or a Wikipedia page or a status update).


## Road Map

* Version 0.1: objective is to define a map made of SVG shapes representing (a local portion of) the graph
* Version 0.2: objective is to put a SVG placeholder on the map to explore it, this placeholder can be moved to different nodes
* ...  


#### Future Implementation (basics of spaceflight dynamics):
* [Refueling] We can consider a system of "refueling". The user starts with a given amount of fuel, and can "refuel" only at some specific nodes/entities. 
* [Orbiting] When the placeholder is at some node, it orbits the node accordingly to gravity (simple physics JS libraries are available, see section below)
* [Gravity] the user's placeholder (spacecraft) moves on the map accordingly to the force of attraction generated by the different nodes (game design example: "bigger" concepts can have higher gravity, or referenced properties can give major boost to leave gravitational fields)
* [Elliptical orbits] Spacecraft has an elliptical orbit, with a given momentum, to give the possibility to spoil gravitational assist.
* [Gravitational assist] to read more about a given entity, the spacecraft has to orbit the entity. The spacecraft can leave the gravitational field only de-orbiting with a gravitational assist at the right moment of the orbit (each outgoing property has a different de-orbiting path), traveling to the next entity.
* [Orbiting model] a simple model that gives in real-time the simulated attitude and velocity of the spacecraft orbiting the entity

#### Inspirational works:
* [ArtSat1](http://www.creativeapplications.net/openframeworks/artsat1-invader-satellites-in-orbit-for-artistic-exploration/)
* [Mirror Moon EP by SantaRagione](http://www.mirrormoongame.com/)
* [A JS RPG game about coding: CodeCombat](https://codecombat.com/)
* [Angry Birds Space](https://www.youtube.com/watch?v=WKgGphfZXqA)
* [Black Rain](https://vimeo.com/3921306)
* [Wanderers](https://vimeo.com/108650530)

#### JS Library for physics
* [P5js has some nice physics implementation: force in liquid example](http://p5js.org/examples/examples/Simulate_Forces.php).
Newton's 2nd law in P5:
```
// Newton's 2nd law: F = M * A
// or A = F / M
Mover.prototype.applyForce = function(force) {
  var f = p5.Vector.div(force,this.mass);
  this.acceleration.add(f);
};
```
* [Physics JS](http://wellcaffeinated.net/PhysicsJS/)
* [Box2D](http://box2d-js.sourceforge.net/index2.html)