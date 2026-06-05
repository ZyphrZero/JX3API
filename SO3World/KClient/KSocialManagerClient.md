English | [中文](./KSocialManagerClient.zh-CN.md)

# KSocialManagerClient

Social manager client for fellowship, foe, blacklist, name card, and online-state operations.

Notes:

- Obtained via `GetSocialManagerClient()`
- In the current client, fellowship-related methods are exposed on `KSocialManagerClient`, not `KPlayer`
- Runtime verified on 2026-06-05: `_G.GetSocialManagerClient` is a `function`, `_G.KSocialManagerClient` is a `table`, and `GetSocialManagerClient()` returns `userdata`
- All 40 method names on this page were verified as `function` through the `GetSocialManagerClient()` userdata index
- Actually invoked read-only methods: `GetFellowshipGroupInfo()` and `GetFellowshipInfoList()`, both returned `table`
- Other parameter and return signatures are organized from historical docs, method names, and runtime ownership; they have not all been executed individually

## Methods

### Fellowship And Groups

[`AddFellowship`](#KSocialManagerClient_AddFellowship)
[`DelFellowship`](#KSocialManagerClient_DelFellowship)
[`AddFellowshipGroup`](#KSocialManagerClient_AddFellowshipGroup)
[`DelFellowshipGroup`](#KSocialManagerClient_DelFellowshipGroup)
[`RenameFellowshipGroup`](#KSocialManagerClient_RenameFellowshipGroup)
[`SetFellowshipGroup`](#KSocialManagerClient_SetFellowshipGroup)
[`SetFellowshipRemark`](#KSocialManagerClient_SetFellowshipRemark)
[`GetFellowshipGroupName`](#KSocialManagerClient_GetFellowshipGroupName)
[`GetFellowshipGroupInfo`](#KSocialManagerClient_GetFellowshipGroupInfo)
[`GetFellowshipInfoList`](#KSocialManagerClient_GetFellowshipInfoList)
[`GetFellowshipInfo`](#KSocialManagerClient_GetFellowshipInfo)
[`IsFriend`](#KSocialManagerClient_IsFriend)
[`IsFellowshipExist`](#KSocialManagerClient_IsFellowshipExist)
[`AddFriendByName`](#KSocialManagerClient_AddFriendByName)

### Foe, Blacklist, And Social Info

[`CanAddFoe`](#KSocialManagerClient_CanAddFoe)
[`DelFoe`](#KSocialManagerClient_DelFoe)
[`GetFoeInfo`](#KSocialManagerClient_GetFoeInfo)
[`GetFeudInfo`](#KSocialManagerClient_GetFeudInfo)
[`GetBlackListInfo`](#KSocialManagerClient_GetBlackListInfo)
[`IsFeud`](#KSocialManagerClient_IsFeud)
[`IsFoe`](#KSocialManagerClient_IsFoe)
[`AddBlackList`](#KSocialManagerClient_AddBlackList)
[`DelBlackList`](#KSocialManagerClient_DelBlackList)
[`AddRemoteBlack`](#KSocialManagerClient_AddRemoteBlack)
[`GetSocialInfo`](#KSocialManagerClient_GetSocialInfo)
[`ApplySocialInfo`](#KSocialManagerClient_ApplySocialInfo)

### Name Card And Role Info

[`ApplyFellowshipCard`](#KSocialManagerClient_ApplyFellowshipCard)
[`GetFellowshipCardInfo`](#KSocialManagerClient_GetFellowshipCardInfo)
[`SetNameCardSkinList`](#KSocialManagerClient_SetNameCardSkinList)
[`GetNameCardRequest`](#KSocialManagerClient_GetNameCardRequest)
[`GetNameCard`](#KSocialManagerClient_GetNameCard)
[`GetNameCardList`](#KSocialManagerClient_GetNameCardList)
[`SetSignature`](#KSocialManagerClient_SetSignature)
[`SetSkin`](#KSocialManagerClient_SetSkin)
[`ApplyRoleEntryInfo`](#KSocialManagerClient_ApplyRoleEntryInfo)
[`GetRoleEntryInfo`](#KSocialManagerClient_GetRoleEntryInfo)
[`ApplyRoleMapID`](#KSocialManagerClient_ApplyRoleMapID)
[`GetFellowshipMapID`](#KSocialManagerClient_GetFellowshipMapID)
[`ApplyRoleOnlineFlag`](#KSocialManagerClient_ApplyRoleOnlineFlag)
[`IsRoleOnline`](#KSocialManagerClient_IsRoleOnline)

---

* <h4 id="KSocialManagerClient_AddFellowship">AddFellowship</h4>

Adds a fellowship friend.

 > (`void`) KSocialManagerClient:AddFellowship(`string` szPlayerName)

* <h4 id="KSocialManagerClient_DelFellowship">DelFellowship</h4>

Deletes a fellowship friend.

 > (`void`) KSocialManagerClient:DelFellowship(`number` dwPlayerID)

* <h4 id="KSocialManagerClient_AddFellowshipGroup">AddFellowshipGroup</h4>

Adds a fellowship group.

 > (`void`) KSocialManagerClient:AddFellowshipGroup(`string` szGroupName)

* <h4 id="KSocialManagerClient_DelFellowshipGroup">DelFellowshipGroup</h4>

Deletes a fellowship group.

 > (`void`) KSocialManagerClient:DelFellowshipGroup(`number` dwGroupID)

* <h4 id="KSocialManagerClient_RenameFellowshipGroup">RenameFellowshipGroup</h4>

Renames a fellowship group.

 > (`void`) KSocialManagerClient:RenameFellowshipGroup(`number` dwGroupID, `string` szGroupName)

* <h4 id="KSocialManagerClient_SetFellowshipGroup">SetFellowshipGroup</h4>

Moves a fellowship friend to a group.

 > (`void`) KSocialManagerClient:SetFellowshipGroup(`number` dwPlayerID, `number` dwOldGroupID, `number` dwNewGroupID)

* <h4 id="KSocialManagerClient_SetFellowshipRemark">SetFellowshipRemark</h4>

Sets fellowship remark.

 > (`void`) KSocialManagerClient:SetFellowshipRemark(`number` dwPlayerID, `string` szRemark)

* <h4 id="KSocialManagerClient_GetFellowshipGroupName">GetFellowshipGroupName</h4>

Gets fellowship group name.

 > (`string` szGroupName) KSocialManagerClient:GetFellowshipGroupName(`number` dwGroupID)

* <h4 id="KSocialManagerClient_GetFellowshipGroupInfo">GetFellowshipGroupInfo</h4>

Gets fellowship group information.

 > (`table` tGroupInfo) KSocialManagerClient:GetFellowshipGroupInfo()

* <h4 id="KSocialManagerClient_GetFellowshipInfoList">GetFellowshipInfoList</h4>

Gets fellowship information list.

 > (`table` tFellowshipList) KSocialManagerClient:GetFellowshipInfoList()

* <h4 id="KSocialManagerClient_GetFellowshipInfo">GetFellowshipInfo</h4>

Gets specified fellowship information.

 > (`table` tFellowship) KSocialManagerClient:GetFellowshipInfo(`number` dwPlayerID)

* <h4 id="KSocialManagerClient_IsFriend">IsFriend</h4>

Checks if a player is a friend.

 > (`boolean` bFriend) KSocialManagerClient:IsFriend(`number` dwPlayerID)

* <h4 id="KSocialManagerClient_IsFellowshipExist">IsFellowshipExist</h4>

Checks if a fellowship relationship exists.

 > (`boolean` bExist) KSocialManagerClient:IsFellowshipExist(`number` dwPlayerID)

* <h4 id="KSocialManagerClient_AddFriendByName">AddFriendByName</h4>

Adds a friend by role name.

 > (`void`) KSocialManagerClient:AddFriendByName(`string` szPlayerName)

* <h4 id="KSocialManagerClient_CanAddFoe">CanAddFoe</h4>

Checks if a player can be added as foe.

 > (`boolean` bCanAdd) KSocialManagerClient:CanAddFoe(`number` dwPlayerID)

* <h4 id="KSocialManagerClient_DelFoe">DelFoe</h4>

Deletes a foe.

 > (`void`) KSocialManagerClient:DelFoe(`number` dwPlayerID)

* <h4 id="KSocialManagerClient_GetFoeInfo">GetFoeInfo</h4>

Gets foe information.

 > (`table` tFoeInfo) KSocialManagerClient:GetFoeInfo(`number` dwPlayerID)

* <h4 id="KSocialManagerClient_GetFeudInfo">GetFeudInfo</h4>

Gets feud information.

 > (`table` tFeudInfo) KSocialManagerClient:GetFeudInfo(`number` dwPlayerID)

* <h4 id="KSocialManagerClient_GetBlackListInfo">GetBlackListInfo</h4>

Gets blacklist information.

 > (`table` tBlackListInfo) KSocialManagerClient:GetBlackListInfo()

* <h4 id="KSocialManagerClient_IsFeud">IsFeud</h4>

Checks if a player is in feud relation.

 > (`boolean` bFeud) KSocialManagerClient:IsFeud(`number` dwPlayerID)

* <h4 id="KSocialManagerClient_IsFoe">IsFoe</h4>

Checks if a player is a foe.

 > (`boolean` bFoe) KSocialManagerClient:IsFoe(`number` dwPlayerID)

* <h4 id="KSocialManagerClient_AddBlackList">AddBlackList</h4>

Adds a player to blacklist.

 > (`void`) KSocialManagerClient:AddBlackList(`string` szPlayerName)

* <h4 id="KSocialManagerClient_DelBlackList">DelBlackList</h4>

Deletes a player from blacklist.

 > (`void`) KSocialManagerClient:DelBlackList(`number` dwPlayerID)

* <h4 id="KSocialManagerClient_AddRemoteBlack">AddRemoteBlack</h4>

Adds a remote blacklist entry.

 > (`void`) KSocialManagerClient:AddRemoteBlack(`number` dwPlayerID)

* <h4 id="KSocialManagerClient_GetSocialInfo">GetSocialInfo</h4>

Gets social information.

 > (`table` tSocialInfo) KSocialManagerClient:GetSocialInfo(`number` dwPlayerID)

* <h4 id="KSocialManagerClient_ApplySocialInfo">ApplySocialInfo</h4>

Requests social information.

 > (`void`) KSocialManagerClient:ApplySocialInfo(`number` dwPlayerID)

* <h4 id="KSocialManagerClient_ApplyFellowshipCard">ApplyFellowshipCard</h4>

Requests fellowship card information.

 > (`void`) KSocialManagerClient:ApplyFellowshipCard(`number` dwPlayerID)

* <h4 id="KSocialManagerClient_GetFellowshipCardInfo">GetFellowshipCardInfo</h4>

Gets fellowship card information.

 > (`table` tCardInfo) KSocialManagerClient:GetFellowshipCardInfo(`number` dwPlayerID)

* <h4 id="KSocialManagerClient_SetNameCardSkinList">SetNameCardSkinList</h4>

Sets name-card skin list.

 > (`void`) KSocialManagerClient:SetNameCardSkinList(`table` tSkinList)

* <h4 id="KSocialManagerClient_GetNameCardRequest">GetNameCardRequest</h4>

Gets name-card request information.

 > (`table` tRequest) KSocialManagerClient:GetNameCardRequest()

* <h4 id="KSocialManagerClient_GetNameCard">GetNameCard</h4>

Gets specified name-card information.

 > (`table` tNameCard) KSocialManagerClient:GetNameCard(`number` dwPlayerID)

* <h4 id="KSocialManagerClient_GetNameCardList">GetNameCardList</h4>

Gets name-card list.

 > (`table` tNameCardList) KSocialManagerClient:GetNameCardList()

* <h4 id="KSocialManagerClient_SetSignature">SetSignature</h4>

Sets personal signature.

 > (`void`) KSocialManagerClient:SetSignature(`string` szSignature)

* <h4 id="KSocialManagerClient_SetSkin">SetSkin</h4>

Sets social name-card skin.

 > (`void`) KSocialManagerClient:SetSkin(`number` dwSkinID)

* <h4 id="KSocialManagerClient_ApplyRoleEntryInfo">ApplyRoleEntryInfo</h4>

Requests role entry information.

 > (`void`) KSocialManagerClient:ApplyRoleEntryInfo(`number` dwPlayerID)

* <h4 id="KSocialManagerClient_GetRoleEntryInfo">GetRoleEntryInfo</h4>

Gets role entry information.

 > (`table` tRoleEntryInfo) KSocialManagerClient:GetRoleEntryInfo(`number` dwPlayerID)

* <h4 id="KSocialManagerClient_ApplyRoleMapID">ApplyRoleMapID</h4>

Requests fellowship role map ID.

 > (`void`) KSocialManagerClient:ApplyRoleMapID(`number` dwPlayerID)

* <h4 id="KSocialManagerClient_GetFellowshipMapID">GetFellowshipMapID</h4>

Gets fellowship role map ID.

 > (`number` dwMapID) KSocialManagerClient:GetFellowshipMapID(`number` dwPlayerID)

* <h4 id="KSocialManagerClient_ApplyRoleOnlineFlag">ApplyRoleOnlineFlag</h4>

Requests role online state.

 > (`void`) KSocialManagerClient:ApplyRoleOnlineFlag(`number` dwPlayerID)

* <h4 id="KSocialManagerClient_IsRoleOnline">IsRoleOnline</h4>

Checks whether a role is online.

 > (`boolean` bOnline) KSocialManagerClient:IsRoleOnline(`number` dwPlayerID)
