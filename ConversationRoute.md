# ConversationRoute

The router performs core internal and external logic. The router also handles parsing of HTTP_POST message.

    public int ID = 0;
    public async void Route(String _GET, ConversationRouteType routeType, bool wildcard_allowed = true, Func<Task<bool>> func = null)
    public ConversationRouteType OverrideConversationRouteType // Override the search type
    public PointInConversation PIC; // Parent Point in Conversation

### Example usage of Router.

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