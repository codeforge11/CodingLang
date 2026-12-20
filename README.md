# CodingLang

A programming font tailored to my personal preferences.

> **Note:** This project is still under development and is not finished yet.

## Why I made it

I kept running into the same problem: I liked different things from different fonts — the shape of certain letters in one, the digits or symbols in another. So I decided to combine what I liked into one and create my own font (configured via `private-build-plans.toml`).

## About
Created with [Iosevka](https://github.com/be5invis/Iosevka)

## Downloading & Building

Because this font can change frequently, I won't be providing pre-built font files for download. If you want to use it, you need to build it manually.

## How to build it

First of all, clone official Iosevka repo.
Then in downloaded folder:

```
    npm install
```

After that, get private-build-plans.toml file into this repo and type:

```
    npm run build ttf::CodingLang
```

At the end, all font files will be inside dist folder

## Disclaimer

This README.md file (along with continuous development assistance) was generated with the help of Gemini.