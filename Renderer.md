###LightsAndColors.java

_Class_

Determines the light and color levels of each thing in the game. Required in the Renderer of the DoomMain to manage the update of lightlevels and sprite colors.

In LightAndColors.java the LIGHTSEGHIFT is the index used in the light palette of each sprite. Change it, shifts the value of spritelights from VisSprites.java updating the illumination.

##RendererState.java

_Class_

Each DoomMain posess a RendererState in which it manages the sprites.

The addition of two methods (darker() and brighter()) allows us to darken or brighten the spritelights, by manipulating the LightsAndColors object of RendererState.java