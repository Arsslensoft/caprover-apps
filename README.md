# Klavidor apps for CapRover

A [CapRover](https://caprover.com) app store with one app: [Klavidor Server](https://github.com/Arsslensoft/Klavidor-Server), the self-hosted, end-to-end encrypted server and web vault for the Klavidor password manager and authenticator.

## Install

1. In CapRover, open **Apps**, then **One-Click Apps/Databases**.
2. At the bottom, under **3rd party repositories**, add `https://arsslensoft.github.io/caprover-apps` and connect it.
3. Pick **Klavidor Server**, give it a name and deploy.
4. Open the app's page, choose **Enable HTTPS**, then **Force HTTPS**. The web vault works only over HTTPS.
5. Open the app's `https://` address. The setup page asks for a one-time code, which is in the app's log.

Back up the file `server.key` apart from the rest of the data. If it is lost, people can't sign in any more.

The project has had no independent security audit yet, and parts of its code are written with AI tools.

The scripts that build this store come from [caprover/one-click-apps](https://github.com/caprover/one-click-apps).
