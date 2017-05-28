# Robloxer

##### Table of Contents 


* [Example](#example)
* [Get Requests](#get-Request)  	
	* [Sets](#sets)
	* [Images](#images)
	* [Clans](#clans)
	* [Groups](#groups)
	* [Users](#users)
	* [Assets](#assets)
	* [Miscellaneous](#misc) 
* [Post Requests](#post-request)


<a name="example"></a>
## Example
```
const rblxApi = require('roblox_api');

rblxApi.getUsersSet(17368046, (data) => {
	console.log(data)
})
```

# Get Requests

<a name="sets"></a>
## Sets

### getUsersSet
Paramaters: <br />
userId ~ int<br />
callback ~ function

Description: Gets a User's sets. Responds with JSON

### getUsersSubbedSets

Paramaters: <br />
userId ~ int<br />
callback ~ function

Description: Gets a User's subscribed sets. Responds with JSON

<a name="images"></a>
## Images

### getHeadshot
Paramaters: <br />
userId ~ int<br />
callback ~ function

Description: Gets a user's image of their head. Responses with JSON that includes link to photo

### getPlaceThumbnail
Paramaters: <br />
placeId ~ int<br />
callback ~ function

Description: Gets a place's thumbnail. Dimensions is 180x180. Responses with JSON that includes link to photo

### getItemThumbnail
Paramaters: <br />
assetId ~ int<br />
callback ~ function

Description: Gets a item's thumbnail. Responses with JSON that includes link to photo

### getAvatarThumbnail
Paramaters: <br />
userId ~ int<br />
callback ~ function

Description: Gets a avatars's thumbnail. Responses with JSON that includes link to photo

### getGroupThumbnail
Paramaters: <br />
groupId ~ int<br />
callback ~ function

Description: Gets a groups's thumbnail. Responses with JSON that includes link to photo

<a name="clans"></a>
## Clans

### getClanDataFromUser
Paramaters: <br />
userId ~ int<br />
callback ~ function

Description: Gets a user's clan details. Responses with JSON

### getClanDataById
Paramaters: <br />
clanId ~ int<br />
callback ~ function

Description: Gets clan details by clanId. Responses with JSON

<a name="groups"></a>
## Groups

### checkIfUserInGroup
Paramaters: <br />
userId ~ int<br />
groupId ~ int<br />
callback ~ function

Description: Checks if a user is in a group. Responds with a boolean(XML).

### getGroupData
Paramaters: <br />
groupId ~ int<br />
callback ~ function

Description: Gets group data. Data such as who the owner is, roles, etc. Responds with JSON

### getPrimary
Paramaters: <br />
username (Not userId) ~ string<br />
callback ~ function

Description: Gets a user's primary group. Responds with JSON

### getGroupAllies
Paramaters: <br />
groupId ~ int<br />
callback ~ function

Description: Gets a group's allies. Responds with JSON

### getGroupEnemies
Paramaters: <br />
groupId ~ int<br />
callback ~ function

Description: Gets a group's enemies. Responds with JSON

<a name="users"></a>
## Users

### canManageItem
Paramaters: <br />
userId ~ int<br />
assetId ~ int<br />
callback ~ function

Description: Checks if a user can manage  a asset. Responds with JSON

### getUserRankName
Paramaters: <br />
userId ~ int<br />
groupId ~ int<br />
callback ~ function

Description: Gets a user's rank name in a group. Responds with XML

### checkTwoFriends
Paramaters: <br />
userId ~ int<br />
userId ~ int<br />
callback ~ function

Description: Checks if two users are friends. Responds with XML

### getUsersFriends
Paramaters: <br />
userId ~ int<br />
callback ~ function

Description: Gets a user's friends. Responds with JSON

### getFriendshipCount
Paramaters: <br />
userId ~ int<br />
callback ~ function

Description: Gets a user's friends count. Responds with JSON

### checkUserFollowing
Paramaters: <br />
userId ~ int<br />
userId ~ int<br />
callback ~ function

Description: Checks if a user is Following a user`. Responds with JSON

### getUsersFollowers
Paramaters: <br />
userId ~ int<br />
callback ~ function

Description: Gets a user's followers. Responds with JSON

### getUsersFollowers
Paramaters: <br />
userId ~ int<br />
callback ~ function

Description: Gets a user's followers. Responds with JSON

### getUsersFollowing
Paramaters: <br />
userId ~ int<br />
callback ~ function

Description: Gets the followers a user follows. Responds with JSON

### idToUser
Paramaters: <br />
userId ~ int<br />
callback ~ function

Description: Gets the Username associated with a ID. Responds with JSON

### userToId
Paramaters: <br />
username ~ string<br />
callback ~ function

Description: Gets the id associated with a Username. Responds with JSON

### gamesCreated
Paramaters: <br />
userId ~ int<br />
callback ~ function

Description: Gets the games created by a user. Responds with JSON

### checkUserTaken
Paramaters: <br />
username ~ string<br />
callback ~ function

Description: Checks if a username is taken. Responds with JSON


<a name="assets"></a>
## Assets

### getPartsOfPackage
Paramaters: <br />
packageId ~ int<br />
callback ~ function

Description: Get Parts of a Package. Responds with an Array

### checkUserHasItem
Paramaters: <br />
userId ~ int<br />
assetId ~ int<br />
callback ~ function

Description: Checks if a user has an item. Responds with a boolean(XML)

### AssetInfo
Paramaters: <br />
assetId ~ int<br />
callback ~ function

Description: Gets infomation on a asset. Responds with JSON

<a name="misc"></a>
## Miscellaneous

### getDeviceInfo
Paramaters: <br />
callback ~ function

Description: Gets device info. Responds with JSON

<a name="post-request"></a>
# Post Requests

### login
Paramaters: <br />
user ~ string <br />
pass ~ string 

Description: This logs you in

### unfollow
Paramaters: <br />
userId ~ int <br />

Requirements: User is logged in. <br />
Description: Unfollows a user

### follow
Paramaters: <br />
userId ~ int <br />

Requirements: User is logged in. <br />
Description: Follows a user

### friend
Paramaters: <br />
userId ~ int <br />

Requirements: User is logged in. <br />
Description: Friends a user

### unfriend
Paramaters: <br />
userId ~ int <br />

Requirements: User is logged in. <br />
Description: Unfriends a user

### acceptfriend
Paramaters: <br />
userId(Requester's ID) ~ int <br />

Requirements: User is logged in. <br />
Description: Accepts a friend request

### declinefriend
Paramaters: <br />
userId(Requester's ID) ~ int <br />

Requirements: User is logged in. <br />
Description: Declines a friend request






+++++++++++++++++++++++++++

TANKS4READING



