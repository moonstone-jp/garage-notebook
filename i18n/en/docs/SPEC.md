# Garage Notebook — specification

This specification describes the finished form of Garage Notebook. It sets out what the screen looks like, how photographs are received, how the vehicle is worked out, how maintenance is counted, and how notices are given. Each rule is written as an agreement — "this is how it is done" — together with the reason for it and both a good example and a thin example. Whoever builds it builds towards this finished form, and when the building is done, compares the result with the reference screens and puts right anything that is out of line.

The name in the nine languages is as follows. In Japanese it is 愛車手帳, in English Garage Notebook, in German Garagen-Notizbuch, in Spanish Cuaderno del garaje, in French Carnet du garage, in Italian Quaderno del garage, in Korean 차고 수첩, in simplified characters 车库手帐, and in traditional characters 車庫手帳.

The line "Working out your fuel consumption every time you fill up gives you a reason to keep the record going" is written only in the words that accompany publication. It is not written anywhere on the screen. The screen is kept easy to look at, does not explain too much, and is thought about simply.

## 1. The overall shape

- Two wheels and four wheels are used in one and the same form. Scooters go into the same form as well. There is no separate version for cars and for motorcycles.
- More than one vehicle can be registered. Each screen shows one vehicle, and switching is done with tabs. If the vehicles grow too many for tabs, a choosing form may take their place, but one vehicle on each screen is kept.
- The base colours of the screen are natural off-white and green. For each vehicle, only an accent colour may be matched to the manufacturer's colour or the colour of the bodywork. The whole screen is never turned into the manufacturer's colour. The accent takes effect only where the accent belongs: the mark on the tab, the line beneath the odometer reading, the photograph button, and places of that kind. The colour for a vehicle can be chosen when it is registered.
- The screen is arranged so that headings, numbers, and photographs carry the meaning. Sentences of explanation are not lined up on the screen.
- Numbers and bars are made from the actual records and from nothing else. No instrument that merely looks as though it moves, and no display that does not agree with the records, is put on the screen.

Good example: one vehicle appears large on each screen, with the odometer reading, the most recent fuel consumption, the average fuel consumption, and the next maintenance task side by side, and the photograph button below, always in the same place.
Thin example: every vehicle is lined up small on one screen, there is a great deal of explanatory text, and the photograph button changes its place from vehicle to vehicle.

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
- The language choice, both at the top of the screen and inside the settings.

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
Thin example: choosing fields for "receipt photograph" and "meter photograph" are lined up from the start, every empty input field is on display, and sorting and typing fall to the person using it.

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
Thin example: the same list of parts is applied to every model, and replacement times are counted even for parts that are not there.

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

- Patrolling a Space is absolutely forbidden. The inputs and the state inside a Space are never picked up by going and looking at intervals of time. A notice takes the form in which the server side of the Space sets work in motion at the moment of the operation itself. Judgement happens at the very moment a record changes: when a fuel record is added, when a maintenance record is added, when a vehicle is registered, when the odometer reading becomes known from reading a photograph, and at moments of that kind.
- There are three stages of notice: when the time is approaching (within 500 kilometres of the guide figure, or within 30 days of it), when the time has passed, and the serious alert when the time has passed while the part is still provisional.
- A provisional part is announced, as its time approaches, as a request for confirmation. If the real replacement point passes without any record arriving, the alert is a serious one.
- For the same vehicle, the same part, the same stage, and the same guide figure, the notice is not given again and again. A record of what has been announced is kept on the server side and used for the judgement. When a maintenance record arrives and the guide figure moves on to the next one, the new guide figure is announced afresh.
- The destination of the notice is that person's main chat. The arrangement never has the identifier of one particular person fixed into it. The destination is either held as a setting or handed to the work that is set in motion.
- The words of a notice include the name of the vehicle, the name of the part, how many kilometres or days remain, or, if the time has passed, by how many kilometres or days it has passed, and whether the part is provisional or confirmed. No abbreviations are used. Part names appear in everyday words.
- For a part whose timing is set by date, the approaching time is announced at the moment of the operation, and the work that is set in motion also prepares a notice for the guide date itself, so that it can be announced on that day too. This is never turned into a patrol.

Good example: "The engine oil on your scooter is 120 kilometres past its replacement point. The guide figure was 12,000 kilometres" is announced once, and not repeated until the stage changes.
Thin example: the same notice is sent every time the screen is opened, or it is picked up by a patrol that goes and looks at intervals of time.

## 8. Languages, units, and currency

- There are nine languages: Japanese, English, German, Spanish, French, Italian, Korean, simplified characters, and traditional characters. The names are as given at the beginning.
- The chosen language is remembered on the server side. It stays the same when the person leaves and comes back, when the screen is opened again, and on a different device.
- Part names appear in the everyday words of each country. In English they are air filter, oil filter, cabin air filter, spark plug, brake fluid, coolant, battery, chain, and drive belt. They are never replaced with invented paraphrases. No abbreviations are used.
- The writing of dates and numbers follows the country. A note written by the person using the notebook is kept exactly as written.
- Units for distance and volume (kilometres and miles, litres and gallons) and the currency symbol can be changed to suit the country. Stored values are kept uniform in kilometres and litres, and the change is made in the display.
- The way fuel consumption is expressed follows the form of the country: for example, kilometres for each litre, litres for each 100 kilometres, or miles for each gallon.
- The notes from reading photographs, and the list of parts researched for a model, also appear in the chosen language.
- The documents in each language are written in fine detail and to the same quality. The Japanese examples are not simply translated as they stand; the turns of phrase proper to each country are taken into account as well.

## 9. Records and calculations

- A fuel record holds the date, the odometer reading, the volume, the amount of money, the price for each litre, whether the tank was filled completely, and a note. It does not include the photographs of the receipt and the meter: once a photograph has been read and recorded, it is discarded and not stored, and only this data remains.
- Fuel consumption is worked out over the stretch between full-tank fill-ups. The volume of a fill-up that was not a full tank is carried over to the next full-tank fill-up.
- A maintenance record holds the date, the odometer reading, what was done, and the amount of money. It does not include a photograph of the meter or anything of that kind: once a photograph has been read and recorded, it is discarded and not stored. A record that names a part makes the notice for that part confirmed, and counting for that part starts again from that record.
- Photographs are not shown in the history, and there is no entrance for attaching a photograph to a record afterwards. When an update brings an existing installation to this form, photographs already stored inside are deleted. The records themselves are not deleted.
- Records can be corrected and deleted. Deleting a vehicle is arranged so that, before anything is deleted, it is clear that the records of that vehicle disappear along with it.
- Material used for testing, such as trial records, is not left behind in the real thing. When checking is finished, it is deleted on the spot.
- Personal records are kept only inside that person's Space. No personal records, secret values, or testing material go into the distributed package.

## 10. How it is built, with a check at each stage

The way the builder proceeds takes the following form.

1. Read the documents.
2. Explain what the tool does, in words the person using it can follow.
3. Ask the first questions (language and country, the model of the vehicle, whether it was bought new or used, and the current odometer reading) and receive the answers.
4. Research the model, show the list, ask what is not needed and what is wanted, and confirm the list.
5. Build it, checking at each stage.
6. Once it is built, compare it with the included reference screens and put right anything that is out of line.
7. Report to the person what was built and what was put right.

How updates are handled is asked once, at the time of the first setting up: "When a new version comes out, may it be updated automatically without asking you each time?" If the answer is yes, later updates are applied without asking, with a note each time one finishes; if the answer is no, the person is asked each time. Either way, the choice can be changed afterwards.

Secret values are kept only in the server-side settings of the screen that was built. Values are never written into conversation, logs, or documents. Any arrangement that moves on its own is written out openly, without hiding its conditions, in a form the person using it can change.

When the real thing cannot be built, it is not papered over with something else that merely pretends to work. The work stops, and the matter is talked over.

## 11. About the reference screens

The reference screens are in `../../../docs/reference/`. They are samples arranged so that no personal record can be recognised. They exist so that the arrangement of the screen, the colours, the place of the photograph button, and the form of the photograph entrance can be compared. The numbers and vehicle names are those of a sample, not real records.

The agreement about enlarging and shrinking: the arrangement of one vehicle on each screen does not fall apart on a smartphone or on a wide screen. The relationship between the tabs, the odometer reading, the fuel consumption, the next maintenance task, and the photograph button is kept. The photograph button stays in the same place, below.

## 12. The Common Chapter and the values specific to this product

This product follows the Common Chapter (`COMMON.md`, version 1.1.11).
The version of the framework it follows is 1.1.11.
Where the Common Chapter and this specification disagree, the Common
Chapter prevails. The common form for versions, checking the version and
updating, errors and the operation log, automatic error notices,
languages, installation, data, the screen and checking follows the
Common Chapter. Only the values specific to this product are written
here.

| Value | The value for Garage Notebook |
|---|---|
| Product name (for codes) | `garage_notebook` |
| Address of the place of distribution | https://github.com/moonstone-jp/garage-notebook |
| Where the version is checked | `version.json` at the place of distribution (https://raw.githubusercontent.com/moonstone-jp/garage-notebook/main/version.json). The minimum supported version and important notices are received in the notice from the operating server (the product name is `garage_notebook`) |
| The core of the product | Letting the owner know when maintenance is due. Working out fuel consumption is the motivation for keeping the record, and is not the core |
| What is asked first | Language and country, the model of the vehicle, whether it was bought new or used, and the current odometer reading. Whether updating is automatic is asked once, as in the Common Chapter |
| What is added to the settings screen | Language, units for distance and volume, and currency. The basics from the Common Chapter (automatic updating, a manual check of the version, the setting to stop the error notices, copying diagnostic information, and showing the version) are placed as they are |
| Shape of the data, upper limit on storage, how it is taken out, how use is ended | Chapter 13 |
| Patrols that go and look outside | None. The version and the notice are checked only when the Space is opened and when checking by hand |
| Whether the operation log is shown on screen | It is not shown. No screen is built for it |

The version is shown at the bottom of the settings screen. While
updating, only "Updating" is shown on screen. The wording on screen when
something has failed is only "An error has occurred" (in each language),
and the reason and the internal arrangements are not shown on screen.
Error notices are sent automatically to the common receiving point, as
in the Common Chapter, and sending them is also written in the guidance
at the entrance. A setting to stop them is placed on the settings
screen, and the default is to send them.

## 13. Storing the data, taking it out, and ending use

- Records of filling up, records of maintenance, registrations of
  vehicles, settings and the choice of language are stored inside the
  owner's Space, and no upper limit is placed on the number of entries.
- The upper limit for the operation log is 500 entries. Beyond that,
  entries are removed from the oldest, and records that are not
  complete are not removed.
- Photographs are read, recorded, and then discarded without being
  stored (chapters 3 and 9).
- How the data is taken out: none. The list of records can be seen on
  screen, but no entrance for taking it out as a file is placed.
- When use is ended: removing the Space removes the vehicles, the
  records, the settings and the operation log. Error notices sent to
  the operating server remain only for the storage period (90 days) and
  are removed after that. Cancelling a registration: none (there is no
  registration with anything outside).

## 14. List of operations (reason codes, stages, conditions for success, upper limits on waiting time)

The common codes follow the table in the Common Chapter, with the
product name `garage_notebook` placed at the front. The operations
specific to this product are as follows. Success is spoken of only after
the response has been confirmed.

| Operation | Reason code (when it fails) | Stage | Condition for success | Upper limit on waiting time | Can it be undone |
|---|---|---|---|---|---|
| Making a photograph smaller | `garage_notebook.photo_read.shrink_failed` | `shrink` | A photograph whose long side is at most 1280 pixels has been obtained | 30 seconds | It can be undone |
| Reading a photograph | `garage_notebook.photo_read.unreadable` | `read` | The values read have gone into the fields. Where they cannot be read, the user is asked again | 120 seconds | It can be undone |
| Storing a record | `garage_notebook.record_save.save_failed` | `save` | The stored record is read back and the same values come back | 30 seconds | It can be undone (it can be corrected and removed) |
| Researching the model | `garage_notebook.vehicle_register.research_failed` | `research` | The list of parts has been shown to the owner. A part that cannot be researched is placed provisionally or the owner is asked about it | 300 seconds | It can be undone |
| Notifying the main chat | `garage_notebook.maintenance_notify.send_failed` | `send` | That the notice arrived has been confirmed in the response | 60 seconds | It cannot be undone. It is not duplicated for the same vehicle, part, stage and guide value |

## 15. Table of acceptance conditions

| Number | Starting point | Operation | Expected result |
|---|---|---|---|
| 1 | A vehicle is registered | Hand over photographs of the receipt and the meter | The vehicle is worked out, the fuel consumption appears, and the screen switches to that vehicle |
| 2 | A vehicle is registered | Press "OK" with only a photograph of the meter | The user is asked "Maintenance?", and what they answer remains in the maintenance record |
| 3 | A record is stored | Open the screen again | No photograph is shown, and only the data of the record remains |
| 4 | A new vehicle | Give the model and register it | The list of parts is shown, and the user is asked what is not needed and what is wanted before it is confirmed |
| 5 | A used vehicle | Register it | The parts begin to be counted provisionally and are not treated as confirmed |
| 6 | There is a record whose maintenance time is approaching | Add a record of filling up | The main chat is notified once only, and it is not repeated |
| 7 | At least six hours since the last check of the version | Open the Space | `version.json` at the place of distribution and the notice from the operating server are checked |
| 8 | Less than six hours since the last check of the version | Open the Space | The check on opening is not made |
| 9 | The settings screen is open | Check the version by hand | One of "There is no new version", "Version such-and-such is available" and "It could not be checked" appears |
| 10 | The settings screen is open | Look at the bottom of the screen | The current version is shown |
| 11 | Conditions under which an operation fails | Carry out that operation | Only "An error has occurred" appears on screen, the code and stage remain in the operation log, and a notice is sent to the common receiving point |
| 12 | The setting to stop the error notices is on | An operation fails | No notice is sent, and no notice waiting to be sent remains |
| 13 | Any of the nine languages | Open the screen | It is shown in that language, and the chosen language is remembered |
| 14 | An update has finished | Open the screen | The data, settings and language remain, and the version shown is the new version |
