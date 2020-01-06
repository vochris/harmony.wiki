## Frontend Routes

The components and routes are organized as follows:

* `Root`
  * `App`
    * `/servers`
      * `ServerIndex` (sidebar #1)
    * `servers/@me`
      * `DirectMessageIndex` (sidebar #2)
    * `servers/:serverId`
      * `ServerIndexItem` and `ChannelIndex` (sidebar #2)
    * **Main Component Goes Here**
    * Footer

The following routes, defined in `App`, will render components between the two `sidebars` and `Footer`.

* `/`
  * `HomePage`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `servers/@me/:dmId`
  * `DirectMessageIndexItem`
* `servers/:serverId/new` (tentative)
  * `ServerForm`
* `servers/:serverId/edit` (tentative)
  * `ServerForm`
* `/servers/:serverId/:channelId`
  * `ChannelIndexItem`
* `servers/:serverId/:channelId/new` (tentative)
  * `ChannelForm`
* `servers/:serverId/:channelId/edit` (tentative)
  * `ChannelForm`
* `users/:userId`
  * `ProfileComponent`
  * `ServerIndex`
    * `ServerIndexItem`


**Note:** Sidebar #2 will render differently depending on the path.

**Note:** Create and update actions and paths are tentative. This is because Discord handles them without changing frontend paths, and instead using modals.
