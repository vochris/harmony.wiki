## Frontend Routes

The components and routes are organized as follows:

* `Root`
  * `App`
    * **Main Component Goes Here**

The following routes, defined in `App`, will render components in the main component:

* `/`
  * `Splash`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/servers/@me`
  * Home
    * PrivateServerIndex
      * PrivateServerIndexItem
* `/servers/:serverId/:channelId`
  * Home
    * ServerIndex
      * ServerIndexItem
    * ServerShow
      * ChannelIndex
        * ChannelIndexItem
    * EditUser
    * MainContent
      * MessageIndex
        * MessageIndexItem
      * UserIndex
        * UserIndexItem
* `/servers/@me/:serverId`
  * Home
    * PrivateServerIndex
      * PrivateServerIndexItem
    * MainContent
      * MessageIndex
        * MessageIndexItem
