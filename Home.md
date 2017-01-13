# Welcome to the BotPostRouting wiki!
---

Class | Description
------------ | -------------
[FauxConversationController](https://github.com/Chaotica-IOChat/BotPostRouting/wiki/FauxConversationController) | A controller which handles routing and contains all conversation points along with their routes.
[PointInConversation](https://github.com/Chaotica-IOChat/BotPostRouting/wiki/PointInConversation) | A class which keeps track of the current point in the conversation.
[ConversationRoute](#) | An HTTP_POST router. ie: "/home"

## FauxConversationController

The controller. Holds all possible `points in conversation`.

## PointInConversation

With the basic AI, the bot can keep track of the `point in conversation` allowing the bot to respond accordingly.

## ConversationRoute

The router performs core internal and external logic. The router also handles parsing of HTTP_POST message.


    public async void Route(String _GET, ConversationRouteType routeType, bool wildcard_allowed = true, Func<Task<bool>> func = null)

    route.Route("/home", ConversationRouteType.EXACT_MATCH, true, async () =>
    {
        //Routed = true
        isRouted = true;

        //Set point in conversation = route PointInConversation
        currentConvoPoint = route.PIC;

        //Post route response
        await context.PostAsync($"{userName}, {route.PIC.ResponseText}");

        return true;
    });
