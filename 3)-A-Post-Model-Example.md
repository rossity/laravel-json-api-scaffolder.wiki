## Initial config file

Lets take a look at an example config file and break down how it works.

```bash
$ php artisan scaffold:config Post 
```

After filling out the prompts, we are left with the following file at `scaffolding/Post.php`

```php
<?php

return [
    'name' => 'Post',
    'order' => 0,
    'fields' => [
        'title' => ['type' => 'string', 'nullable' => false],
        'body' => ['type' => 'text', 'nullable' => false],
        'published_at' => ['type' => 'timestamp', 'nullable' => true],
        'is_published' => ['type' => 'boolean', 'nullable' => false],
    ],
    'relationships' => [
        'User' => ['type' => 'belongsTo'],
        'Comment' => ['type' => 'hasMany'],
        'Tag' => ['type' => 'belongsToMany'],
    ],
    'scaffolds' => [
        'model' => true,
        'migration' => true,
        'controller' => true,
        'resources' => true,
        'requests' => true,
        'policy' => true,
        'factory' => true,
    ],
];
```

Let's break this down by key:

### `name`
The name of the model - will be the exact name you supplied to the command and used through the scaffolding

***
### `order`
The order in which to publish the files - this is mostly due to migrations wanting to be run in a certain order. The script intentionally waits at least a second between models so that migrations do not have the same timestamp.

***
### `fields`
The fields that the model contains. Additional info includes what the field type is as well as whether or not they can be nullable. This information is used for almost every file in the process including: attribute casting, adding the fields to the fillable array, request validation and resources, and model factories.

***
### `relationships`
Relationships to other models.

If it is a `through` relationship, you may specify the other model through which it is related. 

If it is a `belongsToMany` relationship and you know it will be many-to-many, you may add a pivot table. Only add the pivot table to ONE of the models, whichever is migrated second. The scaffolders are smart and will create these tables and relationships with the correct naming.

These relationships will be added to models, controllers, resources, and factories.

***
### `scaffolds`
The scaffolds you want this process to create. Note that if you create a controller, you will also create a policy, requests, and resources.

## Scaffolding the application

```bash
$ php artisan scaffold:application 
```

For now, this is the only file we have. I would recommend adding every model you know the application will have before running this command. Nevertheless, these are the files that are created based on the `Post.php` config above.

## The model at `app\Posts.php`
```php
<?php

namespace App;

use Illuminate\Database\Eloquent\Model;

class Post extends Model
{
    protected $fillable = ['title', 'body', 'published_at', 'is_published'];

    protected $casts = [
        'title' => 'string',
        'body' => 'string',
        'published_at' => 'timestamp',
        'is_published' => 'boolean',
    ];

    public function user()
    {
        return $this->belongsTo(User::class);
    }

    public function comments()
    {
        return $this->hasMany(Comment::class);
    }

    public function tags()
    {
        return $this->belongsToMany(Tag::class);
    }
}

```