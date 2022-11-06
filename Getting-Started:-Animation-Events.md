## Playing a Clip with Events

In this section, you'll learn how to add events to `AnimationClipAssets` and react to these events in code.

### 1. Playing the sample

Open the scene at `All Samples/1 - Basics/2 - Animation Events/DMotion - Basic - AnimationEvents.unity` and hit play. Make sure you have the console open. You'll see the same animation from the previous example, but now it logs _"Footstep raised!"_ every time the robot foot hits the ground.

![image](https://user-images.githubusercontent.com/15620434/200197946-63e32f9b-571f-4325-a8bf-43c87f84acf6.png)

### 2. Timeline Controls

If you check out the clip at `All Samples/1 - Basics/2 - Animation Events/1.2_AnimationEvents_Walk.asset` you'll see it has 2 events (white marker) in it's event timeline.

_Note: The `Preview Object` should have been automatically selected. But if you don't see any preview, just select the `LowPolyRobot` fbx in the `Preview Object` field_


Here's the timeline controls:

- You can scrub the timeline by dragging the _red line_ control.
- You can change the time of any event by clicking and dragging the white marker for the event
- You can create a new event by double clicking an space in the timeline, or clicking the `+` icon at the right
- You can delete an event by clicking it and pressing the `X` button at the right.

![image](https://user-images.githubusercontent.com/15620434/200198431-01f58ab1-ac55-425c-847d-d14d08b54381.png)

### 3. Creating Animation Events

As mentioned above, you can create a new event by double clicking empty space in the timeline, and adjust it's position. The second thing that an animation event needs is a `AnimationEventName`, which is used to identify the event in code.

In DMotion, `AnimationEventName` are empty scriptable objects that you can create via `Create -> DMotion -> Event Name`. This makes it easier and less error prone to re-use event names across the project. After creating a new event name, you can assign it to your Animation Event in the clips editor.

![image](https://user-images.githubusercontent.com/15620434/200198759-fa76e829-ce4f-4e91-b966-fa2a2a4817dd.png)

### 4. Handling events in code

Handling animation events in code is super simple, the code below (see `AnimationEventsSampleSystem`) achieves it:

```csharp
public partial class AnimationEventsSampleSystem : SystemBase
{
    private static readonly int FootstepEventHash = StateMachineParameterUtils.GetHashCode("EV_Footstep");
    protected override void OnUpdate()
    {
        Entities.ForEach((in DynamicBuffer<RaisedAnimationEvent> raisedEvents) =>
        {
            if (raisedEvents.WasEventRaised(FootstepEventHash))
            {
                Debug.Log("Footstep raised!");
            }
        }).Schedule();
    }
}
```

DMotion handles with raising events at the appropriate time, and cleaning up the `RaisedAnimationEvent` buffer every frame, so you only need to react to the event.

### 5. Conclusion

This section showed you how to create and handle animation events in DMotion. In the next section we'll explore how to play clips through code.

