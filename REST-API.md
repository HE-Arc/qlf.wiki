# GET actions (retrieve resources)

## User

* [email, pseudo, PP] getInfo (userid)
* List<User> getFriendsList (userid)
* List<User> getFriendSearchResult (pattern)

## Game

* List<Game> getLiveGames (userid)
* List<Game> getHistoryGames (userid)
* Game getCurrentLiveGame (game, userid) ; or push from server ?

## Market

* List<Template> getInstalledTemplates (userid) ; or locally stored ? android ? web client ?
* List<Template> getUninstalledTemplates (userid, lastTemplateId)
* List<Template> getTemplateSearchResult (pattern)
* Template getTemplateDetailInfo (template)
* List<Template> getUpdatableTemplates (userid)

## Notification

* List<Notification> getNotifications (userid)

# POST actions (create resources)

## User

* Bool addFriend (userid, friend_id)

## Game

* GameCode createLiveGame (userid, template)
* Bool invitePlayer (player_id, game)

## Market

* Bool addInstalledTemplate (userid, template)

# Actions PUT (update resources)

## User

* Bool updatePseudo (pseudo)
* Bool updatePassword (password)
* Bool updatePP (PP)

## Game

* Bool updateGameCell (userid, grid_cell_index, value)
* Bool joinGame (userid, gameCode)

## Notification

* Bool notificationRead (userid, notification)

# Actions DELETE (delete resources)

## User

* Bool deleteFriend (userid, friend_id)
* Bool deleteAccount (userid)

## Game

* Bool deleteLiveGame (userid, game) ; only if game admin
* Bool deleteGameHistory (userid, game)
* Bool removePlayerFromLiveGame (userid, game, player_id) ; only if game admin

## Market

* Bool deleteInstalledTemplate (userid, template)

## Notification

* Bool deleteNotification (userid, notification)