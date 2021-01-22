# FleXRP edge cases

These are all the edge cases pertaining to user input validation and other scenarios which FleXRP address.

This is a **comprehensive list**, all permutations of valid and invalid scenarios have been accounted for such that no unexpected situations can occur.

## Insecure system

A complete, user-friendly security guide is provided as part of the application. It is available immediately on the splash screen upon at application start and is accessible anytime after by clicking the 'Info' button in the main navigation.

The application has been explicitly audited to ensure it is in compliancy w/ Electron best security practices

## Invalid XRP Secret Key 

If the user does not enter a valid XRP secret key, an error will be displayed and they will not be able to submit the main application form

## Invalid ETH address

If the user does not enter a valid ETH address, an error will be displayed and they will not be able to submit the main application form

## Copy ETH Secret

If the user opts to generate a new ETH account, they will be required to explicitly confirm that they have copied / saved the secret key before the window showing it can be closed and it is no longer accessible.

## Copy signed transaction

If the user is running the application in offline mode, they will be required to explicitly confirm that they have copied the signed transaction for subsequent submission before the window showing it can be closed and the application exits.

## Offline Settings Validity

If the user is running the application in offline mode, valid values for the required settings (fee, sequence, max ledger version) will need to be specified before the main form can be submitted and the transaction created / signed

## Signing / Submission / Network issues

Any errors encountered during the final phases of the application lifecycle, after all inputs have been validated and the application is creating and handling the transaction, will result in a prompt being displayed with the relevant information. The user will be able to close this prompt without exiting the application so they can resolve the issue and try again.

If the transaction is successfully signed and/or submitted, a confirmation will be presented and the application will then exit.