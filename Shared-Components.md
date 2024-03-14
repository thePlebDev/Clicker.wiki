<h1 align="center">
  Shared Components
  </h1>
<a href="https://aimeos.org/">
    <img src="https://github.com/thePlebDev/Modderz-style-guide/assets/47083513/264372d7-3802-4a75-b7f5-0d1b29bf40f9" alt="Aimeos logo" title="Aimeos" align="right" height="60" />
</a>
<a href="https://aimeos.org/">
    <img src="https://github.com/thePlebDev/Modderz-style-guide/assets/47083513/264372d7-3802-4a75-b7f5-0d1b29bf40f9" alt="Aimeos logo" title="Aimeos" align="left" height="60" />
</a>

<h3 align="center">
  <i align="center">Documentation for all Composable inside of SharedComponents</i>
</h3>


## Table Of Content

- [NoDrawerScaffold](#NoDrawerScaffold)

- [DrawerScaffold](#DrawerScaffold)
    

### NoDrawerScaffold<a name="NoDrawerScaffold"></a>
 - UI demonstration with code below:

<img width="258" alt="jetpack compose scaffold" src="https://github.com/thePlebDev/Clicker/assets/47083513/760d03f3-7715-4c0e-b0bb-e2dd8c9fd9c5">


- example code:
```
SharedComponents.NoDrawerScaffold(
            topBar = {},
            bottomBar={}
        ) { contentPadding ->
           //CONTENT
           }
        }

```

### DrawerScaffold<a name="DrawerScaffold"></a>
 - UI demonstration of drawer open with code below:
<img width="258" alt="jetpack compose scaffold" src="https://github.com/thePlebDev/Clicker/assets/47083513/2d50c609-df54-462d-80b2-a092ea33dd2a">

```
SharedComponents.DrawerScaffold(
            scaffoldState = scaffoldState,
            topBar = {},
            bottomBar = { },
            drawerContent = {}
        ) { contentPadding ->


        }

```









