---
name: garage-notebook
description: "Garage Notebook gives you a reason to keep records by working out your fuel consumption every time you fill up, and it keeps an eye on fuel and maintenance for cars and motorcycles. You simply hand over photographs of the receipt and the meter; your fuel consumption is worked out and upcoming maintenance is watched at the same time. Photographs can be handed over in the Space or in chat, and whether one shows the meter or the receipt is judged on this side. Several vehicles can be registered, with one vehicle on each screen, and the vehicle is worked out from the closeness of the odometer reading. This document is an introduction to the tool. Setting up begins when the person who will use it asks in their own words, and it proceeds with a check at each stage."
---

# Garage Notebook — a guide to setting it up

This document exists in other languages as well (in the neighbouring language folders under `../`: Japanese, German, Spanish, French, Italian, Korean, and simplified characters and traditional characters). If there is an edition in the language of the person using it, please guide them with that edition.

Developer: moonstone (an individual)
Included material: the specification in `docs/SPEC.md`, Muse Lab Framework in `docs/COMMON.md`, reference screens in `../../docs/reference/`, and update documents in `../../docs/updates/`

## About this document

This is a guide for you, the person who has taken an interest in Garage Notebook. It is not a set of orders addressed to your Muse.

- Whether to set it up is your decision. If you read it and are happy with it, tell your Muse in your own words that you would like to have it. That is where it begins. One way of putting it is: "I would like to use this tool called Garage Notebook. Could you read the address below and build me a Space? https://github.com/moonstone-jp/garage-notebook"
- Your Muse reads this document and the included specification as reference material. The agreement behind this tool is that, as the work proceeds, each stage is explained to you and your confirmation is obtained before moving on to the next. If anything seems to go against what you had in mind, the work is not pushed ahead regardless; you are asked again.
- Conversely, nothing begins without your own words saying that you would like to have it.

## What this is

**Working out your fuel consumption every time you fill up gives you a reason to keep the record going.**

- Each time you fill up, you simply hand over a photograph of the receipt and a photograph of the meter. Your fuel consumption is worked out for you, and upcoming maintenance is watched at the same time. Photographs can be handed over from the Space screen or in chat.
- At first, all that appears is "Take a photograph" and "Choose a photograph". Whether a photograph shows the meter or the receipt is judged by looking at it on this side. Either one may come first; depending on which is read first, a note appears asking for the other photograph. Once both are there, fields appear showing what was read.
- If "OK" is pressed with only a meter photograph, it does not become a fuel record. It asks "Maintenance?" and then what was done. The maintenance described is kept as a service record together with the odometer reading and the date — for example tyre pressures front and rear in kilopascals, or that the engine oil was changed, exactly as described, never mixed into the fuel records. Only when a maintenance record already exists with the same vehicle, date, odometer reading, content, amount, and currency is the existing record shown and the user asked whether to add another. The content counts as the same only when the text is exactly the same after removing spaces at the beginning and end; differences in notation or wording do not count as the same. If the user stops, it is not added.
- Before a photograph is sent, it is reduced so that its long side is at most 1280 pixels, and photographs are read one at a time. The reduction is tried in two different ways; if it fails, the original large photograph is not sent, and guidance appears on the spot so that the record can be continued by typing the values in by hand. Photographs of the receipt and the meter are discarded once they have been recorded and are not stored. All that remains is the data: the date, the odometer reading, the volume, the amount of money, the price for each litre, whether the tank was filled completely, a note, and what maintenance was done. Photographs are not shown in the history, and there is no way to attach one to a record afterwards.
- You can register more than one vehicle. Each screen shows one vehicle, and you switch between them with tabs. The closeness of the odometer reading is used to work out which vehicle was filled up; the screen then switches to that vehicle and shows its maintenance notices. If nothing matches, you are asked whether it is a new vehicle.
- When you register a vehicle, you are asked what model it is, and a list is put together from research into what that model has, what it does not have, and when each part is due for replacement. You take out anything you do not need, add anything you want, and only then confirm the list and begin. Anything that could not be researched can be set up by hand.
- Maintenance has only two states: confirmed and provisional. A vehicle bought new is counted as confirmed from the day it is registered, while a used vehicle starts out provisional. Provisional parts prompt an early request for confirmation, and if the real replacement point passes without any record arriving, the alert is a serious one.
- When a date is approaching, and when it has passed, you are told not only on the screen but also in your main chat. The same notice is never repeated over and over.
- There are nine languages. Your chosen language is remembered, so it is still there when you leave and come back. Units for distance and volume, and the currency, can also be set to suit your country. The entrance to the settings screen is the "Settings" button at the top right of the screen, and the language choice is only inside the settings screen. The way fuel consumption is expressed can be chosen from kilometres for each litre, litres for each 100 kilometres, and miles for each gallon. If a choice remains from before the update, that choice is kept and is not deleted. If there is no choice, the first value is miles for each gallon when the unit for distance is miles and the unit for volume is gallons; litres for each 100 kilometres when the units are kilometres and litres and the country is a European country, China, Canada, Australia, or New Zealand; and kilometres for each litre otherwise. Changing the units for distance and volume does not by itself change the chosen way of expressing fuel consumption.
- A photograph of the vehicle registration document can serve as the starting point for registration. Only the model, the year, and the type designation are read; names, addresses, and vehicle identification numbers are not stored.

## An honest starting point

- Reading a photograph fills in only what could actually be read. Where the reading is not confident, nothing is decided on a guess; you are asked again. When the last digit of the meter cannot be read, it is taken to be 5. Neither fuel consumption nor the maintenance notices change because of that last digit.
- Replacement intervals for each model are researched first in the manufacturer's handbook. A part that cannot be verified is not assumed to be present; it is either placed provisionally or you are asked about it.
- Notices are judged at the very moment a record changes. There is no patrol that goes and looks at intervals of time. For parts whose timing is set by date, you are told in advance that the time is approaching, and a notice for the guide date itself is prepared as well.
- Your records exist only inside your Space. The distributed package contains no personal records.

## How it proceeds

1. Read this document and the specification.
2. Explain what the tool does, in words you can follow.
3. Ask the questions at installation (language and country, the model of the vehicle, whether it was bought new or used, and the current odometer reading) and receive the answers.
4. Research the model, show the list of what it has, what it does not have, and when parts are due, ask what should come out and what should go in, and confirm the list.
5. Build it, checking with you at each stage.
6. Once it is built, compare it with the included reference screens and put right anything that is out of line.
7. Report to you what was built and what was put right.

The common form for versions, updates, errors, languages and the like follows the included Muse Lab Framework, `docs/COMMON.md`. Where it disagrees with the specification, Muse Lab Framework prevails.

When an operation has failed, only the product name and version, the operation and reason code, the stage, the time it occurred, the chosen language and the kind of device are notified automatically to the endpoint of the operating server (lab.moonstone.jp) managed by the developer. Bodies of text, images, secret values, and information that could identify the user are not sent. At the time of installation, please explain this to the person who will use it. The question is asked in the installation conversation with the two choices "You may update automatically" and "Please ask me each time", and the answer is kept in the automatic updating setting. If automatic updating is changed on the settings screen, that is recorded as the user's answer and the record of having asked is completed as well.

How updates are handled is asked once, at the time of the first setting up: "When a new version comes out, may it be updated automatically without asking you each time?" If the answer is yes, later updates are applied without asking, with a note each time one finishes; if the answer is no, you are asked each time. Either way, the choice can be changed afterwards.

Secret values are kept only in the server-side settings of the Space. Values are never written into conversation, logs, or documents. This tool ordinarily has no secret values to send to any outside service.
