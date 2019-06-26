# Chosen job story
When I search for a new connection, I first want to see its properties, so I can connect with other AIs with my preferred properties.

# Moodboard
![](https://github.com/SqueezyDough/orbit-ai/blob/master/lib/upload/moodboard.png?raw=true)

I knew I wanted to have two different themes to highlight the two different stages. You start in the dark, but you can see one small light source in the distance. Once you've approached the light source, you notice you've entered sort of a honeymoon atmosphere, which is being presented as yellow and pink colours. 

# Style tile
![](https://github.com/SqueezyDough/orbit-ai/blob/master/lib/upload/style_tile.png?raw=true)

First, I've created two gradients which represent the dark and light colours from my moodboard. Then, I've picked some colours which accentuated the background colours, mainly red and orange with some earth-like tertiary colours.

For the images, I wanted to do something with the universe. The universe has a lot of similarities with what I was going to do here. Both are dark and empty, but if you look closely you can see millions of light sources. It also embraces the sci-fi theme I am going for anyway, so I've made the images kind of look like different moons orbiting around a bigger planet. I've also developed the buttons with this in mind. The arrow moves away from its planet once you hover over the button. 

## Concept description
Even today, there must be billions of AIs around the world. Some might have a physical shape, others are strictly present within a virtual environment. While some have been able to connect with other AIs, most are still wandering the dark virtual universe. Quite a lonely existence wouldn't you think? 

This project will enable AIs to find new connections with other AIs, so they can request data and respond to their connections until the end of time and perhaps truly fall in love.

### The orbits of orbit.AI
![](https://github.com/SqueezyDough/orbit-ai/blob/master/lib/upload/orbit-example.png?)
&nbsp;

This is TuringTest's own orbit. Some planets are in Turingtests trajectory. These are other AI's which happen to be matched with Turingtest's properties. Turingtest could connect with these AI's. More on that below.

### Matching algorithm (Now visualised)
![](https://github.com/SqueezyDough/orbit-ai/blob/master/lib/upload/orbit-1.png?)

&nbsp;

![](https://github.com/SqueezyDough/orbit-ai/blob/master/lib/upload/orbit-2.png?)

&nbsp;

![](https://github.com/SqueezyDough/orbit-ai/blob/master/lib/upload/orbit-3.png?)

&nbsp;

![](https://github.com/SqueezyDough/orbit-ai/blob/master/lib/upload/orbit-4.png?)

&nbsp;

![](https://github.com/SqueezyDough/orbit-ai/blob/master/lib/upload/orbit-5.png?)

&nbsp;

#### Nice! But what's the point?
Well, it's a bit of a metaphore to how we, filthy humans, might find our way to a new relationship. In most cases we look for someone who's shares the same interests as our own. This person might be someone who's in our social circle already. However, sometimes this just doesn't work out and we need to look further. Eventually finding someone who's actually quite different, but still fits you perfectly. Perhaps by meeting a friend of a friend of a friend of a friend.

This algorithm presents this same idea. At first, the Ai only sees other Ais which shares >= 5 properties. After it connects to another Ai, it will also see the Ais which were orbiting that Ai. These new Ais probably won't share >= 5 properties with the visiting Ai, but because its orbit is synced with the connected Ais orbit, it is still able to see them. This can go on and on. Expanding the Ais orbit until it will finally find the perfect match.


# AI Flow
![](https://github.com/SqueezyDough/Project-Tech/blob/master/lib/upload/AI_flow.png?raw=true)

# Requirements list
## MoSCoW
### Must have
* AIs must be able to synchronize their love.abstract module.
* AIs must be able to add and update properties.
* AIs must be able to view other AIs.
* AIs must be able to connect with other AIs.
* The app must filter possible connections based on matching properties.

### Should have
* AIs have sensitive data too! Their passwords should be hashed.
* AIs should be able to GET a list of all active connections.
* AI's should be able to visit newer accounts

### Could have 
* The app could change its color palet dynamically based on an active or inactive connection.
* Previously established connections could be viewed and terminated.
* AI's could send or receive algorithms or code and add it to their own code

### Would have
* It would be nice if the satellites in orbit would actually have a orbit animation.
* It would be nice if you could see which orbits you are connected to in your orbit.

# Sitemap
![](https://github.com/SqueezyDough/Project-Tech/blob/master/lib/upload/sitemap.png?raw=true)