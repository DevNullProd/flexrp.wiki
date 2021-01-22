# The following details FleXRP and how it works

FleXRP is an [ElectronJS](https://electronjs.org) application that is used to setup an XRP account for the Flare Spark Token Airdrop. The application works by launching an electronjs based process that renders various HTML/JS/CSS webpages in an embedded Chromium browser. Chromium is developed by google and all **security standards and recommendations have been followed in FleXRP without exception** so that you can be sure your crypto keys are safe.

## Initialization

The application entry point is js/index.js where the top level initialization logic can be found. It is here the electronjs subsystem is initalized and splash window is launched.

## Windows

Each window in FleXRP corresponds to a HTML file located in the html subdirectory. Each html file defines a rigid Content-Security-Policy such that **no external resources** are loaded and it is impossible to break out of the application sandbox. The top level application windows are as follows:

- splash: initial window containing application logo, legal information, and security confirmation prompt
- security: system and environment security information, make sure to read this to ensure you are running the application in a secure environment
- main: contains the primary business logic of the application, embeds various subcomponents (see below)
- generate_eth: used to confirm that the user wants to generate a new ETH address, replacing the existing one
- eth_secret: displays the generate ETH secret key so that the user can save it. The user must confirm the key is saved before being able to use it
- signed_tx: displayed on successful transaction signing in offline mode. The user must confirm they have copied the transaction before being able to continue (exiting the process)
- signing_failed: displayed on failed transaction signing. The user will be able to close this window and return to the main form
- submit_success: display on successful transaction submission in online mode. After this window is closed the application will exit
- submit_failed: display on failed transaction submission. The user will be able to close this window and return to the main form

## Components / Partials

FleXRP is modularized in such a manner that functionality is broken out into individual components which are embeded in the main windows and each other. Each of these can be found in the html/partials directory and contain isolated functionality specific to that component

## Business logic / style

Each window and partial component has corresponding control logic located in the js/ directory and css style rules located in the css directory. The js logic is fully documented and implemented in accordance to best coding and security practices. See each module for more information.

Partials logic and style are located in the partials subdirectory under js and css accordingly

## Release engineering

electron-builder is used to build binaries for the Windows, MacOS, RedHat Linux, and Debian/Ubuntu Linux platforms. See the README document for instructions on how to use this tool to build the source code for the various systems