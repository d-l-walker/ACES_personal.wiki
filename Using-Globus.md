# Contents
* [Getting started](https://github.com/ACES-CMZ/reduction_ACES/wiki/_new#getting-started)
* [Transferring data](https://github.com/ACES-CMZ/reduction_ACES/wiki/_new#transferring-data)

# Getting started
### Joining & navigating
The first step is to give Adam your email address. Once added, you will receive an invitation to our `ACES` group. Follow the link and register to join the group. Once this has been approved, you should see `ACES` under the `Groups`. If you navigate the the "Endpoints" tab, you should see `ACES-HPG`.

To navigate the directories containing ACES data and related products, go to `File Manager > Collection:ACES-HPG > Path:/` and you should see this:

![](https://github.com/d-l-walker/ACES_personal/blob/main/wiki_images/Screenshot%202022-02-02%20at%2017.01.34.png)

### Setting up a personal endpoint
In order to download and upload files you need to set up a personal endpoint on the machine that you will be using to inspect/reduce the data. The installation instructions can be found here: [https://docs.globus.org/how-to/globus-connect-personal-linux/#globus-connect-personal-cli](https://docs.globus.org/how-to/globus-connect-personal-linux/#globus-connect-personal-cli). To summarise, you should run the following from the command line:

`wget https://downloads.globus.org/globus-connect-personal/linux/stable/globusconnectpersonal-latest.tgz`

`tar xzf globusconnectpersonal-latest.tgz`

`cd globusconnectpersonal-x.y.z`

`./globusconnectpersonal`

This will then take you through the steps to log in and set up your personal end point.

### Connecting your personal endpoint
Your personal endpoint needs to be online any time you want to transfer files to/from the `ACES-HPG` endpoint. This can be done via:

`./globusconnectpersonal &` (GUI)

or

`./globusconnectpersonal -start &` (no GUI)

### Using the Command Line Interface (CLI)
File transfers using Globus can be done via web browser. If you'd prefer to do things directly from the command line, you can install the CLI Python package: [https://docs.globus.org/cli/](https://docs.globus.org/cli/).

# Transferring data
### Using the web browser
To transfer a file/directory from the `ACES-HPG` endpoint to your personal endpoint:
* Go to the file manager tab and navigate to the relevant path on `ACES-HPG`
* Select the file(s) you wish to transfer and select "Transfer or Sync to ..." on the right.
* Select your personal endpoint and the destination directory, then hit the "Start >" button to initiate the transfer request.

### Using the CLI