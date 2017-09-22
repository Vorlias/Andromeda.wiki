Creating Low-level components
===
Components in Andromeda2D are special classes that can be added to Entities to give a purpose.

The simplest component can be written as follows:
```cs
public class ExampleComponent : Component
{
}
```

You can then add the component to your entities as such
```cs
Entity exampleEntity = new Entity();
exampleEntity.AddComponent<ExampleComponent>();
```

## Giving components a purpose
Our above example doesn't do anything useful. To do that, we'd need to add interfaces.

The interfaces Andromeda2D currently has are:
### IRenderableComponent
Components with this interface will render whatever is in the overridden draw method
```cs
void Draw(RenderTarget target, RenderStates states);
```

### IUpdatableComponent
Components with this interface is for updating things like logic
```cs
void BeforeUpdate();
void Update();
void AfterUpdate();
```

### ITextureComponent
Components with this interface use textures
```cs
string TextureId { get; set; }
Texture Texture { get; set; }
```

### IDestroyedListener
Components with this interface get a method that is called when the parent entity is destroyed
```cs
void OnDestroy();
```

Creating High-level Components
=========
There are higher level abstract component classes, using the above interfaces added to Andromeda2D which you can also use to implement your components.

## TextureComponent
A component that uses textures
```cs
public abstract class TextureComponent : Component, ITextureComponent
{
    public Color Color { get; set; }
    public string TextureId { get; set; }
    public Texture Texture { get; set; }
    public RenderOrder RenderOrder { get; set; }
}
```

## UIComponent
Components that are part of the UserInterface system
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

## UIInteractable
An extension of UIComponent that also handles user interaction (such as mouse clicks)
```cs
public abstract class UIInteractable : UIComponent, IComponentEventListener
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