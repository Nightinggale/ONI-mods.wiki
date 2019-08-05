# Avoid creating mod conflicts (ElementConverter example)

## Background

With the growing number of mods, it's no longer enough to make your mod work. You also have to make sure it isn't overwriting/resetting changes made by other mods. Resetting changes from other mods will result in mod incompatibility and it has happened.

## How to create a simple conflicting mod

Say you want to make plastic being produced at the same temperature as the input petroleum regardless of temperature. Looking up PolymerizerConfig, it shows

```C#

elementConverter.outputElements = new ElementConverter.OutputElement[]
{
	new ElementConverter.OutputElement(0.5f, SimHashes.Polypropylene, 348.15f, false, true, 0f, 0.5f, 1f, 255, 0),
	new ElementConverter.OutputElement(0.008333334f, SimHashes.Steam, 473.15f, false, true, 0f, 0.5f, 1f, 255, 0),
	new ElementConverter.OutputElement(0.008333334f, SimHashes.CarbonDioxide, 423.15f, false, true, 0f, 0.5f, 1f, 255, 0)
};

```

Ok, easy change. Just copy paste it and change the temperature number.

```C#

elementConverter.outputElements = new ElementConverter.OutputElement[]
{
	new ElementConverter.OutputElement(0.5f, SimHashes.Polypropylene, 0f, false, true, 0f, 0.5f, 1f, 255, 0),
	new ElementConverter.OutputElement(0.008333334f, SimHashes.Steam, 473.15f, false, true, 0f, 0.5f, 1f, 255, 0),
	new ElementConverter.OutputElement(0.008333334f, SimHashes.CarbonDioxide, 423.15f, false, true, 0f, 0.5f, 1f, 255, 0)
};

```

Wrong. Now you created a conflict with [Piped Output](https://github.com/Nightinggale/ONI-mods/tree/master/src/PipedOutput) because you are overwriting the change to use a piped output rather than just changing the data you want.

## What to do instead

The answer is actually surprisingly simple. Just don't overwrite any data you aren't changing. That way changes in ONI or from other mods will still be present. You can get the very same change by writing this:

```C#

elementConverter.outputElements[0].minOutputTemperature = 0f;

```

Now other mods can change other aspects of the outputs and if other mods follows the same approach, mods won't conflict unless they mod the very same variable.

However you can make your change even more resistant to conflicts. You can stop assuming an index. Instead do this:

```C#

ElementConverter elementConverter = go.GetComponent<ElementConverter>();
if (elementConverter != null)
{
	for (int i = 0; i < elementConverter.outputElements.Length; ++i)
	{
		if (elementConverter.outputElements[i].elementHash == SimHashes.Polypropylene)
		{
			elementConverter.outputElements[i].minOutputTemperature = 0f;
		}
	}
}

```

Now your mod will still work even if somebody decides that SimHashes.Polypropylene is no longer the first index. There is also another change. If somebody removed the ElementConverter, your mod no longer crashes. It would be valid to write an error message if that happens, but it's important to remember that go.GetComponent can return null.

## Adding a new element to outputs

You shouldn't replace the output elements even if you need to add another element. C# isn't nice about changing the size of an array, but it can be done. Do it like this:

```C#

// Reserve memory for one more element in the array
Array.Resize(ref elementConverter.outputElements, elementConverter.outputElements.Length + 1);
// assign a new OutputElement to what is now the last element in the array
elementConverter.outputElements[elementConverter.outputElements.Length - 1] = new ElementConverter.OutputElement( whatever data you want );

```

Using outputElements.Length instead of a fixed length will ensure that your mod will still work even if another mod changes the number of array elements.

### What to do if there is no alternative to replacing?

That can happen. For instance [Coal Generator Delivery Fixes](https://github.com/Nightinggale/ONI-mods/tree/master/src/CoalGenerator) has to replace EnergyGenerator in order to control the slider. If that's the case, then wait for other mods to finish and then apply your changes. This means you can't do it with a simple postfix where to get go, but it is possible to do it anyway.

```C#
public static void Postfix()
{
	BuildingDef def = Assets.GetBuildingDef(GeneratorConfig.ID);
	if (def != null)
	{
		GameObject go = def.BuildingComplete;
		if (go != null)
		{
			// whatever code you want to replace something
		}
	}
}

```

Doing it this way will make you apply your changes last, but you still have to consider what to do in case somebody changed something. It's useful for replacing a component with one you modded yourself where you can then copy the data from one to the other. Since it's a new component you can't assume other mods to be able to reach it. You could consider inheriting the original component class as go.getComponent<A> will also work on classes, which inherits A. This may or may not be an option.

Replacing a component should always be considered last resort.