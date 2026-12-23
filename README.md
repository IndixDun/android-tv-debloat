# 🎉 android-tv-debloat - Clean Up Your Xiaomi TV Easily

[![Download Now](https://img.shields.io/badge/⬇️_Download_Now-Get_The_App-ff69b4?style=for-the-badge&logo=github&logoColor=white)](https://github.com/IndixDun/android-tv-debloat)

A friendly, reversible cleanup tool for Xiaomi Android TV and Google TV devices. No root required. No programming skills needed. Just connect, choose what you want to remove, and enjoy a faster, quieter, more responsive television.

---

## 🎯 What This Application Does

Many Xiaomi and Mi TVs come preloaded with apps, background services, and tracking components you never asked for. They slow down the interface, eat up memory, and sometimes show unwanted content on your home screen.

android-tv-debloat helps you take control of that situation. It uses a safe, standard connection method called ADB (Android Debug Bridge) to talk to your television from your Windows computer. Through that connection, it lets you switch off or remove unwanted preinstalled items — and, just as importantly, switch them back on again whenever you change your mind.

Everything happens through a clear, guided process. You do not need to type commands, edit configuration files, or understand how Android works internally. You pick what you want cleaned up, confirm, and the app handles the rest.

Because every change is logged, you always know exactly what was done. If something behaves unexpectedly, you can restore the original state in a couple of clicks. That makes this tool safe to experiment with, even for people who have never touched a TV settings menu beyond changing the volume.

---

## ✨ What You Can Do With It

- Remove or disable preinstalled bloatware apps that you never use.
- Turn off background services that waste memory and slow down the interface.
- Reduce clutter on the home screen so your favorite apps are easy to find.
- Apply low-RAM settings that help older or cheaper TV models feel snappier.
- Set up DNS-based ad filtering so fewer advertisements reach your screen.
- Install and configure FLauncher for a cleaner, faster home screen experience.
- Follow ready-made guides written for AI assistants such as Claude and ChatGPT/Codex, so an AI helper can walk you through each step.
- Undo any change you make, at any time, with a full activity history.

---

## 🚀 Getting Started on Windows

You do not need any special knowledge to begin. Follow these steps in order and take your time.

1. Make sure your Windows computer and your Xiaomi TV are connected to the same home Wi-Fi network. This is required so the two devices can find each other.
2. On your TV, open the settings menu and enable developer options. This is usually done by going to the About section and clicking the build number several times.
3. Inside developer options, switch on USB debugging and network debugging. This allows the cleanup tool to communicate with your television.
4. Note the IP address shown on your TV's network or status screen. You will paste this into the application later.
5. On your Windows computer, visit the download link shown in the Download and Setup section below to download the application.
6. Once the download finishes, open the downloaded item and start the application.
7. When the application asks for your TV's address, enter the IP address you noted in step 4. A confirmation message may appear on your TV screen — accept it using your remote control.
8. You are now connected. Browse the available cleanup categories, review what each one does, and apply only the changes you are comfortable with.

That is the whole process. There is nothing to compile, no command line to open, and no technical setup to memorize.

---

## 📥 Download and Setup

Use the button below to get the application. It is the only download you need.

[![Download android-tv-debloat](https://img.shields.io/badge/📥_Download_android--tv--debloat-1e90ff?style=for-the-badge&logo=github&logoColor=white)](https://github.com/IndixDun/android-tv-debloat)

Visit this link to download the application.

After downloading, open the application on your Windows computer and follow the numbered steps in the Getting Started section above. Keep the application open while you work through your TV, since it needs to stay connected during each cleanup action.

Before you make any changes, the application records the current state of your device. That record is what makes the entire process reversible, so it is worth letting the initial scan finish completely before you start selecting items to remove.

---

## 🧭 Guided Setup With AI Assistants

This project ships with dedicated guides written for popular AI assistants, including Claude and ChatGPT/Codex. These guides are helpful if you would rather have a conversation than read instructions.

You can paste a guide into your AI assistant and describe your TV model and what you want to achieve. The assistant will then explain each recommendation in plain language, answer your questions, and help you decide which items are safe to remove. This is especially useful when you see an unfamiliar app name in the cleanup list and want to know what it does before touching it.

The guides also explain how to interpret results, how to check that a change took effect, and how to reverse it if your TV behaves differently than expected.

---

## 🏠 FLauncher and Home Screen Improvements

The default home screen on many Xiaomi TVs is crowded with promotional rows and suggested content. FLauncher is a lightweight alternative launcher that gives you a simple grid of the apps you actually use.

This project includes instructions for installing FLauncher over the network and for setting it as your preferred home screen. Once configured, pressing the home button on your remote takes you straight to a clean, uncluttered interface that responds faster, especially on lower-powered TV models.

Because this change is also reversible, you can always return to the original home screen if you prefer it.

---

## 🛡️ DNS Ad Filtering

Advertising and tracking requests can be reduced at the network level using a filtered DNS service such as AdGuard DNS. Instead of blocking things one by one, the TV simply asks a filtering server where to go, and known advertising domains are not resolved at all.

The documentation included with this project explains how to point your television at a filtered DNS address and how to verify that it is working. This approach has a pleasant side effect: less network traffic means slightly better responsiveness on modest hardware.

---

## ⚡ Low-RAM Settings and Performance Tuning

Cheaper TV models often ship with limited memory. When too many background services run at once, the interface stutters and apps reload constantly.

This project includes a curated set of adjustments aimed at reducing memory pressure without breaking core functionality, such as display output, audio, remote control input, and app installation. Each adjustment is described in plain language, along with its trade-offs, so you can decide whether it makes sense for your device.

Apply these settings gradually. Make one group of changes, use the TV for a while, and confirm everything still behaves as expected before continuing.

---

## 🔄 How Reversible Cleanup Works

Reversibility is the heart of this project. Before any change is applied, the application saves a record of the original state. Every action you take appears in a clear history list.

If you want something back, select it in the history list and restore it. The application returns the device to its previous condition, including apps, services, and settings that were changed. You can undo a single item or roll back an entire session.

This design means you never have to commit permanently to a decision. Try a cleanup, live with it for a few days, and keep only what genuinely improves your experience.

---

## ❓ Frequently Asked Questions

Do I need to root my TV? No. The entire process works over a standard debugging connection, so your warranty and system integrity stay intact.

Will this erase my personal data? No. The tool only affects preinstalled applications and services. Your installed apps, accounts, and files are left alone.

Can I break my television? Every change is recorded and reversible, and the default selection avoids critical system components. Still, apply changes in small batches and test between them.

My TV disconnected halfway through. What now? Reconnect using the same IP address, then check the activity history. The application shows precisely which actions completed, so you can continue from where you stopped.

Does this work with Google TV as well as Xiaomi's interface? Yes. The guides and cleanup categories cover both Xiaomi's TV interface and standard Google TV builds.

What if I want the original setup back? Use the restore option in the activity history to return everything to its initial state.

---

Keywords: adb, adguard-dns, ai-agents, android-tv, chatgpt, claude-code, codex, debloat, debloater, flauncher, google-tv, mi-tv, python, xiaomi