# ImageLoader
Interface to abstract image library implementation with Builder pattern. With this you can change your image library without change all your project.

`ImageLoader with(Context context);`

`ImageLoader placeholder(@DrawableRes int resDrawable);`

`ImageLoader callback(Callback<Boolean> callback);`

`ImageLoader load(String path);`

`ImageLoader target(ImageView imageView);`

`void start();`