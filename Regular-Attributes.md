All attributes based on built-in class - **PropertyAttribute**. It means they work independently to Toolbox Editor, can be used without limitation outside this package, and have priority over all Toolbox attributes. You can use only one attribute per property.

- [TagSelectorAttribute](#tagselector)
- [ProgressBarAttribute](#progressbar)
- [NewLabelAttribute](#newlabel)
- [MinMaxSliderAttribute](#minmaxslider)
- [AssetPreviewAttribute](#assetpreview)
- [HideLabelAttribute](#hidelabel)
- [SuffixAttribute](#suffix)
- [EnumFlagAttribute](#enumflag)
- [NotNullAttribute](#notnull)
- [DirectoryAttribute](#directory)
- [SceneNameAttribute](#scenename)
- [PresetAttribute](#preset)
- [SearchableEnumAttribute](#searchableenum)
- [ClampAttribute](#clamp)
- [PasswordAttribute](#password)
- [LabelByChildAttribute](#labelbychild)
- [ChildObjectOnlyAttribute](#childobjectonly)
- [SceneObjectOnlyAttribute](#sceneobjectonly)
- [PrefabObjectOnlyAttribute](#prefabobjectonly)
- [LeftToggleAttribute](#lefttoggle)
- [FormattedNumberAttribute](#formattednumber)
- [LayerAttribute](#layer)

#### TagSelectorAttribute <a name="tagselector"></a>

Supported types: **string**.
```csharp
[TagSelector]
public string var1;
```

![](https://github.com/arimger/Unity-Editor-Toolbox/blob/develop/Docs/tagselector.png)

#### ProgressBarAttribute <a name="progressbar"></a>

Supported types: **int**, **float**, **double**.
```csharp
[ProgressBar("Name", minValue: 0.0f, maxValue: 100.0f, HexColor = "#EB7D34")]
public float var1 = 80.0f;
```

![](https://github.com/arimger/Unity-Editor-Toolbox/blob/develop/Docs/progressbar1.png)\
![](https://github.com/arimger/Unity-Editor-Toolbox/blob/develop/Docs/progressbar2.png)

#### NewLabelAttribute <a name="newlabel"></a>

Supported types: **all**.
```csharp
[NewLabel("Custom Label", "Element")]
public int[] vars1 = new int[3];
[NewLabel("Custom Label")]
public float var2 = 25.4f;
```

![](https://github.com/arimger/Unity-Editor-Toolbox/blob/develop/Docs/newlabel.png)

*This attribute will be deprecated and reimplemented as part of the Toolbox attributes.

#### MinMaxSliderAttribute <a name="minmaxslider"></a>

Supported types: **Vector2**.
```csharp
[MinMaxSlider(0.5f, 71.7f)]
public Vector2 var1;
```

![](https://github.com/arimger/Unity-Editor-Toolbox/blob/develop/Docs/minmaxslider.png)

#### AssetPreviewAttribute <a name="assetpreview"></a>

Supported types: any UnityEngine.**Object**.
```csharp
[AssetPreview]
public GameObject var1;
[AssetPreview(useLabel: false)]
public Component var2;
```

![](https://github.com/arimger/Unity-Editor-Toolbox/blob/develop/Docs/assetpreview.png)

#### HideLabelAttribute <a name="hidelabel"></a>

Supported types: **all**.
```csharp
[HideLabel]
public Camera var1;
```
![](https://github.com/arimger/Unity-Editor-Toolbox/blob/develop/Docs/hidelabel.png)

#### SuffixAttribute <a name="suffix"></a>

Supported types: **all**.
```csharp
[Suffix("cm")]
public float var1;
```

![](https://github.com/arimger/Unity-Editor-Toolbox/blob/develop/Docs/suffix.png)

#### EnumFlagAttribute <a name="enumflag"></a>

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

![](https://github.com/arimger/Unity-Editor-Toolbox/blob/develop/Docs/enumflag1.png)

```csharp
[EnumFlag(EnumStyle.Button)]
public FlagExample enumFlag = FlagExample.Flag1 | FlagExample.Flag2 | FlagExample.Flag6;
```

![](https://github.com/arimger/Unity-Editor-Toolbox/blob/develop/Docs/enumflag2.png)

#### NotNullAttribute <a name="notnull"></a>

Supported types: any UnityEngine.**Object**.
```csharp
[NotNull("Variable has to be assigned.")]
public Transform var1;
```

![](https://github.com/arimger/Unity-Editor-Toolbox/blob/develop/Docs/notnull1.png)\
![](https://github.com/arimger/Unity-Editor-Toolbox/blob/develop/Docs/notnull2.png)

*This attribute will be deprecated and reimplemented as part of the Toolbox attributes.

#### DirectoryAttribute <a name="directory"></a>

Supported types: **string**.
```csharp
[Directory]
public string var1;
```
![](https://github.com/arimger/Unity-Editor-Toolbox/blob/develop/Docs/directory1.png)\
![](https://github.com/arimger/Unity-Editor-Toolbox/blob/develop/Docs/directory2.png)

#### SceneNameAttribute <a name="scenename"></a>

Supported types: **string**.
```csharp
[SceneName]
public string var1;
```

![](https://github.com/arimger/Unity-Editor-Toolbox/blob/develop/Docs/scenename1.png)\
![](https://github.com/arimger/Unity-Editor-Toolbox/blob/develop/Docs/scenename2.png)

#### PresetAttribute <a name="preset"></a>

Supproted types: **all**.
Remark: can be used only within classes, structs are not supported.
```csharp
private readonly int[] presetValues = new[] { 1, 2, 3, 4, 5 };

[Preset(nameof(presetValues))]
public int presetTarget;
```

![](https://github.com/arimger/Unity-Editor-Toolbox/blob/develop/Docs/preset.png)

#### SearchableEnumAttribute <a name="searchableenum"></a>

Supported types: any **Enum**.
```csharp
[SearchableEnum]
public KeyCode enumSearch;
```

![](https://github.com/arimger/Unity-Editor-Toolbox/blob/develop/Docs/enumsearch.png)

#### ClampAttribute <a name="clamp"></a>

Supported types: **int**, **float**, **double**.
```csharp
[Clamp(minValue = 1.5f, maxValue = 11.3f)]
public double var1;
```

*This attribute will be deprecated and reimplemented as part of the Toolbox attributes.

#### PasswordAttribute <a name="password"></a>

Supported types: **string**.
```csharp
[Password]
public string password;
```

![](https://github.com/arimger/Unity-Editor-Toolbox/blob/develop/Docs/password.png)

#### LabelByChildAttribute <a name="labelbychild"></a>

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

![](https://github.com/arimger/Unity-Editor-Toolbox/blob/develop/Docs/labelbychild1.png)

![](https://github.com/arimger/Unity-Editor-Toolbox/blob/develop/Docs/labelbychild2.png)

#### ChildObjectOnlyAttribute <a name="childobjectonly"></a>

*This attribute will be deprecated and reimplemented as part of the Toolbox attributes.

#### SceneObjectOnlyAttribute <a name="sceneobjectonly"></a>

*This attribute will be deprecated and reimplemented as part of the Toolbox attributes.

#### PrefabObjectOnlyAttribute <a name="prefabobjectonly"></a>

*This attribute will be deprecated and reimplemented as part of the Toolbox attributes.

#### LeftToggleAttribute <a name="lefttoggle"></a>

Supported types: **bool**.
```csharp
[LeftToggle]
public bool var1;
```
![](https://github.com/arimger/Unity-Editor-Toolbox/blob/develop/Docs/lefttoggle.png)

#### FormattedNumberAttribute <a name="formattednumber"></a>

Supported types: **int**, **float**, **double**.
```csharp
[FormattedNumber]
public int bigNumber;
```

![](https://github.com/arimger/Unity-Editor-Toolbox/blob/develop/Docs/formattednumber.png)

#### LayerAttribute <a name="layer"></a>

Supported types: **int**.
```csharp
[Layer]
public int var1;
```