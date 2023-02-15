# Important to know
AnimAll only works with vertex data. That means it only works with:

1. Mesh.

![image](https://user-images.githubusercontent.com/16330340/218752281-ba3a4de6-9e40-4dff-92f4-be58fbb3135b.png)

2. Curves & Surface _(these have the same settings)_.

![image](https://user-images.githubusercontent.com/16330340/218752394-5c9d77ac-076d-4891-95a1-32a2aab51743.png)



# Working with the Stopmotion Addon
Working with the StopMotion addon adds an extra level of complexity and flexible creativity.
The user is now creating keys 3 levels deep. AnimAll _(Vertex data)_ keyframes.

**Keyframe levels:**
1. Object level.
2. Data Block level.
3. Vertex level.

Because StopMotion keyframes are like adding new pages to a book, like new pages holding new content, StopMotion keyframes will only contain relevant AnimAll _(Vertex data)_ keyframes for each new stop motion keyframe.

StopMotion & AnimAll will eventually be rolled into one package with better keyframe management. So what does this look like?
1. Keyframes will have a defined color.
2. Insert keyframe menu options:
> 1. StopMotion.
> 2. StopMotion Point Location Radius Tilt.
> 3. Point Location.
> 4. Point Radius.
> 5. Point Tilt.
> 6. Spline Material Index.


# Working With AnimAll Now
### Committing keyframes:
**BUG:** Keys are only committed if the vertices have been changed/ manipulated/ touched in some way.

___
### Keyframe Color:
Changing the color of the AnimeAll keys is going to help with keyframe management on the timeline.

___
### Scrubbing the timeline:
keyframes will only start to appear from the first AnimAll keyframe that's set on the timeline.

**Workaround:** 
In _**Preferences **_ allow _**negative keyframing**_.
1. Set 2 _(two)_ Stopmotion duplicate.
2. Set 2 _(two)_ AnimAll keyframes at the same time as the StopMotion duplicate keys.

This will help AnimAll addon behave
