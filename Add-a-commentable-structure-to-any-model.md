With the command `make:commentable`, you can add a commentable to any model.

Example in real life, you want to add comments on a `Post` model

Let's create your Post CRUD :
![image](https://github.com/misterdebug/crud-generator-laravel/assets/23297600/d87a7f2e-d071-4da3-a072-5ca1f66e57de)

Imagine, you want to add the comment block in your view `posts/show.blade.php`

```
@extends('default')

@section('content')
    <h1>{{ $post->title }}</h1>
    {!! nl2br($post->content) !!}
@stop
```
Now let's add the comment block

Add somewhere in your show page `{{comment_here}}` like this :
```
    <h1>{{ $post->title }}</h1>
    {!! nl2br($post->content) !!}
    <br><br>
    {{comment_here}}
```

![image](https://github.com/misterdebug/crud-generator-laravel/assets/23297600/c4d03874-6484-4f16-88c0-3bb2b0b49141)

And voilà, you have a comment block in your show page

![image](https://github.com/misterdebug/crud-generator-laravel/assets/23297600/a13fd159-409f-437e-9662-2125033baa24)

Add theses routes in your `web.php`

```
Route::post('comments/store/{post}', [CommentsController::class, 'store'])->name('comments.store');
Route::delete('comments/{id}', [CommentsController::class, 'destroy'])->name('comments.destroy');
```

Enjoy :)

