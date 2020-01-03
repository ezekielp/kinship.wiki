## `users`

|Property|Schema Type|Details|
|-----------|---------|-------|
|`_id`|integer|required, primary key|
|`email`|string|required, unique|
|`password`|string|required|
|`createdAt`|datetime|required|
|`updatedAt`|datetime|required|

## `friends`

|Property|Schema Type|Details|
|-----------|---------|-------|
|`_id`|integer|required, primary key|
|`name`|string|required|
|`user`|ObjectId|ref "User"|
|`categories`|Array|array of subdocuments (categories)|
|`dateOfBirth`|date||
|`children`|array||
|`siblings`|array||
|`pets`|array||
|`parents`|array||
|`hobbies`|array||
|`currentCity`|string||
|`currentCityYears`|number||
|`pastCity`|string||
|`pastCityYears`|number||
|`undergradSchool`|string||
|`undergradSchoolYears`|number||
|`gradSchool`|string||
|`gradSchoolYears`|number||
|`employmentHistory`|string||
|`currentEmploymentStatus`|string||
|`notes`|string||
|`createdAt`|datetime|required|
|`updatedAt`|datetime|required|

## `categories`

|Property|Schema Type|Details|
|-----------|---------|-------|
|`_id`|integer|required, primary key|
|`title`|string|required, unique|
|`user`|ObjectId|optional, ref "User"|
|`createdAt`|datetime|required|
|`updatedAt`|datetime|required|