- Add an ID to your root Layout

`android:id=@+id/root`

- Get the reference of this layout

`View rootView = findViewById(R.id.root);`


- Create your CustomMenu, and add your item

```java
CustomMenu customMenu = new CustomMenu(this);

customMenu.addItem("Facebook", R.drawable.ic_facebook, 0);
customMenu.addItem("Twitter", R.drawable.ic_twitter, 1);
customMenu.addItem("Linkedin", R.drawable.ic_linkedin, 2);
customMenu.addItem("Instagramm", R.drawable.ic_instagram, 3);
customMenu.addItem("GitHub", R.drawable.ic_github, 4);
customMenu.addItem("Google Plus", R.drawable.ic_google_plus, 5);
customMenu.addItem("Youtube", R.drawable.ic_youtube, 6);
```

- Add the listener

`customMenu.setOnMenuItemClickListener(this);`

- Add the view to Update (optional)

`customMenu.setParentView(textView);`

- Remove the `ActionBar` (optional)

`<style name="AppTheme" parent="Theme.AppCompat.Light.NoActionBar">`
