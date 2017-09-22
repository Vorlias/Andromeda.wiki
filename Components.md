Components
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
