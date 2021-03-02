- [Mollie Account](#1-mollie-account)
- [Install Module](#2-install-module)
- [Finalizing Steps](#3-finalizing-steps)

## 1. Mollie Account
First, you need your own Mollie Account. If you don't have an account already, please go to [Mollie signup page](https://www.mollie.com/signup/) and create a new account.

## 2. Install Module

To install the Mollie module for the Gambio GX3 and GX4 system, you will need to install the FTP client (Filezilla, Free FTP, Cyberduck, WinSCP).

### Download module
Mollie module for Gambio can be downloaded from the [releases](https://github.com/mollie/gambio/releases) page.
### For Gambio 4.1.x - 4.3.x.
Download the [latest version](https://github.com/mollie/gambio/releases/latest) of the module (the '.zip' file) via the [Releases](https://github.com/mollie/gambio/releases) page which is compatible with 4.1.x - 4.3.x.
### For Gambio 3.5.x - 4.0.x.
Download the [latest version](https://github.com/mollie/gambio/releases/tag/v1.0.7) of the module (the '.zip' file) via the [Releases](https://github.com/mollie/gambio/releases) page which is compatible with 3.5.x - 4.0.x.
### For Gambio 3.0.x - 3.4.x.
Download the [latest version](https://github.com/mollie/gambio/releases/tag/v0.1.8) of the module (the '.zip' file) via the [Releases](https://github.com/mollie/gambio/releases) page which is compatible with Gambio 3.0.x - 3.4.x.



### Upload module files
Copy the all content of the gambio-x.x.x directory from the extracted files to the root of your Gambio store on your web server using your FTP client.

### Clear Gambio cache
Once all files have been copied to the Gambio store, the store cache should be cleared.
Please go to `Toolbox` » `Cache` on the Gambio admin page, and clear the module, output, and text cache.

### Install module in Gambio module center
Mollie module will be available under the `Modules` » `Modules-Center` on the Gambio admin page. From the module list, select `Mollie` and click on the `Install` button

## 3. Finalizing Steps
To configure the Mollie Payment module you can go to your Gambio admin page, to `Modules` » `Modules-Center` and select Mollie

 1. Click on the `Edit` button
 2. Enter the API keys from Mollie. You can create API keys in your [Mollie dashboard](https://www.mollie.com/dashboard/developers/api-keys).
 3. Click on the `Verify token` button
 4. If the token is correct, click on the `Save changes` button
 5. Under the `Payment methods` section you can find all Mollie available payment methods
 6. Please click on the `Configure` button of the payment method you would like to offer, and click on the `Install` button on the payment method page
 7. Choose a checkout name, description, logo, and API method by clicking on the `Edit` button

If this somehow shows an error, please double-check your API keys, Test Mode, and try to clear your caches. Then it should definitely work.


