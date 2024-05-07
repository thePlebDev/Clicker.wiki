<h1 align="center">
  System Level Chat messages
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
- [System level chats](#system)
- [ChatScope](#ChatScope)
- [Entire System level chats library](#library)
- [Notice Messages](#NoticeMessages)
- [Announce Messages](#AnnounceMessages)
- [ReSub Message](#ReSubMessage)
- [Sub Messages](#SubMessages)
- [AnonGift Messages](#AnonGiftMessages)
- [GiftSub Messages](#GiftMessages)
- [Join Messages](#JoinMessage)
- [ChatErrorMessage ](#ChatErrorMessage )


## System level chats <a name="system"></a>
- We define `System level chats` as messages sent from the [Twitch IRC servers](https://dev.twitch.tv/docs/irc/commands/) and that are not sent by individual users


## Design Philosophy<a name="Philosophy"></a>
- All System level chat messages should have a distinct gradient color
- Naming conventions follow the Google naming convention standard, [HERE](https://android.googlesource.com/platform/frameworks/support/+/androidx-main/compose/docs/compose-api-guidelines.md#naming-unit-composable-functions-as-entities)
- All text sizes are defined at the [ChatScope](#ChatScope) level

## ChatScope<a name="ChatScope"></a>
- All [System level chats](#system) used through this application are surrounded by a ChatScope class. This follows the pattern described by [Bumble tech design system article](https://medium.com/bumble-tech/refining-compose-api-for-design-systems-d652e2c2eac3)
- The entire library of System level components can be found [HERE](#library)


## NoticeMessages<a name="NoticeMessages"></a>
- NoticeMessages is a wrapper composable around the internal SystemMessageBox class
- Composable function meant to display a system level event sent from the Twitch IRC servers. Read more about the
   [NOTICE](https://dev.twitch.tv/docs/irc/commands/#notice) process

- UI demonstration with code below:

<img width="354" alt="NoticeMessage" src="https://github.com/thePlebDev/Clicker/assets/47083513/75e80ff5-0587-4734-8eb5-071cf1c41e77">


```kotlin
val titleFontSize = MaterialTheme.typography.headlineMedium.fontSize
val messageFontSize = MaterialTheme.typography.headlineSmall.fontSize
val chatScope = remember(){ ChatScope(titleFontSize,messageFontSize) }

with(chatScope){
    NoticeMessages(
      systemMessage="",
      message =twitchUser.userType
    )
}

```


## AnnounceMessages<a name="AnnounceMessages"></a>
- AnnounceMessagesis a wrapper composable around the internal SystemMessageBox class
- Composable function meant to display a system level event sent from the Twitch IRC servers. Read more about the
   [USERNOTICE tags](https://dev.twitch.tv/docs/irc/tags/#usernotice-tags) of ***announcement***

- UI demonstration with code below:

<img width="354" alt="Announcement" src="https://github.com/thePlebDev/Clicker/assets/47083513/8c93c270-0115-49b4-8f23-3d10dc5c7e6b">

```kotlin
val titleFontSize = MaterialTheme.typography.headlineMedium.fontSize
val messageFontSize = MaterialTheme.typography.headlineSmall.fontSize
val chatScope = remember(){ ChatScope(titleFontSize,messageFontSize) }
with(chatScope){
    AnnouncementMessages(
        message = "${twitchUser.displayName}: ${twitchUser.systemMessage}"
    )
}
```

## ReSubMessage <a name="ReSubMessage"></a>
- ReSubMessage is a wrapper composable around the internal SystemMessageBox class
- Composable function meant to display a message to the user indicating a reSub event has occurred

- UI demonstration with code below:

<img width="354" alt="ReSubMessage" src="https://github.com/thePlebDev/Clicker/assets/47083513/ea4fa1c7-9b9f-4694-93dc-293d5ca962fa">

```kotlin
val titleFontSize = MaterialTheme.typography.headlineMedium.fontSize
val messageFontSize = MaterialTheme.typography.headlineSmall.fontSize
val chatScope = remember(){ ChatScope(titleFontSize,messageFontSize) }
with(chatScope){
    ReSubMessage(
       systemMessage = twitchUser.systemMessage,
       message = twitchUser.userType,
    )
}
```

## SubMessages<a name="SubMessages"></a>
- SubMessages is a wrapper composable around the internal SystemMessageBox class
- Composable function meant to display a message to the user once a [USERNOTICE tags](https://dev.twitch.tv/docs/irc/tags/#usernotice-tags) of ***sub***

- UI demonstration with code below:

<img width="354" alt="SubMessages" src="https://github.com/thePlebDev/Clicker/assets/47083513/b43a461c-5194-4256-ac75-ef7f5369464f">


```kotlin
val titleFontSize = MaterialTheme.typography.headlineMedium.fontSize
val messageFontSize = MaterialTheme.typography.headlineSmall.fontSize
val chatScope = remember(){ ChatScope(titleFontSize,messageFontSize) }
with(chatScope){
    SubMessages(
      systemMessage = twitchUser.systemMessage,
      message = twitchUser.userType,
    )
}
```


## AnonGiftMessages<a name="AnonGiftMessages"></a>
- AnonGiftMessagesis a wrapper composable around the internal SystemMessageBox class
- Composable function meant to display a message to the user once a [USERNOTICE tags](https://dev.twitch.tv/docs/irc/tags/#usernotice-tags) of ***submysterygift***

- UI demonstration with code below:

<img width="354" alt="AnonGiftMessages" src="https://github.com/thePlebDev/Clicker/assets/47083513/27c358cb-2edc-4d46-a7ca-d920075dfb33">

```kotlin
val titleFontSize = MaterialTheme.typography.headlineMedium.fontSize
val messageFontSize = MaterialTheme.typography.headlineSmall.fontSize
val chatScope = remember(){ ChatScope(titleFontSize,messageFontSize) }
with(chatScope){
    AnonGiftMessages(
        message = twitchUser.userType,
        systemMessage = twitchUser.systemMessage
    )
}
```
## GiftSubMessages <a name="GiftMessages"></a>
- GiftSubMessages is a wrapper composable around the internal SystemMessageBox class
- Composable function meant to display a message to the user once a [USERNOTICE tags](https://dev.twitch.tv/docs/irc/tags/#usernotice-tags) of ***subgift***

- UI demonstration with code below:

<img width="354" alt="AnonGiftMessages" src="https://github.com/thePlebDev/Clicker/assets/47083513/531fe6d0-ff93-4765-98f3-3d40de8daa83">


```kotlin
val titleFontSize = MaterialTheme.typography.headlineMedium.fontSize
val messageFontSize = MaterialTheme.typography.headlineSmall.fontSize
val chatScope = remember(){ ChatScope(titleFontSize,messageFontSize) }
with(chatScope){
    GiftSubMessages(
        message = twitchUser.userType,
        systemMessage = twitchUser.systemMessage
    )
}
```

## JoinMessage<a name="JoinMessage"></a>
- Composable function meant to display a message indicating that we have successfully joined the chat room. This composable
is shown after the [Joining a Chat Room](https://dev.twitch.tv/docs/irc/join-chat-room/) process

- UI demonstration with code below:

<img width="354" alt="JoinMessage" src="https://github.com/thePlebDev/Clicker/assets/47083513/fd857696-4b6e-410e-949e-bd388dd0f696">

```kotlin
val titleFontSize = MaterialTheme.typography.headlineMedium.fontSize
val messageFontSize = MaterialTheme.typography.headlineSmall.fontSize
val chatScope = remember(){ ChatScope(titleFontSize,messageFontSize) }
with(chatScope){
    JoinMessage(
       message = twitchUser.userType ?:""
    )
}
```

## ChatErrorMessage <a name="ChatErrorMessage"></a>
- ChatErrorMessage is a composable meant to signify to the user that an error has occurred relating to chat, ie, the intended action has not taken place

- UI demonstration with code below:

<img width="354" alt="chatErrorMessage" src="https://github.com/thePlebDev/Clicker/assets/47083513/ac969780-8a28-445d-8877-b583e4c9953f">

```kotlin
val titleFontSize = MaterialTheme.typography.headlineMedium.fontSize
val messageFontSize = MaterialTheme.typography.headlineSmall.fontSize
val chatScope = remember(){ ChatScope(titleFontSize,messageFontSize) }
with(chatScope){
    ChatErrorMessage(
         message = twitchChatMessage.userType ?:""
    )
}
```


## Entire System level chats library <a name="library"></a>

```kotlin

/**
 * ChatScope contains all the System level(sent from the Twitch servers) chat messages used throughout the application. ChatScope
 * contains 8 properties
 *
 * @param titleFontSize a [TextUnit] that is used to determine the the size of the messageType parameter used in all the composables
 * @param messageFontSize a [TextUnit] that is used to determine the the size of the message parameter used in all the composables
 *
 * @property NoticeMessages
 * @property AnnouncementMessages
 * @property ReSubMessage
 * @property SubMessages
 * @property GiftSubMessages
 * @property AnonGiftMessages
 * @property JoinMessage
 * @property ChatErrorMessage
 * */
@Stable
class ChatScope(
    private val titleFontSize: TextUnit,
    private val messageFontSize:TextUnit
) {
    /**
     * NoticeMessages is a wrapper composable around the [SystemMessageBox]
     * - Composable function meant to display a system level event sent from the Twitch IRC servers. Read more about the
     * [NOTICE](https://dev.twitch.tv/docs/irc/commands/#notice) process
     * */
    @Composable
    fun NoticeMessages(
        systemMessage: String?,
        message: String?
    ){
        SystemMessageBox(
            systemMessage =systemMessage?:"",
            message=message?:"",
            painter=painterResource(id = R.drawable.baseline_location_on_24),
            color= Color.Yellow,
            messageType = "Alert!"
        )
    }

    /**
     * AnnouncementMessages is a wrapper composable around the [SystemMessageBox]
     * - Composable function meant to display a message to the user once a
     * [USERNOTICE tags](https://dev.twitch.tv/docs/irc/tags/#usernotice-tags) of ***announcement***
     * */
    @Composable
    fun AnnouncementMessages(
        message: String?
    ){
        SystemMessageBox(
            systemMessage ="",
            message=message?:"",
            painter=painterResource(id = R.drawable.baseline_announcement_24),
            color= Color.Blue,
            messageType = "Announcement"
        )
    }

    /**
     * ReSubMessage is a wrapper composable around the [SystemMessageBox]
     * - Composable function meant to display a message to the user indicating a reSub event has occurred
     * */
    @Composable
    fun ReSubMessage(
        systemMessage: String?,
        message: String?
    ){
        SystemMessageBox(
            systemMessage =systemMessage?:"",
            message=message?:"",
            painter=painterResource(id = R.drawable.baseline_new_releases_24),
            color= MaterialTheme.colorScheme.secondary,
            messageType = "Re-Sub"
        )
    }

    /**
     * SubMessages is a wrapper composable around the [SystemMessageBox]
     * - Composable function meant to display a message to the user once a [USERNOTICE tags](https://dev.twitch.tv/docs/irc/tags/#usernotice-tags) of ***sub***
     * */
    @Composable
    fun SubMessages(
        systemMessage: String?,
        message: String?
    ){
        SystemMessageBox(
            systemMessage =systemMessage?:"",
            message=message?:"",
            painter=painterResource(id = R.drawable.baseline_star_outline),
            color= MaterialTheme.colorScheme.secondary,
            messageType = "Sub"
        )
    }

    /**
     * GiftSubMessages is a wrapper composable around the [SystemMessageBox]
     * -  Composable function meant to display a message to the user once a [USERNOTICE tags](https://dev.twitch.tv/docs/irc/tags/#usernotice-tags) of ***subgift***
     * */
    @Composable
    fun GiftSubMessages(
        systemMessage: String?,
        message: String?
    ){
        SystemMessageBox(
            systemMessage =systemMessage?:"",
            message=message?:"",
            painter=painterResource(id = R.drawable.gift),
            color= MaterialTheme.colorScheme.secondary,
            messageType = "Gift Sub"
        )
    }


    /**
     * AnonGiftMessages is a wrapper composable around the [SystemMessageBox]
     - Composable function meant to display a message to the user once a [USERNOTICE tags](https://dev.twitch.tv/docs/irc/tags/#usernotice-tags) of ***submysterygift***
     * */
    @Composable
    fun AnonGiftMessages(
        systemMessage: String?,
        message: String?
    ){
        SystemMessageBox(
            systemMessage =systemMessage?:"",
            message=message?:"",
            painter=painterResource(id = R.drawable.baseline_question_mark_24),
            color= MaterialTheme.colorScheme.secondary,
            messageType = "Anonymous gift sub"
        )
    }

    /**
     * Composable function meant to display a message indicating that we have successfully joined the chat room. This composable
     * is shown after the [Joining a Chat Room](https://dev.twitch.tv/docs/irc/join-chat-room/) process
     *
     * @param message String personal message sent from the user. Meant to be displayed to the rest of chat
     * */
    @Composable
    fun JoinMessage(message: String) {
        SimpleText(message = message)
    }

     /**
     * ChatErrorMessage is a composable meant to signify to the user that an error has occurred relating to chat, ie, the intended
     * action has not taken place
     * 
     * @param message a String meant to display the error information to the user
     * */
    @Composable
    fun ChatErrorMessage(
        message:String
    ){

        val sideFade = Brush.horizontalGradient(
            listOf(
                Color.Red, Color.Red.copy(alpha = 0.8f), Color.Red.copy(alpha = 0.6f),
                Color.Red.copy(alpha = 0.4f), Color.Red.copy(alpha = 0.2f), Color.Red.copy(alpha = 0.0f)
            ),
            startX = 0.0f,
            endX = 130.0f
        )
        Box(
            modifier = Modifier.fillMaxWidth().background(MaterialTheme.colorScheme.primary)
        ){
            Spacer(modifier = Modifier.align(Alignment.CenterStart)
                .width(130.dp)
                .fadingEdge(sideFade)
                .clip(RoundedCornerShape(4.dp))
                .background(Color.Red)
                .height(80.dp)

            )
            Row(){
                Spacer(modifier = Modifier
                    .height(80.dp)

                )
                Spacer(modifier = Modifier
                    .width(17.dp)
                )
                Column(
                    modifier = Modifier
                        .fillMaxWidth()
                ) {
                    Row(verticalAlignment = Alignment.CenterVertically){
                        Text("Error", color = MaterialTheme.colorScheme.onPrimary,fontSize=titleFontSize)
                        Spacer(modifier = Modifier
                            .width(6.dp)
                        )
                        Icon(
                            painter = painterResource(id = R.drawable.error_outline_24),
                            contentDescription = "Chat error",
                            tint = Color.Red,
                            modifier = Modifier.size(20.dp)
                        )
                    }

                    Text(message, color = MaterialTheme.colorScheme.onPrimary,fontSize=messageFontSize)
                }
            }

        }


    }



    /**
     * SystemMessageBox is a private [Box] composable that is used internally to give the System level chat messages their gradient styling
     *
     * @param systemMessage a String representing the message that is sent from the Twitch IRC servers
     * @param message a String representing the message sent from the individual user
     * @param messageType A String representing the type of system level chat being sent
     * @param painter the [Painter] value shown in an icon to the right of [messageType]
     * @param color the color of the Gradient
     * */
    @Composable
   private fun SystemMessageBox(
        systemMessage:String,
        message:String,
        messageType: String,
        painter: Painter,
        color: Color,
    ){

        var height by remember { mutableStateOf(80.dp) }
        val localDensity = LocalDensity.current

        val sideFade = Brush.horizontalGradient(
            listOf(
                color, color.copy(alpha = 0.8f), color.copy(alpha = 0.6f),
                color.copy(alpha = 0.4f), color.copy(alpha = 0.2f), color.copy(alpha = 0.0f)
            ),
            startX = 0.0f,
            endX = 130.0f
        )
        Box(
            modifier = Modifier.fillMaxWidth().background(MaterialTheme.colorScheme.primary)
        ){
            Spacer(modifier = Modifier.align(Alignment.CenterStart)
                .width(130.dp)
                .fadingEdge(sideFade)
                .clip(RoundedCornerShape(4.dp))
                .background(color)
                .height(height)

            )
            Row(){
                Spacer(modifier = Modifier
                    .height(height)

                )
                Spacer(modifier = Modifier
                    .width(17.dp)
                )
                Column(
                    modifier = Modifier
                        .fillMaxWidth()
                ) {
                    Row(verticalAlignment = Alignment.CenterVertically){
                        //todo: this should be message type
                        Text("$messageType", color = MaterialTheme.colorScheme.onPrimary,fontSize=titleFontSize)
                        Spacer(modifier = Modifier
                            .width(6.dp)
                        )
                        Icon(
                            painter = painter,
                            contentDescription = messageType,
                            tint = color,
                            modifier = Modifier.size(25.dp)
                        )
                    }
                    Text(
                        //todo: this should be message type
                        "$systemMessage $message",
                        color = MaterialTheme.colorScheme.onPrimary,
                        fontSize=messageFontSize,
                        modifier = Modifier.onGloballyPositioned {
                            height = with(localDensity) { it.size.height.toDp() + 30.dp }
                        }
                    )
                }
            }

        }


    }



    /**
     * SimpleText is a simple composable used to give the styling of [JoinMessage]
     *
     * @param message a String representing a large amount of information
     * */
    @Composable
    private fun SimpleText(message: String){
        Text(
            message,
            fontSize = titleFontSize,
            color = MaterialTheme.colorScheme.onPrimary,
            modifier = Modifier.padding(start = 5.dp)
        )
    }

}

```





















