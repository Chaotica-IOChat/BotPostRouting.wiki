### Creating a simple conversation

In this tutorial, we will create a basic conversation. The conversation supports a greeting (Hi/Hello) as well as exchanges age information (asking the bot it's age) while keeping track of PointInConversation.

Here is the end result:

[!Screenshot](https://raw.githubusercontent.com/Chaotica-IOChat/BotPostRouting/master/BotPostRouting/bot-route.gif)
 
Creating a simple conversation with BotPostRouting can be easily achieved with just a few simple steps (as outlined below).


1. Create a conversation point.
2. Bind a route to handle required input-text. ie: "what is your name"
3. Perform function on success

Conversation points are important because it keeps track of where you are in a conversation. A conversation point can be created like so:

    PointInConversation ConvoEntryHello_PIC = new PointInConversation(1, "Hi;Hello", "Hey!");
    PointInConversation ConvoEntryAgeRequest_PIC = new PointInConversation(2, "how old", "I am 24 years old. How old are you?");
    PointInConversation ConvoEntryAgeReceived_PIC = new PointInConversation(3, "*", "Thanks for sharing!");

    ConversationPoints.Add(ConvoEntryHello_PIC);
    ConversationPoints.Add(ConvoEntryAgeRequest_PIC);
    ConversationPoints.Add(ConvoEntryAgeReceived_PIC);

The above creates a conversation point that accepts "Hi" or "Hello" and will respond with "Hey!"; You will notice that index's should be separated by a ";". The conversation point is also given an ID of 1.

Now that we have created a few conversation points, we now need to add routes so that responses are routed to the next point-in-conversation (PointInConversation).

Create a route like so:

    ConversationRoute ConvoEntryHelloRoute = new ConversationRoute(ConvoEntryHello_PIC, ConversationRouteType.EXACT_MATCH);
    ConversationRoute ConvoEntryAgeRequestRoute = new ConversationRoute(ConvoEntryAgeRequest_PIC, ConversationRouteType.SEARCH_MATCH);
    ConversationRoute ConvoEntryAgeReceivedRoute = new ConversationRoute(ConvoEntryAgeReceived_PIC, ConversationRouteType.SEARCH_MATCH);

The first parameter indicates the PointInConversation that the bot will route to if the PIC's TargetText is equal to or contains user input. The second parameter determines if the user input must be equal to or contain the PIC's TargetText.

Now bind the routes:

    ConversationRoute[] routes = { ConvoEntryHelloRoute, ConvoEntryAgeRequestRoute };
    ConvoEntryHello_PIC.BindRoutes(routes);
    ConvoEntryAgeRequest_PIC.BindRoute(ConvoEntryAgeReceivedRoute);
    ConvoEntryAgeReceived_PIC.BindRoutes(routes);

This is pretty straight forward. Simply BindRoute() so that the bot is aware it's an accepted route.

Here is the full example of simple conversation which greets and exchanges age information.

    PointInConversation ConvoEntryHello_PIC = new PointInConversation(1, "Hi;Hello", "Hey!");

    PointInConversation ConvoEntryAgeRequest_PIC = new PointInConversation(2, "how old", "I am 24 years old. How old are you?");

    PointInConversation ConvoEntryAgeReceived_PIC = new PointInConversation(3, "*", "Thanks for sharing!");


    // - - - - - Route1: Said Hi or Hello to the bot - - - - - \\
    ConversationRoute ConvoEntryHelloRoute = new ConversationRoute(ConvoEntryHello_PIC, ConversationRouteType.EXACT_MATCH);

    // - - - - - Route2: Requested to know bot's age - - - - - \\
    ConversationRoute ConvoEntryAgeRequestRoute = new ConversationRoute(ConvoEntryAgeRequest_PIC, ConversationRouteType.SEARCH_MATCH);

    // - - - - - Route3: Responded with age - - - - - \\
    ConversationRoute ConvoEntryAgeReceivedRoute = new ConversationRoute(ConvoEntryAgeReceived_PIC, ConversationRouteType.SEARCH_MATCH);

    // - - - - - Bind conversation routes - - - - - \\
    ConversationRoute[] routes = { ConvoEntryHelloRoute, ConvoEntryAgeRequestRoute };
    ConvoEntryHello_PIC.BindRoutes(routes);

    ConvoEntryAgeRequest_PIC.BindRoute(ConvoEntryAgeReceivedRoute);
            
    ConvoEntryAgeReceived_PIC.BindRoutes(routes);

    // - - - - - Add conversation points - - - - - \\
    ConversationPoints.Add(ConvoEntryHello_PIC);
    ConversationPoints.Add(ConvoEntryAgeRequest_PIC);
    ConversationPoints.Add(ConvoEntryAgeReceived_PIC);

More features coming soon! :)