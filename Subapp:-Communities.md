Communities implementation, similar to as described in the [2017 roadmap for Steem](https://steem.com/2017roadmap.pdf).

Every community has an id (name) which consists of 3-20 characters which are lowercase letters, numbers, . or -. Each of these communities has a metadata which includes details such as a profile image and description, which is stored as plaintext (interpreted as json by the interfaces). These communities have a set of members, each of which has a role of one of `owner`, `admin`, `mod` (moderator), `author`, or `blocked`. These each have the following abilities shown in the chart below with some exceptions:

![](https://i.ibb.co/YkS0Fz2/image.png)

The exceptions are:
* Any user can remove themselves from a role that they occupy (with exception to `blocked` of course). 
* Moderators cannot add the user @eo to authorship. Only admins can.

When the (nonexistent) user @eo (stands for everyone) is granted the role of `author`, the community is public and anyone can post in it unless they have the role `blocked`.

Side note: Currently all Stratos operations are prefixed by `stratos_[NETWORK_ID]_` which differentiates these operations from other soft-consensus apps and other networks. The mainnet is network id 0, while testnet is anywhere from 2-4 with certain ones designated for certain uses. Currently all in-development Stratos is done on network id 2.

Posting to a community is done by setting the value of `stratos_[NETWORK_ID]_communities_post` in the `json_metadata` to be the id of the community to post to.

## Operations


`transfer` - Any transfer with value of exactly 1.000 STEEM sent to @shredz7 with memo `stratos_[NETWORK_ID]_cmmts_create [id]` creates a community with id [id].

`cmmts_grant_role` - Grants role [role] to [receiver] in community [community]. Example:

```
{
  role: "admin",
  receiver: "roadscape",
  community: "stratos"
}
```

`cmmts_remove_role` - Grants role [role] from [receiver] in community [community].

```
{
  role: "blocked",
  receiver: "asgarth",
  community: "colorado"
}
```

`cmmts_bulk_role_update` - Has the same effect as broadcasting a group of the above two operations. Here is an example json:

```
{
  community: 'steempeak',
  operations: [
    {
      updateType: 'remove',   // Remove shredz7 from being mod.
      role: 'mod',
      receiver: 'shredz7'
    },
    {
      updateType: 'add',   // Add asgarth as admin.
      role: 'admin',
      receiver: 'asgarth'
    },
    {
      updateType: 'add',   // Add jarvie as author.
      role: 'author',
      receiver: 'jarvie'
    }
  ]
}
```

`cmmts_block_post` - Blocks a post with author [author] and permlink [permlink] in community [community].

```
{
  author: "shredz7",
  permlink: "off-topic-post",
  community: "stratos"
}
```

`cmmts_unblock_post` - Unblocks a post with author [author] and permlink [permlink] in community [community]. Same as above operation but with a different id.

```
{
  author: "asgarth",
  permlink: "on-topic-post",
  community: "stratos"
}
```


`cmmts_feature` - Features a post with author [author] and permlink [permlink] in community [community].

```
{
  author: "roadscape",
  permlink: "awesome-post",
  community: "steemit"
}
```

`cmmts_unfeature` - Unfeatures a post with author [author] and permlink [permlink] in community [community].

```
{
  author: "shredz7",
  permlink: "not-so-great-post",
  community: "bitcoin"
}
```

`cmmts_pin` - Pins a post with author [author] and permlink [permlink] in community. Same data as `cmmts_feature` but different id.

```
{
  author: "shredz7",
  permlink: "rules-for-stratos-community",
  community: "stratos"
}
```

`cmmts_unpin` - Unpins a post with author [author] and permlink [permlink] in community. Same data as `cmmts_pin` but different id.

```
{
  author: "aggroed",
  permlink: "unpin-this-post",
  community: "steem-monsters"
}
```

`cmmts_update_meta` - Updates the metadata of community [community] to [metadata].

```
{
  community: "test",
  metadata: "Metadata here! asdfasd"
}
```

One other note: communities posts are shown on blogs and feeds always unless the `hidden` property is set to true in the json metadata. If the property `hidden` is set to true on a post, all interfaces which support communities should not show that post on blogs or feeds, only directly when viewing, in a community, or on other pages such as tag trending, new, etc. This allows smaller posts such as those by dlike or actifit to not 'spam' interfaces more focused on blogging.

## CLI Commands

`communities_grant_role [role] [receiver] [community]`

`communities_post [permlink] [community]` - This is just used for testing posting using communities. It generates a post with a title 'Test post' to a community.

`communities_block_post [permlink] [author] [community]`

`communities_unblock_post [permlink] [author] [community]`

`communities_block_user [receiver] [community]`

`communities_unblock_user [receiver] [community]`

`communities_feature [permlink] [author] [community]`

`communities_unfeature [permlink] [author] [community]`

`communities_pin [permlink] [author] [community]`

`communities_unpin [permlink] [author] [community]`

`communities_bulk_role_update [community] : [updateType] [receiver] [role] : [updateType] [receiver] [role]...` - Where updateType is either add or remove.

## API


`/communities/[community]/new?limit=[limit]&offset=[offset]` - Gets the latest [limit] new posts from community [community].

`/communities/[community]/featured?limit=[limit]&offset=[offset]` - Gets the latest [limit] featured posts from community [community].

`/communities/[community]/pinned?limit=[limit]&offset=[offset]` - Gets the pinned posts from community [community].

`/communities/[community]` - Gets the metadata and roles for community [community].

`/communities/@[author]/[permlink]/community` - Gets the community for the post [author]/[permlink].

`/communities/search/[filter]?sort=[sort]&limit=[limit]&offset=[offset]&search=[search]` - Gets a list of communities filtered by the [filter], which can either be `name`, `weeklyposts`, `weeklyusers`, `date`, or `posts` (default). [sort] is which direction to sort the values in, can either be `lowest` or `highest` (default) first. For example, with [filter]=`date` and [sort]=`highest`, then the newest communities will be given first. The amount of communities to get is [limit], default 100. 

If `name` is the filter, then communities are sorted by weekly posts but only communities which contain [search] are shown. For example, with [search]=photo and [filter]=name communities photography, beach-photos, and photorealistic-renders will be returned, in order of the amount of posts they have weekly.

Weekly posts and weekly users are calculated every 8 hours (staggered).

