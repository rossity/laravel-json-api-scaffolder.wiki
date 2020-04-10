# Initial config file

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

# Scaffolding the application

```bash
$ php artisan scaffold:application 
```

For now, this is the only file we have. I would recommend adding every model you know the application will have before running this command. Nevertheless, these are the files that are created based on the `Post.php` config above.

### The model at `app\Post.php`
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

***
### The migration at `database\migrations\<timestamp>_create_posts_table.php`
```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

class CreatePostsTable extends Migration
{
    public function up()
    {
        Schema::create('posts', function (Blueprint $table) {
            $table->id();
            $table->foreignId('user_id')->constrained()->onDelete('cascade');
            $table->string('title');
            $table->text('body');
            $table->timestamp('published_at')->nullable();
            $table->boolean('is_published')->default(0);
            $table->timestamps();
        });
    }

    public function down()
    {
        Schema::dropIfExists('posts');
    }
}

```

***
### The controller at `app\Http\Controllers\PostController.php`
```php
<?php

namespace App\Http\Controllers;

use App\Http\Requests\PostStoreRequest;
use App\Http\Requests\PostUpdateRequest;
use App\Http\Resources\PostCollection;
use App\Http\Resources\PostResource;
use App\Post;
use Illuminate\Http\Request;
use Illuminate\Http\Response;
use Spatie\QueryBuilder\AllowedFilter;
use Spatie\QueryBuilder\QueryBuilder;

class PostController extends Controller
{
    public function __construct()
    {
        $this->authorizeResource(Post::class);
    }

    public function index(Request $request)
    {
        $posts = QueryBuilder::for(Post::class)
            ->where('user_id', $request->user()->id)
            ->allowedIncludes(['user', 'comments', 'tags'])
            ->allowedFilters([AllowedFilter::exact('user_id'), 'title', 'body', 'published_at', AllowedFilter::exact('is_published')])
            ->allowedSorts(['title', 'body', 'published_at', 'is_published'])
            ->jsonPaginate();

        return response(new PostCollection($posts), Response::HTTP_OK);
    }

    public function store(PostStoreRequest $request)
    {
        $post = new Post();

        $post->user()->associate($request->user());

        $post->fill($request->validated())->save();

        return response(new PostResource($post), Response::HTTP_CREATED);
    }

    public function show(Post $post)
    {
        response(new PostResource($post), Response::HTTP_OK);
    }

    public function update(PostUpdateRequest $request, Post $post)
    {
        $post->update($request->validated());

        return response(new PostResource($post), Response::HTTP_OK);
    }

    public function destroy(Post $post)
    {
        $post->delete();

        return response(null, Response::HTTP_NO_CONTENT);
    }
}

```

***
### A model resource at `app\Http\Resources\PostResource.php`
```php
<?php

namespace App\Http\Resources;

use Http\Resources\CommentCollection;
use Http\Resources\TagCollection;
use Http\Resources\UserResource;
use Illuminate\Http\Resources\Json\JsonResource;

class PostResource extends JsonResource
{
    public function toArray($request)
    {
        return [
            'id' => $this->id,
            'title' => $this->title,
            'body' => $this->body,
            'published_at' => $this->published_at,
            'is_published' => $this->is_published,
            'user' => new UserResource($this->whenLoaded('user')),
            'comments' => new CommentCollection($this->whenLoaded('comments')),
            'tags' => new TagCollection($this->whenLoaded('tags')),
            'created_at' => $this->created_at,
            'updated_at' => $this->updated_at,
        ];
    }
}

```

***
### A model resource collection at `app\Http\Resources\PostCollection.php`
```php
<?php

namespace App\Http\Resources\Post;

use Http\Resources\CommentCollection;
use Http\Resources\TagCollection;
use Http\Resources\UserResource;
use Illuminate\Http\Resources\Json\ResourceCollection;

class PostCollection extends ResourceCollection
{
    public function toArray($request)
    {
        return [
            'data' => [
                'id' => $this->id,
                'title' => $this->title,
                'body' => $this->body,
                'published_at' => $this->published_at,
                'is_published' => $this->is_published,
                'user' => new UserResource($this->whenLoaded('user')),
                'comments' => new CommentCollection($this->whenLoaded('comments')),
                'tags' => new TagCollection($this->whenLoaded('tags')),
                'created_at' => $this->created_at,
                'updated_at' => $this->updated_at,
            ],
        ];
    }
}

```

***
### A store request at `app\Http\Requests\PostStoreRequest.php`
```php
<?php

namespace App\Http\Requests;

use Illuminate\Foundation\Http\FormRequest;

class PostStoreRequest extends FormRequest
{
    public function authorize()
    {
        return true;
    }

    public function rules()
    {
        return [
            'title' => 'required|string',
            'body' => 'required|string',
            'published_at' => 'nullable',
            'is_published' => 'required|boolean',
        ];
    }
}

```

***
### An update request at `app\Http\Requests\PostUpdateRequest.php`
```php
<?php

namespace App\Http\Requests;

use Illuminate\Foundation\Http\FormRequest;

class PostUpdateRequest extends FormRequest
{
    public function authorize()
    {
        return true;
    }

    public function rules()
    {
        return ['title' => 'string', 'body' => 'string', 'published_at' => 'nullable', 'is_published' => 'boolean'];
    }
}

```
***
### A policy at `app\Policies\PostPolicy.php`
```php
<?php

namespace App\Policies;

use App\Post;
use App\User;
use Illuminate\Auth\Access\HandlesAuthorization;
use Illuminate\Auth\Access\Response;

class PostPolicy
{
    use HandlesAuthorization;

    public function viewAny(User $user)
    {
        return true;
    }

    public function view(User $user, Post $post)
    {
        return true;
    }

    public function create(User $user)
    {
        return true;
    }

    public function update(User $user, Post $post)
    {
        return $user->is($post->user) ? Response::allow() : Response::deny('You do not own this post.');
    }

    public function delete(User $user, Post $post)
    {
        return $user->is($post->user) ? Response::allow() : Response::deny('You do not own this post.');
    }

    public function restore(User $user, Post $post)
    {
        return $user->is($post->user) ? Response::allow() : Response::deny('You do not own this post.');
    }

    public function forceDelete(User $user, Post $post)
    {
        return $user->is($post->user) ? Response::allow() : Response::deny('You do not own this post.');
    }
}


```

***
### A factory at `database\factories\PostFactory.php`
```php
<?php

use App\Comment;
use App\Post;
use App\User;
use Faker\Generator as Faker;

/* @var \Illuminate\Database\Eloquent\Factory $factory */

$factory->define(Post::class, function (Faker $faker) {
    return [
        'user_id' => optional(User::inRandomOrder()->first())->id ?? factory(User::class),
        'title' => $faker->sentence,
        'body' => $faker->paragraphs(5, true),
        'published_at' => $faker->boolean(50) ? $faker->dateTimeBetween($startDate = '-5 years', $endDate = 'now', 'UTC')->format('Y-m-d H:i:s') : null,
        'is_published' => $faker->boolean(50),
    ];
});

$factory->afterCreating(Post::class, function (Post $post, Faker $faker) {
    $post->comments()->saveMany(factory(Comment::class, mt_rand(1, 10))->create());
});

```