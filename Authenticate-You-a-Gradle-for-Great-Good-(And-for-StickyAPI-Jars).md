In order to build a project using our [maven repository](https://maven.pkg.github.com/DumbDogDiner/StickyAPI), you need to configure Gradle to authenticate to GitHub using your username and a [personal access token](https://docs.github.com/en/github/authenticating-to-github/creating-a-personal-access-token).

You'll need to configure a `gradle.properties` file in `$GRADLE_USER_HOME` (which may default to your account home directory unless configured otherwise) containing the following:

```
ghUser=username
ghPass=personalaccesstoken
```

You'll also need to ensure your project's `build.gradle` is configured like so:

```groovy
    maven {
        credentials {
            username "$ghUser"
            password "$ghPass"
        }
        url = "https://maven.pkg.github.com/DumbDogDiner/StickyAPI" }
```

Once this is configured, things will Just Work:tm:

----

For additional reading, including more detailed information on publishing:

- [Configuring Gradle for use with GitHub Packages](https://docs.github.com/en/packages/guides/configuring-gradle-for-use-with-github-packages)
- [Gradle Build Environment](https://docs.gradle.org/current/userguide/build_environment.html)