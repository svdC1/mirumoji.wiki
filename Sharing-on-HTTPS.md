
# Using Zrok To Create an HTTPS URL

> Even though the application is already available at your computer's IPv4 at port 4173, since the Nginx server is configured only with HTTP, the connection will be deemed unsafe by browsers.

> This breaks fundamental functionality like recording audio for transcription and saving clips from the video player because browsers will hide the APIs the frontend uses for these features in unsafe connections.

> The solution is to use HTTPS to make the connection safe when you want to access the application from another device. There are numerous services you can use to achieve this without much extra configuration, but we recommend [`Zrok`](https://zrok.io/) since it's open-source and offers a fast and efficient SaaS implementation with 5Gb of traffic free per day.

> Below is a guide to setting it up on your machine after you have the application running in Docker.

---

## Prerequisites

> Your application is running in Docker and is reachable at your [`localhost`](http://localhost:4173).

---

## Installation

1. **Install zrok:**
   ```bash
   curl -L https://get.zrok.io | bash
   ```
2. **Create a free account:** open the [`Zrok Website`](https://zrok.io), click **Get Started**, and copy the `enable‑token` from the e‑mail.
3. **Activate the CLI (only once):**
   ```bash
   zrok enable <PASTE‑YOUR‑TOKEN>
   ```

---

## Start a share with Basic‑Auth

```bash
# Replace user:pass with any credentials you like
zrok share public 4173 --basic-auth user:pass
```

The command prints something like:

```
https://curly‑iguana‑27.share.zrok.io
```

Leave this terminal **open** while you need access from other devices.

## Access From Any Device
1. Open the URL
2. Enter the **username** and **password** you chose.

> With this you have a password protected working HTTPS which is accessible even outside your local network. The free tier allows **5 GB of traffic per 24 h** and auto‑resets each day. You can check your usage at the [`Zrok Dashboard`](https://myzrok.io/dashboard)

---

## Stop Sharing
Press **Ctrl +C** in the zrok window. The link stops working instantly. Run the share command again any time to get a fresh URL.

---