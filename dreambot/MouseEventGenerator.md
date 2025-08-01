# org.dreambot.api.input.event.impl.mouse.MouseEventGenerator

**Type:** `class`  
**Source:** [View Javadoc](https://dreambot.org/javadocs/org/dreambot/api/input/event/impl/mouse/MouseEventGenerator.html)

Utility class to generate a MouseEvent for the given parameters. Automatically generates necessary modifiers
 Generally speaking should not be used by scripters but is available if they want to make custom implementations of events.


## Methods

- `static java.awt.event.MouseEvent generateClicked ​(int x,
               int y,
               int clickCount,
               boolean popupTrigger,
               int button)()` — 
- `static java.awt.event.MouseEvent generateClicked ​(java.awt.Point p,
               int button)()` — 
- `static java.awt.event.MouseEvent generateClicked ​(java.awt.Point p,
               int clickCount,
               boolean popupTrigger,
               int button)()` — 
- `static java.awt.event.MouseEvent generateDragged ​(int x,
               int y,
               int clickCount,
               boolean popupTrigger,
               int button)()` — 
- `static java.awt.event.MouseEvent generateDragged ​(java.awt.Point p)()` — 
- `static java.awt.event.MouseEvent generateDragged ​(java.awt.Point p,
               int clickCount,
               boolean popupTrigger,
               int button)()` — 
- `static java.awt.event.MouseEvent generateEntered ​(int x,
               int y,
               int clickCount,
               boolean popupTrigger,
               int button)()` — 
- `static java.awt.event.MouseEvent generateEntered ​(java.awt.Point p)()` — 
- `static java.awt.event.MouseEvent generateEntered ​(java.awt.Point p,
               int clickCount,
               boolean popupTrigger,
               int button)()` — 
- `static java.awt.event.MouseEvent generateExited ​(int x,
              int y,
              int clickCount,
              boolean popupTrigger,
              int button)()` — 
- `static java.awt.event.MouseEvent generateExited ​(java.awt.Point p)()` — 
- `static java.awt.event.MouseEvent generateExited ​(java.awt.Point p,
              int clickCount,
              boolean popupTrigger,
              int button)()` — 
- `static java.awt.event.MouseEvent generateMoved ​(int x,
             int y,
             int clickCount,
             boolean popupTrigger,
             int button)()` — 
- `static java.awt.event.MouseEvent generateMoved ​(java.awt.Point p)()` — 
- `static java.awt.event.MouseEvent generateMoved ​(java.awt.Point p,
             int clickCount,
             boolean popupTrigger,
             int button)()` — 
- `static java.awt.event.MouseEvent generatePressed ​(int x,
               int y,
               int clickCount,
               boolean popupTrigger,
               int button)()` — 
- `static java.awt.event.MouseEvent generatePressed ​(java.awt.Point p,
               int button)()` — 
- `static java.awt.event.MouseEvent generatePressed ​(java.awt.Point p,
               int clickCount,
               boolean popupTrigger,
               int button)()` — 
- `static java.awt.event.MouseEvent generateReleased ​(int x,
                int y,
                int clickCount,
                boolean popupTrigger,
                int button)()` — 
- `static java.awt.event.MouseEvent generateReleased ​(java.awt.Point p,
                int button)()` — 
- `static java.awt.event.MouseEvent generateReleased ​(java.awt.Point p,
                int clickCount,
                boolean popupTrigger,
                int button)()` — 
- `static java.awt.event.MouseEvent generateWheel ​(int x,
             int y,
             int rotation)()` — 
- `static java.awt.event.MouseEvent generateWheel ​(java.awt.Point p,
             int rotation)()` — 
