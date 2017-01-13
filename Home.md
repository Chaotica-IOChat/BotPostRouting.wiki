# Welcome to the BotPostRouting wiki!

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
