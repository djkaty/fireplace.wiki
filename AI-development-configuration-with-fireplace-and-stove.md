Fireplace provides an environment where you can write AIs using a simple API, enable them to play against each other, or - with the use of stove - play against your creations using the real Hearthstone client.

## Components

- **fireplace** - a Hearthstone game state simulator. Think of it as a black box where you can feed actions in and get game states out
- **stove** - a combined Battle.net and Hearthstone server which a real Hearthstone client can connect to
- **kettle** - a bridge which connects fireplace and stove, allowing fireplace game states to be translated into a format the Hearthstone client understands and vice versa
- **HearthSwitcher** - a Windows GUI app which allows you to configure the Hearthstone client to connect to a different server

## Pre-requisites

To develop AI and play against it, you require:

- The latest AI fork of fireplace: https://github.com/djkaty/fireplace, branch `work/master`
- The latest fork of stove: https://github.com/djkaty/stove, branch `work-master`
- The latest build of HearthSwitcher: https://github.com/djkaty/HearthSwitcher (do not use the release versions as they do not contain developer tools)

Set these branches as your default working trees.

The Kettle server and client are included in these repos and do not require a separate download.

Fireplace is written in Python and Stove is written in Go. To code AI, you should be familiar with Python.

**IMPORTANT!**: Wherever you see references to the official repos in the instructions below, change those references to the forks above. You **must** be using the forks for the setup to work.

**IMPORTANT!**: The Stove wiki instructions refer to installing UnityHook. This is **not** required for this development setup and you should skip that step.

Detailed Python and Fireplace installation instructions: https://github.com/djkaty/fireplace/wiki/Detailed-Installation-Instructions

Detailed Go and Stove installation instructions: https://github.com/HearthSim/stove/wiki

To use HearthSwitcher, build it in Visual Studio 2015 in Debug configuration. This will add an extra Developer Tools tab to the interface allowing you to override the default server.

## Testing your installation

Start the stove server:

`go run stove.go` (from your stove folder)

Start the kettle server:

`python kettle/kettle.py` (from your fireplace folder)

We recommend creating bash scripts (UNIX/Linux) or Start Menu shortcuts (Windows) so that you can spin these up and down quickly and set the working directory automatically.

Start HearthSwitcher, and in the Developer tab, click `Override server host` and enter `127.0.0.1`. Note that you must specify an IP address! `localhost` will **not** work.

Now click the Play button on the Play tab.

Here is what should happen:

* The Hearthstone client connects to stove and logs in (check your stove log or console output)
* Queue against the innkeeper in practice mode. Stove will connect to kettle and initialize a new game in a new fireplace Game instance (check your kettle console output)
* You can now play against the default AI

If you made it this far, congratulations! You are now ready to start AI development with fireplace!

## The Outland server

We operate a permanent stove server where you can play against AIs, and will eventually be able to upload your own AI scripts to simplify development if you do not want a local install of stove, as well as spectate AIs playing against each other.

Currently (June 2016), you can simply play against the current test AI by queuing against the innkeeper.

Use the New Account tab in HearthSwitcher to create a Hearthstone account on Outland.

**IMPORTANT**: Outland is intended only as an educational, bug testing and development tool. It is not for use by general Hearthstone players. Access must be approved by the server administrator, and as such you need an access key to create an account. Please contact the Outland server administrator to request an access key.

## Simple AI examples

Please see the file `fireplace/ai/contrib/examples.py` for examples of how to write simple rule-based AIs and to get a general feel for the fireplace API. It is recommended you create your AIs as new files in this folder.

More details to follow.
