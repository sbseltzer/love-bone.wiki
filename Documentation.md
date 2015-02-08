## Table of Contents
* [Library](#library)
* [Objects](#objects)
  * [Actor](#actor)
  * [Skeleton](#skeleton)
  * [Bone](#bone)
  * [Animation](#animation)
  * [Visual](#visual)
  * [Attachment](#attachment)
  * [EventHandler](#eventhandler)
  * [Transformer](#transformer)

## Library

The library consists mostly of constructor methods.

---

**`newBone(parent, layer, offset, defaultRotation, defaultTranslation, defaultScale)`:** See [Bone](#bone)

---

**`newSkeleton()`:** See [Skeleton](#skeleton)

---

**`newAnimation(skeleton)`:** See [Animation](#animation)

---

**`newActor(skeleton, skinData)`:** See [Actor](#actor)

---

**`newVisual(vis, ...)`:** See [Visual](#visual)

---

**`newAttachment(visual)`:** See [Attachment](#attachment)

---

**`isType(t, typeName)`:** Allows you to type check objects created using the library.

```lua
-- This will print 'true'
print(lovebone.isType(lovebone.newSkeleton(), "Skeleton"));
```

---

## Objects
The object heirarchy is as follows.

<p align="center">
  <img src="https://github.com/geekwithalife/love-bone/blob/master/images/objects.png?raw=true" alt="button"/>
</p>

### Actor

Actors are what ties everything together.  They must hold a reference to a skeleton definition before they can be used.

```lua
local actor = lovebone.newActor(skeleton);
```

To use them, you must call their update and draw methods.

```lua
function love.update(dt)
	actor:Update();
end
function love.draw()
	actor:Draw();
end
```

#### Methods

---

**`SetSkeleton(skeleton):`** sets the skeleton reference to use.

**`GetSkeleton():`** returns a reference of the currently used skeleton. See [Skeleton](#skeleton) for more details.

```lua
skeleton = lovebone.newSkeleton();
...
actor:SetSkeleton(skeleton);
...
skeleton = actor:GetSkeleton();
```

---

**`GetTransformer():`** returns a reference to the actors unique transformer object. See [Transformer](#transformer) for more details.

```lua
transformer = actor:GetTransformer();
```

---

**`GetEventHandler():`** returns a reference to the actors unique event handler object. See [EventHandler](#eventhandler) for more details.

```lua
eventhandler = actor:GetEventHandler();
```

---

**`SetAttachment(boneName, attachName, attachment):`** puts an attachment in the attachName slot of the bone with name boneName. See [Attachment](#attachment) for more details.

**`GetAttachment(boneName, attachName):`** returns the attachment in the attachName slot of the bone with name boneName.

```lua
attachment = lovebone.newAttachment(lovebone.newVisual("images/gun.png"));
actor:SetAttachment("hand", "gun", attachment);
...
attachment = actor:GetAttachment("hand", "gun");
```

---

**`SetDebug(boneName|boneList, enabled, settings):`** enables or disables debug rendering for one or more bones. If enabled, debug rendering will use the provided settings.

**`GetDebug(boneName):`** returns the enabled status and the settings table for debug rendering of the named bone.

The `settings` table has the following values. Any nil values default to `{0, 0, 0, 0}`.

| Variable | Description |
| :------- | :---------- |
| boneLineColor | Color of bone lines. |
| boneTextColor | Color of bone name text. |
| attachmentLineColor | Color of attachment outlines. |
| attachmentTextColor | Color of attachment name text. |

In this case, colors are represented as tables with 4 numbers representing the RGBA values for the color.

```lua
settings = {};
settings.boneLineColor = {255, 0, 0, 255};
settings.boneTextColor = {0, 255, 0, 255};
settings.attachmentLineColor = {0, 0, 255, 255};
settings.attachmentTextColor = {255, 0, 255, 255};
actor:SetDebug({"head", "hand"}, true, settings);
...
enabled, settings = actor:GetDebug("head");
```

---

**`Draw():`** draws attachments according to their render order.

```lua
function love.draw()
	actor:Draw();
end
```

---

**`Update():`** updates the transformer for this actor.

```lua
function love.update(dt)
	actor:Update();
end
```

---

### Skeleton

Every actor needs a skeleton.  Skeletons never change state.  They are merely a reference for actors so they know what their bone structure looks like and what skins/animations are available to them.

```lua
local skeleton = lovebone.newSkeleton();
skeleton:SetBone(boneName, bone);
...
skeleton:Validate();
```

#### Methods

---

**`SetBone(boneName, bone):`** adds `bone` with name `boneName` to the skeleton bone structure. Adding bones to a valid skeleton invalidates the skeleton.

**`GetBone(boneName):`** returns the bone with name `boneName`.

---

**`GetBoneList(boneName):`** returns a list of bone names that are part of the bone hierarchy of `boneName`, including itself. If `boneName` is nil, it returns a list of all bone names.


---

**`BuildRenderOrder():`** rebuilds the render order of the bones for this skeleton based on their currently set layer number.

```lua
bone = skeleton:GetBone("head");
bone:SetLayer(bone:GetLayer() + 1);
skeleton:BuildRenderOrder();
```

---

**`Validate():`** checks the bone hierarchy and marks the skeleton as either valid or invalid.

**`IsValid():`** returns whether the skeleton has been marked as valid or not.

---

### Bone

Bones are objects that are used to create skeletons.

```lua
local bone = lovebone.newBone(parent, layer, offset, defaultRotation, defaultTranslation, defaultScale);
```

#### Methods

---

**`SetParent(parentName):`** sets the parent bone by bone name.

**`GetParent():`** returns the parent bone name.

---

**`SetLayer(layer):`** sets the layer number for this bone. Determines draw order.

**`GetLayer():`** returns the layer number for this bone.

---

**`SetOffset(x, y):`** sets the bone position relative to its parent.

**`GetOffset():`** returns the bone position relative to its parent.

---

The following are used to set the bind pose for the skeleton. These orientations are used to automatically generate a default keyframe at time 0 when creating new animations.

**`SetDefaultRotation(angle):`** sets the default rotation in radians of the bone relative to its parent.

**`GetDefaultRotation():`** returns the default rotation of the bone relative to its parent.

```lua
bone:SetDefaultRotation(math.rad(15));
...
angle = math.deg(bone:GetDefaultRotation());
```

**`SetDefaultTranslation(x, y):`** sets the default translation of the bone relative to its offset.

**`GetDefaultTranslation():`** returns the default translation of the bone relative to its offset.

```lua
bone:SetDefaultTranslation(10, 10);
...
x, y = bone:GetDefaultTranslation();
```

**`SetDefaultScale(x, y):`** sets the default scale of the bone relative to its parent.

**`GetDefaultScale():`** returns the default scale of the bone relative to its parent.

```lua
bone:SetDefaultScale(0.5, 0.5);
...
sx, sy = bone:GetDefaultScale();
```
---

### Animation

Animations are a convenient way to apply transformations to your actors.

#### Methods

---

**`AddKeyFrame(boneName, keyTime, rotation, translation, scale):`** adds a keyframe to the animation.

---

**`AddEvent(keyTime, eventName):`** adds an event trigger to the animation.

For more information, see [EventHandler](#eventhandler);

---

**`GetEventNames():`** returns the list of existing event trigger names for this animation.

---

**`GetDuration():`** returns the animation duration in seconds.

---

### Visual

Visuals are an abstraction for visible elements. They could be an image, a canvas, a particle emitter, and much more!

```lua
local visual;
visual = lovebone.newVisual(imagePath | imageData | image | canvas, quad | x, y, w, h);
visual = lovebone.newVisual(particleEmitter);
visual = lovebone.newVisual(mesh);

local vw, vh = visual:GetDimensions();
visual:SetOrigin(vw/2, vh/2);
```

#### Methods

---

**`SetData(vis, ...):`** sets internal data structure to represent the visual (usually a Drawable type).

```lua
visual:SetData(imagePath | imageData | image | canvas, quad | x, y, w, h);
visual:SetData(particleEmitter);
visual:SetData(mesh);
```

**`GetData():`** returns the visual data, and a quad if applicable.

```lua
visual:SetData("gun.png", 0, 0, 32, 16);
local image, quad = visual:GetData();
```

---

**`GetDimensions():`** returns the dimensions of the visual. The meaning of this depends on what its backing data is. Textures with quads will return the quad size. Textures without quads will return the image size. Anything else returns a predicted size based on the objects attributes (i.e. Meshes will compute a bounding box).

---

**`SetOrigin(x, y):`** sets the render origin of the visual.

**`GetOrigin():`** returns the render origin of the visual.

---

**`SetRotation(angle):`** sets the rotation of the visual relative to the attachment using it. This is useful if you made a sprite sheet with sprites at odd angles to save space, and want them treated as though they are at a different angle.

**`GetOrigin():`** returns the rotation of the visual relative to the attachment using it.

---

**`SetScale(x, y):`** sets the scale of the visual relative to the attachment using it.

**`GetScale():`** returns the scale of the visual relative to the attachment using it.

---

### Attachment

Attachments are used to attach a Visual object to a bone on an Actor. Skins are simply attachments without any special transformations applied to them.

In many cases, multiple attachments could use the same visual (i.e. images). In some cases, you may want to have each attachment have a unique visual. It all depends on your individual needs.

```lua
local attachment = lovebone.newAttachment(visual);
actor:SetAttachment(boneName, attachName, attachment);
```

#### Methods

---

**`SetVisual(visual):`** sets the reference to the visual representation of the attachment. For more details, see [Visual](#visual).

**`GetVisual():`** returns the reference to the attachment visual.

---

**`SetRotation(angle):`** sets the angle of the attachment relative to its bone.

**`GetRotation():`** returns the angle of the attachment relative to its bone.

---

**`SetTranslation(x, y):`** sets the position of the attachment relative to its bone.

**`GetTranslation():`** returns the position of the attachment relative to its bone.

---

**`SetScale(x, y):`** sets the scale of the attachment relative to its bone.

**`GetScale():`** returns the scale of the attachment relative to its bone.

---

**`SetLayerOffset(n):`** sets the render layer of the attachment relative to its bone.

**`GetLayerOffset():`** returns the render layer of the attachment relative to its bone.

---

**`SetColor(r, g, b, a):`** sets the color of the attachment.

**`GetColor():`** returns the color of the attachment.

---


### EventHandler

Every actor has an EventHandler automatically created for them. You can use it to register animation event callbacks.

```lua
local eventhandler = actor:GetEventHandler();
```

#### Methods

---

**`Register(animObj, eventName, callback):`** registers a function to be called when `animObj` fires an event trigger for `eventName`.

```lua
eventhandler:Register(myWalkAnim, "foot_down", function(actor, animObj)
	stepSound:play();
end);
```

---

### Transformer

Every actor has a Transformer automatically created for them. The transformer is what calculates and represents the bone orientations of an individual actor.

```lua
local transformer = actor:GetTransformer();
```

Three types of transformations are currently supported.

| Transformation | Description |
| :------------- | :---------- |
| Animation | Animation object. |
| Table | Raw transformation table reference to use. |
| Function | Function to call which returns a transformation table. |

Transformation tables have the following attributes:

| Variable | Description |
| :------- | :---------- |
| rotation | The angle to rotate by relative to its parent. |
| translation | The x/y coordinates to move by relative to its parent. |
| scale | The x/y scaling factors to scale by relative to its parent. |

Transformation functions return a transformation table, and take the following arguments:

| Variable | Description |
| :------- | :---------- |
| transformer | Reference to the transformer object. |
| transName | Name of the transformation that is calling the function. |
| boneName | Name of the bone that's currently being transformed. |

#### Methods

---

Before a transformation can be used, it must be registered with the transformer.

**`SetTransform(name, transformation, boneMask):`** registers a transformation with an optional bone mask.

**`GetTransform(name):`** returns the transformation registed with `name`.

```lua
transformer = actor:GetTransformer();
transformer:SetTransform("walk", myWalkAnim);
...
myWalkAnim = transformer:GetTransform("walk");
```

The `boneMask` allows you to tell the transformer the specific set of bones that the transformation should affect. If `boneMask` nil, it will default to the set of all bones.

For instance:

```lua
transformer:SetTransform("fistpump", myFistPumpAnim, actor:GetSkeleton():GetBoneList("arm"));
```

This will register the animation `myFistPumpAnim` with a bone mask containing the list of all bones that are part of the arm bone hierarchy. This mean that the transformation will only affect the arm and its children.

---

Transformation power is a number between 0 and 1 that represents how strong of an effect the transformation has on bones, where 0 is not affecting the bone at all, and 1 is completely affecting the bone.

Power defaults to 0 for all transformations.

**`SetPower(name, power):`** sets the desired transformation power. Values given for `power` that are outside the range [0, 1] will be clamped.

**`GetPower(name):`** returns desired transformation power.

---

When multiple transformations affect the same bone, they will each apply their transformations according to their power with no regard for one another. This is not always the desired effect.

Since any number of transformations could be attempting to modify the same set of bones, there needs to be a way of telling the transformer about cases where a certain transformation should be prioritized.

To remedy this, each transformation has a priority level for modifying each bone. By default they all have a priority level of 0 (no priority).

**`SetPriority(name, priority, boneList):`** sets priority level of the named transformation for all bone names in `boneList`. If a string is provided for `boneList`, it will be converted to a table containing only that bone. If `boneList` is left blank, it defaults to all bones.

**`GetPriority(name, boneName):`** returns the priority level of the named transformation for bone with name `boneName`.

Whenever a bone has multiple transformations of varying priority levels acting on it, lower priority levels internally receive a modified transformation power that changes based on the average power of the next priority level up.

For example, if the average power of priority level 0 is 1 and the average power of priority level 1 and 0.7, the powers of priority level 0 will be modified such that their new average power is 0.3.

This means that if the average power of a priority level is 1, all priority levels below it will receive a modified power of 0.

---

**`GetVariables(name):`** returns a reference to the a persistent table owned by the transformation of name `name`. Intended to be used for keeping track of state.

---

**`GetRoot():`** returns a reference to the root transformation table. Modifying this table will apply changes to the root node of the actor.

```lua
rootRef = actor:GetTransformer():GetRoot();
-- Rotate the actor 90 degrees, translate 200 pixels to the right, and scale by 1/2. 
rootRef.rotation = math.rad(90);
rootRef.translation = {200, 0};
rootRef.scale = {0.5, 0.5}
```

---

The following methods return the absolute (world) orientation of a bone or attachment.  These can be very useful for game logic.

If `boneName` is nil, it will default to the root transformation bone.

If `attachName` is nil, the method will return bone orientation. Otherwise, it will return attachment orientation.

**`GetAngle(boneName, attachName):`** returns the current angle of a bone or attachment.

**`GetPosition(boneName, attachName):`** returns the current position of a bone or attachment.

**`GetScale(boneName, attachName):`** returns the current scale of a bone or attachment.

**`GetForward(boneName, attachName):`** returns the current forward vector of a bone or attachment.

**`GetUp(boneName, attachName):`** returns the current up vector of a bone or attachment.

---