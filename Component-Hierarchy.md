# React Component Hierarchy

## Functional Component Hierarchy
* `Root`
  * `App`
    * `Main`

## Messages
* `MessageIndexContainer` + `MessageIndex`
  * Route: `/channels/:serverId/:channelId`
  * State: `messages`, `channels`, `users`
  * Components:
    * `MessageIndexItem`
      * State: `messages[:id]`, `channels[:id]`, `users[:id]`, `ui`
* `DirectMessageIndexContainer` + `MessageIndex`
  * Route: `/channels/@me`
  * State: `direct_messages`, `messages`, `users`
  * Components:
    * `MessageIndexItem`
      * State: `messages[:id]`, `direct_messages[:id]`, `ui`

## Servers
* `ServerIndexContainer` + `ServerIndex`
  * Route: `/channels/:serverId`
  * State: `servers`, `users`
  * Components:
    * `ServerIndexItem`
      * State: `servers[:id]`, `users[:id]`
* `ChannelIndexContainer` + `ChannelIndex`
  * Route: `/channels/:serverid/:channelId`
  * State: `channels`
    * Components:
      * `ChannelIndexItem`
        * State: `channels[:id]`, `servers[:id]`

## Session
* `SessionFormContainer` + `SessionForm`
  * Route: `/login` and `register`
  * State: `errors.login`