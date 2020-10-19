State loading mechanism was implemented as follows:\
In general, every class that needs to save and load something, must implement two methods from the **IAcceptsStateChange** interface: **GetState** and **RestoreState**. On **GetState** it stores everything he needs to a **snippet** class. Snippet has a number of properties that will contain the data that being stored. If the class has not only properties/fields that need to be saved, but also has child objects (like controllers, or monitors, or treatments, etc.), these subobjects should also implement **IAcceptsStateChange**, and their states will be stored inside on a snippet in a **ChildStates** collection. Same way, when restoring state, local fields and simple properties are restored from the properties of a snippet, and states of subobject are restored via the **RestoreState** call on them passing an object from the **ChildStates** collection.\
Here is an example of a simple state implementation with 4 simple properties and one subobject:
``` csharp
#region State Manage

public IStateSnippet GetState()
{
    var state = new InventoryHealthEffectsSnippet
    {
        PlayerRunSpeedBonus = this.PlayerRunSpeedBonus,
        PlayerWalkSpeedBonus = this.PlayerWalkSpeedBonus,
        PlayerCrouchSpeedBonus = this.PlayerCrouchSpeedBonus,
        IsFreezed = this.IsFreezed
    };

    state.ChildStates.Add("FreezedByInventoryOverloadEvent", _freezedByInventoryOverloadEvent.GetState());

    return state;
}

public void RestoreState(IStateSnippet savedState)
{
    var state = (InventoryHealthEffectsSnippet)savedState;

    PlayerRunSpeedBonus = state.PlayerRunSpeedBonus;
    PlayerWalkSpeedBonus = state.PlayerWalkSpeedBonus;
    PlayerCrouchSpeedBonus = state.PlayerCrouchSpeedBonus;
    IsFreezed = state.IsFreezed;

    _freezedByInventoryOverloadEvent.RestoreState(state.ChildStates["FreezedByInventoryOverloadEvent"]);
}

#endregion 
```

Snippets is the layer that "talks" to the **IAcceptsStateChange**-based class itself. But what is being saved to a final state object are **contracts**. These are very simple entities that contain only basic data types (ints, floats, strings, arrays) and other contracts. Snipper has **FromContract** and **ToContract** methods that put their properties into the contract at the same time simplifying them. Every subobject state from the **ChildStates** collection is also must be put into the contract object as a separate property (field). **FromContract** does everything **ToContract** does -- but is reverse.\
Contracts operate with simpliest types and arrays, and snippets -- with more friendly types and Lists.

Using this approach, we can save any complex class into the contract that contains simple fields and child contracts inside, and so on, and so on. You can imagine this like a tree that goes from couple of objects on top and bursting into branches as it goes deeper.

Contracts layer allows to set up and change how the overall state is being serialized, without altering the save-load logic at all. Saving logic that lives inside every **IAcceptsStateChange**-based class is totally separated from the serialization and deserialization logic.