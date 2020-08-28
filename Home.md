# CloudlyText

CloudlyText is an API to send json messages, messages with titles and messages in the action bar.

## Use
first you create a instance of type CloudlyText.

```
  private CloudyText cloudlyText;
  
  @Override
  public void onEnable(){
     TextFactory textFactory = new TextFactory();
      cloudlyText = textFactory.getTextVersion();
  }
```

## Send Title 

You must create an object of type title

```  
Title title = new Title("title","subtitle",fadeInTime,fadeShowTime,fadeOutTime);
```  
And send it with this method
```  
cloudlyText.sendTitle(player,title);
```

## Send ActionBar

```
  cloudlyText.sendActionBar(player,"this is actionbar");
```

## Send json message
you must first create a BaseComponent with BuilderMessage and send

```
BaseComponent baseComponent = new BuilderMessage("Hello world")
                              .setHover("this is a hover")
                              .setAction(new Action(ActionType.COMMAND,"gamemode creative"));
                              .build();
                              
#player.spigot().sendMessage(baseComponent);     
```        

## Get a BaseComponent using a configuration
For this, you can do

 ```
ConfigurationSection section = #configuration.getConfigurationSection("message");
BaseComponent baseComponent = BuilderMessage.buildByConfig(section);
```    
The configuration should be like this
 ```
message:
   text: "hello world"
   color: COLOR_RED #optional
   actiontype: COMMAND #optional
   value: "help" #optional
   hover: #optional
      - "hello"
```    
        
enjoy!