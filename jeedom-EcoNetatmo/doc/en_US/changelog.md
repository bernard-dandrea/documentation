# EcoNetatmo plugin changelog

# 12/12/2026

- Fixed a bug that was blocking updates (thanks to kvb14)

# 22/11/2026

- Translation of the plugin and documentation into en_US, es_ES, de_DE, it_IT, pt_PT
- Improving log messages
- encryption of access codes in the database
- switch to vanilla JS
- code cleanup and optimizations
- Simplifying documentation management in GitHub

# 26/07/2026

- Ability to set up a standalone cron job in the task engine

# 07/11/2025

- Fixed an issue in PHP 8 related to token renewal
- Fix to remove PHP warning during synchronization
- Moved the documentation to a separate GitHub repository so that the documentation can be updated without triggering a plugin update
- Plugin validation on Debian 12 Jeedom 4.5
  
# 09/09/2025

- Correction to Netamo's web addresses (replace .net with .com): You will likely need to regenerate the tokens to restore communication

# 20/05/2025

- Modification to the Netatmo access library following an issue that prevented data retrieval

# 07/11/2024

- Converting cron methods to static to avoid errors in PHP 8

# 25/02/2024

- Documentation Update

# 21/07/2023

- Removal of the "scope" parameter when refreshing the token

# 20/07/2023

- Change to handle authentication via authorization_code (see documentation)

# 26/05/2023

- Remove PayPal link
- Changes to links to the GitHub documentation
- Added links to the beta documentation

# 25/05/2023

- Initial loading
