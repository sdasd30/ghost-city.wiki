# Object Name Dictionary
For the sake of consistency, here's a list of terms we've agreed upon & their meanings. 

* **Character**: Includes the categories of Player, Neutral, Enemy, and NPC. 
   * **Player**: Is player. What else did you expect?
   * **Neutral**: Doesn't attack you. 
   * Enemy: Does attack you. 
   * NPC: You can talk & interact to them. 
* **Object**: GameObject. Yes, this means literally everything. That's object-oriented programming for you.
   * Item: You can interact with it. You can put it in your inventory. Not a character. 
   * **Phantom** _(adj)_: Used to refer to objects that are not interactable when light shines on them (e.g. phantom platform, phantom door, phantom space goldfish, etc.)

* **Layers**: Rendering layers (I believe?)/ Z values. If you're not an artist, layers -1 to 1 are the only one's you're likely working with. Layers 2, -2, -3, and -4 are affected by the parallax effect.
   * **Foreground**: Layer 2. Renders in front of characters. Mostly is art that exists to look atmospheric. Parallax background code affects this. 
   * **Character**: Layer 1. All characters rendered here, and probably most items. Is affected by lighting. 
   * **Ground**: Layer 0. Implies "Ground Layer". All blocks that are 'solid' to the player. Is not affected by lighting, but affects lighting by casting shadows.(e.g. the literal ground, doors, barriers, a wall perpendicular to the 2D plane our game is set in)
   * **Background**: Layer -1. Is affected by light. Is not 'solid' to the player. Includes close background objects, like a wall parallel to the player.
   * **Parallax 1**: Layer -2. Consists of closer background elements. Is not affected by light. Parallax background code affects this. Only matters if you're an artist, or working on parallax code. 
   * **Parallax 2**: Layer -3. Consists of background elements closer to the horizon, such as mountains & other faraway objects. Is not affected by light. Parallax background code affects this. Only matters if you're an artist, or working on parallax code. 
   * **Base**: Layer -4. Consists of the sky/other furthest away background elements. Is not affected by light. Parallax background code affects this. Only matters if you're an artist, or working on parallax code. 
