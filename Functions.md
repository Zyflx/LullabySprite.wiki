# LullabySprite:new(tag, path, x, y, animated, spriteType)

- This is the initialization function for `LullabySprite` and is the first function you'll call when creating one.

## Arguments
- `tag` - The sprites identifier.
- `path` - The path to the graphic of this sprite.
- `x` - The x position of this sprite.
- `y` - The y position of this sprite.
- `animated` - Whether this sprite is an animated sprite or not.
- `spriteType` - The type of animated sprite this sprite is. (Defaults to "sparrow")

# LullabySprite:add(infront)

- This function is used for adding the sprite to the game.

## Arguments
- `infront` - Whether the sprite should be layered over the characters or not.

# LullabySprite:insert(pos)

- This function is also used for adding the sprite into the game except it adds it at the specified position in the members array.

## Arguments
- `pos` - The position you want the sprite to be inserted at.

# LullabySprite:remove(destroy)

- This function removes the sprite from the game.

## Arguments
- `destroy` - Whether to destroy the sprite instead of just removing it.

# LullabySprite:getIndex()

- This function gets the position index of the sprite.

`Return Value` - The position index of the sprite.

# LullabySprite:getMidpoint()

- This function gets the midpoint of the sprite.

`Return Value` - The midpoint x and y of the sprite.

# LullabySprite:getGraphicMidpoint()

- This function gets the graphic midpoint of the sprite.

`Return Value` - The graphic midpoint x and y of the sprite.

# LullabySprite:getScreenPosition()

- This function gets the current screen position of the sprite.

`Return Value` - The current screen x and y position of the sprite.

# LullabySprite:makeGraphic(width, height, color)

- This function creates a graphic for the sprite.

## Arguments
- `width` - The width of the graphic.
- `height` - The height of the graphic.
- `color` - The color of the graphic.

# LullabySprite:loadGraphic(path, width, height)

- This function loads a graphic for the sprite.

## Arguments
- `path` - The path to the graphic.
- `width` - The width at which the graphic should be sliced at (for animation)
- `height` - The height at which the graphic should be sliced at (for animation)

# LullabySprite:loadFrames(path, spriteType)

- This function loads frames for the sprite.

## Arguments
- `path` - The path to the graphic.
- `spriteType` - The type of frames to load. (Defaults to "sparrow")

# LullabySprite:setCamera(cam)

- This function sets the camera the sprite should be drawn on.

## Arguments
- `cam` - The camera you want the sprite to be drawn on.

# LullabySprite:setPosition(x, y)

- This function sets the x and y position of the sprite.

## Arguments
- `x` - The x position.
- `y` - The y position.

# LullabySprite:tween(name, fields, duration, usePBR, options)

- This function tweens the sprite.

## Arguments
- `name` - The identifier for the tween.
- `fields` - The fields/properties you want to tween.
- `duration` - The duration of the tween.
- `usePBR` - Whether the duration should take `playbackRate` into account.
- `options` - Tween options (ex: `startDelay`, `ease`, etc.)

# LullabySprite:scale(x, y, updateHB)

- This function scales the sprite using the specified x and y values.

## Arguments
- `x` - The x scale.
- `y` - The y scale.
- `updateHB` - Whether the hitbox of the sprite should be updated.

# LullabySprite:updateHitbox()

- This function updates the hitbox of this sprite.

# LullabySprite:screenCenter(axis)

- This function centers the sprite on the specified axis.

## Arguments
- `axis` - The axis you want the sprite to be centered on.

# LullabySprite:setScrollFactor(x, y)

- This function sets the scrollFactor of the sprite on the specified x and y axis.

## Arguments
- `x` - The x scroll.
- `y` - The y scroll.

# LullabySprite:set(field, value)

- This function sets a field/property of the sprite to a value.

## Arguments
- `field` - The field/property you want to set.
- `value` - The value you want to set the field/property to.

# LullabySprite:get(field)

- This function gets the specified field of the sprite

## Arguments
- `field` - The field you want to get the value of.

`Return Value` - The value of the field.

# LullabySprite:fromTag(tag) - This function has been removed for the time being. This message will disappear when it is fixed.

- This function gets another `LullabySprite` from the specified tag.

## Arguments
- `tag` - The name of the sprite you want to get.

`Return Value` - A `LullabySprite` from the specified tag.
