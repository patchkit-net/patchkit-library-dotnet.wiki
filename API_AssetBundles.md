## GET /1/asset_bundles

Lists all asset bundles created by current user.

### Arguments
* api_key

### Returns
* asset_bundles : []
  * name : string
  * secret : string

## GET /1/asset_bundles/:secret/versions

Lists all versions for asset bundle identified by _secret_. If _api_key_ is provided, it will also return a draft version information if exists.

### Arguments
* api_key (optional)

### Returns
* versions : []
  * id : int
  * label : string
  * published : boolean
  * changelog : string
  * publish_time : long (unix timestamp)
  * content_guid : string
  * diff_guid : string
  * content_xxhash : string
  * diff_xxhash : string