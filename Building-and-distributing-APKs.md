## What are APKs?

APK stands for Android Package Kit (APK) and is one of the most commonly used packages for Android.

APKs enable users to download, install, and run an app on their own phone, like any other app.

APKs are also useful for developers, as we are able to distribute mobile apps extremely easily.

## How to create an APK?

Right now, we have setup a GitHub Actions workflow, that enables us to build the APK on the cloud!

This can be easily done, by going to Actions tab in the DSS github repo:

![Skjermbilde 2023-01-24 154436](https://user-images.githubusercontent.com/29090665/214327761-076812ac-7347-4f69-94b4-4500ae04110c.png)

Then, if you select the **Build APK** workflow on the left hand side, you should see a button which says `Run workflow`.

Clicking it should open this small pop-up, where you can click the green `Run workflow` button, which should launch the task.

![Skjermbilde 2023-01-24 154513](https://user-images.githubusercontent.com/29090665/214327865-e146bbb4-2236-416a-a3c0-b04b40f9a099.png)

After launching, a new Build APK task should be added to the list, with yellow circle indicating that it is in progress.

Note that it might take some time for the task to start!

![Skjermbilde 2023-01-24 154606](https://user-images.githubusercontent.com/29090665/214328341-f297c83f-9b3b-4229-8d9c-6aa15a87ee9f.png)

When it has started, it might take some time for it to finish, as building APKs can take some time!

If you are interested in knowing how the workflow is going, you can click the active `Build APK` task from the list, which should redirect you here:

![Skjermbilde 2023-01-24 154617](https://user-images.githubusercontent.com/29090665/214329260-a1852141-316c-4a75-842e-e0399e6eae5c.png)

To see the actual progress, you have to click on the `Build` task, which should show you the steps:

![Skjermbilde 2023-01-24 154627](https://user-images.githubusercontent.com/29090665/214329518-90970b10-9568-4eb2-b42d-c6709036a4e5.png)

When finished, be sure to click on the `Summary` button on the left hand side, which should send you here:

![Skjermbilde 2023-01-24 160307](https://user-images.githubusercontent.com/29090665/214329825-703808c7-de53-4b63-b679-6295ee8cda9d.png)

If you are signed into GitHub, you should then be able to see that a new **Artifact** has been generated.

That is the APK! This can then be downloaded on any mobile device for further testing :]

## How to install the APK on your phone

### Enabling development options

As the APK itself has not been signed by a trusted developer (yet), we need to **enable development options** (more details on how to do that [here](https://developer.android.com/studio/debug/dev-options#enable)).

This can simply be achieved by:
1) Go to `Settings` on your Android phone.
2) Scroll down to the `About phone` tab and open it.
3) Click on `Software information`.
4) Then, click on the `Build number` *five times* which should prompt a dialog whether you wish to enable developer mode (or similar).
5) Then go back to `Settings`, scroll all the way down, click on `Developer options`, and at the top toggle to enable it (it should say `On` if enabled).

