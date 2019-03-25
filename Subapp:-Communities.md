Communities implementation, similar to as described in the [2017 roadmap for Steem](https://steem.com/2017roadmap.pdf).

## Operations


`transfer` - Any transfer with value of exactly 1.000 STEEM sent to @shredz7 with memo `stratos_[NETWORK_ID]_cmmts_create [id]` creates a community with id [id].

`cmmts_grant_role` - Grants role [role] to [receiver] in community [community].

`cmmts_remove_role` - Grants role [role] from [receiver] in community [community].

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

`cmmts_unblock_post` - Unblocks a post with author [author] and permlink [permlink] in community [community]. Same as above operation but with a different id.

`cmmts_block_user` - Blocks user [receiver] in community [community].

`cmmts_unblock_user` - Unblocks user [receiver] in community [community]. Same as above operation but with a different id.

`cmmts_feature` - Features a post with author [author] and permlink [permlink] in community [community].

`cmmts_unfeature` - Unfeatures a post with author [author] and permlink [permlink] in community [community].

`cmmts_pin` - Pins a post with author [author] and permlink [permlink] in community. Same data as `cmmts_feature` but different id.

`cmmts_unpin` - Unpins a post with author [author] and permlink [permlink] in community. Same data as `cmmts_pin` but different id.

`cmmts_update_meta` - Updates the metadata of community [community] to [metadata].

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

