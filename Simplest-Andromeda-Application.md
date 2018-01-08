The most basic application in Andromeda is created with the `Application` type.

```cs
using Andromeda.System;
using SFML.Window;

namespace Example
{
    class ExampleApp : Application
    {
        public ExampleApp(VideoMode mode, string title, WindowStyle wndStyle = WindowStyle.Resizable) : base(mode, title, wndStyle)
        {
        }

        public static void Main(string[] args)
        {
            ExampleApp app = new ExampleApp(new VideoMode(800, 600), "Test");
            app.Run();
        }
    }
}
```

This will pop up with an empty black background window of the size 800x600, and the title "Test".

That's boring though, we need something to happen...

# The Render Method
The render method is the function which handles the rendering of the window

All rendering calls within the render method should be done through `Window.Draw(object)`

In the example below, we use the SFML `RectangleShape` type to render a basic rectangle.

```cs
using Andromeda.System;
using SFML.Graphics;
using SFML.System;
using SFML.Window;

namespace Example
{
    class ExampleApp : Application
    {
        protected override void Render()
        {
            RectangleShape rs = new RectangleShape();
            rs.Size = new Vector2f(100, 100);
            rs.Position = new Vector2f(100, 100);
            Window.Draw(rs);
        }

        public ExampleApp(VideoMode mode, string title, WindowStyle wndStyle = WindowStyle.Resizable) : base(mode, title, wndStyle)
        {
        }

        public static void Main(string[] args)
        {
            ExampleApp app = new ExampleApp(new VideoMode(800, 600), "Test");
            app.Run();
        }
    }
}
```

Cool, now we have a white rectangle rendered on our window! 

Lets do something with it...

# The Update Method
The update method is called before our render method, and is what we use to update things like player movement etc.

```cs
using Andromeda.System;
using SFML.Graphics;
using SFML.System;
using SFML.Window;

namespace Example
{
    class ExampleApp : Application
    {
        Vector2f position;

        protected override void Render()
        {
            RectangleShape rs = new RectangleShape();
            rs.Size = new Vector2f(100, 100);
            rs.Position = position;
            Window.Draw(rs);
        }

        protected override void Update()
        {
            position += new Vector2f(50, 50) * DeltaTime;   
        }

        public ExampleApp(VideoMode mode, string title, WindowStyle wndStyle = WindowStyle.Resizable) : base(mode, title, wndStyle)
        {
        }

        public static void Main(string[] args)
        {
            ExampleApp app = new ExampleApp(new VideoMode(800, 600), "Test");
            app.Run();
        }
    }
}
```

In our example above, we just simply move the rectangle towards the bottom right.

`DeltaTime` is used to ensure that the movement is consistent no matter what the framerate is.

# It's as simple as that
That's the most basic example of using Andromeda. You can get more complexity out of Andromeda through using the `StateApplication` type which involves GameStates and entities.