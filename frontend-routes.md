# Frontend Routes
***

Main Components (Chat) – 
* `Root`
  * `App`
    * `ServerNav`
    * (main)

Routes - 
* `/servers`
  * `ServerDisplay`
  * `TopBar`
* `/servers/new`
  * `ServerForm`
* `/servers/edit`
  * `ServerSettingsForm`
* `/servers/@me`
  * `FriendsList`
    * `FriendsListItem`
  * `PMChannelNav`
    * `PMChannelsList`
      * `PMChannelsListItem`
    * `UserDisplayBar`
  * `/servers/@me/channels/:channelId`
    * `ChatDisplay`
      * `MessagesIndex`
        * `MessagesIndexItem`
      * `MessageForm`
* `/servers/:serverId/channels/:channelId`
  * `ChannelNav`
    * `ServerDropdown`
    * `ChannelsList`
      * `ChannelsListItem`
    * `ChatDisplay`
      * `MessagesIndex`
        * `MessagesIndexItem`
          * `MessageActionsDropdown`
          * `MessagesEditForm`
      * `MessageForm`
    * `MembersList`
      * `MembersListItem`
        * `UserInfoDropdown`
* `/settings/` (custom route)
  * `UserSettingsForm`