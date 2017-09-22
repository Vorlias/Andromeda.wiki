Components
===
Components in Andromeda2D are special parts that can be added to an entity.

To begin writing a component, you can simply just type:
```cs
public class MyComponent : Component
{
}
```

It's as easy as that. There are extra interfaces that Andromeda uses for different component behaviours.

IUpdatableComponent
----
Used to update things per frame, an example of this would be AI logic

IUpdatable will give the component the following members:
```cs
void BeforeUpdate();
void Update();
void AfterUpdate();
UpdatePriority UpdatePriority { get; }
```

Example:

```cs
public class AILogic : Component, IUpdatableComponent
{
    public void BeforeUpdate()
    {
        // ... Handle things before AI logic processing
    }   

    public void Update()
    {
        // ... Process AI logic here
    }

    public void AfterUpdate()
    {
        // ... Handle things after AI logic processing
    }
}
```

IRenderableComponent
----
Used to render things per frame

IRenderableComponent gives the following members:
```cs
void Draw(RenderTarget target, RenderStates states);
RenderOrder RenderOrder { get; set; }
```

Example:

```cs
public class RectangleRenderer : Component, IRenderableComponent
{
    Color _color = Color.White;
    public Color Color
    {
        get => _color;
        set => _color = value;
    }

    public void Draw(RenderTarget target, RenderStates states)
    {
        // This will draw a rectangle at this entity's transform position
        RectangleShape rectangle = new RectangleShape(new Vector2f(100, 100));
        rectangle.Position = Transform.Position;
        rectangle.FillColor = Color;
        target.Draw(rectangle);
    }
}
```

ITextureComponent
----
Extension of IRenderableComponent, includes properties for textures - if you want a version that is properly implemented, use `TextureComponent` instead of `Component`
```cs
string TextureId { get; set; }
Texture Texture { get; set; }
```

IContainerComponent
----
Events for components that act as containers, e.g. UserInterface
```cs
void ChildAdded(Entity entity);
```

IEventListenerComponent
----
Handles recieved input
```cs
void InputRecieved(UserInputAction inputAction);
```

IDestroyedListener
----
Contains `OnDestroy` which is called when the attached entity is destroyed.
```cs
void OnDestroy();
```

TextureComponent
===
```cs
public abstract class TextureComponent : Component, ITextureComponent
{
    public Color Color { get; set; }
    public string TextureId { get; set; }
    public Texture Texture { get; set; }
    public RenderOrder RenderOrder { get; set; }
}
```

UIComponent
=========
```cs
public abstract class UIComponent : Component, IRenderableComponent, IUpdatableComponent
{
    public Vector2f AbsoluteSize { get; }
    public Vector2f AbsolutePosition { get; }
    public UITransform Transform { get; }
    public UICoordinates Position { get; set; }
    public UICoordinates Size { get; set; }
    public Color Color { get; set; }
    public RenderOrder RenderOrder { get; set; }
}
```

UIInteractable
=========
```cs
public abstract class UIInteractable : UIComponent, IComponentEventListene
{
    public Vector2f AbsoluteSize { get; }
    public Vector2f AbsolutePosition { get; }
    public UITransform Transform { get; }
    public UICoordinates Position { get; set; }
    public UICoordinates Size { get; set; }
    public RenderOrder RenderOrder { get; set; }
    public Color Color { get; set; }
    public event InterfaceEvent OnMouseEnter, OnMouseLeave;
    public UserInterface UserInterface { get; };
    public bool IsMouseDown { get; }
    public abstract void OnButtonInit(Entity entity);
    public abstract override void Draw(RenderTarget target, RenderStates states);
    public abstract void ButtonClick(MouseInputAction action);
    public virtual void ButtonClickOutside(MouseInputAction action);
}
```