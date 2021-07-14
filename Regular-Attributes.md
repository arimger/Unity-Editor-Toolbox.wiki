All attributes based on built-in class - **PropertyAttribute**. It means they work independently to Toolbox Editor, can be used without limitation without this package, and have priority over all Toolbox attributes. 

#### TagSelectorAttribute

Supported types: **string**.
```csharp
[TagSelector]
public string var1;
```

![](https://github.com/arimger/Unity-Editor-Toolbox/blob/develop/Docs/tagselector.png)

#### ProgressBarAttribute

Supported types: **int**, **float**, **double**.
```csharp
[ProgressBar("Name", minValue: 0.0f, maxValue: 100.0f, HexColor = "#EB7D34")]
public float var1 = 80.0f;
```

![inspector](https://github.com/arimger/Unity-Editor-Toolbox/blob/develop/Docs/progressbar1.png)\
![inspector](https://github.com/arimger/Unity-Editor-Toolbox/blob/develop/Docs/progressbar2.png)

#### NewLabelAttribute

Supported types: **all**.
```csharp
[NewLabel("Custom Label", "Element")]
public int[] vars1 = new int[3];
[NewLabel("Custom Label")]
public float var2 = 25.4f;
```

![inspector](https://github.com/arimger/Unity-Editor-Toolbox/blob/develop/Docs/newlabel.png)

*This attribute will be deprecated and reimplemented as part of the Toolbox attributes.

#### MinMaxSliderAttribute

Supported types: **Vector2**.
```csharp
[MinMaxSlider(0.5f, 71.7f)]
public Vector2 var1;
```

![inspector](https://github.com/arimger/Unity-Editor-Toolbox/blob/develop/Docs/minmaxslider.png)

#### AssetPreviewAttribute

Supported types: any UnityEngine.**Object**.
```csharp
[AssetPreview]
public GameObject var1;
[AssetPreview(useLabel: false)]
public Component var2;
```

![inspector](https://github.com/arimger/Unity-Editor-Toolbox/blob/develop/Docs/assetpreview.png)

#### HideLabelAttribute

Supported types: **all**.
```csharp
[HideLabel]
public Camera var1;
```
![inspector](https://github.com/arimger/Unity-Editor-Toolbox/blob/develop/Docs/hidelabel.png)

#### SuffixAttribute

Supported types: **all**.
```csharp
[Suffix("cm")]
public float var1;
```

![inspector](https://github.com/arimger/Unity-Editor-Toolbox/blob/develop/Docs/suffix.png)

#### EnumFlagAttribute

Supported types: any **Enum** marked with the **FlagsAttribute**.
```csharp
[System.Flags]
public enum FlagExample
{
	Nothing = 0,
	Flag1 = 1,
	Flag2 = 2,
	Flag3 = 4,
	Flag4 = 8,
	Flag5 = 16,
	Flag6 = 32,
	Flag7 = 64,
	Flag8 = 128,
	Flag9 = 256,
	Everything = ~0
}

[EnumFlag]
public FlagExample enumFlag = FlagExample.Flag1 | FlagExample.Flag2 | FlagExample.Flag6;
```

![inspector](https://github.com/arimger/Unity-Editor-Toolbox/blob/develop/Docs/enumflag1.png)

```csharp
[EnumFlag(EnumStyle.Button)]
public FlagExample enumFlag = FlagExample.Flag1 | FlagExample.Flag2 | FlagExample.Flag6;
```

![inspector](https://github.com/arimger/Unity-Editor-Toolbox/blob/develop/Docs/enumflag2.png)

#### NotNullAttribute

Supported types: any UnityEngine.**Object**.
```csharp
[NotNull("Variable has to be assigned.")]
public Transform var1;
```

![inspector](https://github.com/arimger/Unity-Editor-Toolbox/blob/develop/Docs/notnull1.png)\
![inspector](https://github.com/arimger/Unity-Editor-Toolbox/blob/develop/Docs/notnull2.png)

*This attribute will be deprecated and reimplemented as part of the Toolbox attributes.

#### DirectoryAttribute

Supported types: **string**.
```csharp
[Directory]
public string var1;
```
![inspector](https://github.com/arimger/Unity-Editor-Toolbox/blob/develop/Docs/directory1.png)\
![inspector](https://github.com/arimger/Unity-Editor-Toolbox/blob/develop/Docs/directory2.png)

#### SceneNameAttribute

Supported types: **string**.
```csharp
[SceneName]
public string var1;
```

![inspector](https://github.com/arimger/Unity-Editor-Toolbox/blob/develop/Docs/scenename1.png)\
![inspector](https://github.com/arimger/Unity-Editor-Toolbox/blob/develop/Docs/scenename2.png)

#### PresetAttribute

Supproted types: **all**.
Remark: can be used only within classes, structs are not supported.
```csharp
private readonly int[] presetValues = new[] { 1, 2, 3, 4, 5 };

[Preset(nameof(presetValues))]
public int presetTarget;
```

![inspector](https://github.com/arimger/Unity-Editor-Toolbox/blob/develop/Docs/preset.png)

#### SearchableEnumAttribute

Supported types: any **Enum**.
```csharp
[SearchableEnum]
public KeyCode enumSearch;
```

![inspector](https://github.com/arimger/Unity-Editor-Toolbox/blob/develop/Docs/enumsearch.png)

#### ClampAttribute

Supported types: **int**, **float**, **double**.
```csharp
[Clamp(minValue = 1.5f, maxValue = 11.3f)]
public double var1;
```

*This attribute will be deprecated and reimplemented as part of the Toolbox attributes.

#### PasswordAttribute

Supported types: **string**.
```csharp
[Password]
public string password;
```

![inspector](https://github.com/arimger/Unity-Editor-Toolbox/blob/develop/Docs/password.png)

#### LabelByChildAttribute

Supported types: **all**.
```csharp
[System.Serializable]
public class SampleClass1
{
	public Material var1;
	public KeyCode var2;
	public SampleClass2 var3;
}

[System.Serializable]
public class SampleClass2
{
	public int var1;
	public string var2;
}

[LabelByChild("var2")]
public SampleClass1[] vars1;
[LabelByChild("var3.var2")]
public SampleClass1 var1;
```

![inspector](https://github.com/arimger/Unity-Editor-Toolbox/blob/develop/Docs/labelbychild1.png)

![inspector](https://github.com/arimger/Unity-Editor-Toolbox/blob/develop/Docs/labelbychild2.png)

#### ChildObjectOnlyAttribute

#### SceneObjectOnlyAttribute

#### PrefabObjectOnlyAttribute

#### LeftToggleAttribute

Supported types: **bool**.
```csharp
[LeftToggle]
public bool var1;
```
![inspector](https://github.com/arimger/Unity-Editor-Toolbox/blob/develop/Docs/lefttoggle.png)

#### FormattedNumberAttribute

Supported types: **int**, **float**, **double**.
```csharp
[FormattedNumber]
public int bigNumber;
```

![inspector](https://github.com/arimger/Unity-Editor-Toolbox/blob/develop/Docs/formattednumber.png)