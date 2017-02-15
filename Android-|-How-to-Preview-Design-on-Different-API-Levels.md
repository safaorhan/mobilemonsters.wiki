In our projects we generally use Material Design screens. So you will need to use lot's of components from support library, especially the support design library.

After designing your xml view files you may need to check if you get the expected UI design on different API levels. To see your xml designs on pre-lollipop and post-lollipop you should install the platform tools for required API levels.

Let's say we want to see layout previews in API 16 but in out preview API options we don't have API 16 option, then we should follow the following steps:

On Android Studio:

- Go to `Tools > Android > SDK Manager`
- Click `Launch Standalone SDK Manager`
- Check `Android 4.1.2 (API 16) > SDK Platform`
- Click `Install 1 package...`
- Accept the licence and install the packages.

After restarting Android studio, you are good to go.