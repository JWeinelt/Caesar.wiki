This page will guide you through the development process of an example plugin for the Caesar system.

### Prerequisites
- Java JDK 21 or newer
- IntelliJ IDEA (recommended)
- Maven (recommended)


### Get started
First of all, you need to import the main API of Caesar into your project:

TODO


You have to let Caesar know that you want to register a plugin. Your plugin needs a main class that extends ``CPlugin``. Example:

```java
public class YourPlugin extends CPlugin {
  @Getter
  private static YourPlugin instance;

  @Override
  public void onLoad() {
    instance = this; // Recommended at onLoad(). Afterwards, you can call YourPlugin.getInstance(); at runtime.
  }

  @Override
  public void onEnable() {
    // Code at enable startup goes here.
  }

  @Override
  public void onDisable() {
    // What should your plugin do when its being disabled?
  }
}
```