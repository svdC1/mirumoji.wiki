
# Using Zrok To Create an HTTPS URL

### When do I need to do this ?

> You will need to do this if you want to access the `Clip Saving` functionality and when you want to `Record Audio via Stream` directly on the application **while accessing it on a different device in your network through your computer's IPv4**. The `Transcribe` page can still work without doing this but you'll have to provide an audio file, or use the `Record Video` functionality on IOS, for example, when clicking the `Upload File` button.

### Why is this necessary ?

> Even though the application is already available at your computer's IPv4 at port 4173, **since the Nginx server is configured only with HTTP, the connection will be deemed unsafe by browsers when you're accessing it outside of your localhost**, as in other devices in the network. **This breaks fundamental functionality like recording audio for transcription and saving clips from the video player** because browsers will hide the APIs the frontend uses for these features in unsafe connections. Specifically, the [`getUserMedia`](https://developer.mozilla.org/en-US/docs/Web/API/MediaDevices/getUserMedia) and the [`HTMLMediaElement.captureStream`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLMediaElement/captureStream) **which are used for accessing your device's microphone and to record the clip of the currently playing video respectively.**

### Proposed Solution

> The solution is to **use HTTPS to make the connection safe when you want to access the application from another device**. There are numerous services you can use to achieve this without much extra configuration, but we recommend **[`Zrok`](https://zrok.io/) since it's open-source and offers a fast and efficient SaaS implementation with 5Gb of traffic free per day which works on all platforms.**

### Self Hosting (Optional)
> Zrok also **offers you the ability to run a completely self-hosted version of the application if you don't want to use the SaaS**. Since the free quota of 5Gb per day is more than enough for most users, and for the sake of simplicity, **this guide instructs you on running the SaaS pre-configured version. If you'd like to set up the self-hosted version on your own you can access their [`Self Hosting Guides`](https://docs.zrok.io/docs/category/self-hosting/)**

---

## Prerequisites

> Your application is running in Docker and is reachable at your [`localhost`](http://localhost:4173).

---

## Installation

### **Install Zrok**

> open the [`Zrok Website`](https://docs.zrok.io/docs/getting-started). You can read information about the service there and find the download and instructions for your system. 

### **Create a Free Account**

> In the [`Getting Started`](https://docs.zrok.io/docs/getting-started) page, you’ll see options for Self-Hosting the service or using the SaaS implementation. This guide is for the SaaS implementation. Click on [`Create an Account`](https://myzrok.io/)

### **Activate the CLI Once**

> After you create an account and verify your email, you’ll receive a token. 

> After downloading the Zrok binary for your platform, you’ll need to run this command once to store the token which allows connection with your account

   ```bash
   zrok enable <PASTE‑YOUR‑TOKEN>
   ```

---
## Starting the Service

### Start a Share with Basic‑Auth
> By running the command below, Zrok will proxy all requests between the generated HTTPS website, which devices like IOS can trust automatically and expose the APIs the frontend needs.

```bash
# Replace user:pass with any credentials you like
zrok share public 4173 --basic-auth user:pass
```

> Setting up this `user` and `password` is optional. However, even though the URL is random and the chance of it accidentally getting found out by someone on the internet is minimal, this extra step to dismiss snoopers is recommended since the app will be globally available.

> The command will give you a random URL like `https://curly‑iguana‑27.share.zrok.io
` which you can access from anywhere.

> The first time you access you’ll see a Zrok page called an [`Interstitial`](https://docs.zrok.io/docs/guides/self-hosting/interstitial-page/) which is there for safety and to warn users that this is a Zrok Proxy. You can just click a button to dismiss it.

> After that, you’ll be prompted for you `user` and `password` you set up in the last step.

> After inserting them you’ll be allowed to access the app over HTTPS.


> Leave this terminal **open** while you need access from other devices.

### Access From Any Device

> Open the URL
> Enter the `**username**` and `**password**` you chose.

> With this you have a password protected, working HTTPS which is accessible even outside your local network. The free tier allows **5 GB of traffic per 24 h** and auto‑resets each day. You can check your usage at the [`Zrok Dashboard`](https://myzrok.io/dashboard)

---

## Stopping the Service

> Press **Ctrl +C** in the zrok window. The link stops working instantly. Run the share command again any time to get a fresh URL.

---