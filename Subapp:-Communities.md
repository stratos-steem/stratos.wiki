Communities implementation, similar to as described in the [2017 roadmap for Steem](https://steem.com/2017roadmap.pdf).

## Operations


`cmmts_create` - Creates a community of id [id].

`cmmts_grant_role` - Grants role [role] to [receiver] in community [community].

`cmmts_remove_role` - Grants role [role] from [receiver] in community [community].

`cmmts_block_post` - Blocks a post with author [author] and permlink [permlink] in community.[community].

`cmmts_feature` - Features a post with author [author] and permlink [permlink] in community.

`cmmts_update_meta` - Updates the metadata of community [community] to [metadata].

## CLI Commands

`communities_create [id]`

`communities_grant_role [role] [receiver] [community]`

`communities_post [permlink] [community]` - This is just used for testing posting using communities. It generates a post with a title 'Test post' to a community.

`communities_block_post [permlink] [author] [community]`

`communities_feature [permlink] [author] [community]`

## API


`/communities/[community]/new?limit=[limit]` - Gets the latest [limit] new posts from community [community].

`/communities/[community]/featured?limit=[limit]` - Gets the latest [limit] featured posts from community [community].

`/communities/[community]` - Gets the metadata and roles for community [community].

`/communities/@[author]/[permlink]/community` - Gets the community for the post [author]/[permlink].


THIS IS AN INCOMPLETE DOCUMENTATION. FULL DOCS WILL BE COMPLETED SHORTLY