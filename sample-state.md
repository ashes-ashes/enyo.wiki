```
{
  entities: {
    users: {
      1: {
        id: 1,
        username: 'ash',
        email: 'ashes-ashes@enyo.talk',
      },
      2: {
        id: 2,
        username: 'zee',
        email: 'smokebomb@gmail.com'
      },
    },
    servers: {
      0: {
        id: 0,
        name: null,
        owner_id: 1
      },
      1: {
        id: 1,
        name: 'enyo dev server',
        owner_id: 1
      },
    channels: {
      1: {
        id: 1,
        name: 'q-and-a'
        server_id: 1,
        description: 'ask questions about enyo'
      };
      2: {
        id: 2,
        name: '',
        server_id: 0,
        description: ''
      };
    messages: {};
  },
  ui: {
    
  };
  session: { currentUserId: 5 };
  errors: {
    channelForm: ["Channel name cannot be blank"]
  };

}
```