# CS 2510, Fall 2027, Topics
These are the topics we are going to cover in class each day. Links to [example student videos ](https://www.youtube.com/playlist?list=PLH9qo0GKu2iSlchbSeksN18S87gMIjHOg) 

<br/><br/>
---
---


# Day 29 - December 9 - Publishing & Networking Game Programming (🧑‍🏫Lecture 16)

# Ways to publish a game
## Major electronic distribution
- Examples: Steam, App Store, etc.
- Games often need a long time to be approved, so you need to bake that into your release timeline
- Games often need numerous unique testers across a period of weeks
- Some consoles have closed SDKs
- Users have some minimum guarantees of quality and completeness

## Minor electronic distribution
- Examples: itch.io
- Games need no approval
- Users have no guarantees about quality and completeness

## Publishing on itch.io
- You need to have an `index.html` file in the root of your project
  - You can have this file point to another .html file in your folder hierarchy

```html
<!DOCTYPE html>
<meta http-equiv="refresh" content="0; url=./games/top-down/index.html">
```

- Zip up all of your folder contents
- Upload to itch.io
- Label the upload as something that can run in browser
- Fill out a *long* form
- Your game is live!
- If you are concerned about someone understanding your code, consider an obfuscator
  - Even with obfuscation, you cannot assume that your code cannot be understood or modified

# Networking in Game Programming
- Discussion about centralized and decentralized game programming
- Discussion about time rewinding in realtime games
- Discussion about security in network games



<br/><br/>
---
---

# Day 28 - December 7  (👟Sprint 12)

## Topics covered briefly
- You can do more games in CSCI 3510, ART 3170, Independent Studies, and Capstones
- Procedural generation in invisible game objects
- How to pause a game

<br/><br/>
---
---




# Day 27 - December 2 - Behavior Trees (🧑‍🏫Lecture 16)

## 🖼️Activity:
- Look at the boss in a game. How would you describe their behavior?
- Look at a game character will a pursuit behavior. How would you describe that behavior?
- Think about the rules you follow when you came to class today. How would you describe the things you thought about?

## 💡New Idea: AI abstraction
- AI in games can be implemented at one of three levels of abstraction
  - Simple if statements
  - State machines
  - Behaviors trees
- There are other approaches, but these are the major methods of abstraction.
  - What is abstracting AI important?
    - It allows other people to work just on AI
- Behavior trees are used throughout AAA games.
- Unreal Engine pioneered behavior trees in the commerical game engine space, but other game engines have adopted them as well.
- One advantage of Behavior Trees is that they are easy to represent and debug graphically.
- Behavior trees are *trees* that a component traces when it makes a decision
- Behavior trees are made of nodes.
  - There are control nodes that determine the path the logic takes in the tree
  - There are ?action node that update the state of game objects
- Control nodes can have child nodes.
- All nodes have to return one of three values
  - SUCCESS - The node has completed its task
    - For example, the NPC found the player, the NPC finished a patrol cycle, or a control node finished calling all of its children
  - FAILURE - The node failed to complete its task
    - For example, the NPC could not find the player, something is blocking the NPC from finishing a patrol cycle, or a control node had a child node that returned FAILURE.
  - RUNNING - The node did not succeed or fail. It should be called again on the next update.
    - For example, an NPC is still trying to find the player, the NPC is in the middle of a patrol cycle, or a control node had a child node that returned RUNNING

## 👩‍💻Code Together:
- Build the major conttrol nodes
- Build ?action nodes
- Put them together to control an NPC in a game

## 🧭Ideas to explore on your own
- There are lots of control nodes that we can't cover in a lecture
  - Random pick nodes
  - Invert nodes
  - Look at AI you have implemented in your game. How could be convert that into behavior trees?



<br/><br/>
---
---



# Day 26 - November 30  (👟Sprint 11)

## Topics covered briefly
- Finding the distance from a point to a line
  - Use $Ax+By+C=0$
- Linear interpolation for smooth movement


<img src="./whiteboard/day23/a.jpg" alt="Description" style="max-width: 300px; max-height: 300px;">
  
<br/><br/>
---
---

# Day 25 - November 23  (👟Sprint 10)



<br/><br/>
---
---

# Day 24 - November 18 - RectTransforms for the UP (🧑‍🏫Lecture 15)

## 💡New Idea: RectTransform
- We need more power to place items on the UI
- Not everything is anchored to the upper left
- Some UI elements will expand and shrink relative to the screen (relative sizing or relative positioning)
- Some UI elements do not change size when the screen size changes (absolute sizing or relative positioning)
- RectTransform gives us the flexibility to do this

## 💡New Idea: RectTransform - Anchors
- Anchors allow up to position items relative to the screen
- Anchors allows us to size items relative to the screen
- The values in `anchorMin` and `anchorMax` give us the rectangle or point that define the relative parts of the UI element
  

  ## 💡New Idea: RectTransform - Offsets
  - Offsets give us the pixel (absolute) change from the anchors
  - This allows us to position and size items as a combination of both relative and absolute.


## 💡New Idea: Transparency/Opacticy/Alpha
- Setting an alpha value allows us to use traditional colors but all some transparency


<img src="./whiteboard/day24/a.jpg" alt="Description" style="max-width: 300px; max-height: 300px;">
<img src="./whiteboard/day24/b.jpg" alt="Description" style="max-width: 300px; max-height: 300px;">

<br/><br/>
---
---


# Day 23 - November 16  (👟Sprint 9)

## Topics covered briefly
- Collision Layers


<img src="./whiteboard/day23/a.jpg" alt="Description" style="max-width: 300px; max-height: 300px;">
  
<br/><br/>
---
---

# Day 22 - November 11 - Aspect Ratios & Letter Boxing (🧑‍🏫Lecture 14)


## 🖼️Activity:
- Identify letterboxing in games. For example, how is letter boxing used in [Brawl Stars](https://www.youtube.com/watch?v=j6nQgmtcN18)
- Look at the aspect ratios used in iPhones over time. We can't predict the aspect ratio that the user will have, thus necessetating letter boxing.
- The term letter boxing comes from early film where there were different aspect ratios in use--letter boxing was the solution.

## 💡New Idea:
- Letter boxing allows a game to have a fixed aspect ratio. This means your game will look the same, regardless of the size of the browser window.
  - This makes it easier to predict what the user will see
  - This can be used to prevent cheating or unfair advantanges on eGames
  - This is *really* helpful when it comes to designing a UI

## 👩‍💻Code Together:
- Add letter boxing to our game
  - We need to specify the aspect ratio that we want in our game
    - If the desired aspect ratio is greater than the current aspect ratio, then we will have horizontal letter boxing (top and bottom)
    - If the desired aspect ratio is less than the current aspect ratio, then we will have vertical letter boxing (left and right)
  - We need to specify the width of the camera in world space
    - When we draw a scene, after we translate to the center, we scale by `Engine.canvas.width`/`Engine.cameraWidthInWorldSpace`
    - We need to add this scale to the `onMouseOver` calculations.
    - If we have letter boxes, then the scale changes to be `(Engine.canvas.width-Engine.letterBoxingWidth)`/`Engine.cameraWidthInWorldSpace`
  - We draw letter boxing after we draw the scene
  - We draw four letter boxing rectangles, but at least two of them will have a width or height of 0, so they won't be seen
  - The game objects drawn in world space do not need to be offset by the letter boxing
  - The game objects drawn in UI space can be offset. Some games draw the UI on the screen regardless of letterboxing while other only put the UI inside the letter boxing.
  - We need to store the current size of the letter boxing in the Engine so it can be used throughout the game
  - Letter boxing will also affect our screen space to UI space calculations, so this will alter our calculations about where the mouse is when we are checking for collisions in UI space.
  - A more advanced approach would be to use clipping so the letterboxing isn't covering what is already drawn

## 🧭Ideas to explore on your own
- How could you add letter boxing to your game that doesn't use plain rectangles.
- Browsers can be shrunk down to very small sizes. There are ways to try to force a browser window to be a certain size, but there are really no guarantees.
- Can you find examples of letter boxing in other games?



<br/><br/>
---
---




# Day 21 - November 9  (👟Sprint 9)

## Topics covered briefly
- Disabling the right mouse context menu.

  
<br/><br/>
---
---

# Day 20 - November 4 - Physics 3 (🧑‍🏫Lecture 13)


## Module: [fixedUpdate](./modules/Fixed%20Update.md)

## Module: [Detailed Collisions](./modules/Detailed%20Collisions.md)

## Module: [Platformer Dynamics](./modules/Platformer%20Dynamics.md)

<br/><br/>
---
---

# Day 19 - November 2  (👟Sprint 8)

## Topics covered briefly
- A website for comparing GitHub repos: https://bricks-teaching.github.io/differ/
- Fixed a bug that prevented onMouseOver from being called on UI game objects

  
<br/><br/>
---
---


# Day 18 - October 28 - Phiscs 1 (🧑‍🏫Lecture 12)
![Weights](support/weights.jpg)



## Module: [Newton's Laws of Motion](./modules/Newtons%20Laws%20of%20Motion.md)

## Module: [Collision Resolution](./modules/Collision%20Resolution.md)

## New Idea: Top-Down Game
- With collision resolution, we can make a top-down game
- By adding a rigid body component to a game object, we indicate that it has collision resolution
- This game object will now stop when it runs into another game object that has a `Collider`
- If two game objects overlap and they both have `RigidBody` components, then they will push each other
- This process also produces wall sliding, but is apt to have ghost collisions (discussed later in class).




## Module: [Rigid Body Dynamics](./modules/Rigid%20Body%20Dynamics.md)

## Module: [Platformer Dynamics](./modules/Platformer%20Dynamics.md)

<br/><br/>
---
---

# Day 17 - October 26  (👟Sprint 7)

## Topics covered briefly
- "Diffing" code using open source tools, such as KDiff 3
  
<br/><br/>
---
---


# Day 16 - October 21 - Collisions 2 (🧑‍🏫Lecture 11)

## Module: [Multi Polygon Collisions](./modules/Multi%20Polygon%20Collisions.md)

## Module: [Colliders](./modules/Colliders.md)

## Module: [Platformer Dynamics](./modules/Platformer%20Dynamics.md)

<br/><br/>
---
---


# October 19 - No Class, University Holiday

<br/><br/>
---
---

# Day 15 - October 14 - Collisions 1 (🧑‍🏫Lecture 10)

![A shuttle launch](support/shuttle.jpg)

# Multiline Text Label
- Break the text of the label down using `split`
- Add each word to the current line. 
- If the line is now too long, write the line without the word.

## 🖼️Activity:
- Look at collisions in a game: https://www.allsonicgames.net/sonic-the-hedgehog.php

## Module: [Vector Operations](./modules/Vector%20Operations.md)

## Module: [Separate Axis Theorem](./modules/Separate%20Axis%20Theorem.md)

<img src="./whiteboard/day15/a.jpg" alt="Description" style="max-width: 300px; max-height: 300px;">
<img src="./whiteboard/day15/b.jpg" alt="Description" style="max-width: 300px; max-height: 300px;">


<br/><br/>
---
---


# Day 14 - October 12  (👟Sprint 5)

## Topics covered briefly
- Mouse Move
- Text Height
  
<br/><br/>
---
---




# Day 13 - October 07 - Game Object Children and Mouse (🧑‍🏫Lecture 9)

![Hierarchy Banner Image](./support/hierarchy.jpg)



## Module: [Game Object Hierarchies](./modules/Game%20Objects%20Hierarchies.md)

## Module: [Mouse Input](./modules/Mouse%20Input.md)



## 🧭Ideas to explore on your own
- How can you convert your game to use hierarchies?
- Why do many games use a combination of inputs, e.g. mouse and keyboard instead of just keyboard or mouse?

<br/><br/>
---
---

# Day 12 - October 5  (👟Sprint 4)

## Topics covered briefly
- Line wrapping in TextLabels (do it yourself)
- Scene background bug
- JSDoc so VS Code is helpful
- Scale/rotate bug (make sure your code is updated)
- Review AI policy
- Compare code (e.g. githubcompare.com)
- Negative scales produce a flip
- Transparency in colors
  
<br/><br/>
---
---


# Day 11 - September 30 - Cameras and Layers (🧑‍🏫Lecture 8)

## Module: [`broadcastMessage`](./modules/broadcastMessage.md)

## Module: [Layers](./modules/Layers.md)

## Module: [Cameras](./modules/Cameras.md)


## 💡New Idea: Scenes can have background colors
- This allows you to really differentiate start and stop scenes from the main game scenes
- The Camera component of the main camera stores the background color


# Day 10 - September 28  (👟Sprint 3)

[No additional topics covered]

<br/><br/>
---
---

# Day 09 - September 23 - SceneManager & Globals (🧑‍🏫Lecture 7)

## Module: [`SceneManager`](./modules/SceneManager.md)

## Module: [`Globals`](./modules/Globals.md)

- Level Controllers

## 💡New Idea: Search game objects by attributes (tags)
- Unity doesn't allow you to search for multiple game objects by name
- Instead, we give game objects "tags", or a list of string attributes
- This allows us to look for all game objects that are tagged as enemies or UI
- The function we add is `GameObject.findGameObjectsWithTag`
  





<br/><br/>
---
---


# Day 08 - September 21  (👟Sprint 2)


## Module: [`getComponent`](./modules/GetComponent.md)

## Module: [`TextLabel`](./modules/TextLabel.md)


<br/><br/>
---
---


# Day 07 - September 16 - Communication Basics (🧑‍🏫Lecture 6)

Add scale and rotate to transforms. See the [Module on Transforms](./modules/Transform%20-%20Basics.md)




## Activity: Add an enemy ship to our game
- Our ship has the same shape as our player ship
  - We can save time by creating an asset and reusing it
  - We can save time by rotating the ship asset for the enemy ship


## Module: [Time.deltaTime](./modules/Time.deltaTime.md)

## Module: [GameObject.name](./modules/GameObject.name.md)

## Module: [Communication - GameObject.find](./modules/Communication%20-%20GameObject.find.md)

## Module: [Basic Collisions](./modules/Basic%20Collisions.md)



<br/><br/>
---
---

# Day 06 - September 14  (👟Sprint 1)

## Module: [Game Object Lifecycle - Destroy](./modules/Game%20Object%20Lifecycle%20-%20Destroy.md)


<br/><br/>
---
---

# Day 05 - September 9 - Engine-Level Components (🧑‍🏫Lecture 5)
![A shuttle launch](support/caterpillar.jpg)

## Module: [Transform - Basics](./modules/Transform%20-%20Basics.md)

## Module: [Instantiate](./modules/Instantiate.md)

## Module: [Polygon Component](./modules/Polygon%20Component.md)

## Module: [Customizable Components](./modules/Customizable%20Components.md)



## Activity: Look for Scenes, Game Objects, and Components
- Look at a video about a game and look for scenes, game objects, and components





<br/><br/>
---
---

# Day 04 - September 2 - Standard Architecture for Games (🧑‍🏫Lecture 4)
![Standard Architecture for Games Banner Image](support/plan.jpg)

## 📢Announcements
- Upcoming sprint expectations
  - You can [study JS](https://javascript.info) as part of your sprint
  - You can plan the scenes, game objects, and components in your game. Just make sure you can show it to us during the sprint.
  - You can review/finish transcribing the engine. You can go through and add comments to help you understand the concepts.
  - Otherwise, work on your engine and game

## Module: [Standard Architecture for Games](./modules/Standard%20Architecture%20for%20Games.md)


<br/><br/>
---
---

# Day 03 - August 31 - Engines and Keyboard Input (🧑‍🏫Lecture 3)
![Keyboard Banner Image](support/keyboard.jpg)

## 🔙Review
- What is a game loop?
- What is a vector?

## Module: [Intro to Game Engines](./modules/Intro%20to%20Game%20Engines.md)

## Module: [Intro to Keyboard Input](./modules/Intro%20to%20Keyboard%20Input.md)


<br/><br/>
---
---

# Day 02 - August 26 - Game Loop (🧑‍🏫Lecture 2)
![Game Loop Banner Image](support/loop.jpg)

## 📺 Video Summary
- Many of the topics from this lecture can be found in [this video about game loops](https://www.youtube.com/watch?v=zIxjCk4BCHE)

## 🔙Review
- What is the difference between the Box Model, SVG, and Canvas?
- What is the difference between the JS keyword `let` and `const`?

## Syllabus Review

## 💡New Idea: What is a computer game? (Review from previous day)
- In this class, a game is an enjoyable, interactive, visual simulation.
- How are we going to learn game programming?
  - Learn the math
  - Learn the architecture
  - Practice




## Module: [Introduction to Game Loop](./modules/Intro%20to%20Game%20Loop.md)

## Module: [Introduction to Vectors](./modules/Introduction%20to%20Vectors.md)

## Module: [Classes in Javascript](./modules/Classes%20in%20Javascript.md)


## 👩‍💻Activity
- Create a simple moving game object simulation using the new Vector2 class. 

## 🤔To Think About
- Why is creative mode in Minecraft considered a game while a painting app is not?

## Ideas to explore on your own
- Can you make the code use arrays so that you don't need to manually call `lineTo` for each vertex?

<br/><br/>
---
---


# Day 01 - August 24 - Introduction (🧑‍🏫Lecture 1)
![Game Loop Banner Image](support/drawing.jpg)

## 📺 Video Summary
- Many of the topics from this lecture can be found in [this video about game loops](https://www.youtube.com/watch?v=zIxjCk4BCHE)


## 📢Announcements
- Welcome to class
- Get a GitHub account

## Module: [Game Programming Courses](./modules/Game%20Programming%20Courses.md)


## 🎉Course Goals
- We are going to build a 2D game engine and game in [JavaScript](javascript.info)
- So we can focus on programming, not gathering assets, our games in this class will not include:
  - Images (Including emoji)
  - Sounds
- I will be using the [VS Code IDE](https://code.visualstudio.com/) in class, but you can use any IDE
- I will be using the [Live Server](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer) in VS Code, but you don't have to.
- You can see some [examples of what previous students have done on YouTube](https://www.youtube.com/playlist?list=PLH9qo0GKu2iSlchbSeksN18S87gMIjHOg)
  
## Module: [Drawing in HTML](./modules/Drawing%20in%20HTML.md)

## Module: [Intro to JavaScript](./modules/Intro%20to%20Javascript.md)

## Module: [Drawing to a Canvas](./modules/Drawing%20on%20a%20Canvas.md)
  


