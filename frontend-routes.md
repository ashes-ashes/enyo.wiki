# Frontend Routes
***

Main Components – 
* `Root`
  * `App`
   * (main)

Routes - 
* `/`
  * `Splash`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/servers`
  * `ServerNav`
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