# Methods of updating Moonlight app on Tizen TV

- [Updating using Tizen Studio](https://github.com/ndriqimlahu/moonlight-tizen/wiki/Updating-Guide#updating-using-tizen-studio)
	- [Deleting the old Moonlight app from Tizen Studio](https://github.com/ndriqimlahu/moonlight-tizen/wiki/Updating-Guide#deleting-the-old-moonlight-app-from-tizen-studio)
	- [Installing the new Moonlight app on TV using Tizen Studio](https://github.com/ndriqimlahu/moonlight-tizen/wiki/Updating-Guide#installing-the-new-moonlight-app-on-tv-using-tizen-studio)
- [Updating using Docker image](https://github.com/ndriqimlahu/moonlight-tizen/wiki/Updating-Guide#updating-using-docker-image)
	- [Deleting the old Moonlight app from Docker Desktop](https://github.com/ndriqimlahu/moonlight-tizen/wiki/Updating-Guide#deleting-the-old-moonlight-app-from-docker-desktop)
	- [Installing the new Moonlight app on TV using Docker image](https://github.com/ndriqimlahu/moonlight-tizen/wiki/Updating-Guide#installing-the-new-moonlight-app-on-tv-using-docker-image)

## Updating using Tizen Studio

The following method works for everyone, but is more recommended for users with newer Samsung TVs running Tizen OS starting from model year `2024 (Tizen 8.0) or later`.

### Deleting the old Moonlight app from Tizen Studio

To avoid conflicts when importing the updated Tizen project into Tizen Studio by selecting the root directory or uploading an archive file, then you should follow the steps below carefully.

>[!NOTE]
> Before proceeding further, you should delete the existing Moonlight app that you have already installed on your Samsung TV to prevent errors while installing the new updated Moonlight app.

1. Run `Tizen Studio` and make sure to open the `Moonlight` project under the `Project Explorer` view.
2. In the `Project Explorer` view:
	- Right-click on the `Moonlight` project and select the `Delete` option to continue.
3. In the `Delete Resources` window:
	- Check the `Delete project contents on disk` box and click the `OK` button to remove the Tizen project.
4. Now you need to follow the [Importing the Moonlight app into Tizen Studio](https://github.com/ndriqimlahu/moonlight-tizen/wiki/Installation-Guide#importing-the-moonlight-app-into-tizen-studio) guide from the beginning to import the updated Tizen project to `Tizen Studio`.
5. Ensure you have already enabled `Developer mode` and connected your TV to `Device Manager`, otherwise check the [Enabling Developer Mode and Connecting the TV to the Device Manager](https://github.com/ndriqimlahu/moonlight-tizen/wiki/Installation-Guide#enabling-developer-mode-and-connecting-the-tv-to-the-device-manager) guide from the beginning to enable `Developer mode` and connect your target device in `Device Manager`.
6. After that, check if you already have an existing certificate, otherwise you will need to follow the [Creating and Signing the Certificate Profile](https://github.com/ndriqimlahu/moonlight-tizen/wiki/Installation-Guide#creating-and-signing-the-certificate-profile) guide to create and sign a new certificate profile.

### Installing the new Moonlight app on TV using Tizen Studio

If you have completed all the previous steps, then you can install the updated Moonlight app on the target device.

- Now you need to follow the [Installing the Moonlight app on TV using Tizen Studio](https://github.com/ndriqimlahu/moonlight-tizen/wiki/Installation-Guide#installing-the-moonlight-app-on-tv-using-tizen-studio) guide to successfully install the latest version of Moonlight app on your Samsung TV.

## Updating using Docker image

The following method is recommended for users with older Samsung TVs running Tizen OS starting from model year `2020 (Tizen 5.5) to 2023 (Tizen 7.0)`.

### Deleting the old Moonlight app from Docker Desktop

To avoid conflicts when pulling the updated Docker image to Docker Desktop, then you should follow the below steps carefully.

>[!NOTE]
> Before proceeding further, you should delete the existing Moonlight app that you have already installed on your Samsung TV to prevent errors while installing the new updated Moonlight app.

1. Run `Docker Desktop` and make sure to close any resource intensive applications.
2. Then, open `Windows PowerShell` or a similar terminal depending on your OS.
3. In the `Windows PowerShell` window, enter the following command to remove the Docker image:
	 ```
	 docker image rm ghcr.io/ndriqimlahu/moonlight-tizen:master
	 ```
4. After that, you can enter the `exit` command to close the `Windows PowerShell` window.

### Installing the new Moonlight app on TV using Docker image

If you have completed all the previous steps, then you can install the updated Moonlight app on the target device.

- Now you need to follow the [Installing the Moonlight app on TV using Docker image](https://github.com/ndriqimlahu/moonlight-tizen/wiki/Installation-Guide#installing-the-moonlight-app-on-tv-using-docker-image) guide to successfully install the latest version of Moonlight app on your Samsung TV.