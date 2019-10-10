# Frontend Routes
Our components are organized as follows:
* `Root`
  * `App`
    * `ServerIndex`
    * (main content here)

* These routes, defined in `App`, will render components in the main content area.

* `/`
  * `Home`
    * `DMIndex`
      * `DMItem`
    * `NoticeBoard`

* `DMIndex` is replaced with `ChannelIndex`
* `NoticeBoard` is replaced with `ChannelShow`

* `/dm/:serverId`
  * `ChannelShow`
    * `MessageIndex`
      * `MessageIndexItem`
      * `Message Form`
* `/:serverId`
  * `ServerShow`
    * `ChannelIndex`
      * `ChannelIndexItem`
* `/:serverId/:channelId`
  * `ChannelShow`
    * `MessageIndex`
      * `MessageShow`
        * `MemberIndexItem`
      * `CreateMessageForm`
  * `MemberIndex`
    * `MemberIndexItem`
* `/:serverId/:channelId/user/:userId`
  * `UserShow`
* `/:serverId/:channelId/message/:messageId/edit`
  * `EditMessageForm`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`