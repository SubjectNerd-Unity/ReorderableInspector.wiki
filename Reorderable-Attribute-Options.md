# Reorderable Attribute Options

Optional settings when using the `Reorderable` attribute that changes how the reorderable list is displayed.

```C#
Reorderable(string elementLabel, bool isZeroIndex=true, bool isSingleLine=false)
```

## Element Label

Custom string for the element label
```C#
public class ListReorderTest : MonoBehaviour
{  
	[Reorderable("String")]
	public string[] stringArray; // Array elements listed as: "String 0"

	[Reorderable("Other String", isZeroIndex:false)]
	public List<string> stringList; // Array elements listed as: "Other String 1"
}
```
![Custom Element Names](https://github.com/ChemiKhazi/ReorderableInspector/raw/master/Docs/element-names.png)

## Is Zero Index

Does the array display start from 0?

## Is Single Line

Force the element to be drawn as a single line in the list. Useful for serialized classes or structs that don't contain that many elements.