# Garage Notebook

This notebook is also available in other languages: [日本語](../../README.md) / [Deutsch](../de/README.md) / [Español](../es/README.md) / [Français](../fr/README.md) / [Italiano](../it/README.md) / [한국어](../ko/README.md) / [简体字](../zh-Hans/README.md) / [繁體字](../zh-Hant/README.md)

**Working out your fuel consumption every time you fill up gives you a reason to keep the record going.**

Garage Notebook keeps an eye on fuel and maintenance for your cars and motorcycles. Each time you fill up, you simply hand over a photograph of the receipt and a photograph of the meter. Your fuel consumption is worked out for you, and upcoming maintenance is watched at the same time. Photographs can be handed over from the Space screen or in chat. Whether a photograph shows the meter or the receipt is judged on this side, so you can send either one first.

You can register more than one vehicle. Each screen shows one vehicle, and you switch between them with tabs. The closeness of the odometer reading is used to work out which vehicle was filled up; the screen then switches to that vehicle and shows its maintenance notices. When you register a vehicle, you are asked what model it is, and a list is put together from research into what that model has, what it does not have, and when each part is due for replacement. You take out anything you do not need, add anything you want, and only then confirm the list and begin.

- Two wheels and four wheels work in one and the same form. Scooters belong here too.
- Maintenance has only two states: confirmed and provisional. A vehicle bought new is counted as confirmed from the day it is registered, while a used vehicle starts out provisional. If the real replacement point passes while a part is still provisional, the alert is a serious one.
- When a date is approaching, and when it has passed, you are told not only on the screen but also in your main chat. The same notice is never repeated over and over.
- There are nine languages: Japanese, English, German, Spanish, French, Italian, Korean, simplified characters, and traditional characters. Your chosen language is remembered, so it is still there when you leave and come back. Units for distance and volume, and the currency, can also be set to suit your country.
- Part names appear in the everyday words of each country. In English that means air filter, oil filter, cabin air filter, spark plug, brake fluid, coolant, battery, chain, and drive belt.
- A photograph of the vehicle registration document can serve as the starting point for registration. Only the model, the year, and the type designation are read; names, addresses, and vehicle identification numbers are not stored.
- Photographs of the receipt and the meter are read, recorded, and then discarded; they are not stored. All that remains is the data: the date, the odometer reading, the volume, the amount of money, the price for each litre, whether the tank was filled completely, a note, and what maintenance was done. Photographs are not shown in the history, and there is no way to attach a photograph to a record afterwards. Before a photograph is sent, it is reduced so that its long side is at most 1280 pixels, and photographs are read one at a time.

Your screen is built as a Space in Muse. Your Garage Notebook simply joins the Muse you already use, so there is no separate application to install.

Published by moonstone (an individual publisher)
Licence: Apache License 2.0 (the `LICENSE` file included in the package)

> Muse is a service of Meta. Garage Notebook is an unofficial tool made by moonstone as an individual, and it has no connection with Meta.

## How to set it up

Please start by reading the guide written for the person setting it up.

- **Setting-up guide: [SKILL.md](SKILL.md)**
- The details of how it is built are in the specification, which describes the finished form: [docs/SPEC.md](docs/SPEC.md). Reference screens are in [../../docs/reference/](../../docs/reference/).

Setting up begins when you, the person who will use it, tell your own Muse in your own words that you would like to have it. For example, you might say something like this:

> I would like to use this tool called Garage Notebook. Could you read the address below and build me a Space?
> https://github.com/moonstone-jp/garage-notebook

Your Muse will then build the screen as your Space, checking with you at each stage along the way.

## How to take the package in

This package is distributed in the Agent Skills form, with `SKILL.md` as its entrance.

Place the whole folder that contains `SKILL.md` in the skills folder of your own agent. The name of that folder differs from one agent to another. Keep the `docs/` folder beside it and the `../../i18n/` folder at the top of the package alongside it, without changing how the folders are arranged.

## What is inside

| Location | Contents |
|---|---|
| `SKILL.md` | The entrance written for people: what the tool is and the agreements behind it |
| `docs/SPEC.md` | The specification (a description of the finished form: the screen, the photograph entrance, working out which vehicle it is, counting maintenance, the shape of notices, languages and units, and the steps for rebuilding and distributing it) |
| `docs/COMMON.md` | The Common Chapter (the same wording in every product: the common form for versions, updates, errors, languages and the like) |
| `../../docs/reference/` | Reference screens (samples arranged so that no personal record can be recognised) |
| `../../docs/updates/` | Documents for updating from one version to the next (the complete current form of whatever has changed) |
| `../` | The editions in the other languages (entrance, specification, Common Chapter and update documents) |
| `../../version.json` | The current version |
| `../../CHANGELOG.md` | The record of changes |

## About versions

The version is published in `version.json`, and the record of changes is kept in `CHANGELOG.md`.

## About the error notices

When an operation has failed, only the product name and version, the operation and reason code, the stage, the time it occurred, the language of the screen and the kind of device are notified automatically to the common receiving point on the operating side (lab.moonstone.jp). Bodies of text, the other person's name, images, secret values, addresses and locations, and information that could identify the user are not sent. The notices can be stopped on the settings screen (the default is to send them).

If you run into trouble, please first use copying diagnostic information on the settings screen. The place to enquire is the place of distribution, https://github.com/moonstone-jp/garage-notebook.
