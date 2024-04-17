<h1 align="center">
  Button style guide and Library
  </h1>
<a >
    <img src="https://github.com/thePlebDev/Modderz-style-guide/assets/47083513/264372d7-3802-4a75-b7f5-0d1b29bf40f9" alt="Modderz logo" title="Modderz " align="right" height="60" />
</a>
<a >
    <img src="https://github.com/thePlebDev/Modderz-style-guide/assets/47083513/264372d7-3802-4a75-b7f5-0d1b29bf40f9" alt="Modderz logo" title="Modderz " align="left" height="60" />
</a>

<h3 align="center">
  <i align="center">Twitch's unoffical mobile Android modview 🚀</i>
</h3>

<h4 align="center">
  <a href="https://play.google.com/store/apps/details?id=elliott.software.clicker">
    <img src="https://github.com/thePlebDev/Modderz-style-guide/assets/47083513/e18a269d-931b-4d30-a307-2ac04f59ca72" alt="link to google play store for app" >
  </a>
  

</h4>

## GitHub Code:
- [HERE](https://github.com/thePlebDev/Clicker)

## Table Of Content
- [Design Philosophy](#Philosophy)
- [Entire Button Library](#library)
- [ButtonScope](#ButtonScope)
- [DualIconsButton](#DualIconsButton)
- [Button](#Button)

## Design Philosophy<a name="Philosophy"></a>
- All Buttons components should have a default `containerColor` of `MaterialTheme.colorScheme.secondary`. 
- Naming conventions follow the Google naming convention standard, [HERE](https://android.googlesource.com/platform/frameworks/support/+/androidx-main/compose/docs/compose-api-guidelines.md#naming-unit-composable-functions-as-entities)
- All text sizes are defined at the [ButtonScope](#ButtonScope) level
- The text displayed on the Button's should not exceed 3 words. Avoid words such as `click here` or `press`. The design should intuitively tell the user that this button is meant to be clicked

## ButtonScope<a name="ButtonScope"></a>
- All Buttons used through this application are surrounded by a ButtonScope class. This follows the pattern described by [Bumble tech design system article](https://medium.com/bumble-tech/refining-compose-api-for-design-systems-d652e2c2eac3)
- The entire library of Button components can be found [HERE](#library)

## DualIconsButton<a name="DualIconsButton"></a>
- DualIconsButton is a Button that displays a Text surrounded by two Icon composables

- UI demonstration with code below:

<img width="204" alt="UI demonstration of DualIconsButton" src="https://github.com/thePlebDev/Clicker/assets/47083513/065d5f16-c5a4-43a4-b411-b40e64c07e54">


```kotlin
val fontSize =MaterialTheme.typography.headlineSmall.fontSize
val buttonScope = remember(){ ButtonScope(fontSize) }
with(buttonScope){
    this.DualIconsButton(
        buttonAction ={scrollToBottomOfList()},
        iconImageVector = Icons.Default.ArrowDropDown,
        iconDescription = stringResource(R.string.arrow_drop_down_description),
        text = stringResource(R.string.scroll_to_bottom),
        modifier = modifier
    )
}
```

## Button<a name="Button"></a>
- Button a the default basic button used throughout this application. It acts as a wrapper for the [Material3 Button](https://developer.android.com/develop/ui/compose/components/button)

- UI demonstration with code below:

<img width="204" alt="UI demonstration of Button" src="https://github.com/thePlebDev/Clicker/assets/47083513/3419abc3-6108-442c-a86d-45b950a8dd23">

```kotlin
val fontSize =MaterialTheme.typography.headlineSmall.fontSize
val buttonScope = remember(){ ButtonScope(fontSize) }
with(buttonScope){
    this.Button(
            text =stringResource(R.string.login_with_twitch),
            onClick = { loginWithTwitch()},
         )
}

```


## Entire Button Library<a name="library"></a>
```kotlin

/**
 * ButtonScope contains all the Button components that are used throughout the application
 *
 * @property DualIconsButton
 * @property Button
 *
 * @param textSize a [TextUnit] that is used to determine the the size of the text displayed on the button
 *
 * */
@Stable
class ButtonScope(
    private val textSize: TextUnit
) {

    /**
     * DualIconsButton is a [Button] that displays a [Text] surrounded by two [Icon] composables
     *
     * @param buttonAction a function that will be called when the internal [Button] is clicked
     * @param iconImageVector a [ImageVector] that represents the two icons shown to the user
     * @param iconDescription a String representing the content description of the [iconImageVector]
     * @param text a String representing the information that is displayed to the user
     * @param modifier a [Modifier] that will be applied to the internal [Button]
     * */
    @Composable
    fun DualIconsButton(
        buttonAction: () -> Unit,
        iconImageVector: ImageVector,
        iconDescription: String,
        text: String,
        modifier: Modifier = Modifier
    ) {
        Button(
            modifier = modifier,
            colors = ButtonDefaults.buttonColors(containerColor = MaterialTheme.colorScheme.secondary),
            shape = RoundedCornerShape(4.dp),
            onClick = { buttonAction() }
        ) {
            Icon(
                imageVector = iconImageVector,
                contentDescription = iconDescription,
                tint = MaterialTheme.colorScheme.onSecondary,
                modifier = Modifier
            )
            Text(
                text,
                color = MaterialTheme.colorScheme.onSecondary,
                fontSize = textSize
            )
            Icon(
                imageVector = iconImageVector,
                contentDescription = iconDescription,
                tint = MaterialTheme.colorScheme.onSecondary,
                modifier = Modifier
            )
        }
    }

    /**
     * Button a the default basic button used throughout this application. It acts as a wrapper for the [Material3 Button] 
     * (https://developer.android.com/develop/ui/compose/components/button)
     *
     * @param text a String representing the information that is displayed to the user
     * @param onClick a function that will be called when the internal [Button] is clicked
     * @param modifier a [Modifier] that will be applied to the internal [Button]
     * @param textColor a [Color] that will be used to change the color of the [text]
     * @param buttonColors a [ButtonColors] object that will be used to change all the colors of the internal [Button]
     * */
    @Composable
    fun Button(
        text: String,
        onClick: () -> Unit,
        modifier: Modifier = Modifier,
        textColor: Color = MaterialTheme.colorScheme.onSecondary,
        buttonColors: ButtonColors = ButtonDefaults.buttonColors(containerColor = MaterialTheme.colorScheme.secondary)
    ) {
        Button(
            onClick = { onClick() },
            colors = buttonColors,
            modifier = modifier,
            shape = RoundedCornerShape(4.dp)
        )
        {
            Text(text = text, color = textColor, fontSize = textSize)
        }
    }
}


```

