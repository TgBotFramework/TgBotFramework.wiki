Welcome to the TgBotFramework wiki!

Please, read all pages of this wiki BEFORE you start writing code and study examples. That will save you a lot of time later.

Main idea of this framework - create pipeline to process updates. 

![image](https://user-images.githubusercontent.com/4276164/125536009-47025d35-0a7b-430f-b518-783a21180a4e.png)

As you can see all process from receiving update to the end of processing is splitted to few stages:
1) Receiving there is 2 ways you can receive updates Webhook (asp.net core controller) or Longpolling. And we need a way to unify it so we are using System.Threading.Channels. 
2) Processor - 1st and main part of the library. It builds single pipeline (on start) and then starts receiving updates from channel. Each update pushed into that pipeline.
3) Middleware - usually each update object processing has steps that required for any type of update. For example: set up exception handling, logging update, populate some fields of context, etc.
4) States/Stages - Sometimes you need to handle some user`s updates in different way. For example you need from user to fill some forms. Yeah, you can send them to fill some google form, but it might be better to use bot. To achieve that we need to handle some user inputs in different way. For that we using stage concept. Lets say we need First name from user and then his last name (As separate inputs). We sending him message "enter your First name" and we put him on a stage "Waiting for imput". At this step we checking at which stage he is now. If it is something other then "default" we searching for corresponding handler and adding it to pipeline. And if its "default" user proceeds to next stage.
5) Commands - bot commands are special entities that starts with / and can be processed in pipeline(if some requirements are met) or they can be found by the framework and processed automatically if marked by CommandAttibute.
6) UpdatePipeline - user-defined part, same as in [Telegram.Bot.Framework](https://github.com/TelegramBots/Telegram.Bot.Framework). 

Now lets talk little bit about pipeline and handlers in it. 
all pipeline consist with methods that has 3 paramethers:
1) Context - object that has info about user state, botClient to communicate with telegram API, and some other fields (you can inherit it and extend with fields that you need.
2) link to next pipeline handler. Thats the way for you to control pipeline behavior. You can stop flow at any handler. So you should be careful about it. to call next pipeline handler just call await next(context, cancellationToken);
3) CancelationToken - ... no description, its obvious. 

