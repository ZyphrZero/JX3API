[English](./KSocialManagerClient.md) | 中文

# KSocialManagerClient（社交管理客户端）

社交管理客户端，用于好友、仇人、黑名单、名片和在线状态相关操作。

说明：

- 通过 `GetSocialManagerClient()` 获取
- 当前客户端中，好友相关方法挂在 `KSocialManagerClient`，不是 `KPlayer`
- 2026-06-05 运行时已验证：`_G.GetSocialManagerClient` 为 `function`，`_G.KSocialManagerClient` 为 `table`，`GetSocialManagerClient()` 返回 `userdata`
- 本页 40 个方法名均已验证会从 `GetSocialManagerClient()` 返回对象索引为 `function`
- 已实际调用的只读方法：`GetFellowshipGroupInfo()`、`GetFellowshipInfoList()`，均成功返回 `table`
- 其它方法的参数和返回值签名按历史文档、函数名和运行时归属整理，尚未逐个执行验证

## 方法

### 好友与分组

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

### 仇人、黑名单与社交信息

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

### 名片与角色信息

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

添加好友。

 > (`void`) KSocialManagerClient:AddFellowship(`string` szPlayerName)

* <h4 id="KSocialManagerClient_DelFellowship">DelFellowship</h4>

删除好友。

 > (`void`) KSocialManagerClient:DelFellowship(`number` dwPlayerID)

* <h4 id="KSocialManagerClient_AddFellowshipGroup">AddFellowshipGroup</h4>

添加好友分组。

 > (`void`) KSocialManagerClient:AddFellowshipGroup(`string` szGroupName)

* <h4 id="KSocialManagerClient_DelFellowshipGroup">DelFellowshipGroup</h4>

删除好友分组。

 > (`void`) KSocialManagerClient:DelFellowshipGroup(`number` dwGroupID)

* <h4 id="KSocialManagerClient_RenameFellowshipGroup">RenameFellowshipGroup</h4>

重命名好友分组。

 > (`void`) KSocialManagerClient:RenameFellowshipGroup(`number` dwGroupID, `string` szGroupName)

* <h4 id="KSocialManagerClient_SetFellowshipGroup">SetFellowshipGroup</h4>

移动好友到指定分组。

 > (`void`) KSocialManagerClient:SetFellowshipGroup(`number` dwPlayerID, `number` dwOldGroupID, `number` dwNewGroupID)

* <h4 id="KSocialManagerClient_SetFellowshipRemark">SetFellowshipRemark</h4>

设置好友备注。

 > (`void`) KSocialManagerClient:SetFellowshipRemark(`number` dwPlayerID, `string` szRemark)

* <h4 id="KSocialManagerClient_GetFellowshipGroupName">GetFellowshipGroupName</h4>

获取好友分组名称。

 > (`string` szGroupName) KSocialManagerClient:GetFellowshipGroupName(`number` dwGroupID)

* <h4 id="KSocialManagerClient_GetFellowshipGroupInfo">GetFellowshipGroupInfo</h4>

获取好友分组信息。

 > (`table` tGroupInfo) KSocialManagerClient:GetFellowshipGroupInfo()

* <h4 id="KSocialManagerClient_GetFellowshipInfoList">GetFellowshipInfoList</h4>

获取好友信息列表。

 > (`table` tFellowshipList) KSocialManagerClient:GetFellowshipInfoList()

* <h4 id="KSocialManagerClient_GetFellowshipInfo">GetFellowshipInfo</h4>

获取指定好友信息。

 > (`table` tFellowship) KSocialManagerClient:GetFellowshipInfo(`number` dwPlayerID)

* <h4 id="KSocialManagerClient_IsFriend">IsFriend</h4>

检查指定玩家是否为好友。

 > (`boolean` bFriend) KSocialManagerClient:IsFriend(`number` dwPlayerID)

* <h4 id="KSocialManagerClient_IsFellowshipExist">IsFellowshipExist</h4>

检查指定好友关系是否存在。

 > (`boolean` bExist) KSocialManagerClient:IsFellowshipExist(`number` dwPlayerID)

* <h4 id="KSocialManagerClient_AddFriendByName">AddFriendByName</h4>

按角色名添加好友。

 > (`void`) KSocialManagerClient:AddFriendByName(`string` szPlayerName)

* <h4 id="KSocialManagerClient_CanAddFoe">CanAddFoe</h4>

检查是否可以添加为仇人。

 > (`boolean` bCanAdd) KSocialManagerClient:CanAddFoe(`number` dwPlayerID)

* <h4 id="KSocialManagerClient_DelFoe">DelFoe</h4>

删除仇人。

 > (`void`) KSocialManagerClient:DelFoe(`number` dwPlayerID)

* <h4 id="KSocialManagerClient_GetFoeInfo">GetFoeInfo</h4>

获取仇人信息。

 > (`table` tFoeInfo) KSocialManagerClient:GetFoeInfo(`number` dwPlayerID)

* <h4 id="KSocialManagerClient_GetFeudInfo">GetFeudInfo</h4>

获取敌对关系信息。

 > (`table` tFeudInfo) KSocialManagerClient:GetFeudInfo(`number` dwPlayerID)

* <h4 id="KSocialManagerClient_GetBlackListInfo">GetBlackListInfo</h4>

获取黑名单信息。

 > (`table` tBlackListInfo) KSocialManagerClient:GetBlackListInfo()

* <h4 id="KSocialManagerClient_IsFeud">IsFeud</h4>

检查指定玩家是否为敌对关系。

 > (`boolean` bFeud) KSocialManagerClient:IsFeud(`number` dwPlayerID)

* <h4 id="KSocialManagerClient_IsFoe">IsFoe</h4>

检查指定玩家是否为仇人。

 > (`boolean` bFoe) KSocialManagerClient:IsFoe(`number` dwPlayerID)

* <h4 id="KSocialManagerClient_AddBlackList">AddBlackList</h4>

添加黑名单。

 > (`void`) KSocialManagerClient:AddBlackList(`string` szPlayerName)

* <h4 id="KSocialManagerClient_DelBlackList">DelBlackList</h4>

从黑名单删除。

 > (`void`) KSocialManagerClient:DelBlackList(`number` dwPlayerID)

* <h4 id="KSocialManagerClient_AddRemoteBlack">AddRemoteBlack</h4>

添加跨服黑名单。

 > (`void`) KSocialManagerClient:AddRemoteBlack(`number` dwPlayerID)

* <h4 id="KSocialManagerClient_GetSocialInfo">GetSocialInfo</h4>

获取社交信息。

 > (`table` tSocialInfo) KSocialManagerClient:GetSocialInfo(`number` dwPlayerID)

* <h4 id="KSocialManagerClient_ApplySocialInfo">ApplySocialInfo</h4>

请求社交信息。

 > (`void`) KSocialManagerClient:ApplySocialInfo(`number` dwPlayerID)

* <h4 id="KSocialManagerClient_ApplyFellowshipCard">ApplyFellowshipCard</h4>

请求好友名片信息。

 > (`void`) KSocialManagerClient:ApplyFellowshipCard(`number` dwPlayerID)

* <h4 id="KSocialManagerClient_GetFellowshipCardInfo">GetFellowshipCardInfo</h4>

获取好友名片信息。

 > (`table` tCardInfo) KSocialManagerClient:GetFellowshipCardInfo(`number` dwPlayerID)

* <h4 id="KSocialManagerClient_SetNameCardSkinList">SetNameCardSkinList</h4>

设置名片皮肤列表。

 > (`void`) KSocialManagerClient:SetNameCardSkinList(`table` tSkinList)

* <h4 id="KSocialManagerClient_GetNameCardRequest">GetNameCardRequest</h4>

获取名片请求信息。

 > (`table` tRequest) KSocialManagerClient:GetNameCardRequest()

* <h4 id="KSocialManagerClient_GetNameCard">GetNameCard</h4>

获取指定名片信息。

 > (`table` tNameCard) KSocialManagerClient:GetNameCard(`number` dwPlayerID)

* <h4 id="KSocialManagerClient_GetNameCardList">GetNameCardList</h4>

获取名片列表。

 > (`table` tNameCardList) KSocialManagerClient:GetNameCardList()

* <h4 id="KSocialManagerClient_SetSignature">SetSignature</h4>

设置个性签名。

 > (`void`) KSocialManagerClient:SetSignature(`string` szSignature)

* <h4 id="KSocialManagerClient_SetSkin">SetSkin</h4>

设置社交名片皮肤。

 > (`void`) KSocialManagerClient:SetSkin(`number` dwSkinID)

* <h4 id="KSocialManagerClient_ApplyRoleEntryInfo">ApplyRoleEntryInfo</h4>

请求角色条目信息。

 > (`void`) KSocialManagerClient:ApplyRoleEntryInfo(`number` dwPlayerID)

* <h4 id="KSocialManagerClient_GetRoleEntryInfo">GetRoleEntryInfo</h4>

获取角色条目信息。

 > (`table` tRoleEntryInfo) KSocialManagerClient:GetRoleEntryInfo(`number` dwPlayerID)

* <h4 id="KSocialManagerClient_ApplyRoleMapID">ApplyRoleMapID</h4>

请求好友地图 ID。

 > (`void`) KSocialManagerClient:ApplyRoleMapID(`number` dwPlayerID)

* <h4 id="KSocialManagerClient_GetFellowshipMapID">GetFellowshipMapID</h4>

获取好友地图 ID。

 > (`number` dwMapID) KSocialManagerClient:GetFellowshipMapID(`number` dwPlayerID)

* <h4 id="KSocialManagerClient_ApplyRoleOnlineFlag">ApplyRoleOnlineFlag</h4>

请求角色在线状态。

 > (`void`) KSocialManagerClient:ApplyRoleOnlineFlag(`number` dwPlayerID)

* <h4 id="KSocialManagerClient_IsRoleOnline">IsRoleOnline</h4>

检查角色是否在线。

 > (`boolean` bOnline) KSocialManagerClient:IsRoleOnline(`number` dwPlayerID)
