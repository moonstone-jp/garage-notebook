# Garage Notebook — specification

This specification describes the finished form of Garage Notebook. It sets out what the screen looks like, how photographs are received, how the vehicle is worked out, how maintenance is counted, and how notices are given. Each rule is written as an agreement — "this is how it is done" — together with the reason for it and both a good example and a bad example. The user's Muse builds towards this finished form, and when the building is done, compares the result with the reference screens and puts right anything that is out of line.

The name in the nine languages is as follows. In Japanese it is 愛車手帳, in English Garage Notebook, in German Garagen-Notizbuch, in Spanish Cuaderno del garaje, in French Carnet du garage, in Italian Quaderno del garage, in Korean 차고 수첩, in simplified characters 车库手帐, and in traditional characters 車庫手帳.

The line "Working out your fuel consumption every time you fill up gives you a reason to keep the record going" is written only in the words that accompany publication. It is not written anywhere on the screen. The screen is kept easy to look at, does not explain too much, and is thought about simply.

## 1. The overall shape

- Two wheels and four wheels are used in one and the same form. Scooters go into the same form as well. There is no separate version for cars and for motorcycles.
- More than one vehicle can be registered. Each screen shows one vehicle, and switching is done with tabs. If the vehicles grow too many for tabs, a choosing form may take their place, but one vehicle on each screen is kept.
- The base colours of the screen are natural off-white and green. For each vehicle, only an accent colour may be matched to the manufacturer's colour or the colour of the bodywork. The whole screen is never turned into the manufacturer's colour. The accent takes effect only where the accent belongs: the mark on the tab, the line beneath the odometer reading, the photograph button, and places of that kind. The colour for a vehicle can be chosen when it is registered.
- The screen is arranged so that headings, numbers, and photographs carry the meaning. Sentences of explanation are not lined up on the screen.
- Numbers and bars are made from the actual records and from nothing else. No instrument that merely looks as though it moves, and no display that does not agree with the records, is put on the screen.

Good example: one vehicle appears large on each screen, with the odometer reading, the most recent fuel consumption, the average fuel consumption, and the next maintenance task side by side, and the photograph button below, always in the same place.
Bad example: every vehicle is lined up small on one screen, there is a great deal of explanatory text, and the photograph button changes its place from vehicle to vehicle.

## 2. What the screen contains

The screen for one vehicle shows the following.

- The vehicle tabs, and the entrance for registering a vehicle, marked "+ Vehicle".
- The name of the vehicle, its kind (car, motorcycle, or scooter), whether it was bought new or used, and the date it was registered.
- A large odometer reading, with the accent-coloured line beneath it.
- The most recent fuel consumption, the average fuel consumption, and the next maintenance task (the name of the part, and how many kilometres or days remain, or, if the time has passed, by how many kilometres or days it has passed).
- The number of fill-ups, the total volume, the total amount of money, and the date of the previous fill-up.
- A part that is past its time is shown in a band of a colour that stands out. The name of the part, the distance or number of days by which it is overdue, and the guide figure are shown.
- The maintenance list. For each part, the remaining distance or number of months, whether it is provisional or confirmed, and, if its time has passed, that fact.
- A large photograph button below. Its wording takes the form "Photographs of the receipt and the meter", and it sits in the same place on the screen of every vehicle.
- Put a "Settings" button at the top right of the screen. Put the language choice only inside the settings screen, not at the top of the screen. There is only one language setting.

The list of fuel records and the list of maintenance records can also be seen from the screen of the same vehicle. Records can be corrected and deleted. A fill-up that was not a full tank can be marked as such, and its volume is carried over to the next full-tank fill-up when fuel consumption is worked out.

## 3. The photograph entrance

Photographs can be registered from the Space screen or in chat. Both go into the same records.

The photograph entrance on the screen follows this flow.

1. At first, only "Take a photograph" and "Choose a photograph" are shown. The fields below appear when what was read is known.
2. Whether a photograph shows the meter or the receipt is judged by looking at the photograph on this side. The person using it is not made to choose.
3. Either photograph may be handed over first. No order is imposed.
4. If the meter is read first, the screen says: "Now add a photograph of the receipt from when you filled up." If the receipt is read first, the screen says: "Now add a photograph of the meter."
5. Once both are there, fields appear showing what was read. The fields are the date of the fill-up, the odometer reading, the volume filled, the amount of money, the price for each litre, the kind of fill-up (whether the tank was filled completely), and a note. Only what could be read is filled in, and everything can be corrected.
6. With only one photograph, "Record with just this" brings what could be read into the fields so that it can be recorded.
7. If the person presses "OK" with only a meter photograph, do not make it a fuel record. Ask "Maintenance?" and then ask what was done. Keep the maintenance they describe as a service record together with the odometer reading and the date. For example, keep tyre pressures front and rear in kilopascals, or that the engine oil was changed, exactly as described; when the part can be identified, use it to restart that part's counting. Never mix this into the fuel records.
8. Where the reading is not confident, nothing is decided on a guess; the person is asked again. If reading one photograph fails, the values from the other are kept.

Before a photograph is sent, reduce it so that its long side is at most 1280 pixels. Read photographs one at a time. Try the reduction in two different ways. If both fail, do not send the original large photograph; show guidance on the spot so that the record can be continued by typing the values in by hand. Even if one photograph fails, keep the values read from the other. Photographs of the receipt and the meter are read, recorded, and then discarded; they are not stored. All that remains is the data: the date, the odometer reading, the volume, the amount of money, the price for each litre, whether the tank was filled completely, a note, and what maintenance was done. This is because keeping the photographs means they are all loaded when the screen opens, which makes it slow to start.

The same flow applies when photographs arrive in chat. Whether one shows the meter or the receipt is judged, the missing one is asked for, and once both are there, the result is confirmed and recorded.

Good example: handing over two photographs is enough for the vehicle to be worked out, the fuel consumption to appear, and the maintenance notices to show on that vehicle's screen.
Bad example: choosing fields for "receipt photograph" and "meter photograph" are lined up from the start, every empty input field is on display, and sorting and typing fall to the person using it.

## 4. Working out which vehicle it is

When the odometer reading becomes known from a photograph, which vehicle it belongs to is worked out. The signals, in order of strength, are as follows.

1. Closeness to the odometer reading in the previous record, and whether the increase makes sense.
2. The size of the volume filled. A motorcycle takes little; a car takes a lot.
3. The appearance of the meter.

When the signals agree, the fill-up is recorded against that vehicle without asking, the fuel consumption is worked out, the screen switches to that vehicle, and its maintenance notices are shown. A question is asked only when things are genuinely unclear — for example, when two vehicles have close odometer readings, or when the photograph cannot be read.

If no vehicle matches, the person is asked whether it is a new vehicle. If it is, they are asked for its name and registration begins. The same form applies when the model in the photograph differs from the models already registered.

When the last digit of the meter is halfway through turning, or cannot be read, it is taken to be 5. When it can be read, the digit that was read is used. Neither fuel consumption nor the maintenance notices change because of that last digit, so it is never settled without confidence.

## 5. Registering a vehicle and researching the model

At registration, once the model has been asked, the first thing done is to research what that model has, what it does not have, and when each part is due for replacement. This is the heart of registration.

- The manufacturer's handbook is researched first. If it cannot be found, the facts are confirmed from parts listings and maintenance records.
- A part that cannot be verified is not assumed to be present; it is either placed provisionally or the person using the notebook is asked about it. Figures from a different year or a different generation are never applied just as they stand.
- The researched list is shown to the person, who is asked: "Tell me if there is anything you do not need. Tell me, too, if there is anything you would like added." The list is put right and confirmed before anything begins. The list keeps growing out of the maintenance records; the first list is not the finished form.
- When the model cannot be identified, parts can be set up by hand. Not being able to identify the model is never a reason to stop.
- At registration, the accent colour for that vehicle — the manufacturer's colour or the colour of the bodywork — can be chosen.

A photograph of the vehicle registration document may serve as the entrance to registration. Only the model, the year, and the type designation are read; the name, the address, the vehicle identification number, the registration number, and anything of that kind are not stored. The photograph itself is not stored either.

Good example: the model is asked and researched, and the list is shown with words such as "This model has no oil filter. It has two air filters", and what is not needed and what is wanted are asked about before the list is confirmed.
Bad example: the same list of parts is applied to every model, and replacement times are counted even for parts that are not there.

## 6. Counting maintenance (confirmed and provisional)

Maintenance has only two states: confirmed and provisional.

- Confirmed: the date and the odometer reading of the previous maintenance are known.
- Provisional: they are not known, and counting runs from the day of registration.

For a vehicle bought new, every part is counted as confirmed from the day it was delivered. For a used vehicle, counting starts provisionally from the day of registration. It is never treated as though maintenance had just been done. Counting always begins behind the scenes. The form in which no notice ever appears, however many tens of thousands of kilometres pass without maintenance, is not allowed.

- For a provisional part, an early request for confirmation appears as its time approaches. When a maintenance record or a photograph arrives, that part alone becomes confirmed.
- If the real replacement point passes while a part is still provisional, the alert is a serious one. It is never quietly overlooked.
- A confirmed part, too, is announced as its time approaches, and announced strongly once its time has passed. The further the overdue distance grows, the stronger the words become.
- When a maintenance record is entered, a photograph of the meter at that moment is asked for. In this way, the provisional parts of a used vehicle turn confirmed one record at a time.
- Replacement timing is judged by whichever comes first: distance or period of time.

Examples of parts are as follows. Shared by cars and motorcycles are engine oil, oil filter, coolant, brake fluid, air filter, spark plug, tyres, and battery. Belonging to cars alone are transmission oil, cabin air filter, differential oil, and things of that kind. Belonging to motorcycles alone are chain, drive belt, and things of that kind. What a model has, what it does not have, and when each part is due differ from model to model. They are settled by the research in chapter 5.

Tyres are kept separately for the front and the rear, because on a scooter the rear wears sooner, and on a car the positions are swapped around. Judgement rests on the remaining tread, the number of years in use, and the distance travelled. A photograph of the week and year of manufacture on the side of the tyre, and of the tread, is useful. Checking the air pressure is brought to mind at fill-up time, because air pressure falls month by month and affects fuel consumption as well.

## 7. Notices in the main chat

When the time comes, the person is told not only on the screen but also in the main chat.

- A notice takes the form in which the server side of the Space sets work in motion at the moment of the operation itself. Judgement happens at the very moment a record changes: when a fuel record is added, when a maintenance record is added, when a vehicle is registered, when the odometer reading becomes known from reading a photograph, and at moments of that kind.
- There are three stages of notice: when the time is approaching (within 500 kilometres of the guide figure, or within 30 days of it), when the time has passed, and the serious alert when the time has passed while the part is still provisional.
- A provisional part is announced, as its time approaches, as a request for confirmation. If the real replacement point passes without any record arriving, the alert is a serious one.
- For the same vehicle, the same part, the same stage, and the same guide figure, the notice is not given again and again. A record of what has been announced is kept on the server side and used for the judgement. When a maintenance record arrives and the guide figure moves on to the next one, the new guide figure is announced afresh.
- The destination of the notice is that person's main chat. The arrangement never has the identifier of one particular person fixed into it. The destination is either held as a setting or handed to the work that is set in motion.
- The words of a notice include the name of the vehicle, the name of the part, how many kilometres or days remain, or, if the time has passed, by how many kilometres or days it has passed, and whether the part is provisional or confirmed. No abbreviations are used. Part names appear in everyday words.
- For a part whose timing is set by date, the approaching time is announced at the moment of the operation, and the work that is set in motion also prepares a notice for the guide date itself, so that it can be announced on that day too. This is never turned into a patrol.

Good example: "The engine oil on your scooter is 120 kilometres past its replacement point. The guide figure was 12,000 kilometres" is announced once, and not repeated until the stage changes.
Bad example: the same notice is sent every time the screen is opened, or it is picked up by a patrol that goes and looks at intervals of time.

## 8. Languages, units, and currency

- Part names appear in the everyday words of each country. In English they are air filter, oil filter, cabin air filter, spark plug, brake fluid, coolant, battery, chain, and drive belt. They are never replaced with invented paraphrases. No abbreviations are used.
- The unit for distance (kilometres or miles) and the unit for volume (litres or gallons) can be changed separately. The currency can also be changed. Stored distances are kept in kilometres and stored volumes in litres, and the change is made in the display. When the display is in miles or gallons, values read from photographs, values entered by hand, and values corrected by hand (the odometer reading, the amount of fuel, and the distance for a part's replacement time) are received as values in the unit being displayed, converted into kilometres and litres, and then stored. A number in the displayed unit must never be stored as it stands as kilometres or litres. Each entry field shows the unit now in use. When the unit written in a photograph or the unit of the meter differs from the display, conversion is made from that unit. When the unit is not known, the value is received as a value in the displayed unit.
- An amount of money is stored with each record, together with the currency that was chosen when that record was entered. The amount and the unit price of a new record are stored as amounts in the currency chosen at the time of entry. Changing the currency setting does not convert the amounts and unit prices of records that already exist; they are shown in the currency in which they were recorded. The symbol must never be changed while the number stays the same. Totals are shown separately for each currency, and amounts in different currencies are never added together.
- The way fuel consumption is expressed is a settings screen item, chosen from kilometres for each litre, litres for each 100 kilometres, and miles for each gallon. If a choice remains from before the update, that choice is kept and is not deleted. If there is no choice, the first value is miles for each gallon when the unit for distance is miles and the unit for volume is gallons; litres for each 100 kilometres when the units are kilometres and litres and the country is a European country, China, Canada, Australia, or New Zealand; and kilometres for each litre otherwise. Changing the units for distance and volume does not by itself change the chosen way of expressing fuel consumption.
- Everything shown on the screen (headings, buttons, settings, part names, the list of parts, and the notes from reading photographs) appears in the chosen language, and when the language is changed, all of it changes. Put the language choice only inside the settings screen, not at the top of the screen. There is only one language setting. The order of the settings screen items is language, the unit for distance, the unit for volume, the way fuel consumption is expressed, currency, automatic updating, "Check for updates", and showing the version. Do not show an item for copying diagnostic information or a settings item for stopping automatic error notices on the screen.

## 9. Records and calculations

- A fuel record holds the date, the odometer reading, the volume, the amount of money, the price for each litre, whether the tank was filled completely, and a note. It does not include the photographs of the receipt and the meter: once a photograph has been read and recorded, it is discarded and not stored, and only this data remains.
- Fuel consumption is worked out over the stretch between full-tank fill-ups. The volume of a fill-up that was not a full tank is carried over to the next full-tank fill-up.
- A maintenance record holds the date, the odometer reading, what was done, and the amount of money. It does not include a photograph of the meter or anything of that kind: once a photograph has been read and recorded, it is discarded and not stored. A record that names a part makes the notice for that part confirmed, and counting for that part starts again from that record. Only when a maintenance record already exists with the same vehicle, date, odometer reading, content, amount, and currency is the existing record shown and the user asked whether to add another. The content counts as the same only when the text is exactly the same after removing spaces at the beginning and end; differences in notation or wording do not count as the same. Add it only if the user chooses to add it. If the user stops, do not add it and do not start counting the maintenance timing again. Keep a way to enter the same maintenance twice on purpose.
- Photographs are not shown in the history, and there is no entrance for attaching a photograph to a record afterwards. When an update brings an existing installation to this form, photographs already stored inside are deleted. The records themselves are not deleted.
- Records can be corrected and deleted. Deleting a vehicle is arranged so that, before anything is deleted, it is clear that the records of that vehicle disappear along with it.

## 10. How it is built, with a check at each stage

The way the user's Muse proceeds takes the following form.

1. Read the documents.
2. Explain what the tool does, in words the person using it can follow.
3. Ask the questions at installation (language and country, the model of the vehicle, whether it was bought new or used, and the current odometer reading) and receive the answers.
4. Research the model, show the list, ask what is not needed and what is wanted, and confirm the list.
5. Build it, checking at each stage.
6. Once it is built, compare it with the included reference screens and put right anything that is out of line.
7. Report to the person what was built and what was put right.

## 11. About the reference screens

The reference screens are in `../../../docs/reference/`. They are samples arranged so that no personal record can be recognised. They exist so that the arrangement of the screen, the colours, the place of the photograph button, and the form of the photograph entrance can be compared. The numbers and vehicle names are those of a sample, not real records. The reference screens include the first screen, the photograph entrance, and the settings screen. The reference screens for the settings screen are `settings-ja.jpg` and `settings-en.jpg`.

The agreement about enlarging and shrinking: the arrangement of one vehicle on each screen does not fall apart on a smartphone or on a wide screen. The relationship between the tabs, the odometer reading, the fuel consumption, the next maintenance task, and the photograph button is kept. The photograph button stays in the same place, below.

## 12. Muse Lab Framework and the values specific to this product

This product follows Muse Lab Framework (`COMMON.md`, version 1.2.11).
The version of the framework it follows is 1.2.11.
Where Muse Lab Framework and this specification disagree, Muse Lab Framework prevails. The common form for versions, checking the version and
updating, errors and the operation log, automatic error notices,
languages, installation, data, the screen and checking follows
Muse Lab Framework. Only the values specific to this product are written
here.

| Value | The value for Garage Notebook |
|---|---|
| Product name (for codes) | `garage_notebook` |
| Address of the place of distribution | https://github.com/moonstone-jp/garage-notebook |
| Where the version is checked | `version.json` at the place of distribution (https://raw.githubusercontent.com/moonstone-jp/garage-notebook/main/version.json) |
| The specification of the product | Letting the user know when maintenance is due. Working out fuel consumption is the motivation for keeping the record |
| Questions asked at installation | Language and country, the model of the vehicle, whether it was bought new or used, and the current odometer reading. Whether updating is automatic is asked once, as in Muse Lab Framework |
| Settings screen items | Language, the unit for distance, the unit for volume, the way fuel consumption is expressed, currency, automatic updating, "Check for updates", and showing the version. There is only one language setting. The entrance is the "Settings" button at the top right of the screen |

The words on screen for the manual check are "Check for updates".
| Data structure, upper limit on storage, how it is taken out | Chapter 13 |
| Patrols that go and look outside | None. The version is checked only when the Space is opened and when checking by hand |
| Whether the operation log is shown on screen | It is not shown. No screen is built for it |

## 13. Data structure, upper limit on storage, how it is taken out

- Records of filling up, records of maintenance, registrations of
  vehicles, settings and the choice of language are stored inside the
  user's Space, and no upper limit is placed on the number of entries.
- Photographs are read, recorded, and then discarded without being
  stored (chapters 3 and 9).
- How the data is taken out: none. The list of records can be seen on
  screen, but no entrance for taking it out as a file is placed.

## 14. List of operations (reason codes, stages, conditions for success, upper limits on waiting time)

The common codes follow the table in Muse Lab Framework, with the
product name `garage_notebook` placed at the front. The operations
specific to this product are as follows. Success is spoken of only after
the response has been confirmed.

| Operation | Reason code (when it fails) | Stage | Condition for success | Upper limit on waiting time |
| --- | --- | --- | --- | --- |
| Making a photograph smaller | `garage_notebook.photo_read.shrink_failed` | `shrink` | A photograph whose long side is at most 1280 pixels has been obtained | 30 seconds |
| Reading a photograph | `garage_notebook.photo_read.unreadable` | `read` | The values read have gone into the fields. Where they cannot be read, the user is asked again | 120 seconds |
| Storing a record | `garage_notebook.record_save.save_failed` | `save` | The stored record is read back and the same values come back | 30 seconds |
| Researching the model | `garage_notebook.vehicle_register.research_failed` | `research` | The list of parts has been shown to the user. A part that cannot be researched is placed provisionally or the user is asked about it | 300 seconds |
| Notifying the main chat | `garage_notebook.maintenance_notify.send_failed` | `send` | That the notice arrived has been confirmed in the response. It is not duplicated for the same vehicle, part, stage and guide value | 60 seconds |

## 15. Table of acceptance conditions

| Number | Starting point | Operation | Expected result |
|---|---|---|---|
| 1 | A vehicle is registered | Hand over photographs of the receipt and the meter | The vehicle is worked out, the fuel consumption appears, and the screen switches to that vehicle |
| 2 | A vehicle is registered | Press "OK" with only a photograph of the meter | The user is asked "Maintenance?", and what they answer remains in the maintenance record |
| 3 | A record is stored | Open the screen again | No photograph is shown, and only the data of the record remains |
| 4 | A new vehicle | Give the model and register it | The list of parts is shown, and the user is asked what is not needed and what is wanted before it is confirmed |
| 5 | A used vehicle | Register it | The parts begin to be counted provisionally and are not treated as confirmed |
| 6 | There is a record whose maintenance time is approaching | Add a record of filling up | The main chat is notified once only, and it is not repeated |
| 7 | A maintenance record with exactly the same vehicle, date, odometer reading, content, amount of money, and currency already exists | The same maintenance record is about to be added | The existing record is shown and the user is asked whether to add it. If the user stops, it is not added and the maintenance timing is not counted again |
