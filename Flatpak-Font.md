# 🛠️ Flatpak Font Troubleshooting Guide

Flatpak on some versions of Linux distributions do not correctly pick up system font configurations, which can lead to missing glyphs, incorrect font fallback, or poor CJK (Chinese / Japanese / Korean) rendering in Readest.

This page documents a workaround for fixing font issues in the Flatpak version of Readest.


## Symptoms

You may experience one or more of the following:

- Chinese / Japanese / Korean characters not rendering correctly
- Incorrect fallback fonts
- Fonts looking different from other native apps
- Language-specific typography rules not applied


## Root Cause

Flatpak apps run in a sandbox and **do not automatically inherit the host system’s Fontconfig rules** from:

- `/etc/fonts/conf.d`
- `~/.config/fontconfig`

Even though system fonts are visible inside the sandbox, the **font configuration logic is not**, which causes incorrect font matching and fallback behavior.


## ✅ Working Solution (Recommended)

### 1. Create Readest’s Fontconfig Directory

```bash
mkdir -p ~/.var/app/com.bilingify.readest/config/fontconfig
```


### 2. Copy System Language Font Configuration into Readest

For Chinese (Simplified) language selector rules:

```bash
cp /etc/fonts/conf.d/*-language-selector-zh-cn.conf \
   ~/.var/app/com.bilingify.readest/config/fontconfig/fonts.conf
```

> 💡 You may adjust the wildcard to match your locale, for example:
>
> - `*-language-selector-zh-tw.conf`
> - `*-language-selector-ja.conf`
> - `*-language-selector-ko.conf`


### 3. Refresh Font Cache Inside the Flatpak Sandbox

```bash
flatpak run --command=fc-cache com.bilingify.readest -fv
```

This regenerates the font cache **inside Readest’s sandbox**, ensuring the new configuration is applied.


### 4. Restart Readest

Close and reopen Readest to apply the changes.

```bash
flatpak run com.bilingify.readest
```