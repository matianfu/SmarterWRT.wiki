Really don't know how google android studio developers thinks about this:

If you have a legacy project on github. How can you import this project into Android Studio and upgrade it to Gradle build? I had no luck to figure it out.

So I delete the github project first and do following steps:

First, launch Android Studio, in Welcome screen, choose `import project (Eclipse ADT, Gradle, etc.)`

Second, navigate to the folder where code is located. For this project, it is the `<SDK>/samples/android-21/legacy/WiFiDirectDemo/`, follow the wizard to import the project and update it to Gradle build.

Third, in menu:

```
VCS ->
  Import into Version Control ->
    Share project on GitHub
```

input any information necessary.

And finally, go to GitHub web page to create a ReadMe file.
