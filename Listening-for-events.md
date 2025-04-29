> [!WARNING]
> This feature is still **work in progress.** It may not be finished yet or may contain bugs.

Now you know how to define and call events, but what about listening to it?

Creating event listeners is really simple:

```java
public class ExampleListener {
  @Subscripe("ExampleEvent") // Defines which event should be listened for
  public void onExampleEvent(Event event) {
    String text = event.get("example").asString();
    int number = event.get("number").asInt();
    float comma = event.get("comma").asFloat();
    double comma2 = event("comma2").asDouble();
    Player player = event.get("player").getAs(Player.class);
  }
}
```
The `getAs` method uses reflection to cast the object provided into the right class. This may throw a ``ClassCastException`` if it fails.