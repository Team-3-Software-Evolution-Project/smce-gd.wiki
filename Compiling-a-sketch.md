Before following this tuturial, be sure to have SMCE and all the dependencies setup ([See here](../wiki#setup-with-prebuilts)).
## Compiling and running a sketch

Once the application has started, you'll be asked to select a profile; start fresh. 
To begin we have to create a sketch, be clicking the + button in the top left corner; a window should pop up asking you to select a sketch.

So let's quickly create a sketch that we can work with, create a folder on your computer named `basic_sketch` and in that folder create a new file with the name `basic_sketch.ino`. Open it and put in the following content:
```cpp
void setup() {
    Serial.begin(9600);
    Serial.println("Hello world!");
}

void loop() {
    Serial.println("This will get printed every second!");
    delay(1000);
}
```
_**note:** It is important that folder and the file share the same name._

Now let's get back to the emulator, as you now have a sketch to compile, click the `+ Add New` button and navigate to the location of your previously created sketch. Select it the .ino file and press open, the window should now list your sketch, and allow you to select it.

![](https://i.imgur.com/v0RdDha.png)

_**note:** If it displays an error after having added a sketch, you are likely missing CMake or other dependencies._

The only thing left to do is hit the `Compile` button and wait, you will be notified when the compile succeeded, if you want to watch things move open the `log` window next to the `compile` button. It's the same place where you will find compilation errors if things failed.

![](https://i.imgur.com/gTLBzRT.png)

Once compiled, hit start, you will see a car has appeared and the attachment list has populated. Open the `Serial` window on the bottom left; you should see text being printed out.

![](https://i.imgur.com/81yDaQx.png)

_**note:** the first time will take considerably longer as it needs to download some Arduino dependencies._

That's pretty much it, there's not much to it; while you are at it you can try out the `Suspend`, `Follow` and `Reset pos` buttons to see what they do. To stop the sketch press `Stop`; the window won't disappear so you can restart the sketch immediately. Note that once a sketch is compiled you can reuse it in multiple boards, but if you decide to recompile a sketch all active boards running that sketch get stopped.

