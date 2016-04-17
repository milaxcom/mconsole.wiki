# API

## Images

##### attach($data)

Attach images collection to given object

* `@param`  `string` `$data['group']`   [Group name]
* `@param`  `Collection` `$data['images']`  [Images collection]
* `@param`  `mixed` `$data['related']` [Related object]
* `@param`  `mixed` `$data['unique']` [Should be unique]

* `@return` `mixed`

***

##### get($group, $class, $id, $url, $scriptURL)

Get images for given group, class and id

* `@param`  `string` `$group` [Group name]
* `@param`  `string` `$class` [Related class name]
* `@param`  `int`    `$id`    [Related object id]
* `@param`  `string` `$url`   [Prefix URL]
* `@return` `Illuminate\Support\Collection`

***

##### preview($dir, $fileID = null)

Get image preview

* `@param`  `string` `$dir`    [Directory OR filename]
* `@param`  `string` `$fileID` [Optional filename if directory is set]
* `@return` `mixed`

***

##### upload($config = [])

Handle images upload to tmp directory

* `@param` `array` `$config` [Override uploader library config]
* `@return` `string`

***

##### delete($id)

Delete image by given id

* `@param`  `int` `$id` [Image id]
* `@return` `void`

***

##### handle($closure)

Register callback handler

`@return` `void`

***

## Info

##### setAppVersion($version)

Set App version

* `@param` `string` `$version` [App version]
* `@return` `void`

***

##### getAppVersion()

Get App version

* `@return` `mixed`

***

## Menu

##### get($flatten = false)

Get application menu tree

* `@param` `bool` `$flatten` [True to flat array]
* `@return` `Illuminate\Support\Collection`

***

## Modules

##### get($key = null)

Get list of modules

* `@param`  `string`    `$key` [Get specific array key]
* `@return` `array`

***