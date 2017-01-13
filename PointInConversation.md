# PointInConversation

With the basic AI, the bot can keep track of the point in conversation allowing the bot to respond accordingly.

    public int ID = 0; // Route ID
    public String TargetText; // Parameter, ie: '/home'
    public String ResponseText; // Text to respond with
        
    public ObservableCollection<ConversationRoute> Routes; // Routes
    public PointInConversation BadRouteConvoPoint; // BadRoute

    internal void BindRoute(ConversationRoute route) // Bind Route
    internal void BindRoutes(ConversationRoute[] route) // Bind Multiple Route
    internal void UnbindRoute(ConversationRoute route) // Unbind Route