# Changelog
- All notable changes to this project will be documented in this file.
- See [changelog structure](https://keepachangelog.com/en/0.3.0/) for more information of how to write perfect changelog.

## Release note
- Make sure what version is required for the client. Is it production or testing
- Make sure why developing, set DISABLE_CACHE to true in order for dependency injection loaded containers would change.
  Otherwise, they are in immutable state.
- When developing, set DEV_MODE to true in order for test BASE_URL and Register/Login
- When providing the zip , make sure there are no .git or var folder
- Make sure to create git tags when adding new version. Use git tag -a vx.x.x commit-hash -m 'release of vx.x.x'
- Install vendors using composer install --no-dev --optimize-autoloader


## [1.0.0] - 2018-07-05

### Changed
- enabled production version by default
- cached dependency injection container

## [1.0.1] - 2018-07-10

### Changed
- removed authentication button from modules tab in BO
- divided BO "Refund confirmation message" setting for single and bulk actions

## [1.0.2] - 2018-07-19

### Changed
- fixed PrestaShop validation errors
- added license comments and file
- added index.php files
- added functionality that deletes authentications tab when logged in instead of css hide

## [1.0.3] - 2018-07-20

### Changed
- raised composer.json version to 5.4
- fixed get Norway Iso exceptions error - constant with array changed to static function
- fixed description spacing

## [1.0.4] - 2018-07-20

### Changed
- disabled cache and enabled live environment

## [1.0.5] - 2018-08-07

### Changed
- changed test mode MyViaBill button URL
- added 'ViaBill Test Mode' setting that allows to switch between test and live modes

## [1.0.6] - 2018-08-09

### Changed
- fixed settings controller setMedia error
- added redirect to authentication page after test mode setting switch

## [1.0.7] - 2018-08-20

### Changed
- added error when countries is failed to load in registration

## [1.0.8] - 2018-09-10

### Changed
- added terms and conditions button in registration
- added pending order state

## [1.0.9] - 2018-09-21

### Changed
- added additional field 'affiliate' in registration request payload
- added target blank to Go To My ViaBill button
- made request o ViaBill API to get auto login link to MyViaBill

## [1.1.0] - 2018-10-01

### Changed
- added DEV_MODE setting to keep test BASE_URL and Register/Login
- removed relog function from production mode

## [1.1.1] - 2018-11-07

### Changed
- added setting in BO to chose if display ViaBill logo in checkout payment selection step
- fixed Go To MyViaBill button error, not it not display field if it's empty
- now Go To MyViaBill button error will be shown ass warning to stop preventing settings changes

## [1.1.2] - 2018-11-14

### Changed
- fixed capture/refund issue on prices with comma as thousands separator
- added missing Da/No module translations

## [1.1.3] - 2019-01-07

### Changed
- added terms and conditions for US
- added price tag for US
- payment service now accepting US locale
- fixed PS1.7.5+ services file issue

### Changed
## [1.1.4] - 2019-03-06

### Changed
- added different payment logo for US currency

## [1.1.5] - 2019-07-01

### Changed
- removed different payment logo for US currency
- fixed ViaBill transaction not appearing on customer account issue
- added auto full capture functionality when the status of the order is changed to "Payment completed by ViaBill"
- disallowed merchants to change order status if order status is "Payment pending by ViaBill"

### Changed
## [1.1.6] - 2019-09-27
- fixed issue when module was installed from dashboard admin 'tabs' weren't installed.

### Changed
## [1.1.7] - 2019-11-04
- improved API request exceptions caching functionality to prevent page breaks when request fails

### Changed
## [1.1.8] - 2020-01-21
- added auto-capture and order statuses multiselect for auto-capture settings in module BO setting tab.
- changed order status hook logic to capture orders with auto-capture multiselect setting statuses in module BO instead
    of hardcoded "Payment completed by ViaBill" status.
- refactored Terms&Conditions link. Now link is made from country code taken from API locales instead of hardcoded.  
    In this way no extra work will be needed in future for T&C link.
    
## [1.1.9] - 2020-01-31
- recreated auto-capture when order status is set to "Payment completed by ViaBill".
- added data-country-code tag in priceTag.
- Added Spanish translations
    
### Changed
## [1.1.10] - 2020-02-21
- added functionality that changes order status to "Payment cancelled by ViaBill" when "cancelled" or "rejected" callback is received. Order status change by hand is still not allowed when status is pending.
    
### Changed
## [1.1.11] - 2020-02-21
- fixed order status revert issue when ViaBill callback is setting order to accepted state and auto-capture is enabled on accepted state.

### Changed
## [1.1.12] - 2020-08-05
- Changed capture amount from float to string when sending capture request via api.

### Changed
## [1.1.13] - 2020-12-14
- getContainer() function changed to gotModuleContainer() for prestashop 1.7.7 compatibility 
- added cart duplication functionality to duplicate customers cart when canceling the order.

### Changed
## [1.1.14] - 2020-12-23
- Viabill order status change validation now works only in back-office

### Changed
## [1.1.15] - 2020-12-28
- Viabill module compatibility with prestashop 1.7.7 
  - Bootstrap backoffice order template upgrade to bootstrap 4
  - As from new PS version some parameters are gone, which caused wrong redirects after any form submit in new AdminOrders page fixed
  - AdminOrdersController doesn't support legacy grids, so new functionality added GridDefinitions to display actions and bulk actions in Admin order list page
  - PS1.7.7 doesn't support overrides on Symfony migrated pages, so new controller and service added for all module functions in order view page

### Changed
## [1.1.16] - 2021-04-19
- Bug fixes & code refactoring
- Improved logging capabilities
- Built-in contact form for technical support
- Troubleshooting section

### Changed
## [1.1.17] - 2021-07-01
- Added customer info to the checkout API request
    
### Changed
## [1.1.18] - 2021-07-08
- Send an email message for order confirmation only after a successful payment

### Changed
## [1.1.19] - 2021-07-22
- Improved order confirmation functionality for older Prestashop versions

### Changed
## [1.1.22] - 2021-08-04
- Display a warning when there is a conflict with third party payment gateways

### Changed
## [1.1.23] - 2021-08-09
- Added platform info to the notifications request

### Changed
## [1.1.24] - 2021-10-04
- Add filter the js script

### Changed
## [1.1.25] - 2022-01-11
- Added customer info during checkout

### Changed
## [1.1.26] - 2022-03-24
- New checkout Viabill logo

### Changed
## [1.1.27] - 2022-04-29
- New logging capabilities with transactions history db table

### Changed
## [1.1.28] - 2022-05-24
- New language specific logo

### Changed
## [1.1.29] - 2022-08-22
- Added cart info during checkout

### Changed
## [1.1.30] - 2022-09-01
- Improved cart info

### Changed
## [1.1.31] - 2022-09-12
- Sanitize phone number

### Changed
## [1.1.40] - 2022-09-29
- Try before you Buy

### Changed
## [1.1.41] - 2022-09-29
- Fixed Forgot Password URL
- New TBYB logos

### Changed
## [1.1.42] - 2022-12-20
- Different checkout page PriceTags
- New TBYB logos

### Changed
## [1.1.43] - 2023-01-25
- Hide TBYB method for merchants in Spain

### Changed
## [8.1.0] - 2023-02-07
- First version compatible with Prestashop 8.x

### Changed
## [8.1.2] - 2023-07-05
- Added the option to hide Viabill payment method in the checkout page

### Changed
## [8.2.0] - 2023-07-07
- Changed the way the viabill tables are installed and uninstalled
- Changed the way the name of the merchant is sent via the register call

### Changed
## [8.2.1] - 2024-08-08
- Added the taxId registration parameters, which is required for Spanish merchant.

### Changed
## [8.2.2] - 2024-08-08
- Made the taxId registration parameter required for all merchants.

### Changed
## [8.2.3] - 2024-10-08
- Change the refund and capture validation method to handle irregular numeric amounts.

### Changed
## [8.2.4] - 2025-06-24
- Added new configuration options to control the order status after payment.
- Added new configuration options to control the pricetag selector and triggers.

### Changed
## [8.2.5] - 2025-08-12
- Made more robust the way the callback are handling the incoming arguments.

### Changed
## [8.2.6] - 2026-01-12
- Added a custom CSS/JS section for fine tuning the pricetag display.

### Changed
## [9.0.0] - 2026-01-21
- Made the module compatible with Prestashp 9.0.x.

### Changed
## [9.1.0] - 2026-05-07
- Revised the checkout request.

### Changed
## [9.1.2] - 2026-05-12
- Update the composer.json to explicitly specify the Guzzle client.

### Changed
## [9.1.3] - 2026-05-14
- Updated the translation methods.

### Changed
## [9.1.4] - 2026-05-28
- Modernize the HTTP calls.

### Changed
## [9.1.5] - 2026-05-28
- Updated PriceTag Trigger selection.

## [9.2.1]
- Replaced account registration and login with the new account credentials form.

## [9.2.2]
- Added the sign-up url, under the viabill account credentials form.

## [9.2.3]
- Fixed a token validation issue in the presense of multiple viabill payments providers.

## [9.2.4]
- Improved logging capabilities.

## [9.2.5]
- Added support for legal note.

## [9.2.6]
- Added styling options for the legal note (font size, font style, text color, text alignment, margins and extra CSS).
- The legal note is always shown, with the default text in the selected language. Its default font style is normal.

## [9.2.7]
- Changed the Viabill logos.

### Changed
- Merchants no longer register or log in through the ViaBill server to retrieve their credentials. The API key, API secret and PriceTag script are now entered manually, either on the "ViaBill Account Credentials" page (former Authentication page) or in the new "ViaBill Account Credentials" section at the top of the ViaBill Settings page.
- The API secret is rendered as a masked password field and is never printed back to the page; leaving it empty keeps the currently stored secret.

### Removed
- The register and login forms, the corresponding ViaBill API calls (/register, /login) and their supporting classes and services.
